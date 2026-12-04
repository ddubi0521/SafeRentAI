# SafeRent AI 도구 API 명세

## 1. 개요

- 도구명: SafeRent AI – AI 기반 임대차계약서 위험 조항 분석 서비스
- toolCode: `SAFE_RENT_AI`
- 도구 버전: `1.0.0`
- 개발 축: Frontend / Backend / Core
- 희망 Frontend 경로: `/tools/safe-rent`
- 희망 Backend BasePath: `/api/tools/safe-rent`
- 외부 연동: 국가법령정보센터 Open API, OpenAI API

사용자가 업로드한 임대차계약서 PDF에서 위험 조항을 탐지하고 관련 법령·판례, 위험 사유, 권고 사항 및 하이라이트 PDF를 제공한다. Frontend는 Backend를 경유하며 Core를 직접 호출하지 않는다.

## 2. 인증

- 운영 Backend API: `Authorization: Bearer <access_token>` (JWT Bearer)
- 로컬 개발 환경에서만 `LOCAL_DEV_NO_AUTH=true`를 사용한다. 운영 환경에서는 인증 생략을 허용하지 않는다.
- Backend → Core 내부 분석 API: `X-Core-Token: <CORE_SHARED_TOKEN>`
- Core와 Backend의 공유 토큰 설정값은 동일해야 한다.
- 실제 인증키, 토큰 및 운영 접속 정보는 제출물에 포함하지 않는다.

## 3. 엔드포인트

### 3.1 Backend API

| 메서드 | 경로 | 요청 | 성공 응답 | 오류 응답 |
|---|---|---|---|---|
| POST | `/api/tools/safe-rent/analyze` | multipart `file` (PDF) | `{data: Analysis}` | `{payload: {message: string}}` |
| GET | `/api/tools/safe-rent/health` | 없음 | `{data: {status: "UP"}}` | Backend 오류 응답 형식 참조 |

### 3.2 Core API

| 메서드 | 경로 | 요청 | 성공 응답 | 오류 응답 |
|---|---|---|---|---|
| POST | `/internal/analyze` | multipart `file` (PDF), `X-Core-Token` 헤더 | `Analysis` | FastAPI `detail` |
| GET | `/health` | 없음 | `{"status":"UP"}` | FastAPI 오류 응답 |
| GET | `/api/laws` | query parameter `query` (기본값: 주택임대차보호법) | 국가법령정보센터 법령 검색 JSON | FastAPI `detail` |
| GET | `/api/cases` | query parameter `query` (기본값: 임대차보증금) | 국가법령정보센터 판례 검색 JSON | FastAPI `detail` |

Core의 법령·판례 검색 API는 내부 조회용이며 현재 코드상 별도의 토큰 검증이 적용되어 있지 않다. 운영 환경에서는 Core를 외부에 직접 노출하지 않고 접근 제어를 적용해야 한다.

## 4. 요청 형식

### 계약서 분석

- Content-Type: `multipart/form-data`
- 필드명: `file`
- 형식: PDF 파일
- 최대 파일 크기: 20MB (20 × 1024 × 1024 bytes)
- 최대 페이지 수: 100페이지

Frontend에서 `FormData`를 사용하며, multipart boundary가 자동으로 설정되도록 Content-Type을 수동 지정하지 않는다.

## 5. 응답 스키마

### 5.1 Analysis

| 필드 | 타입 | 설명 |
|---|---|---|
| filename | string | 업로드 파일명 |
| findings | Finding[] | 탐지된 위험·주의 조항 목록 |
| missing_checks | string[] | 키워드 기반 필수 계약 항목 미확인 목록 |
| extracted_chars | integer | 추출한 텍스트의 문자 수 |
| annotated_pdf_base64 | string | 하이라이트 PDF의 Base64 데이터 |
| references_status | string | 법령·판례 연동 및 참고 자료 안내 |
| disclaimer | string | 법률 자문 및 안전성 보증 관련 면책 안내 |

### 5.2 Finding

| 필드 | 타입 | 설명 |
|---|---|---|
| severity | `"danger"` 또는 `"warning"` | 위험도 |
| title | string | 위험 유형 |
| quote | string | 탐지된 계약서 원문 |
| reason | string | 위험 사유 |
| recommendation | string | 수정 및 추가 확인 권고 |
| legal_basis | string | 기본 법률 검토 안내 |
| page | integer 또는 null | PDF 페이지 번호(1부터 시작) |
| highlighted | boolean | PDF 원문 하이라이트 성공 여부 |
| related_laws | LawReference[] | 검색된 관련 법령 목록 |
| related_cases | CaseReference[] | 검색된 관련 판례 목록 |
| legal_explanation | LegalExplanation 또는 null | 선별된 법률 조문 및 판례 근거 |
| llm_analysis | LLMAnalysis 또는 null | GPT 기반 상세 분석 |

현재 위험 유형은 보증금 반환 제한, 과도한 수선비 부담, 임대인의 임의 출입, 일방적인 계약 해지, 관리비 변경 재량의 5개 유형이다.

### 5.3 LawReference / CaseReference

| 객체 | 필드 | 타입 | 설명 |
|---|---|---|---|
| LawReference | name | string | 법령명 |
| LawReference | id | string 또는 number | 법령일련번호 |
| CaseReference | name | string | 사건명 |
| CaseReference | case_number | string | 사건번호 |
| CaseReference | id | string 또는 number | 판례일련번호 |

검색 목록은 참고 후보이며, 모든 항목이 관련성 검증을 통과했다는 의미는 아니다.

### 5.4 LegalExplanation

| 필드 | 타입 | 설명 |
|---|---|---|
| law_name | string | 검토 대상 법령명 또는 미지정 안내 |
| article_number | integer 또는 null | 검토 대상 조문 번호 |
| article_text | string | 조회된 법률 조문 원문(미확보 시 빈 문자열) |
| case | Case 또는 null | 최종 선정된 참고 판례 |
| risk_reason | string | 위험 유형별 기본 법률 검토 사유 |
| verification_status | string | 자동 검색 자료 및 적용 한계 안내 |

### 5.5 Case

| 필드 | 타입 | 설명 |
|---|---|---|
| name | string | 사건명 |
| case_number | string | 사건번호 |
| id | string | 판례일련번호 |
| issue | string | 판시사항 발췌 |
| judgment_summary | string | 판결요지 발췌 |
| match_score | integer | 키워드 및 참조조문 기반 관련성 점수 |
| relevance | `"direct"` 또는 `"indirect"` | 최종 선정 판례의 관련성 분류 |
| relevance_reason | string | GPT 관련성 분류 이유 |

관련성 부족(`irrelevant`) 또는 검증 실패(`unverified`) 후보는 최종 판례 선정 대상에서 제외한다.

### 5.6 LLMAnalysis

| 필드 | 타입 | 설명 |
|---|---|---|
| case_summary | string | AI 판례 핵심 요약(판례가 없으면 빈 문자열을 의도함) |
| risk_analysis | string | 조회된 근거 기반 위험 사유 분석 |
| limitations | string | 적용상의 한계 및 추가 확인 사항 |

법률 자료를 확보하지 못하거나 GPT 상세 분석에 실패하면 `llm_analysis`는 null일 수 있다. 관련 법령·판례 목록은 비어 있을 수 있다.

## 6. 응답 포맷 및 오류 처리

### Backend 성공 응답 예시 (축약)

```json
{
  "data": {
    "filename": "sample.pdf",
    "findings": [],
    "missing_checks": [],
    "extracted_chars": 1200,
    "annotated_pdf_base64": "<base64-encoded-pdf>",
    "references_status": "법령·판례 검색 결과는 참고 자료입니다.",
    "disclaimer": "법률 자문 또는 계약 안전성 보증이 아닙니다."
  }
}
```

### Backend 오류 응답 예시 (제출용 래퍼)

```json
{
  "payload": {
    "message": "PDF 분석 실패"
  }
}
```

### Core 오류 응답 예시

```json
{
  "detail": "PDF 파일만 지원합니다"
}
```

| HTTP 상태 | Core 분석 API 기준 오류 원인 |
|---|---|
| 401 | 내부 인증 토큰 누락 또는 불일치 |
| 413 | 20MB 또는 100페이지 제한 초과 |
| 415 | PDF 확장자 또는 파일 시그니처 검증 실패 |
| 422 | 암호화 PDF, 텍스트 추출 불가, PDF 처리 실패 또는 요청 검증 오류 |
| 502 | Core 법령·판례 검색 API의 외부 API 호출 실패 |

FastAPI 요청 검증 오류의 `detail`은 문자열이 아닌 오류 객체 배열일 수도 있다. Backend의 최종 HTTP 상태 및 오류 매핑은 Backend 구현과 운영 연동 정책을 따른다.

**통합 주의:** `{data: ...}` 및 `{payload: ...}` 래퍼는 싱크인사이트 가이드의 필드 패턴을 따른 제출용 형식이다. 실제 제품의 CommonResponse 구조, 인증 발급자, Gateway 라우팅 및 최종 서비스 경로는 싱크인사이트 팀과 협의하여 확정해야 한다.

## 7. Backend–Core 연동

- 호출 방식: Spring WebClient
- Core URL 설정 키: `CORE_BASE_URL`
- 로컬 Core URL 예시: `http://127.0.0.1:8001`
- 호출 경로: `POST /internal/analyze`
- 내부 인증 헤더: `X-Core-Token`
- 요청 형식: `multipart/form-data`
- 응답 형식: `Analysis` JSON

처리 흐름: Frontend → Backend → Core → 위험 조항 탐지 및 PDF 하이라이트 → 법령·판례 조회 및 관련성 검증 → GPT 상세 분석 → Backend → Frontend.

## 8. 외부 API 및 환경변수

| 환경변수 | 사용 위치 | 용도 |
|---|---|---|
| CORE_BASE_URL | Backend | Core 서버 주소 |
| CORE_SHARED_TOKEN | Backend / Core | 내부 분석 API 인증 |
| LAW_API_OC | Core | 국가법령정보센터 Open API 인증 정보 |
| OPENAI_API_KEY | Core | OpenAI API 인증 키 |
| OPENAI_MODEL | Core | 사용 모델(코드상 기본값: `gpt-5.1`) |
| JWT_ISSUER_URI | Backend | JWT 발급자 설정 |
| LOCAL_DEV_NO_AUTH | Backend | 로컬 개발용 인증 생략 설정 |

환경변수의 실제 비밀값은 별도 실행 환경에서 설정한다. 국가법령정보센터 Open API로 법령 검색, 법률 조문 조회, 대법원 판례 검색 및 판례 상세 조회를 수행한다. OpenAI Responses API로 계약서 문맥 기반 위험 탐지, 판례 관련성 검증 및 상세 설명 생성을 수행한다.

## 9. 제약 및 운영 주의사항

- 텍스트 추출이 가능한 주거용 임대차계약서 PDF를 대상으로 한다.
- 암호화 PDF 및 텍스트 레이어가 없는 스캔 PDF는 지원하지 않는다.
- 서비스 자체 업로드 한도는 20MB, 100페이지이며, 싱크인사이트의 기본 업로드 한도와 차이가 있으므로 운영 적용 시 협의한다.
- 현재 5개 위험 유형을 분석하며 위험도는 유형별 사전 정의 기준에 따라 위험/주의로 분류한다.
- 필수 계약 항목 점검은 키워드 기반이며 실제 누락을 확정하지 않는다.
- 외부 API 오류나 원문 일치 실패로 일부 분석·하이라이트 결과가 누락될 수 있다. GPT 탐지 실패 시 빈 후보 목록이 반환될 수 있으므로 위험 미탐지와 정상 분석을 구분하는 안내는 향후 개선 대상이다.
- 국가법령정보센터 법령·판례 API 및 OpenAI API는 연동되어 있으며, 별도의 표준계약서 API는 현재 연동하지 않았다.
- 계약서 텍스트가 외부 AI API로 전달될 수 있으므로 운영 전 개인정보 비식별화, 사용자 동의 및 데이터 처리 정책을 검토해야 한다.
- 본 도구는 법률 자문을 대체하거나 계약의 법적 효력 및 안전성을 보장하지 않는다.
