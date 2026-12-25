# dev Plugin

오픈소스 라이선스 조사, OpenAPI 스펙 갱신, SQLite–D1 복제, mise 설정 스킬을 제공하는 개발 보조 도메인 플러그인입니다.

## 🛠 포함 스킬

- **`license`**: 빌드 산출물에 포함된 오픈소스 라이선스 전수 조사
- **`update-openapi`**: 서버 OpenAPI/Swagger 스펙 파일을 최신 버전으로 갱신
- **`sqlite-d1-sync`**: SQLite와 Cloudflare D1 간 전체 복제. 테이블별 건수를 확인하고 승인한 뒤 대상을 교체합니다.
- **`mise`**: 프로젝트에서 사용하는 도구 버전과 실행 명령을 확인해 `mise.toml`을 생성하거나 갱신합니다.

## 🚀 설치 방법

```bash
claude plugin install dev@zzizily
```
