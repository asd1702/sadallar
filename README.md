# 사달라 (SADALLAR)

**대화로 시장과 내 계좌를 확인하고, 주문까지 준비하는 AI 주식 도우미**

"내 보유 종목 손익 알려줘", "이 종목 1주 시장가로 매수할 승인안 만들어줘"처럼 평소 말하듯 요청하면 AI가 실제 시세와 계좌를 조회해 답하고 주문안을 만듭니다. AI가 스스로 주문하지는 않습니다. 주문은 사용자가 내용을 두 번 확인한 뒤에만 증권사로 전송됩니다.

> SSAFY 15기 특화 프로젝트 · 팀 프로젝트 · GitLab에서 이전한 저장소

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 시장·종목 조회 | 지수, 등락 종목, 현재가, 가격 추이, 투자의견을 조회해 답변 |
| 종목 분석·비교 | 한 종목 분석, 두 종목 비교, 비슷한 종목 찾기 |
| 뉴스 요약 | 관련 뉴스를 찾아 요약하고 영향 정리 |
| 내 투자 현황 | 잔고, 수익률, 보유 종목과 포트폴리오 분석 |
| 주문 | 대화로 주문 승인안을 만들고 사용자가 확인하면 전송 |
| 주문·체결 내역 | 주문 상태, 체결 수량과 가격 조회, 상태 변경 알림 |

실제로 연동된 증권사는 한국투자증권입니다. 이미 접수된 주문의 취소와 정정은 지원하지 않으며, 증권사 앱에서 처리해야 합니다.

## 주문이 전송되기까지

1. AI가 종목, 수량, 가격을 정리하고 호가 단위, 상·하한가, 잔고, 매도 가능 수량을 검사해 **승인안**을 만듭니다. 승인안은 3분 뒤 만료됩니다.
2. 사용자가 승인 카드에서 `수락하기`를 누르고, 최종 확인 화면에서 `주문하기`를 누릅니다.
3. 백엔드가 저장된 승인안으로만 증권사에 주문을 전송합니다. 화면에서 보낸 종목이나 수량은 사용하지 않습니다.
4. 증권사에 체결 상태를 조회해 주문 내역에 반영하고 사용자에게 알립니다.

돈이 오가는 기능이라 다음 원칙을 지킵니다.

- **중복 주문 방지**: 승인안 하나로는 주문을 한 번만 실행할 수 있습니다.
- **불확실하면 다시 보내지 않음**: 응답 시간 초과처럼 결과를 알 수 없으면 `UNKNOWN`으로 남기고 자동으로 재전송하지 않습니다.
- **증권사 인증 정보 암호화**: 사용자의 증권사 API 키는 AES-GCM으로 암호화해 저장합니다.

자세한 내용은 [주문 실행 안전 규칙](docs/order-execution.md)에 있습니다.

## 시스템 구성

```mermaid
flowchart LR
    FE["Frontend<br/>React PWA"] -->|REST| BE["Backend<br/>Spring Boot"]
    BE -->|SSE 알림| FE
    BE --> DB[("PostgreSQL")]
    BE --> RD[("Redis")]
    BE <-->|요청 · 결과 이벤트| MQ["Kafka"]
    MQ <--> AG["Agent worker<br/>LangGraph"]
    AG --> LLM["LLM API"]
    AG --> MCP["MCP server<br/>조회 · 승인안 도구"]
    MCP -->|조회| KIS["한국투자증권<br/>Open API"]
    BE -->|주문 전송 · 상태 조회| KIS
```

- **AI 답변은 비동기로 처리합니다.** 백엔드가 질문을 Kafka에 넣으면 Agent worker가 답변을 만들고, 진행 상황은 SSE로 화면에 전달됩니다.
- **요청 유실을 막기 위해 outbox를 사용합니다.** 질문 저장과 Kafka로 보낼 요청 기록을 한 트랜잭션으로 묶습니다.
- **AI에는 주문 전송 권한이 없습니다.** MCP server의 주문 도구는 승인안만 만들고, 실제 전송은 백엔드가 맡습니다.
- **답변은 나가기 전에 한 번 더 검사합니다.** 투자 권유, 범위를 벗어난 답변, 민감 정보가 있으면 정해진 안내 문구로 바꿉니다.

## 인프라와 운영

백엔드와 AI 서버는 AWS의 k3s 클러스터에, 프론트엔드는 Vercel에 배포하도록 구성했습니다.

- **운영 구성 두 가지**: 비용을 줄인 `low-cost`(앱별 1개)와 가용성을 높인 `ha`(백엔드, Agent, MCP 각 3개)를 Git에서 전환합니다.
- **DB 이중화**: PostgreSQL 3대를 동기 복제로 구성해, 복제본 최소 한 곳에 기록된 뒤 저장이 완료됩니다.
- **배포 자동화**: GitLab CI/CD에서 테스트, 이미지 빌드, DB 스키마 확인, 배포를 차례로 실행합니다.
- **장애 대응 기록**: DB 이중화 설정이 실제로 적용되지 않았던 문제를 로컬에서 재현해 분석하고, 배포 후 검증을 추가했습니다. ([장애 기록](docs/incidents/2026-09-24-cnpg-ha-sync-not-reloaded.md))

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Zustand, Recharts, PWA |
| Backend | Java 17, Spring Boot 4, Spring Security, JPA, Resilience4j |
| AI | Python 3.14, FastAPI, LangGraph, MCP |
| Data | PostgreSQL 16, Flyway, Redis, Kafka |
| Infra | AWS, k3s, Kustomize, CloudNativePG, GitLab CI/CD, Vercel |
| 테스트·모니터링 | JUnit, pytest, k6, Prometheus |

## 폴더 구조

```text
├── FE/          # 웹 화면
├── BE/          # 백엔드 API, 주문 실행, 계좌 연결, 알림
├── AI/
│   ├── agent-server/   # 질문 분류와 답변 생성
│   ├── mcp-server/     # AI가 사용하는 증권 조회 · 승인안 도구
│   └── contracts/      # 백엔드와 AI 사이의 메시지 형식
├── database/    # DB 마이그레이션
├── k3s/         # 배포 설정
├── tests/sre/   # 부하 · 장애 전환 실험
├── docs/        # 설계, 운영 절차, 장애 기록
└── exec/        # 포팅 매뉴얼, 외부 서비스 정보, 시연 시나리오
```

## 빌드와 테스트

**Frontend** (Node.js 22)

```bash
cd FE
npm ci
npm run build
```

**Backend** (JDK 17). 테스트에는 암호화 키 환경 변수가 필요하며, 아래 값은 테스트 전용입니다.

```bash
cd BE
export APPKEY_ENC_CURRENT_KEY_ID=v1
export APPKEY_ENC_KEY_V1=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=
./gradlew test
```

**AI** (Python 3.14, [uv](https://docs.astral.sh/uv/))

```bash
cd AI/agent-server        # mcp-server도 같은 방법으로 실행
uv sync --locked --dev
uv run pytest
```

전체 서비스를 실행하려면 PostgreSQL, Redis, Kafka와 Google 로그인, 한국투자증권, LLM API 설정이 필요합니다. 환경 변수와 배포 순서는 [포팅 매뉴얼](exec/01_포팅_매뉴얼.md)을 참고하세요. MCP server의 기본 설정은 실제 증권사를 호출하지 않는 `mock` 모드입니다.

## 문서

| 문서 | 내용 |
| --- | --- |
| [시연 시나리오](exec/04_시연_시나리오.md) | 화면별 사용 흐름 |
| [포팅 매뉴얼](exec/01_포팅_매뉴얼.md) | 환경 변수, 빌드, 배포 |
| [외부 서비스 정보](exec/02_외부_서비스_정보.md) | Google, 한국투자증권, AWS 연동 |
| [백엔드-AI 메시지 계약](AI/contracts/mq-session-contract.v0.1.md) | Kafka 요청과 응답 형식 (제안 단계 문서) |
| [CI/CD 구조](docs/ci-cd-refactor.md) | 배포 파이프라인 설계 |
| [부하·장애 실험](tests/sre/README.md) | 실험 방법과 판단 기준 |

## 커밋 메시지 규칙

| **메시지 타입** | **설명**                                                    |
| --------------- | ----------------------------------------------------------- |
| **feat**        | ✨ 새로운 기능 추가 및 기존 기능 수정                       |
| **fix**         | 🐛 버그 수정                                                |
| **docs**        | 📚 문서 및 주석 수정                                        |
| **style**       | 🎨 코드 스타일 및 포맷팅 수정                               |
| **refact**      | ♻️ 기능 변화 없는 코드 리팩터링                             |
| **test**        | ✅ 테스트 코드 추가/수정                                    |
| **chore**       | 🔧 패키지 매니저 수정 및 기타 잡다한 변경(ex: `.gitignore`) |
| **merge**       | 🔀 브랜치 병합                                              |

💡 **사용 예시:**  
feat: 로그인 폼 생성 완료  
fix: 회원가입 에러 수정
