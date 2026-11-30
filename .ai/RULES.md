# Repository Common Rules (.ai/RULES.md)

This document serves as the Single Source of Truth (SSoT) for all runtime AI agents working in this repository.

## Project Overview

- **Project**: `zzizily` — Personal automation AI Agent Skill marketplace providing domain plugins (등록 현황은 `.claude-plugin/marketplace.json` 기준).
- **Repository**: `deuxksy/ai-agent-skill`
- **Plugin Versions**: independent per-plugin SemVer (v2.0.0 epoch; latecomer plugins `kisa`, `email`, `monitoring` start at 1.x). Source of Truth: `.claude-plugin/marketplace.json` (marketplace-registered plugins only)
- **Author**: Crong (kyolim)

## Versioning & Commit Convention

- **GitHub Releases**: Use the release date in `Asia/Seoul` formatted as `YYYY.MM.DD` for both the repository Git tag and the GitHub Release title, exactly (e.g. `2026.12.01`). Keep plugin-specific SemVer in plugin metadata and release notes. Before publishing, verify that the tag and title match the date exactly.
- **SemVer**: Follow Semantic Versioning per plugin. All plugin manifests (`.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`, `plugins/*/.claude-plugin/`, `plugins/*/.codex-plugin/`, `plugins/*/plugin.json`) and catalog tables must stay in sync. `plugins/*/plugin.json` is a symlink to `.claude-plugin/plugin.json` — edit the real file only.
- **신규 plugin 등록점**: manifest 2개와 symlink `plugin.json`, marketplace 2개, `docs/okf/reference/plugins.md`(행과 버전 정책 문구), `docs/okf/how-to/install-plugins.md`(런타임 3곳), plugin `README.md`, 이 파일의 분류 원칙과 후발 plugin 문구, `AGENTS.md` 구조 트리, 루트 `README.md` 도메인 문장. 누락은 기존 plugin 문자열을 저장소 전체에서 찾아 확인한다. 출력이 없으면 통과다.
  ```bash
  for f in $(git grep -l -e 'plugins/email' -e 'email@zzizily' -e 'email/' -- . ':!plugins/email' ':!docs/archive' ':!docs/superpowers'); do git grep -q '<new-plugin>' -- "$f" || echo "MISSING $f"; done
  ```
- **Local-only plugins**: Not registered in `marketplace.json`. Never add them to public catalog tables.
- **Conventional Commits**: Commit tag in English (e.g. `feat`, `fix`, `docs`, `chore`), commit message in Korean.

## Core Guidelines

1. **Runtime Neutrality**: Skills must remain runtime-neutral and cross-compatible across Claude, Gemini/Antigravity, and Codex.
2. **SKILL.md Specification** (Agent Skills standard, [agentskills/agentskills](https://github.com/agentskills/agentskills)): Every skill folder under `plugins/<domain>/skills/` must contain a `SKILL.md` with YAML frontmatter:
   ```yaml
   ---
   name: <skill-name>               # 1-64 chars, lowercase/numbers/hyphens only, must match parent directory name
   description: <one-line summary>  # 1-1024 chars: purpose, when to use, keywords
   ---
   ```
   Keep the body under 500 lines; move details to `references/`, executable code to `scripts/`, templates/data to `assets/`. Validate that `name` matches the parent directory name and the format rules above. 아래 명령으로 확인한다. 출력이 없으면 통과다.
   ```bash
   for f in plugins/*/skills/*/SKILL.md; do d=$(basename "$(dirname "$f")"); n=$(awk '/^---$/{c++;next} c==1&&/^name:/{sub(/^name: */,"");print;exit}' "$f"); dl=$(awk '/^---$/{c++;next} c==1&&/^description:/{sub(/^description: */,"");print length($0);exit}' "$f"); end=$(awk 'NR>1&&/^---$/{print NR;exit}' "$f"); body=$(( $(wc -l < "$f") - ${end:-0} )); if [ "$n" != "$d" ] || [ "${dl:-9999}" -gt 1024 ] || [ "$body" -ge 500 ]; then echo "FAIL $f name=$n desc_len=$dl body_lines=$body"; fi; done
   ```
3. **No Hardcoded Secrets/Paths**: Never commit credentials, personal absolute paths, or unverified environment configurations.

## Development & Verification

- 플러그인에는 빌드·테스트 과정이 없다. `SKILL.md`를 직접 편집해 commit한다.
- `scripts/`를 동봉한 스킬은 commit 전에 구문 검증을 돈다. Python은 `python3 -m py_compile <file>`, shell은 `bash -n <file>`. PowerShell script는 검증 수단이 없다.

## 분류 원칙

신규 스킬은 아래 기준으로 카테고리를 배치한다. 충돌 시 위 번호가 우선.

1. **보안 목적** (탐지/대응) → `security` (KISA 체크리스트 점검은 `kisa`)
2. **호스트/OS/VM 상태 변경** → `infra`
3. **주기적 데이터 수집/동기화** → `trackers`
4. **교차 검증/리뷰** → `review`
5. **빌드/배포/개발 도구** → `dev`
6. **파일/문서/번역 콘텐츠 처리** → `l10n`
7. **메일 수신·조회·발송** → `email`
8. **세션/작업 보존** → `sessions`
9. **부하 테스트/JMeter 실행** → `jmeter`
10. **모니터링 알림 조회·읽기 전용 조사** → `monitoring`
