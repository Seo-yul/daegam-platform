# 대감 (Daegam)

[English](README.md) | 한국어

대감은 회사가 가진 API 를 MCP Tool 로 바꾸고, Gateway 로 묶고, 그 Tool 을 쓰는 Agent 를 만들어 운영하고 통제하는
콘솔이다. 모든 것은 회사의 Kubernetes 클러스터에서 동작한다.

왼쪽 메뉴는 일하는 순서대로 놓여 있다. **Tool** 에는 MCP Hub, Backend APIs, MCP Servers, Gateways 가 있고,
**Agent** 에는 Agents, Skills, Knowledge Base, Database 가 있다. **관리** 에는 Tenant Settings, Audit, Usage,
Clusters, Platform Settings 가 있다. 첫 화면은 배포한 Agent 와 나누는 대화다. 콘솔은 한국어와 영어로 볼 수 있다.
아래 화면은 실제로 동작하는 설치본에서 찍었다.

![MCP Tool 로 답하는 Agent 와의 대화](.github/readme/ko/chat.webp)

Agent 는 MCP Tool 로 읽어 온 날짜로 답한다. 답 아래 줄에는 그 턴에 쓴 토큰이 나오고 여기서 트레이스를 연다.

## API 에서 MCP Tool 까지

### Backend APIs

WSDL, Swagger 2.0, OpenAPI 3.x 문서를 올리거나 붙여 넣는다. 콘솔은 문서를 검사해 어떤 Tool 이 나오는지 보여 주고,
WSDL 과 Swagger 2.0 은 OpenAPI 3.x 로 바꿔 저장하기 전에 손볼 수 있게 한다. Backend API 에는 버전이 쌓이고 버전마다
통과·경고·실패 수를 담은 검사 결과가 붙는다. 실제로 부를 Endpoint, 인증 방식, 자격증명이 든 Kubernetes Secret 의
이름도 여기에 둔다. 플랫폼은 Secret 의 이름만 저장하고 값은 읽지 않는다.

![버전, 접속 정보, Tool 이 보이는 Backend API](.github/readme/ko/backend-api.webp)

### MCP Servers

MCP Server 는 Backend API 를 하나 이상 정해 그 버전을 고정하고, 선택한 Tool 만 내보낸다. Backend API 에 새 버전이
생겨도 이미 배포된 서버는 바뀌지 않는다. 저장할 때마다 리비전이 생긴다. 두 리비전을 비교하고, 하나를 클러스터에
배포하고, 고친 뒤에는 재배포한다. 배포 해제는 클러스터에서 도는 것만 지우고 정의는 남긴다.

**Tool 규칙**은 Tool 마다 누가 부를 수 있는지를 정한다. 역할(viewer, developer, tenant-admin)이 있는 멤버, 인증
제공자의 그룹, 지정한 Agent 가 그 대상이다. 외부에 데이터를 쓰지 않는 Tool 은 읽기 전용으로 표시한다. 인자 조건에
맞지 않는 호출은 백엔드에 보내지 않고 거절한다.

![MCP Server 의 Tool 규칙과 리비전](.github/readme/ko/mcp-server-rules.webp)

나머지 탭에서는 클러스터 안 엔드포인트와 외부 주소, 준비 상태, 이 서버를 쓰는 허브 항목과 Gateway, 호출 메트릭을
본다. Advanced 탭은 클러스터 리소스를 그대로 보여 주고, 플랫폼이 관리하는 값은 잠가 둔다.

### MCP Hub

허브는 테넌트가 쓸 수 있는 Tool 의 출처를 모아 둔 목록이다. 게시한 MCP Server, URL 이나 컨테이너 이미지로 등록한
외부 MCP 서버, 플랫폼이 제공하는 `web_fetch` 와 `web_search`, Tool 로 게시한 Agent 가 여기에 모인다. **카탈로그에서
가져오기**는 ToolHive 카탈로그의 공개 MCP 서버를 보여 주고 등록 폼을 채워 준다. 컨테이너 이미지는 Platform
Settings 에 정한 레지스트리에 있고, 정한 키로 서명된 것만 받는다.

![외부 MCP 서버의 등록 폼을 채워 주는 MCP 카탈로그](.github/readme/ko/hub-catalog.webp)

### Gateways

Gateway 는 허브 항목 여럿을 MCP 엔드포인트 하나로 묶는다. 백엔드 사이에 Tool 이름이 겹칠 때 어떻게 풀지, 백엔드가
실패하면 어떻게 할지를 정한다. Gateway 에도 Tool 규칙이 있다. 이 규칙은 서버의 규칙에 더해 적용되므로, 서버가 막은
호출을 Gateway 에서 열 수는 없다. Gateway 를 허브에 게시하면 다른 Gateway 의 백엔드로 쓸 수 있다.

Gateway 를 Ingress 로 외부에 노출하면 개요 탭에 Claude Code, Cursor, VS Code, Codex 에 붙여 넣을 설정이 나온다.
클라이언트는 로그인으로 연결하거나 토큰으로 연결한다. 로그인으로 연결하면 처음 부를 때 브라우저에서 로그인과 연결
허용 화면이 열린다.

![주소와 클라이언트 연결 설정이 보이는 Gateway](.github/readme/ko/gateway.webp)

## Agent

### 캔버스에서 만든다

Agent 는 노드를 이어 만든 그래프다.

| 노드 | 정하는 것 |
|---|---|
| Chat 트리거 | 세션 TTL, 턴 수, 사용자별 분당 한도, 인사말 |
| 에이전트 | 메인 하나와 서브 여럿. 프롬프트, 실행 한도, 응답 형식 |
| 모델 | provider 와 모델, 출력 토큰, 추론 강도, 폴백 모델 |
| MCP | Gateway 나 MCP Server 의 Tool, Tool 별 승인과 타임아웃 |
| 메모리 | Postgres 또는 Redis 체크포인터, 세션 색인, 공유 카운터, 사용자별 장기 기억 |
| 가드레일 | 최대 길이, 차단 패턴, PII 마스킹, 판정 모델 |
| 지식 | Knowledge Base 를 검색 Tool 로 붙인다 |

캔버스는 노드를 놓을 때마다 그래프를 검증한다. 템플릿을 쓰면 바로 동작하는 Agent 에서 시작할 수 있다. 저장한
리비전은 테스트 채팅으로 먼저 대화해 보고, 레플리카와 리소스, 외부 노출을 정해 배포한다. Scale to zero 를 켜면
대화가 없는 동안 파드를 0개로 줄였다가, 다음 대화나 자동 실행이 오면 다시 띄운다.

![Gateway 의 Tool 을 붙인 Agent 캔버스](.github/readme/ko/agent-canvas.webp)

Agent 에는 MCP Tool 말고도 붙일 수 있는 것이 있다.

- **코드 실행.** 대화마다 격리된 작업 공간이 생기고, Agent 는 거기서 Python 과 셸 명령을 실행하고 파일을 만든다.
  작업 공간은 네트워크에 연결되지 않으며, 30분 동안 쓰지 않거나 대화가 닫히면 지워진다.
- **Skills.** Skill 은 `SKILL.md` 로 적은 절차다. Agent 는 요청에 맞는 Skill 을 읽고 그 절차를 따른다.
- **Knowledge Base 와 Database.** Database 는 한 번 등록해 두고 쓰는 Postgres 나 Redis 다. Knowledge Base 는 문서를
  임베딩 모델로 색인해 Database 에 넣고, Agent 가 이를 검색한다.
- **다른 Agent.** 허브에 게시한 Agent 는 같은 테넌트의 다른 Agent 가 Tool 로 부른다.
- **예산.** 세션당, 일당 토큰 예산을 걸어 두면 토큰을 지나치게 쓰는 Agent 가 멈춘다.

### 승인

Tool 마다 실행 전에 사람이 내릴 수 있는 결정(approve, edit, reject, respond)을 선택한다. 대화는 그 호출에서 멈춰
인자를 보여 주고 결정을 기다린다. 사용자는 선택을 30일 동안 기억하게 할 수 있고, 기다리는 요청은 Agent 의 승인함
탭에 모인다.

![대화에서 승인을 기다리는 Tool 호출](.github/readme/ko/approval.webp)

### 트레이스, 메트릭, 평가

턴마다 모델 호출과 Tool 호출이 걸린 시간과 함께 트레이스로 남는다. 본문 기록을 켜면 인자와 결과도 함께 남는다.

![Tool 호출을 펼친 턴의 트레이스](.github/readme/ko/trace.webp)

메트릭 탭은 세션, 완료한 턴, 토큰, 지연, 비용을 세고, 모델 호출과 Tool 실행을 오류 수와 함께 나눠 보여 준다.
답변에는 좋아요와 아쉬워요 피드백이 쌓이고, 이를 평가 세트의 사례로 복사한다. Agent 는 사람 없이도 실행된다.
일정(cron)에 맞춰 실행되거나, 다른 시스템이 웹훅 트리거로 실행한다.

![Agent 의 메트릭](.github/readme/ko/agent-metrics.webp)

## 청지기

청지기는 화면 오른쪽 패널에 있는 플랫폼 비서다. "Petstore 스펙으로 MCP Server 를 만들어 줘" 처럼 말로 시키면
플랫폼 API 를 불러 그 일을 대신 한다. 청지기는 로그인한 사용자의 권한으로 움직이므로, 사용자가 할 수 없는 일은
청지기도 할 수 없다. 배포, 삭제, 설정 변경은 사용자의 승인을 받은 뒤에 한다. 감사 로그에서는 청지기가 한 것만 골라
볼 수 있다.

![MCP Server 를 만들고 배포 승인을 기다리는 청지기](.github/readme/ko/steward.webp)

## 회사 전체에서 운영하기

### 테넌트, 역할, 로그인

모든 리소스는 테넌트에 속하고, 테넌트마다 네임스페이스와 멤버, 역할이 따로 있다. Tenant Settings 에서는 기본
클러스터와 사용할 수 있는 클러스터, 네임스페이스의 ResourceQuota 를 정한다. CI 처럼 사람 없이 MCP 를 부르는
프로그램에 줄 서비스 어카운트도 여기서 만든다. 로그인은 로컬 계정이나 OIDC 로 한다. OIDC 를 쓰면 Group Mappings 가
인증 제공자의 그룹을 테넌트와 역할에 이어 준다.

### 감사

감사 로그는 둘로 나뉜다. **Platform API** 는 콘솔에서 누가 무엇을 바꿨는지를 남긴다. **MCP proxy** 는 Tool
호출마다 Tool, 백엔드, 부른 주체, 거쳐 간 구성요소를 남긴다. 그래서 Agent 가 Gateway 를 거쳐 MCP Server 를 부른
호출은 단계마다 기록된다.

![Tool 호출만 골라 본 MCP proxy 감사 로그](.github/readme/ko/audit.webp)

### 사용량과 비용

Usage 는 테넌트가 LLM 호출과 웹 검색에 쓴 토큰과 비용을 보여 주고, Platform Usage 는 모든 테넌트의 사용량을 함께
보여 준다. 둘 다 CSV 로 내려받을 수 있다. 비용은 모델별 가격표로 계산하고, 관리자가 규칙을 더하면 그 규칙이 기본
가격보다 우선한다. LLM 게이트웨이를 켜면 Agent 와 청지기가 provider 대신 게이트웨이를 부른다. 이때 provider 키는
게이트웨이만 가지며, 분당 토큰 한도를 테넌트와 provider 마다 걸 수 있다.

### 클러스터

대감은 자신이 설치된 클러스터에 배포하고, 등록해 둔 다른 클러스터에도 배포한다. 클러스터의 preflight 는 Kubernetes 와
ToolHive 버전, NetworkPolicy 가 집행되는지, 플랫폼에 필요한 권한이 모두 있는지를 확인한다. 코드 실행은 그 클러스터의 격리
점검이 통과한 뒤에 열리고, 동시에 쓸 수 있는 작업 공간 수가 화면에 나온다.

![preflight 와 코드 실행 격리 점검이 보이는 클러스터](.github/readme/ko/cluster.webp)

### Platform Settings

Platform Settings 에는 모든 테넌트에 적용되는 값이 모여 있다. 기본 이미지와 모델, 기본 클러스터, OIDC, 청지기,
LLM provider, LLM 게이트웨이와 토큰 한도, Agent 트레이스를 외부 백엔드로 보내는 OTLP 내보내기, 허브 이미지의
레지스트리와 서명 키, 가격표, 웹 Tool 과 그 호출 한도, 사내망에서 쓰는 CA bundle 이 있다. 여기에 넣은 API 키는
Kubernetes Secret 에 저장되고 화면에 다시 나오지 않는다.

## Kubernetes 에서 동작하는 방식

WSDL, Swagger 2.0, OpenAPI 3.x 문서를 올리면 [spec2openapi](https://github.com/Seo-yul/spec2openapi) 가 FastMCP 가
읽을 수 있는 OpenAPI 로 바꾸고 검사한다. MCP Server 는 그 스펙에서 Tool 을 골라
[ToolHive](https://github.com/stacklok/toolhive) 오퍼레이터의 `MCPServer` CR 로 배포되고, 파드는 고정된 런타임
이미지 `mcp-runtime`(FastMCP)으로 뜬다. 여러 MCP 서버를 묶는 Gateway 는 ToolHive 의 `VirtualMCPServer` 다. Agent 는
캔버스 그래프이고 고정 이미지 `agent-runtime`(LangChain deepagents)의 Deployment 로 실행된다. 플랫폼은 파드를 직접
만들지 않는다. CR 을 적용하고, Agent 는 Deployment 를 적용한 뒤 그 상태를 읽는다.

```
Backend API ──▶ MCP Server (MCPServer CR, mcp-runtime 파드)
                    │  직접 게시
                    ▼
                 MCP Hub ──▶ Gateway (VirtualMCPServer CR)

Agent (캔버스 그래프; Deployment, agent-runtime 파드)
   Tool = MCP Server 나 Gateway, 지식 = Knowledge Base, 메모리 = Database (Postgres 또는 Redis)

외부 노출(선택): MCP Server(앞단 MCPRemoteProxy 를 거친다), Gateway, Agent 앞에 Ingress 를 둔다
```

MCP Server, Gateway, Agent 는 정의와 배포를 문서 하나에 함께 둔다. 만들면 `draft` 로 저장되고, 배포하면 CR 이나
파드가 클러스터에 생긴다. 배포 해제는 클러스터에 있는 것만 지우고 정의와 리비전은 남긴다.

## 설치와 개발

저장소 구조, 설치, 빌드와 테스트는 영어 README 의 [Repository layout](README.md#repository-layout),
[Installing](README.md#installing), [Building and testing](README.md#building-and-testing) 에 있다. Helm 차트의 값과
Secret, 업그레이드와 삭제 순서는 [charts/daegam/README.md](charts/daegam/README.md) 에서 다룬다.

## 기반 프로젝트

- [stacklok/toolhive](https://github.com/stacklok/toolhive): MCP 서버를 실행하고 관리하는 오퍼레이터 (Apache-2.0, Go).
- [Seo-yul/spec2openapi](https://github.com/Seo-yul/spec2openapi): 오래된 형식의 스펙을 FastMCP 가 읽는 OpenAPI 로
  바꾼다 (Apache-2.0, Python).
- [FastMCP](https://github.com/jlowin/fastmcp): mcp-runtime 의 MCP 서버 프레임워크.
- [LangChain deepagents](https://github.com/langchain-ai/deepagents): agent-runtime 의 에이전트 하네스.

## 라이선스

대감은 오픈 소스가 아니라 소스를 공개한(source-available) 소프트웨어다.
[PolyForm Strict License 1.0.0](LICENSE) 을 따르므로 비상업 목적으로만 사용할 수 있고, 배포하거나 수정하거나 이를
바탕으로 새 저작물을 만들 수 없다. 상업적 이용이나 수정본처럼 그 밖의 사용은 소유자([Seo-yul](https://github.com/Seo-yul),
janglab15@gmail.com)에게 문의한다. GitHub 이용 약관에 따라 누구나 저장소를 보고 GitHub 안에서 포크할 수 있지만, 포크에도
이 라이선스가 적용되므로 수정하거나 배포하려면 소유자의 허락이 필요하다. 다른 프로젝트에서 온 자료는 각자의 라이선스를
따른다([NOTICE](NOTICE)). 보안 문제는 [SECURITY.md](SECURITY.md) 에 적힌 방법으로 알린다. 라이선스의 조건은 영어
원문인 [LICENSE](LICENSE) 가 정한다.
