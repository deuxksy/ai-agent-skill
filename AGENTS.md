# AGENTS.md

> **[IMPORTANT]** Before starting work in this repository, read `.ai/RULES.md` for shared repository rules, commit conventions, and core guidelines.

This file provides guidance to OpenAI Codex CLI when working with code in this repository.

## 프로젝트 개요

**zzizily** — 독립 도메인 플러그인을 통합 제공하는 개인 자동화 AI Agent Skill 마켓플레이스.

- Author: Crong (kyolim)
- GitHub Repository: `deuxksy/ai-agent-skill`
- 플러그인 버전: 플러그인별 독립 SemVer — `.claude-plugin/marketplace.json` 기준

## 구조

```
.
├── .ai/
│   └── RULES.md             # 모든 runtime 공통 rule (SSoT)
├── .claude-plugin/
│   └── marketplace.json     # Claude용 도메인 플러그인 마켓플레이스
├── .agents/plugins/
│   └── marketplace.json     # Codex용 도메인 플러그인 마켓플레이스
├── agents/verify.md         # Claude Code 교차 검증 어댑터
├── docs/                    # 프로젝트 문서 (OKF 허브·superpowers specs·archive)
└── plugins/
    ├── security/            # 코드/시스템 보안 감사
    ├── infra/               # 인프라 프로비저닝
    ├── trackers/            # 자동화/트래커
    ├── sessions/            # 세션 워크플로우
    ├── l10n/                # 콘텐츠/번역
    ├── git/                 # Git 워크플로우
    ├── rules/               # 에이전트 지침 관리
    ├── docs/                # README 및 문서 관리
    ├── review/              # 교차 검증
    ├── dev/                 # OSS 라이선스·OpenAPI·SQLite-D1 복제
    ├── jmeter/              # 부하 테스트
    ├── kisa/                # KISA 서버·웹·AI·DB 취약점 점검
    ├── email/               # hiworks 메일 수신·조회·발송
    └── monitoring/          # Grafana 알림 조회·읽기 전용 조사
```

## 개발 명령

빌드·테스트 과정, 구문 검증, `SKILL.md` 규격 검사, 신규 plugin 등록점은 `.ai/RULES.md`의 Development & Verification와 Versioning & Commit Convention 항을 따른다.
