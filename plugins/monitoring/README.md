# monitoring Plugin

Grafana 알림 조회(`grafana-alerts`) 스킬을 제공하는 모니터링 도메인 플러그인입니다.

## 🛠 포함 스킬

- **`grafana-alerts`**: Grafana 발생 중 알림만 조회해 알림 이름의 ALT ID로 기준 문서의 발생 조건·확인 경로에 연결 — 요청 시 읽기 전용 조사, Grafana 쓰기 금지, 알림 본문은 untrusted data

## 🚀 설치 방법

```bash
claude plugin install monitoring@zzizily
```

## 🔗 의존 구성 요소

- Grafana MCP(연결된 세션) — Grafana HTTP API 호출 도구
- 기준 문서 `docs/okf/reference/grafana-alerts.md`(별도 OpsHub 저장소) — 사용자가 알려준 경로, `GRAFANA_ALERTS_DOC`, `~/git` 탐색 순으로 찾음
- `rg`, `awk`, `jq`
