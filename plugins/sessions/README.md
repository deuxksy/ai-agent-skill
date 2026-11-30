# sessions Plugin

대화 세션 작업 상태 구조화 저장(`handoff`) 및 새 세션에서의 태스크 이어받기(`pickup`) 스킬을 제공하는 세션 워크플로우 도메인 플러그인입니다.

## 🛠 포함 스킬

- **`handoff`**: 컨텍스트 압축 또는 세션 종료 전 현재 작업을 `~/.local/state/handoff/<project>/`에 안전 저장
- **`pickup`**: 모든 프로젝트의 최신 handoff 5개와 프로젝트별 개수를 표시하고, 선택한 세션의 작업을 이어받기. 목록에서 `더 보기`, `전체 보기`, 프로젝트명으로 추가 조회

## 🚀 설치 방법

```bash
claude plugin install sessions@zzizily
```
