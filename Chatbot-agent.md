# Chatbot Agent 작업 기획안

작성 기준: 2026-11-29 현재 작업 트리의 `com.sh.commercechatbot` 코드.
이 문서는 단일 상품 리뷰 상담을 위한 제한된 Tool Calling의 현재 구현과 남은 작업을 정의한다.
기존 고정 대화 단계·의도 분류 JSON을 현재 실행 흐름으로 사용한다고 가정하지 않는다.
체크된 항목은 코드가 존재한다는 의미이며, 실제 API 평가나 운영 준비 완료를 의미하지 않는다.

## 1. 목적과 범위

사용자 요청과 대화 이력을 LLM에 전달하고, LLM이 필요한 Tool과 인자를 선택하게 한다.
서버는 Tool 실행 권한·인자·상품 범위를 검증하고 데이터를 조회한다.
LLM은 실행 결과를 받은 뒤 추가 Tool 호출, 사용자 질문, 근거 안내 또는 판단 보류를 선택한다.

목표는 모든 대화 분기를 서버에 나열하는 부담을 줄이면서 상담 조건과 리뷰 근거의 정확성을 유지하는 것이다.
Agent라는 명칭이나 Tool 호출 성공만으로 개선을 판단하지 않는다.

포함 범위:

- 상품명 검색, 후보 확인·선택, 단일 ProductVariant 확정
- 사용자 제공 신체정보·핏·착용 요구에 따른 리뷰 검색
- 신체정보 없는 리뷰 검색과 제한된 리뷰 경향 안내
- 동일 상담의 조건 변경, 사용자 확인을 거친 상품 전환
- Redis 상담 세션과 제한된 수동 Tool Calling 반복

제외 또는 후속 범위:

- 복수 상품 자율 비교, 주문·결제·취소 실행, Commerce 원본 수정
- 별도 Agent 서버 신설, 무제한 재검색
- 실제 판매 옵션 조회·추천 사이즈 검증: 사용자가 현재 범위에서 제외
- SSE: 현재 기본 상담 API에 연결되어 있지 않으며 후속 과제

## 2. 실제 요청 처리 구조

```text
POST /api/chat
→ ChatService: ChatType에 맞는 Agent·SessionRepository 선택
→ prepareLlmRequest: 요청 검증 → Redis 조회/신규 세션 생성
→ saveSession: 현재 USER 메시지 저장
→ LlmChatRequestDto 생성
→ ReviewAgent.respond
   → 모델에 맞는 LlmClientService 선택 / 동시 실행 permit 획득
   → createInitialRequest: Prompt + 서버 후보·확정 상품 + 대화 이력 + Tool 정의
   → runStep: GptService.getNonStream → OpenAI 응답
      ├─ 일반 답변: 최종 문자열 반환
      └─ tool_calls:
         → 호출 개수·허용 Tool·누적 예산·중복 검사
         → ReviewAgentToolRegistry.execute
         → 검증 후 ReviewAgentToolService의 실제 메서드 실행
         → 상품 검색이면 Redis 후보 갱신
         → createFollowUpRequest: ASSISTANT 호출 + TOOL 결과 메시지 추가
         → runStep 재실행
→ ChatService.saveResponseSession: 최신 세션 재조회 → 최종 ASSISTANT 답변 저장
→ Mono<ResponseEntity<ChatResponseDto>> JSON 응답
```

LLM은 메서드를 직접 실행하거나 ES·Redis에 직접 접근하지 않는다.
Spring AI의 `@Tool`, `@ToolParam`, `ToolDefinition`을 스키마 작성에 사용하지만,
자동 Tool 실행 루프는 사용하지 않는다. Registry와 Agent가 실행·재요청을 수동 관리한다.

### 2.1. 전체 실행 Flow — 현재 구현

```text
사용자 요청
  ↓
ChatService
  ├─ 요청 검증 / 세션 조회
  └─ USER 메시지 Redis 저장
  ↓
ReviewAgent
  └─ Prompt + 대화 + 상품 컨텍스트 + Tool 정의 구성
  ↓
LLM 요청 ◀─────────────────────────────────────┐
  │                                           │
  ├─ 일반 답변                                │
  │    → 최종 답변 추출                        │
  │    → 최신 세션 조회 / ASSISTANT 저장        │
  │    → JSON 응답 / 요청 종료                 │
  │                                           │
  └─ Tool 호출 요청                           │
       → 허용 Tool·개수·예산·중복 검사          │
       → Registry: 인자·소유권·상품 범위 검증   │
       → ToolService 실행                      │
       → 결과 DTO 생성 / 상품 검색이면 후보 저장│
       → 호출·결과 메시지 추가 ─────────────────┘

예산 소진·중복 → 제한 안내 → 최종 답변 저장 → 종료
잘못된 호출·검증 실패·실행 실패·timeout → 오류 종료
```

세션 조회·저장 실패도 오류 종료한다. 위 반복은 하나의 HTTP 요청 내부에서만 진행된다.
사용자에게 확인 질문을 반환하면 해당 요청은 끝나며, 다음 사용자 메시지는 새로운 요청으로 시작한다.

### 2.2. 상품 검색·확인 Flow — Prompt가 의도하는 정상 경로

```text
현재 요청 + 이전 대화 해석
  │
  ├─ 동일 상품이 이미 확정됨 → 리뷰 검색 판단
  │
  └─ 미확정 또는 다른 상품 요청
       │
       ├─ 상품명 없음 → 상품명 질문 → 요청 종료
       │
       └─ 상품명 있음 → searchProductByName → ES 검색
            ↓
          candidates 저장
            │
            ├─ 0개 → 상품명 재확인 질문 → 요청 종료
            ├─ 1개 → “이 상품이 맞나요?” → 요청 종료
            └─ 여러 개 → 후보 선택 요청 → 요청 종료

────────────── 다음 사용자 요청 ──────────────

사용자 확인·선택 + 저장된 후보 해석
  │
  ├─ 모호함 → 추가 확인 질문 → 요청 종료
  │
  └─ 명확함 → confirmProductSelection
                → 서버가 소유권·현재 후보 검증
                → productDto 저장 / candidates 비우기
                → CONFIRMED 결과를 LLM에 전달
                → 리뷰 검색 판단
```

키·몸무게·핏이 처음 요청에 포함돼도 후보 확인은 생략하지 않는다.
이 그림의 의미상 순서는 Prompt 정책이며 서버가 모든 전이를 강제한 상태는 아니다.
현재 LLM이 확인을 건너뛰면 Registry에서 예외가 발생할 수 있다.

### 2.3. 리뷰 검색·재판단 Flow

```text
확정 상품 + 사용자 제공 조건
  │
  ├─ 키 또는 몸무게 있음
  │    → searchReviewByBodyInfoAndPreferenceQuery
  └─ 신체정보 없음
       → searchReviewAll
  ↓
Registry: 확정 상품 ID 일치 검증
  ├─ 실패 → 현재 구현은 예외로 종료
  └─ 통과
       ↓
     상품 필터 + 제공된 신체조건만 적용
       ├─ 착용 요구 검색어 있음 → Embedding + KNN
       └─ 검색어 없음 → 일반 필터 검색
       ↓
     최대 10개 리뷰 근거 DTO → LLM 재판단
       │
       ├─ 안내 가능 → 경향·상충 내용·한계 설명
       ├─ 추가 정보 필요 → 사용자 질문
       └─ 근거 부족
            ├─ 대체 검색 미허용 → 판단 보류
            └─ 같은 신체조건의 대체 검색 명시적 허용
                 → 신체조건 Tool의 핏 검색 0건인 경우
                 → 상품·신체조건 유지 / 검색어만 생략
                 → 1회 재검색 → LLM 재판단
                 → 다시 0건이면 판단 보류

최종 안내·질문·보류 답변 → ASSISTANT 저장 → 응답 종료
인프라 실패 → 오류 종료 (리뷰 0건으로 처리하지 않음)
```

대체 검색 역시 LLM의 선택이며 서버의 누적 예산·중복 제한을 적용한다.
대체 결과도 0건이면 보류하고 반복하지 않는다. 인프라 실패는 이 0건 경로로 처리하지 않는다.
검색어가 공백일 때 두 Repository 메서드의 분기 차이는 7절의 후속 정리 항목이다.

### 2.4. 상품 전환 Flow — 보완 목표, 미구현 항목 포함

```text
상품 A 상담 중 “다른 상품 B를 볼래” 요청
  ↓
LLM이 새 상품 검색 선택
  ↓
[보완 목표] 이전 확정 상품 A 사용 중지
  ↓
상품 B 검색 → 새 candidates 저장
  │
  ├─ 결과 없음 → 상품명 재확인 (A 리뷰로 대신 답하지 않음)
  └─ 결과 있음 → B 확인·선택 질문 → 요청 종료

────────────── 다음 사용자 요청 ──────────────

사용자가 B 확인·선택
  ↓
현재 후보 검증 → B를 productDto에 저장
  ↓
사용자가 유지하려는 조건으로 B 리뷰 검색
```

현재 후보 저장 메서드는 이전 productDto를 유지한다. 따라서 위의 이전 확정 상품 사용 중지는
아직 구현된 것으로 간주하지 않는다. 현재 요청에 임시로 주입한 상품 컨텍스트의 갱신과
전환 중 잘못된 리뷰 호출 차단까지 함께 보완해야 한다.

## 3. 컴포넌트 책임

실제 파일은 `src/main/java/com/sh/commercechatbot` 아래에 있다.

| 컴포넌트 | 현재 책임 |
| --- | --- |
| `chat/controller/ChatController` | `/api/chat` 요청과 JSON 응답 |
| `chat/service/ChatService` | 요청 검증, 세션 저장, Agent 호출, 최종 답변 저장 |
| `agent/ChatAgent` | `getChatType`, `respond` 공통 계약 |
| `config/ChatAgentConfig` | `Map<ChatType, ChatAgent>` 구성 |
| `config/ChatSessionRepositoryConfig` | ChatType별 세션 Repository 구성 |
| `agent/review/agent/ReviewAgent` | 리뷰 상담 Prompt, 서버 컨텍스트, LLM·Tool 반복 및 예산 관리 |
| `agent/review/tool/ReviewAgentToolRegistry` | 활성 Tool 정의, 인자 검증, 서버 파라미터 주입, 실행 분기 |
| `agent/review/tool/ReviewAgentToolService` | 상품 조회, 후보 확정·저장, 리뷰 조회·근거 DTO 변환 |
| `agent/review/tool/dto/ReviewToolResult` | 상품·리뷰 결과의 공통 반환 계약 |
| `review/repository/ReviewChatSessionRepository` | Reactive Redis 세션 읽기·쓰기 |
| `es/product/repositroy/ProductDocumentNativeQueryImpl` | 상품 ES 검색. `repositroy`는 현재 실제 패키지명 |
| `es/review/repository/ReviewDocumentNativeQueryImpl` | 상품 필터·신체 범위·벡터 리뷰 검색 |
| `gpt/service/GptService` | WebClient로 Chat Completions 호출·응답 변환 |
| `gpt/dto/request/GptRequestDto` | 역할·Tool 호출·Tool 결과를 OpenAI 요청으로 변환 |

Agent 확장은 ChatAgent 구현과 ChatType 매핑을 통해 한다. LLM 공급자 선택은 별도의 LlmClientService 경계로 유지한다.
새 챗봇의 Tool과 Prompt는 해당 Agent의 책임으로 두고 공통 ChatService에 추가하지 않는다.

## 4. API와 LLM 요청 계약

```json
{
  "chatType": "REVIEW",
  "currentMessage": "에센셜 후드 라이트 헤더 그레이 사이즈 추천해줘. 177cm이고 오버핏 원해.",
  "llmModel": "gpt-4o"
}
```

- 요청은 `application/json`으로 전달한다.
- `selectedVariantId` 필드는 DTO에 있으나 현재 ChatService는 값이 있으면 거부한다.
  현재 상품 선택은 대화와 `confirmProductSelection` 경로를 사용한다.
- LLM 요청은 `/v1/chat/completions`, `stream=false`이다.
- 활성 Tool이 있으면 `tool_choice=auto`, `parallel_tool_calls=false`를 설정한다.
- LLM 응답의 `tool_calls`가 없으면 일반 답변으로 종료한다. 있으면 서버 실행 후 다시 판단한다.
- Tool 재요청에는 ASSISTANT의 `toolCalls`와 TOOL의 `toolCallId`를 연결하여 전달한다.
- 한 응답에 Tool 하나만 허용하지만 하나의 HTTP 요청 안에서 여러 단계를 순차 실행할 수 있다.

## 5. 활성 Tool 계약

| Tool | LLM 입력 | 서버 처리 | 결과 |
| --- | --- | --- | --- |
| `searchProductByName` | `productName` 필수 | 상품 ES 조회, 최대 10개 후보 | NOT_FOUND / SINGLE_FOUND / MULTI_FOUND |
| `confirmProductSelection` | `variantId` 필수 | 세션 소유권·현재 후보 포함 여부 확인 후 확정 저장 | CONFIRMED |
| `searchReviewByBodyInfoAndPreferenceQuery` | `variantId` 필수, `weight`, `height`, `preferenceQuery` 선택 | 세션 확정 상품 일치 검증 후 조건별 조회 | REVIEWS_FOUND / INSUFFICIENT_REVIEW_DATA |
| `searchReviewAll` | `variantId` 필수, `preferenceQuery` 선택 | 확정 상품 내 신체 필터 없는 조회 | REVIEWS_FOUND / INSUFFICIENT_REVIEW_DATA |

`confirmProductSelection`의 `memberId`, `ChatSessionRepository`는 서버가 전달한다.
이 값들은 LLM 입력 스키마에 포함하지 않는다. 확정 Tool의 스키마는 Registry에서 직접 작성하며,
나머지 Tool 스키마는 메서드에서 생성한다.

`ReviewToolResult`는 `status`, 상품 후보 `results`, 리뷰 근거 `reviews`로 구성된다.
확정 Tool은 Redis 상담 상태만 변경하며 Commerce 상품·리뷰 원본을 수정하지 않는다.

### 입력 검증

- Tool ID·type·function·arguments 검사, JSON trailing token 거부, 정의되지 않은 Tool 거부
- 인자 문자열 최대 2,048자, 상품명 공백 제거 후 1~200자
- variantId는 양의 Long 범위 정수
- height·weight는 선택값이며 제공 시 양의 정수, 현재 코드 상한 1,000
  이 상한은 구현된 공통 입력 제한이며 적절한 도메인 범위 확정으로 간주하지 않는다.
- preferenceQuery는 null 또는 문자열, 최대 500자
- 리뷰 Tool의 미허용 필드 거부, 세션 소유권·확정 상품 ID 일치 확인

## 6. 상품 확인과 대화 정책

- 상품명만으로 확정하지 않는다. 검색 결과 한 개도 후보로 저장한다.
- 후보 한 개면 정확한 상품명을 보여주고 사용자 확인을 요청한다.
- 후보 여러 개면 사용자에게 선택을 요청하고 해당 응답을 종료한다.
- 키·몸무게·핏을 처음부터 제공해도 상품 확인을 생략하지 않는다.
- 사용자 확인 후 confirmProductSelection이 CONFIRMED를 반환해야 리뷰를 검색한다.
- 기존 USER 메시지에 있는 조건을 재질문하지 않고, 후속 변경은 명시된 부분만 반영한다.
- 핏 변경 시 취소되지 않은 기장·소매 등 착용 요구는 유지한다. 총장과 소매 근거를 혼동하지 않는다.
- 다른 상품 요청이면 새 상품을 검색하고 선택·확정한다. 이전 상품 리뷰를 새 상품 근거로 사용하지 않는다.
- 과거 요청을 되묻는 질문은 대화 이력에서 답하며 불필요한 검색을 하지 않는다.

위 대화 정책은 주로 Prompt에 구현되어 있다. 모든 의미 판단이 서버에서 검증되는 것은 아니다.
현재 `createInitialRequest`는 요청 시작 시 후보가 없으면 확정 Tool을 제외한다.
리뷰 Tool은 미확정 상태에도 제공되고, Registry가 실제 실행을 거부한다.
후속 LLM 요청은 처음의 Tool 목록을 유지하며 상태별로 갱신하지 않는다.

## 7. 리뷰 검색과 근거 전달

- 모든 리뷰 조회는 productVariantId 필터를 사용한다.
- 신체정보가 제공되면 키 ±5cm, 몸무게 ±5kg 범위를 각각 적용한다. 없는 조건은 적용하지 않는다.
- preferenceQuery가 있으면 해당 착용 요구를 Embedding하고 contentEmbedding KNN으로 조회한다.
- KNN은 현재 `k=10`, `numCandidates=100`, 최종 페이지 크기 10이다.
  numCandidates는 반환 개수가 아니라 샤드별 내부 탐색 후보 수다.
- 신체조건 Tool은 preferenceQuery가 null 또는 공백이면 일반 필터 검색을 한다.
- searchReviewAll은 현재 preferenceQuery가 null이면 일반 검색, null이 아니면 벡터 검색한다.
  공백 문자열 처리의 차이는 정리할 후속 항목이다.
- ToolService는 상품 일치 필터와 최대 10건 제한을 거친 뒤 ReviewEvidenceDto로 변환한다.
- 전달 필드: reviewId, productVariantId, purchasedSize, fitEvaluation, content(최대 500자).
  벡터·구조화 신체정보·날짜는 이 DTO에 포함하지 않는다. 원문 내 개인정보 비식별화는 별도 미구현이다.
- 리뷰 삭제·제외 상태 필터와 추천의 의미상 근거 검증은 현재 코드만으로 완료했다고 볼 수 없다.

사용자가 같은 신체 조건의 대체 검색을 명시적으로 허용한 경우,
Prompt는 신체조건 Tool 결과 0건 후 variantId·height·weight를 유지하고 preferenceQuery만 생략해
한 번 더 검색하도록 지시한다. 자동 서버 fallback은 아니며 호출 예산 안에서 LLM이 선택한다.
일반 검색 결과를 선호 핏에 맞는 리뷰로 표현하거나 사용자의 원래 요구를 변경하면 안 된다.

현재 최종 응답은 문자열이다. Prompt는 판매 옵션 검증 전 특정 사이즈의 최종 추천을 금지한다.
실제 옵션 검증·구조화 추천·의미상 리뷰 근거 검증은 구현된 것으로 표시하지 않는다.

## 8. Redis 저장 계약

키: `chat:review:session:{memberId}`. TTL: 저장할 때마다 60분으로 갱신.

```json
{
  "memberId": 1,
  "productDto": {"productVariantId": 15, "productName": "에센셜 플리스 후드 라이트 헤더 그레이 - 24FW"},
  "candidates": [],
  "messages": [
    {"role": "USER", "content": "177cm이고 오버핏 원해"},
    {"role": "ASSISTANT", "content": "조회된 리뷰의 착용 경향을 안내합니다."}
  ]
}
```

위 memberId는 데이터 형태 예시다. 운영 세션 소유권은 인증된 사용자에 연결해야 한다.

- 사용자 메시지는 Agent 호출 전 저장한다. 이후 요청 실패 시에도 USER 메시지는 남을 수 있다.
- 검색 결과는 candidates에 저장하며 결과 한 개도 자동 확정하지 않는다.
- 확정 Tool은 productDto를 저장하고 candidates를 비운다.
- 최종 응답 저장은 세션을 다시 읽어 최신 상품·후보를 유지한다.
- Redis messages에는 USER와 최종 ASSISTANT만 저장한다.
- 중간 ASSISTANT Tool 호출과 TOOL 결과는 해당 요청의 LLM 컨텍스트에만 유지한다.
- 후보·확정 상품의 임시 컨텍스트 메시지는 Redis 대화 이력에 추가하지 않는다.
- 신체정보·핏·대화 단계를 별도 JSON 필드로 추출하지 않고 대화 이력을 사용한다.
- 대화 제한 초과 시 현재는 거부한다. 자동 요약·오래된 대화 삭제는 구현되어 있지 않다.
- 동일 회원의 동시 요청은 세션 덮어쓰기 위험이 있으므로 동시성 정책이 필요하다.

## 9. 실행 제한과 Reactive 경계

아래는 현재 코드의 기본값이며 설정에 의해 달라질 수 있다.

| 항목 | 현재 기본값 / 구현 |
| --- | --- |
| 사용자 메시지 | 2,000자 |
| Redis 대화 이력 | 40개 / 내용 합계 20,000자 |
| 세션 조회·저장 timeout | 각각 2초 |
| Agent 전체 timeout | 15초. ChatService의 앞뒤 저장까지 포함한 HTTP 전체 시간은 아님 |
| Agent 동시 실행 | ReviewAgent 인스턴스의 Semaphore 20, 대기 없이 거절 |
| 누적 Tool 실행 | HTTP 요청당 최대 3회, 설정 허용 범위 1~10 |
| LLM 호출 | 정상 반복 경로에서 Tool 한도 + 1회 |
| 한 응답의 Tool 개수 | 1개, 병렬 다중 실행 거부 |
| Tool 결과 JSON | 20,000자 |
| 후속 판단 누적 컨텍스트 | Prompt·내용·호출 정보를 계산하여 100,000자 제한 |
| 중복 호출 | 요청 내부 Set에 Tool 이름·인자 조합 기록, 재실행 중단 |

예산·중복 제한 시 서버가 안내 문구로 종료한다. 일반 실패는 안전한 ChatbotException으로 처리한다.
미확정 상품도 현재는 예외이며 PRODUCT_NOT_CONFIRMED를 Tool 결과로 돌려주는 복구는 아직 없다.
최종 답변의 크기 제한·저장 실패가 응답 반환에 영향을 줄 수 있다.

ES·Redis·Chat Completions는 Reactive 경로를 사용한다.
동기 Embedding 호출은 fromCallable + 공용 boundedElastic에 격리되어 있다.
전용 bounded Scheduler와 단계별 timeout·Circuit Breaker는 후속 점검·구현 대상이다.
Semaphore는 성공·실패·취소 시 반환하지만 실제 외부 요청 취소 전파는 검증이 필요하다.

## 10. 현재 구현과 작업 목록

### 코드 구현 확인

- [x] ChatType별 ChatAgent·ChatSessionRepository 선택
- [x] ReviewAgent 내부 Prompt와 활성 Tool 설정
- [x] USER 선저장 및 최종 ASSISTANT 저장
- [x] 상품 검색·후보 저장·사용자 선택 상품 확정
- [x] 신체조건 선택 검색 및 신체정보 없는 리뷰 검색
- [x] 서버 인자·소유권·확정 상품 범위 검증
- [x] Tool 결과를 LLM에 전달하는 수동 반복과 호출 예산·중복 제한
- [x] Prompt의 단일 후보 확인·조건 유지·허용된 대체 검색 지시

### 우선 보완

- [ ] ChatController의 고정 memberId=1을 제거하고 인증된 사용자 식별 연결
- [ ] ReviewAgentToolService의 키·몸무게·preferenceQuery 원문 로그 제거
- [ ] Prompt가 확인을 건너뛰었을 때 예외 대신 확인 질문으로 복구할 결과 계약 설계·검증
- [ ] 새 상품 검색 시 기존 productDto를 유지하는 현재 저장 동작의 전환 정책 보완
- [ ] 이전 상품·새 후보·LLM 요청 컨텍스트의 불일치와 잘못된 리뷰 실행 방지
- [ ] 후보 확인 의사의 검증이 Prompt에 의존하는 한계를 평가
- [ ] searchReviewAll의 공백 검색어 정규화 및 검색 오류·0건 구분
- [ ] 동일 회원 동시 요청의 세션 갱신 충돌 방지
- [ ] 사용자 조건 유지와 근거 의미 정합성 평가

### 후속 품질·운영 작업

- [ ] Embedding 전용 bounded Scheduler, 단계별 실행 제한과 외부 장애 격리
- [ ] Tool 실패·timeout·Client 취소·반복 한도 경계 테스트
- [ ] 리뷰 사용 가능 상태 필터와 근거 개인정보 최소화
- [ ] 원문 없이 requestId·결과 코드·시간·개수 기반 관측 정보 정리
- [ ] 세션 초기화·만료·실패 후 재요청 정책 명시
- [ ] 필요 시 최종 답변만 SSE로 제공하고 정상 완료된 전체 답변 저장
- [ ] 판매 옵션 검증·구조화 추천은 별도 범위 승인 후 진행

## 11. 평가 계획

기본 품질을 확보한 상태에서 변경 대응 비용과 운영 비용을 비교한다.

1. 두 구현의 커밋·Prompt·모델·ES 데이터·Redis 격리를 기록한다.
2. 정보 제공 순서 변경, 신체정보 거절, 후속 핏 변경, 상품 전환, 근거 부족을 동일 입력으로 확인한다.
3. 새 요구는 먼저 무수정으로 실행하고 결과를 보존한다.
4. 수정이 필요하면 서버 분기·컴포넌트·Prompt·설정 변경과 분석·구현·디버깅·검증 시간을 기록한다.
5. 같은 품질을 충족한 결과에서 지연·LLM/Embedding/검색 호출 수·토큰 비용·반복 편차를 비교한다.
6. 기존 Tool 보유 차이, 데이터·매핑 오류, 담당자 숙련도를 아키텍처 효과와 구분한다.

사용자가 제공한 테스트 데이터 기준:

- variantId 15: 에센셜 플리스 후드 라이트 헤더 그레이 - 24FW. 리뷰 2~7, Embedding 존재 설명.
- variantId 39: 팔라스 x 나이키 트라이 스우시 후드 블랙 - 25FW. 제공 결과 10건, Embedding 없음 설명.
- 위 상태는 실행 전에 다시 확인한다. 39번은 리뷰 없음 사례로 사용하지 않는다.
- 두 상품의 날짜 형식이 다르므로 문서 변환 성공 여부를 먼저 확인한다.
- 실제 리뷰 없음, 벡터 필드 없음, 검색 조건 불일치, ES 오류를 별도 기록한다.

## 12. 완료 기준과 문서 관계

- [ ] 단일·복수 후보 확인 및 확정 후 리뷰 검색이 반복 실행에서도 유지됨
- [ ] 최초 신체정보·착용 요구와 후속 변경이 보존됨
- [ ] 다른 상품 리뷰 혼합·미확정 실행·근거 없는 추천을 차단함
- [ ] 데이터 부족은 보류하고 인프라 실패를 리뷰 0건으로 위장하지 않음
- [ ] 개인정보 로그·고정 사용자 식별 문제 해결
- [ ] 호출·시간·결과 크기 제한과 세션 저장 실패 동작 검증
- [ ] 동일 품질 기준의 변경 대응 비용·운영 비용 및 한계 기록

현재 작업 트리에는 planning/specs/feature.toml 및 기존 필수 기획 문서,
이전에 논의한 review-agent-test.md가 확인되지 않았다. 본 문서를 새 Agent 작업 기획의 기준으로 작성한다.
기존 AGENTS.md의 목표 아키텍처·SSE·고정 워크플로 표현은 구현 완료 근거로 사용하지 않는다.
이 문서 작성으로 AGENTS.md의 보안·Reactive 원칙을 폐기하지 않으며, 다른 문서는 삭제하지 않는다.
본 작업에서는 애플리케이션 코드 변경이나 실제 비교 테스트를 수행하지 않았다.
