# 환경변수

| 변수 | 사용 위치 | 용도 | 로컬 예시 |
|---|---|---|---|
| CORE_BASE_URL | Backend | Core 서버 주소 | http://127.0.0.1:8001 |
| CORE_SHARED_TOKEN | Backend/Core | 내부 API 인증 | 임의의 긴 랜덤 문자열 |
| LAW_API_OC | Core | 국가법령정보센터 인증 정보 | your-law-api-id |
| OPENAI_API_KEY | Core | OpenAI API 인증 키 | your-openai-api-key |
| OPENAI_MODEL | Core | 사용 모델 | gpt-5.1 |
| JWT_ISSUER_URI | Backend | 운영 JWT 발급자 | https://issuer.example.invalid/ |
| LOCAL_DEV_NO_AUTH | Backend | 로컬만 인증 생략 | true (운영 false) |

`CORE_SHARED_TOKEN`을 Backend와 Core 프로세스에 동일하게 설정하세요. 실제 키를 소스에 저장하지 마세요.
