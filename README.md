# AI-AGENT-SKILL

zzizily는 Claude Code, Codex, OpenCode, Antigravity(Gemini) 등 멀티 Agent 런타임을 지원하는 개인 자동화 AI Agent Skill 플러그인 모음입니다. 보안 감사, 인프라 프로비저닝, 일상 자동화, 런타임 교차 검증부터 Git 워크플로우, 문서 관리, JMeter 스트레스 테스트, hiworks 메일 및 Grafana 알림 조회까지 전체 스킬을 독립 도메인 플러그인으로 모듈화하여 제공합니다.

## 빠른 시작

### Claude Code

```bash
# 마켓플레이스 등록 (최초 1회)
claude plugin marketplace add deuxksy/ai-agent-skill

# 필요한 플러그인만 골라 설치
claude plugin install security@zzizily
```

### OpenCode

```bash
# 저장소 클론 (최초 1회)
git clone https://github.com/deuxksy/ai-agent-skill

# 필요한 스킬만 골라 ~/.config/opencode/skills에 심링크
ln -s "$PWD/ai-agent-skill/plugins/git/skills/commit" ~/.config/opencode/skills/commit
```

자세한 설치 방법(플러그인 전체 심링크 등)은 [설치 및 사용 가이드](./docs/okf/how-to/install-plugins.md#4-opencode-mode-opencode)를 따른다.

Codex와 Antigravity 설치 방법, 전체 플러그인 목록도 [설치 및 사용 가이드](./docs/okf/how-to/install-plugins.md)를 따른다.

## 문서

- [설치 및 사용 가이드](./docs/okf/how-to/install-plugins.md)
- [플러그인 카탈로그](./docs/okf/reference/plugins.md)
- [문서 허브](./docs/README.md)
- [OKF 문서 인덱스](./docs/okf/README.md)

## License

MIT License © Crong (ZZiZiLY)
