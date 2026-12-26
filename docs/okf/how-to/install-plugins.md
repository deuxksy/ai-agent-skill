# 설치 및 사용 가이드 (Quick Start)

런타임 환경(`claude`, `code`, `opencode`, `agy`)별 플러그인 및 스킬 설치 방법입니다.

## 1. Claude Mode (`claude`)

Claude Code CLI 환경에서 마켓플레이스를 추가하고 필요한 도메인 플러그인을 설치합니다.

```bash
# 마켓플레이스 등록
claude plugin marketplace add deuxksy/ai-agent-skill

# 필요한 플러그인만 선택해 설치
claude plugin install security@zzizily
claude plugin install infra@zzizily
claude plugin install trackers@zzizily
claude plugin install sessions@zzizily
claude plugin install l10n@zzizily
claude plugin install git@zzizily
claude plugin install rules@zzizily
claude plugin install docs@zzizily
claude plugin install review@zzizily
claude plugin install dev@zzizily
claude plugin install jmeter@zzizily
claude plugin install kisa@zzizily
claude plugin install email@zzizily
claude plugin install monitoring@zzizily
```

**사용 방법:**
```bash
/security:code-audit                       # 코드 보안 감사 스킬 호출
/infra:setup                               # 초기 설정 스킬 호출
/review:verify                             # 런타임 교차검증 스킬 호출
/sessions:handoff                          # 세션 저장 스킬 호출
/git:commit                                # git 스킬 호출
```

## 2. Code Mode (`code` / Codex / Cursor / VS Code)

Codex CLI 및 VS Code / Cursor AI 환경에서 마켓플레이스를 등록하거나 스킬 디렉토리를 연동합니다.

### Marketplace 설치 (Codex)
```bash
# 마켓플레이스 등록
codex plugin marketplace add deuxksy/ai-agent-skill

# 원하는 독립 플러그인 설치
codex plugin add security@zzizily
codex plugin add infra@zzizily
codex plugin add trackers@zzizily
codex plugin add sessions@zzizily
codex plugin add l10n@zzizily
codex plugin add git@zzizily
codex plugin add rules@zzizily
codex plugin add docs@zzizily
codex plugin add review@zzizily
codex plugin add dev@zzizily
codex plugin add jmeter@zzizily
codex plugin add kisa@zzizily
codex plugin add email@zzizily
codex plugin add monitoring@zzizily
```

## 3. AGY Mode (`agy` / Antigravity)

Antigravity CLI(`agy`) 환경에서 설치합니다. URL subpath 설치는 미지원이므로 로컬 디렉토리 설치 또는 타 런타임 import를 사용합니다.

```bash
# 1) 저장소 클론 후 로컬 디렉토리로 설치 (필요한 도메인만 선택 설치 가능)
git clone https://github.com/deuxksy/ai-agent-skill
agy plugin install ./ai-agent-skill/plugins/security
agy plugin install ./ai-agent-skill/plugins/infra
agy plugin install ./ai-agent-skill/plugins/trackers
agy plugin install ./ai-agent-skill/plugins/sessions
agy plugin install ./ai-agent-skill/plugins/l10n
agy plugin install ./ai-agent-skill/plugins/git
agy plugin install ./ai-agent-skill/plugins/rules
agy plugin install ./ai-agent-skill/plugins/docs
agy plugin install ./ai-agent-skill/plugins/review
agy plugin install ./ai-agent-skill/plugins/dev
agy plugin install ./ai-agent-skill/plugins/jmeter
agy plugin install ./ai-agent-skill/plugins/kisa
agy plugin install ./ai-agent-skill/plugins/email
agy plugin install ./ai-agent-skill/plugins/monitoring

# 2) 또는 claude/gemini에 이미 설치된 플러그인 import
agy plugin import claude

# 설치된 플러그인 확인
agy plugin list
```

## 4. OpenCode Mode (`opencode`)

OpenCode는 마켓플레이스를 지원하지 않고, `~/.config/opencode/skills/`에서 스킬을 로드한다. 저장소를 클론한 뒤 필요한 스킬만 심링크로 등록한다.

```bash
# 1) 저장소 클론 (최초 1회)
git clone https://github.com/deuxksy/ai-agent-skill

# 2) 필요한 스킬만 골라 전역 skills 디렉토리에 심링크
#    (플러그인 <도메인>/skills/<스킬> 구조 그대로 1:1 매핑)
ln -s "$PWD/ai-agent-skill/plugins/git/skills/commit" ~/.config/opencode/skills/commit
ln -s "$PWD/ai-agent-skill/plugins/git/skills/commit-push" ~/.config/opencode/skills/commit-push
ln -s "$PWD/ai-agent-skill/plugins/security/skills/code-audit" ~/.config/opencode/skills/code-audit

# 3) 또는 플러그인 전체 스킬을 한 번에 심링크
for d in ai-agent-skill/plugins/git/skills/*/; do
  ln -s "$PWD/$d" ~/.config/opencode/skills/"$(basename "$d")"
done
```

심링크 방식이라 저장소의 스킬 변경이 그대로 반영된다. 설정 디렉토리는 실시간 감시되므로 재시작 없이 바로 사용할 수 있고, `@commit`처럼 스킬 ID로 직접 호출할 수도 있다.

## 프로젝트 간 세션 이어받기

Claude Code, Codex, OpenCode, Antigravity에서 `sessions`를 설치하면 같은 handoff 파일을 이어서 사용할 수 있습니다. 현재 작업을 저장할 때는 `sessions:handoff` 스킬을 호출하고, 새 세션에서는 `sessions:pickup` 스킬을 선택합니다.

Pickup은 전체 프로젝트의 최신 세션 5개를 표시합니다. 그 아래에 `api(12) · web(8) · tools(3)`처럼 프로젝트별 저장 개수가 표시됩니다. `더 보기`로 다음 5개를 펼치거나 프로젝트명을 말해 목록을 좁힌 뒤, 항목을 선택하고 복원을 승인합니다.
