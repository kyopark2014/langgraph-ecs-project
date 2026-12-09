# ECS에서 LangGraph로 Agent 활용하기 

[Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-getting-started.html)를 활용하여 LangGraph Agent에서 단기/장기 메모리를 구현합니다. Agent는 MCP뿐 아니라 [Skill](https://github.com/anthropics/skills)을 활용하여 다양한 기능을 편리하게 구현할 수 있으며, [LangGraph](https://www.langchain.com/langgraph)로 구현한 Agent를 ECS Fargate에 배포하여 활용합니다. CloudFront → ALB → ECS Fargate로 Streamlit을 제공하고, User ID별로 대화·메모리를 분리합니다. **Agent (Chat)** 모드의 LangGraph checkpoint는 **Amazon S3 Files**를 `/mnt/workspace`에 마운트하여 ECS 태스크 재시작 후에도 유지합니다.

전체 인프라는 [installer.py](./installer.py)로 자동 배포합니다. Agent는 MCP와 skill을 함께 활용하여 RAG, 웹 검색, 문서 처리 등 다양한 작업을 수행할 수 있습니다.


<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c478ba4c-3dfb-4fa4-b25a-01b657bb043a" />


## Session Storage (S3 Files)

**Agent (Chat)** 모드에서 LangGraph 대화 이력(checkpoint)을 유지하려면 **Session Storage**가 필요합니다. 이 프로젝트는 ECS Fargate 태스크 재시작·배포 후에도 checkpoint를 유지하기 위해 **Amazon S3 Files**를 `/mnt/workspace`에 마운트하고, LangGraph **AsyncSqliteSaver**가 `langgraph_checkpoints.sqlite`에 대화 이력을 저장합니다.

| 구분 | AgentCore Memory (위 Memory 절) | S3 Files Session Storage (본 절) |
|------|--------------------------------|----------------------------------|
| 목적 | short/long term memory (MCP·strategy) | LangGraph **Agent (Chat)** checkpoint |
| 저장 형식 | Bedrock Memory 이벤트·record | SQLite `langgraph_checkpoints.sqlite` |
| 활성 조건 | Memory 체크박스 `Enable` | **Agent (Chat)** + `history_mode=Enable` |
| 백엔드 | AgentCore Memory API | S3 bucket `agentcore-sessions/` prefix |

### ECS Task Definition 마운트

[langgraph-runtime](https://github.com/kyopark2014/langgraph-runtime)의 AgentCore Runtime은 `s3FilesAccessPoint` API로 마운트합니다. **본 프로젝트(ECS)** 는 [installer.py](./installer.py)의 `deploy_ecs_service()`에서 ECS Fargate task definition에 S3 Files 볼륨을 붙입니다.

```python
# installer.py — deploy_ecs_service() 요약
task_definition_kwargs["volumes"] = [
    {
        "name": "session-storage",
        "s3filesVolumeConfiguration": {
            "fileSystemArn": file_system_arn,
            "accessPointArn": access_point_arn,
            "rootDirectory": "/",
        },
    }
]
container_definition["mountPoints"] = [
    {
        "sourceVolume": "session-storage",
        "containerPath": "/mnt/workspace",
        "readOnly": False,
    }
]
container_definition["environment"] = [
    {"name": "SESSION_STORAGE_DIR", "value": "/mnt/workspace"},
    # ... APP_CONFIG_JSON 등
]
```

ECS 태스크는 private subnet에서 실행되며, S3 Files mount target SG와 NFS **TCP 2049**로 통신합니다.

### LangGraph checkpointer 연동

기존 `MemorySaver`는 프로세스 메모리에만 저장되어 컨테이너가 재시작되면 history가 사라집니다. **Agent (Chat)** 모드(`history_mode=Enable`)일 때 [application/app.py](./application/app.py)가 요청마다 `asyncio.run(langgraph_agent.run_langgraph_agent(...))`을 호출하고, [application/chat.py](./application/chat.py)의 `ensure_checkpointer()`가 **AsyncSqliteSaver**를 초기화합니다. [application/langgraph_agent.py](./application/langgraph_agent.py)의 `buildChatAgentWithHistory()`가 이를 checkpointer로 사용합니다.

| 모드 | `history_mode` | checkpointer | 대화 이력 |
|------|----------------|--------------|-----------|
| **Agent** | `Disable` | 없음 (stateless) | 턴마다 초기화 |
| **Agent (Chat)** | `Enable` | AsyncSqliteSaver + S3 Files | User ID(`thread_id`)별 유지 |

| 경로 | 역할 |
|------|------|
| `/tmp/langgraph-checkpoints/{user_id}/langgraph_checkpoints.sqlite` | 런타임 working copy (NFS 잠금 회피) |
| `/mnt/workspace/{user_id}/langgraph_checkpoints.sqlite` | durable copy (S3 Files 마운트) |
| `s3://{bucket}/agentcore-sessions/{user_id}/...` | S3 동기화 대상 (NFS → S3 지연 ~60초) |

#### Streamlit + `asyncio.run()` 이벤트 루프

ECS Streamlit 앱은 요청마다 `asyncio.run()`으로 **새 이벤트 루프**를 만들고 종료합니다. `AsyncSqliteSaver` 내부 `asyncio.Lock`은 생성 시점 루프에 바인딩되므로, 전역 캐시를 그대로 재사용하면 두 번째 메시지부터 `RuntimeError: Lock ... is bound to a different event loop`가 발생할 수 있습니다.

이를 방지하기 위해 구현은 다음과 같습니다.

1. **`chat.ensure_checkpointer()`** — `_checkpointer_loop`로 현재 루프를 추적하고, 루프가 바뀌면 기존 SQLite 연결을 닫고 checkpointer를 재생성합니다. 초기화 동기화는 `threading.Lock()`을 사용합니다. `langgraph-checkpoint-sqlite` 미설치·SQLite 오류 시 `MemorySaver`로 폴백합니다.
2. **`langgraph_agent.run_langgraph_agent()`** — MCP·Skill·User ID·`history_mode` 변경 시, 또는 `history_mode=Enable`에서 이벤트 루프 ID(`active_loop_id`)가 바뀌면 캐시된 LangGraph `app`을 폐기하고 `create_agent()`로 재빌드합니다.
3. **요청 종료 시** — `persist_checkpoint_to_session_storage()`로 working DB를 `/mnt/workspace/{user_id}/`에 복사하여 다음 요청(새 루프)에서 `_restore_from_session_storage()`로 복원합니다.

```python
# application/chat.py — ensure_checkpointer() 요약
loop = asyncio.get_running_loop()
if _sqlite_checkpointer is not None and _checkpointer_loop is not loop:
    await _close_sqlite_checkpointer()   # 루프 변경 시 재생성
_restore_from_session_storage(checkpoint_db)
_sqlite_checkpointer = await _open_existing_sqlite_checkpointer(checkpoint_db)
_checkpointer_loop = loop
```

```python
# application/langgraph_agent.py — run_langgraph_agent() 캐시 무효화
loop_id = id(asyncio.get_running_loop())
if (
    app is None
    or active_mcp_servers != mcp_servers
    or active_skills != skill_list
    or active_history_mode != history_mode
    or current_id != chat.user_id
    or (history_mode == "Enable" and active_loop_id != loop_id)
):
    app, config = await create_agent(...)
```

요청 종료 시 [application/langgraph_agent.py](./application/langgraph_agent.py)의 `run_langgraph_agent()`가 `finally`에서 `persist_checkpoint_to_session_storage()`를 호출합니다.

```python
# application/langgraph_agent.py — run_langgraph_agent()
try:
    async for stream in app.astream(inputs, config, stream_mode="messages"):
        ...
finally:
    if history_mode == "Enable":
        await chat.persist_checkpoint_to_session_storage()
```

`buildChatAgentWithHistory()`는 compile 시 checkpointer를 전달합니다.

```python
return workflow.compile(
    checkpointer=chat.checkpointer,
    store=chat.memorystore,
)
```

사이드바 **대화 초기화** 버튼은 `chat.reset_checkpoint_state()`를 호출하여 메모리·checkpoint 상태를 초기화합니다 ([application/app.py](./application/app.py)).

### User ID와 thread_id

ECS Streamlit 앱은 AgentCore Runtime을 거치지 않으므로, 세션 키는 **User ID**를 사용합니다.

- `config["configurable"]["thread_id"]` = `chat.user_id`
- checkpoint 파일 경로 = `/mnt/workspace/{user_id}/langgraph_checkpoints.sqlite`
- 동일 User ID로 재접속하면 이전 checkpoint를 복원

```mermaid
sequenceDiagram
    participant UI as Streamlit (app.py)
    participant LG as langgraph_agent.py
    participant CP as chat.py (AsyncSqliteSaver)
    participant WS as /mnt/workspace (S3 Files)
    participant S3 as S3 agentcore-sessions/

    UI->>LG: asyncio.run — Agent (Chat), user_id
    LG->>CP: ensure_checkpointer() (루프 변경 시 재생성)
    CP->>WS: restore /mnt/workspace/{user_id}/ → /tmp/...
    LG->>LG: astream(..., thread_id=user_id)
    CP->>CP: SQLite read/write on /tmp/...
    LG->>CP: persist_checkpoint_to_session_storage()
    CP->>WS: copy /tmp/... → /mnt/workspace/{user_id}/
    WS-->>S3: 비동기 동기화 (~60초)
```

### 환경 변수·config.json

| 변수 / 키 | 기본값 | 설명 |
|-----------|--------|------|
| `SESSION_STORAGE_DIR` (환경 변수) | `/mnt/workspace` | ECS task definition에서 설정 |
| `s3_files_mount_path` (config.json) | `/mnt/workspace` | installer가 기록 |
| `s3_files_access_point_arn` | — | S3 Files access point ARN |
| `s3_files_file_system_id` | — | S3 Files file system ID |

`SESSION_STORAGE_DIR` 해석 순서 ([application/chat.py](./application/chat.py)의 `_resolve_session_storage_dir()`):

1. 환경 변수 `SESSION_STORAGE_DIR` (ECS task definition에서 설정)
2. `config.json`의 `s3_files_mount_path`
3. `/mnt/workspace` 디렉터리 존재 시 해당 경로
4. 로컬: `application/.session_storage`

로컬 개발 시 `/mnt/workspace`가 없으면 checkpoint durable 경로는 `application/.session_storage/{user_id}/`입니다.

### S3 Files 활용

LangGraph checkpoint를 ECS 배포·태스크 재시작 후에도 유지하려면 **Amazon S3 Files**를 bring-your-own 파일시스템으로 마운트합니다. [langgraph-runtime/README.md](https://github.com/kyopark2014/langgraph-runtime/blob/main/README.md)의 S3 Files 설계를 ECS Fargate에 맞게 적용한 것입니다.

| 항목 | ECS (본 프로젝트) | langgraph-runtime (참고) |
|------|-------------------|--------------------------|
| 마운트 방식 | ECS `s3filesVolumeConfiguration` | AgentCore `s3FilesAccessPoint` API |
| 네트워크 | Fargate private subnet + NFS 2049 | AgentCore Runtime VPC 모드 |
| 태스크 재시작 후 | checkpoint **유지** | cold start 후 **유지** |
| 실제 저장소 | S3 `agentcore-sessions/` prefix | 동일 |
| 앱 코드 | `SESSION_STORAGE_DIR=/mnt/workspace` | 동일 패턴 |

#### 전체 아키텍처

```mermaid
flowchart TB
    subgraph installer ["installer.py"]
        A[create_vpc] --> B[create_s3_files_session_storage]
        B --> C[attach_ecs_task_s3files_policy]
        C --> D[apply_s3_files_config → config.json]
        D --> E[deploy_ecs_service — S3 Files volume mount]
    end

    subgraph s3files_aws ["S3 Files (AWS)"]
        F[S3 bucket / agentcore-sessions/]
        G[File System + Mount Targets]
        H[Access Point]
    end

    subgraph ecs ["ECS Fargate"]
        I["/mnt/workspace 마운트"]
        J[Streamlit + langgraph_agent.py]
    end

    subgraph app ["application/chat.py"]
        K["AsyncSqliteSaver → langgraph_checkpoints.sqlite"]
    end

    B --> F
    B --> G
    B --> H
    E --> I
    I --> J
    J --> K
    H --> I
    K --> I
```

#### 배포 흐름 (`installer.py`)

VPC 생성 직후 `[5.5/10] Creating S3 Files session storage for ECS` 단계에서 다음을 **멱등**으로 프로비저닝합니다.

1. **`_get_or_create_s3files_sync_role()`** — S3 ↔ NFS 동기화용 IAM role (`elasticfilesystem.amazonaws.com` trust)
2. **`_get_or_create_s3files_file_system()`** — `agentcore-sessions/` prefix, bucket versioning `Enabled` 필수
3. **Security groups** — ECS SG ↔ mount target SG, NFS **TCP 2049**
4. **`_ensure_s3files_mount_targets()`** — private subnet별 mount target
5. **`_get_or_create_s3files_access_point()`** — POSIX `uid/gid: 0/0`
6. **`_ensure_s3files_file_system_policy()`** — ECS task role에 NFS `ClientMount` / `ClientWrite` 허용
7. **`attach_ecs_task_s3files_policy()`** — ECS task role IAM에 `s3files:GetAccessPoint`, `ListMountTargets` 등 추가
8. **`deploy_ecs_service()`** — task definition에 `s3filesVolumeConfiguration` + `mountPoints`
9. **기존 ECS 서비스 재배포** — 서비스가 이미 있으면 `update_service`로 task definition·`networkConfiguration`·`loadBalancers`를 함께 갱신. `services_stable` 대기 실패 시 `_log_ecs_service_diagnostics()`가 ECS 이벤트·stopped task 원인을 로그에 출력

`application/config.json`에 저장되는 키:

```json
{
  "s3_files_file_system_id": "fs-xxxxxxxx",
  "s3_files_access_point_arn": "arn:aws:s3files:...",
  "s3_files_mount_path": "/mnt/workspace",
  "ecs_session_vpc_subnets": ["subnet-aaa", "subnet-bbb"],
  "ecs_session_security_groups": ["sg-ecs-xxx"]
}
```

#### ECS task role IAM (요약)

`attach_ecs_task_s3files_policy()`가 task role에 아래 권한을 추가합니다.

```python
file_system_arn = f"arn:aws:s3files:{region}:{accountId}:file-system/{file_system_id}"

# Client mount/write (file system ARN + access point condition)
{
    "Sid": "S3FilesClientAccess",
    "Effect": "Allow",
    "Action": ["s3files:ClientMount", "s3files:ClientWrite", "s3files:ClientRootAccess"],
    "Resource": file_system_arn,
    "Condition": {
        "ArnEquals": {"s3files:AccessPointArn": "{access_point_arn}"}
    },
}
# GetAccessPoint (access point ARN)
{
    "Sid": "S3FilesGetAccessPoint",
    "Effect": "Allow",
    "Action": ["s3files:GetAccessPoint"],
    "Resource": "{access_point_arn}",
}
```

**S3 Files file system policy** — `_ensure_s3files_file_system_policy()`가 ECS task role을 Principal로 resource-based policy를 설정합니다.

배포 로그에서 아래 메시지로 S3 Files 적용 여부를 확인할 수 있습니다.

```text
[5.5/10] Creating S3 Files session storage for ECS
✓ S3 Files session storage ready for ECS
  S3 Files volume mounted at /mnt/workspace (access point: arn:aws:s3files:...)
  ECS Session Mount Path: /mnt/workspace
```

애플리케이션 로그에서 checkpoint 복원 여부:

```text
SQLite checkpointer opened (existing): /tmp/langgraph-checkpoints/{user_id}/langgraph_checkpoints.sqlite
Checkpoint persisted to session storage: /mnt/workspace/{user_id}/langgraph_checkpoints.sqlite
```

`opened (existing)`이면 이전 history 복원 성공, `initialized`이면 새 DB 생성(이전 history 없음)입니다.

#### 적용·재배포

```bash
cd langgraph-ecs-project
pip install -r requirements.txt   # langgraph-checkpoint-sqlite, aiosqlite 포함
python3 installer.py              # S3 Files + ECS task definition 재등록
```

Docker 이미지를 갱신한 경우 installer가 ECR push 후 ECS service를 `forceNewDeployment`합니다. 컨테이너 시작 시 [docker-entrypoint.sh](./docker-entrypoint.sh)가 ECS task definition의 `APP_CONFIG_JSON` 환경 변수를 `/app/application/config.json`으로 씁니다.

#### 주의사항

- S3 bucket **versioning은 `Enabled`** 여야 합니다 (`create_s3_bucket()` / `_ensure_s3_bucket_versioning_enabled`).
- S3 Files는 **private subnet + NFS 2049**가 필요합니다. SG·AZ가 맞지 않으면 태스크가 checkpoint에 쓰지 못할 수 있습니다.
- S3 Files는 NFS 기반이므로 S3 API로 즉시 읽어야 하는 downstream에는 동기화 지연(~60초)을 고려해야 합니다.
- access point POSIX UID/GID는 컨테이너 실행 사용자와 일치해야 합니다. 현재 구현은 `uid/gid: 0/0`(root)입니다.
- checkpoint 파일은 버킷 루트가 아니라 **`agentcore-sessions/`** prefix 아래에 동기화됩니다. 콘솔에서 prefix로 확인하세요.
- **의존성**: [Dockerfile](./Dockerfile), [requirements.txt](./requirements.txt)에 `langgraph-checkpoint-sqlite`, `aiosqlite`가 포함되어 있습니다.
- **트러블슈팅**
  - S3 bucket에 `agentcore-sessions/`가 없음 → 첫 대화 후 1~2분 대기, `history_mode=Enable` 및 `persist_checkpoint_to_session_storage` 로그 확인
  - `/mnt/workspace`에 `Permission denied` → `_ensure_s3files_file_system_policy()` 및 `attach_ecs_task_s3files_policy()` 재실행(installer 재배포)
  - 대화 초기화 후에도 파일이 남음 → S3 Files는 파일 삭제까지 동기화 지연 가능; 로컬은 `chat.reset_checkpoint_state()` + **대화 초기화** 버튼 사용
  - **Agent (Chat)** 두 번째 메시지에서 `Lock ... is bound to a different event loop` → `chat.py`·`langgraph_agent.py`의 이벤트 루프 재생성 로직이 포함된 최신 이미지로 재배포
  - ECS `Waiter ServicesStable failed` → installer 진단 로그·CloudWatch에서 `InvalidSubnetID` / `InvalidGroup` / 삭제된 target group 참조 여부 확인 후 `installer.py` 재실행
  - CloudWatch `/ecs/app-for-{project}` 로그에서 `SQLite checkpointer`, `Event loop changed; recreating SQLite checkpointer` 메시지 확인


## Operation Architecture

```mermaid
flowchart TB
  subgraph UI["Streamlit (app.py)"]
    UID[User ID 입력]
    MEMCHK[Memory on/off]
    M[대화 모드 선택]
    SKUI[Skill / MCP 선택]
  end

  subgraph MemoryStack["AgentCore Memory"]
    STM[Short-term: create_event / list_events]
    LTM[Long-term: strategy 추출 / retrieve]
    UJSON["user_{user_id}.json"]
  end

  subgraph LLM["Amazon Bedrock"]
    BR[Bedrock Runtime]
    CB["ChatBedrock (chat.get_chat)"]
  end

  subgraph Skills["Agent Skills (skill.py)"]
    SRC["skills/*/SKILL.md"]
    SM[SkillManager]
    BSP[build_skill_prompt]
    GSI[get_skill_instructions]
  end

  subgraph LangGraphStack["LangGraph Agent (langgraph_agent.py)"]
    RLA[run_langgraph_agent]
    SG[StateGraph]
    CM[call_model]
    TN[ToolNode]
    SC[should_continue]
    BT["Built-in: execute_code, write_file, read_file, bash, upload_file_to_s3, get_current_time"]
    MCPC[MultiServerMCPClient]
  end

  subgraph MCPServers["MCP Servers (mcp_config.py)"]
    STMCP[short-term memory]
    LTMCP[long-term memory]
    T[websearch / use-aws]
    R[knowledge base]
    WF[web_fetch / korea_weather / trade_info]
    OTH[aws_documentation / text_extraction / ...]
  end

  subgraph Storage["Artifacts / S3 / ECS / S3 Files"]
    ART[artifacts/]
    S3[(S3)]
    SF["S3 Files /mnt/workspace"]
    ECS[ECS Fargate]
  end

  UID --> RLA
  MEMCHK -->|save_to_memory| STM
  M --> RLA
  SKUI -->|skill_list| BSP
  SKUI -->|mcp_servers| MCPC

  RLA --> SG
  SG --> CM
  CM --> SC
  SC -->|tool_calls| TN
  TN --> CM
  CM --> CB
  CB --> BR
  TN --> BT
  TN --> GSI
  RLA --> MCPC
  BSP -->|system_prompt| CM
  GSI --> SM
  SM --> SRC
  MCPC --> MCPServers
  MCPC --> STMCP
  MCPC --> LTMCP
  STMCP --> STM
  LTMCP --> LTM
  STM --> UJSON
  LTM --> UJSON
  BT --> ART
  BT --> S3
  RLA --> SF
  SF --> S3
  ECS --> SF
```

| 모드 | 모듈 | 설명 |
|------|------|------|
| 일상적인 대화 | `chat.general_conversation` | 대화 이력 + ChatBedrock 스트리밍 |
| RAG | `chat.run_rag_with_knowledge_base` | Bedrock Knowledge Base 검색(`retrieve`) 후 ChatBedrock으로 답변 생성 |
| **Agent** | `langgraph_agent.run_langgraph_agent` | LangGraph StateGraph + built-in tools + MCP + Skills. `history_mode=Disable`, checkpointer 없음 (단일 턴) |
| **Agent (Chat)** | `langgraph_agent.run_langgraph_agent` | Agent와 동일 + **AsyncSqliteSaver** checkpointer. `history_mode=Enable`, `thread_id` = `user_id`, S3 Files `/mnt/workspace`에 영속화. Streamlit은 요청마다 `asyncio.run()` 사용 |
| 번역하기 | `chat.translate_text` | 한국어 ↔ 영어 번역 |
| 이미지 분석 | `chat.summarize_image` | ChatBedrock 멀티모달 (이미지 + 텍스트) 분석 |

### Context Window Management

긴 대화·거대 도구 결과(문서 fetch 등)를 처리하기 위하여 [runtime_agent/langgraph/langgraph_agent.py](./application/langgraph_agent.py)는 **두 계층**으로 컨텍스트를 관리합니다. 도구 출력 크기를 제한하고, 토큰이 임계치 이상이면 Codex처럼 compaction을 수행합니다. checkpointer·UI의 전체 대화는 유지하고, **모델에 넣는 입력만** 줄입니다.

```text
call_model 파이프라인
  sanitize (Bedrock용)
    → Tool Result Cap          # Codex: ~10k tok, head+tail
    → thinking sanitize
    → Codex Compaction         # 토큰 90% 임계치 + handoff 요약
    → system + messages → LLM
```

| 계층 | 역할 | 기준 |
|------|------|------|
| **Tool Result Cap** | 개별 도구 출력 크기 억제 | **~10k tokens**, head+tail middle truncate, **LLM 요약 없음** |
| **Conversation Compaction** | 대화가 길어질 때 오래된 구간을 handoff 요약으로 접기 | tokens (window의 90%), Codex local 스타일 |

#### Tool Result Cap (Codex local)

Compaction만으로는 **한 턴 안의 거대 `ToolMessage`**(예: `web_fetch`의 `get_raw_text`, MCP 조회 JSON)를 막지 못합니다. OpenAI Codex와 같이 **토큰 예산 + 가운데 truncate(head+tail)** 로 자릅니다. **LLM으로 도구 결과를 요약하지 않습니다.**

참고: [Codex truncate.rs](https://github.com/openai/codex/blob/main/codex-rs/utils/string/src/truncate.rs), 기본 `tool_output_token_limit` ≈ 10,000 tokens.

**기본값**

| 항목 | 상수 | 값 |
|------|------|-----|
| 도구 결과 1개 | `TOOL_RESULT_MAX_TOKENS` | **10,000** tokens |
| 토큰 추정 | `approx_tokens_from_text` | UTF-8 bytes / 4 |
| 자르기 | `truncate_middle_with_token_budget` | head 50% + tail 50%, 가운데 삭제 |
| 턴 합산 budget | (없음) | Codex와 같이 **결과마다 독립** cap |

**초과 시 형태**

```text
Warning: truncated tool output (original token count: N)
<head>…M tokens truncated…<tail>
```

마커/`Warning` 헤더는 retained text 예산 바깥에 붙습니다(Codex와 동일).

**삽입 위치**

1. **`_action_node`** — `ToolNode.ainvoke` 직후, state/checkpointer에 넣기 **전** (`_cap_tool_node_result`)
2. **`call_model`** — Bedrock용 메시지 정규화 후 `cap_tool_messages` 재적용 (옛 체크포인트 방어)

UI/SSE의 `truncate_for_stream`(약 8k)과 **별개**입니다. `tool_call_id`는 유지됩니다.

```python
# runtime_agent/langgraph/langgraph_agent.py
TOOL_RESULT_MAX_TOKENS = 10_000

def truncate_middle_with_token_budget(content, *, max_tokens=10_000) -> str: ...
def cap_tool_messages(messages, *, per_result_max_tokens=10_000) -> list: ...
def _cap_tool_node_result(result) -> dict: ...
```

단위 테스트: [runtime_agent/langgraph/test_tool_result_cap.py](./application/test_tool_result_cap.py)  
(head+tail 보존, 결과별 독립 cap, 요약 헬퍼 부재, 뒤 턴 본문 보존)

#### Conversation Compaction (Codex local)

OpenAI Codex **로컬** compaction을 LangGraph/`call_model`에 맞게 이식했습니다. 대화가 모델 context window의 **약 90%**에 이르면 오래된 구간을 handoff 요약으로 접고, 최근 사용자 발화와 **현재 턴**만 자세히 남깁니다.

참고 모델: [Codex Book — Compaction](https://xjli1972.github.io/the-codex-book-public/ch08-compaction.html), [codex compact.rs](https://github.com/openai/codex/blob/main/codex-rs/core/src/compact.rs)

**기본값**

| 항목 | 상수 | 값 |
|------|------|-----|
| 트리거 | `COMPACTION_TRIGGER_FRACTION` | context window의 **90%** |
| Hard cap | `COMPACTION_HARD_FRACTION` | **95%** (초과 시 retain user 예산 축소) |
| 최근 user 유지 | `COMPACTION_RETAIN_USER_TOKENS` | **20,000** tokens (newest-first) |
| 토큰 추정 | `approx_tokens_from_text` | UTF-8 bytes / 4 (Codex `APPROX_BYTES_PER_TOKEN`) |
| 요약 목표 | `COMPACTION_SUMMARY_TARGET_CHARS` | **8,000** chars |
| 기본 window | `COMPACTION_DEFAULT_CONTEXT_WINDOW` | **200,000** |

`get_model_context_window(model_id, model_type)`가 모델별로 window를 고릅니다. 예: Claude 1M급 ID → 1,000,000, OpenAI/GPT → 272,000, Nova/Ergo → 300,000, 그 외 → 200,000.

**State 필드** (모델 입력용 메타; UI 메시지 삭제 아님)

| 필드 | 의미 |
|------|------|
| `conversation_summary` | 지금까지 접힌 구간의 handoff 요약 텍스트 |
| `conversation_summary_through` | `messages`에서 이미 요약에 포함된 선두 인덱스 (증분 요약용) |

**모델 입력 레이아웃 (compaction 후)**

1. `[conversation summary]` — Codex식 checkpoint (Progress/Decisions, Constraints, Next steps, Critical data)
2. 최근 **HumanMessage**들 — ≤20k tokens, newest-first. 오래된 assistant/tool 본문은 verbatim으로 두지 않고 요약에 흡수
3. **마지막 HumanMessage → 끝까지** (`current_turn_tail`) — 해당 턴의 `AIMessage` / `ToolMessage` 쌍을 **그대로** 유지

3번은 Codex 원본(최근 user만 유지)과 다른 **필수 적응**입니다. Bedrock/LangGraph는 미해결 `tool_calls`↔`ToolMessage` 쌍이 필요하므로, 방금 받은 `use-context` 등 현재 턴 도구 결과를 요약만으로 대체하면 API 오류나 “본문을 못 봤다” 응답이 납니다.

**동작 단계**

1. `estimate_model_input_tokens` — 가능하면 최근 `AIMessage.usage_metadata`를 앵커로 쓰고, 그 이후 메시지만 bytes/4로 가산. 없으면 summary + uncovered tail을 bytes/4로 추정.
2. `tokens <= 90% * window` — 추가 compact 없이, 이미 요약이 있으면 `summary + retained users + tail` 뷰 유지.
3. 초과 시 — `conversation_summary_through`부터 **마지막 Human 직전**까지를 `summarize_conversation_segment`로 증분 요약.
4. `_retain_recent_user_messages` — 마지막 Human 이전의 실제 사용자 발화를 newest-first로 최대 20k tokens 복원.
5. `through`를 마지막 Human 인덱스로 갱신해 다음 호출에서 같은 구간을 재요약하지 않음.
6. 요약 실패 시 — 새 summary 없이 retained users + current-turn tail만 유지 (fallback).
7. 뷰가 95% hard cap을 넘으면 retain user 예산을 줄여 재구성.

```python
# runtime_agent/langgraph/langgraph_agent.py
COMPACTION_TRIGGER_FRACTION = 0.90
COMPACTION_HARD_FRACTION = 0.95
COMPACTION_RETAIN_USER_TOKENS = 20_000

def approx_tokens_from_text(text) -> int: ...
def get_model_context_window(model_id=None, model_type=None) -> int: ...
def estimate_model_input_tokens(messages, *, prior_summary="", prior_through=0) -> int: ...
def compact_messages_for_model(messages, *, prior_summary="", prior_through=0, context_window=...) -> tuple[list, str, int]: ...
def summarize_conversation_segment(messages, *, prior_summary="", target_chars=...) -> str | None: ...
```

단위 테스트: [runtime_agent/langgraph/test_conversation_compaction.py](./application/test_conversation_compaction.py)  
(트리거 미달 no-op, current-turn tool pair 보존, 증분 요약, fallback, retain user 예산, window 분기)

**Session Storage와의 관계**

- checkpointer(SQLite)에는 **전체 대화 이력**이 남습니다. Codex처럼 `replace_compacted_history`로 UI/롤아웃을 물리 교체하지 않습니다.
- compaction·cap은 LLM 컨텍스트 관리용이며, 화면 타임라인의 tool 결과 표시와는 별개입니다(SSE는 별도 truncate).

**CloudWatch 로그 키워드**

| 로그 | 의미 |
|------|------|
| `tool result truncated (codex middle):` | Tool Result Cap (head+tail) 적용 |
| `compacted conversation (codex-local):` | 대화 요약 성공 후 모델 뷰 재구성 |
| `compaction fallback without new summary (codex-local):` | 대화 요약 실패, users+tail만 유지 |

#### 두 계층의 관계 / 업계 대비

| 보호 | 무엇을 줄이는가 | 무엇을 못 막는가 |
|------|-----------------|------------------|
| Tool Result Cap (Codex middle) | **개별** tool 결과 크기 (~10k tok) | 오래된 대화 턴 자체 |
| Conversation Compaction | 오래된 **대화** (요약 + 최근 user) | 한 턴 안의 거대 tool 결과 |

**정상 구성 = Tool Result Cap + Codex Compaction.** 둘 다 `call_model` 경로에서 순서대로 동작합니다. 도구 결과에는 LLM 요약을 쓰지 않고, 대화가 길어질 때만 compaction 요약을 씁니다.

| | Codex (참고) | langgraph-ecs-project (현재) |
|--|--------------|---------------------|
| 대화 압축 트리거 | window **90%** tokens | 동일 |
| 대화 압축 후 유지 | 최근 user ≤20k tok + summary | 동일 + **current-turn tail** (Bedrock용) |
| Tool 출력 | ~10k tok, **head+tail**, 요약 없음 | **동일** |
| History | compaction 시 세션 history 교체 가능 | checkpointer/UI **유지**, 모델 뷰만 압축 |

## 배포하기

### installer.py로 배포하기

저장소를 클론한 후 `installer.py`로 전체 인프라(AgentCore Memory, Knowledge Base, VPC, **S3 Files 세션 스토리지**, ALB, ECS Fargate, CloudFront)를 배포합니다.

```bash
git clone https://github.com/kyopark2014/langgraph-ecs-project
cd langgraph-ecs-project
pip install -r requirements.txt
python installer.py
```

API 구현에 필요한 credential은 secret으로 관리합니다. 설치 시 필요한 credential 예시:

- 일반 인터넷 검색: [Tavily Search](https://app.tavily.com/sign-in) API Key (`tvly-`로 시작)
- 날씨 검색: [openweathermap](https://home.openweathermap.org/api_keys) API Key (Free plan)

설치가 완료되면 **CloudFront URL**(`sharing_url` in `config.json`)로 접속하여 Agent를 실행합니다. 앱 시작 시 **User ID**를 입력하고, 사이드바에서 **Memory** 및 MCP(`short term memory`, `long term memory`)를 선택합니다. **Agent (Chat)** 모드에서 User ID별 LangGraph checkpoint가 S3 Files(`/mnt/workspace`)에 영속화됩니다. 애플리케이션 코드 변경 후에는 Docker 이미지 재빌드·ECR push가 필요하며, `installer.py`가 ECS `forceNewDeployment`까지 수행합니다.

인프라가 더 이상 필요 없을 때에는 [uninstaller.py](./uninstaller.py)를 이용해 제거합니다.

```bash
python uninstaller.py
```

상세한 installer 동작은 [installer.md](./installer.md)를 참조하세요.


### MCP

Plugin의 Connector는 MCP를 이용해 구현합니다. Memory 관련 MCP는 아래와 같습니다.

- **short term memory**: [mcp_server_short_term_memory.py](./application/mcp_server_short_term_memory.py) — 최근 대화 이벤트 조회 (`list_events`)
- **long term memory**: [mcp_server_long_term_memory.py](./application/mcp_server_long_term_memory.py) — 시맨틱 검색·CRUD (`long_term_memory`)

기타 MCP 설정은 아래를 참조합니다.

- [Slack](https://github.com/kyopark2014/mcp/blob/main/mcp-slack.md): Slack 내용을 조회하고 메시지를 보낼 수 있습니다. SLACK_TEAM_ID, SLACK_BOT_TOKEN으로 설정합니다.

- [Tavily](https://github.com/kyopark2014/mcp/blob/main/mcp-tavily.md): Tavily를 이용해 인터넷을 검색합니다. [installer.py](./installer.py)에서 secret으로 설정후에 [utils.py](./application/utils.py)에서 TAVILY_API_KEY로 등록하여 활용합니다.

- [RAG](https://github.com/kyopark2014/mcp/blob/main/mcp-rag.md): Knowledge Base를 이용해 RAG를 활용합니다. IAM 인증을 이용하므로 별도로 credential 설정하지 않습니다.

- [web_fetch](https://github.com/kyopark2014/mcp/blob/main/mcp-web-fetch.md): playwright기반으로 url의 문서를 markdown으로 불러올 수 있습니다. 별도 인증이 필요하지 않습니다.

- [Google 메일/캘린더](https://github.com/kyopark2014/mcp/blob/main/mcp-gog.md): 구글 메일을 조회하거나 보낼 수 있습니다. Gog CLI를 설치하여 google 인증을 통해 활용합니다.

- [Notion](https://github.com/kyopark2014/mcp/blob/main/mcp-notion.md): Notion을 읽거나 쓸 수 있습니다. [installer.py](./installer.py)에서 secret으로 설정후에 [utils.py](./application/utils.py)에서 NOTION_TOKEN을 등록하여 활용합니다.

- [text_extraction](https://github.com/kyopark2014/mcp/blob/main/mcp-text-extraction.md): 이미지의 텍스트를 추출합니다. 별도 인증이 필요하지 않습니다.





## 실행 결과



## Reference

[langgraph-runtime — Session Storage / S3 Files (참고)](https://github.com/kyopark2014/langgraph-runtime#session-storage)

[installer.md — 인프라 상세](./installer.md)

[uninstaller.py — 인프라 삭제](./uninstaller.py)

[Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-getting-started.html)

[agentcore-memory (참조 프로젝트)](https://github.com/kyopark2014/agent-memory)

[anthropics / skills](https://github.com/anthropics/skills)

[Agent Skills](https://agentskills.io/home)

[Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)

[Claude Code Skills](https://support.claude.com/en/articles/12512176-what-are-skills)

[example skills](https://github.com/anthropics/skills)

[Agent Skills for Strands Agents SDK](https://github.com/aws-samples/sample-strands-agents-agentskills)

[Claude Code Plugins: Orchestration and Automation](https://github.com/wshobson/agents/tree/main)

[Deep Agents CLI](https://github.com/langchain-ai/deepagents/tree/master/libs/cli)

[Using skills with Deep Agents CLI](https://www.youtube.com/watch?v=Yl_mdp2IiW4)

[Open Agent Skills](https://skills.sh/)
