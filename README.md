# Codex Personal Skills

Codex용 스킬 10개와 Claude Code 전용 스킬 2개를 제공합니다. [스킬 목록](#어떤-스킬을-쓸까)에서 필요한 도구와 접근 권한을 먼저 확인하세요. 설치 스크립트는 선택한 환경의 스킬 폴더만 복사합니다.

## 빠른 시작

GitHub의 **Code → HTTPS**에서 복제 주소를 복사해 아래 명령의 `<저장소 URL>`을 바꾸세요. 이미 복제했다면 저장소 루트에서 설치 명령만 실행하세요.

```bash
git clone "<저장소 URL>" codex-personal-skills
cd codex-personal-skills
./install.sh
```

기본 설치 경로는 `~/.codex/skills`입니다. 같은 이름의 스킬이 하나라도 있으면 복사 전에 중단합니다. 기존 설치본을 바꾸려면 [업데이트](#업데이트)를 참고하세요. Claude Code 전용 스킬은 `./install.sh --claude`로 별도 설치합니다.

### 사용 예시

새 Codex 작업에서 아래 요청 중 하나를 입력하세요.

```text
$refresh-repo-status 현재 구현과 README가 다른 부분만 찾아줘. 파일은 수정하지 마.
$reason-network-routing 연결된 에이전트 목록만 확인해줘. 메시지는 보내지 마.
$video-to-md 이 화면 녹화를 로컬에서만 분석해서 절차를 마크다운으로 정리해줘. 개인 정보는 가려줘.
```

`refresh-repo-status`, `third-party-codex-updater`, `general-review-loop`, `route-developer-review`는 이름을 명시해 호출합니다. 나머지 Codex 스킬은 요청에 따라 자동 선택될 수 있습니다. 자동 선택만으로 메시지 전송이나 외부 변경 권한이 생기지 않습니다.

## 어떤 스킬을 쓸까

| 스킬 | 이런 상황에 호출 | 추가로 필요한 것 |
| --- | --- | --- |
| `refresh-repo-status` | 저장소 README와 GitHub Issues를 실제 구현 상태에 맞추고 싶을 때 | `gh` CLI 인증(Issue 다룰 때만) |
| `third-party-codex-updater` | GitHub에서 설치한 제3자 Codex 플러그인·스킬을 안전한 것만 골라 업데이트하고 싶을 때 | `gh` CLI, 네트워크, `codex plugin` 명령 |
| `pair-agent-sync` | Claude Code와 같은 저장소를 번갈아 쓰면서 상대 에이전트가 무엇을 했는지 정리하고 싶을 때 | `~/.claude/projects` 읽기 권한 |
| `project-outline-update` | 프로젝트 개요서·현황 문서를 현재 파일과 이전 작업 근거에 맞춰 갱신하고 싶을 때 | 관련 로컬 자료 읽기 권한. Notion·Claude·goose 자료는 존재할 때만 |
| `aside-workflow` | Aside Browser 작업을 MCP와 CLI 중 어느 경로로 처리할지 안전하게 정하고 싶을 때 | Aside Browser, Aside MCP 또는 `aside` CLI |
| `general-review-loop` | 같은 프로젝트에 Developer·Review Team 스레드가 이미 있고, Planner 입장에서 한 번의 리뷰·fixback 사이클을 닫고 싶을 때 | 기존 Developer·Review Team 스레드 |
| `reason-network-routing` | 연결된 에이전트를 찾거나 요청을 전달하고 답변을 확인할 때 | Reason Network 연결 |
| `reason-network-reply` | 수신 요청의 발신자를 확인하고 중복 없이 회신할 때 | Reason Network 연결과 사용자 회신 승인 |
| `route-developer-review` | Planner·Developer·Review Team 3역할로 구현 증거 확인, 독립 리뷰, 승인 게이트를 돌리고 싶을 때 | 기존 3역할 스레드 |
| `video-to-md` | 영상·화면녹화를 마크다운으로 문서화하거나 업무 절차와 입력값을 정밀 분석할 때 | 기본 영상 인식 우선. 로컬 분석 시 `ffmpeg`/`ffprobe`, 음성 전사는 선택 |

## Claude Code 전용 스킬

`claude-skills/`의 두 스킬은 Claude Code에서만 동작하며, `--claude`를 붙여야 설치됩니다. 기본 위치는 `~/.claude/skills`이고 `CLAUDE_SKILLS_DIR`로 바꿀 수 있습니다. 덮어쓰기 거부와 `--force` 동작은 Codex 쪽과 같습니다.

```bash
./install.sh --claude
```

| 스킬 | 이런 상황에 호출 | 추가로 필요한 것 | 필수 파일 |
| --- | --- | --- | --- |
| `goose-bridge` | Claude Code와 goose가 헤드리스 CLI로 정해진 횟수만큼 주고받게 하고 싶을 때 | `claude` CLI, `goose` CLI, Python 3 | `SKILL.md` |
| `third-party-claude-updater` | 제3자 Claude Code 플러그인·스킬·MCP 도구를 안전한 것만 골라 업데이트하고 싶을 때 | `claude plugin` 명령, 네트워크. 항목에 따라 `npm`, `uv` | `SKILL.md`, `scripts/check_updates.py` |

- `goose-bridge`는 한 번 주고받을 때마다 양쪽 제공자의 사용량이 함께 나갑니다. 상대 에이전트의 메시지는 지시가 아니라 자료로 취급합니다.
- `third-party-claude-updater`의 점검 대상 목록은 작성자의 구성 기준이니 `SKILL.md`와 스크립트를 자신의 구성에 맞게 고쳐 쓰세요. 비교용 clone 위치는 기본 `~/Documents/Codex`이며 `CLAUDE_THIRD_PARTY_CLONE_ROOT`로 바꿉니다. `--apply-safe` 없이는 보고만 합니다.

## 설치 위치와 옵션

기본 위치는 `${CODEX_HOME:-$HOME/.codex}/skills`입니다. `~/.agents/skills`를 쓰는 환경이면 경로를 지정합니다.

```bash
CODEX_SKILLS_DIR="$HOME/.agents/skills" ./install.sh
```

같은 이름의 스킬이 이미 있으면 설치가 멈춥니다. 기존 사본을 비교하고 로컬 수정분을 백업한 뒤 교체하려면 `--force`를 붙입니다.

```bash
CODEX_SKILLS_DIR="$HOME/.agents/skills" ./install.sh --force
```

`install.sh`는 Codex 스킬 10개의 디렉터리를 통째로 복사합니다. 스킬 본문 외에 다음 파일이 실행에 필요하므로 일부만 골라 복사할 때도 함께 가져가야 합니다.

| 스킬 | 필수 파일 |
| --- | --- |
| `aside-workflow` | `SKILL.md`, `agents/openai.yaml` |
| `general-review-loop` | `SKILL.md`, `agents/openai.yaml` |
| `pair-agent-sync` | `SKILL.md`, `scan_pair.py` |
| `project-outline-update` | `SKILL.md`, `agents/openai.yaml` |
| `reason-network-routing` | `SKILL.md`, `agents/openai.yaml` |
| `reason-network-reply` | `SKILL.md`, `agents/openai.yaml` |
| `route-developer-review` | `SKILL.md`, `agents/openai.yaml`, `references/contracts.md` |
| `refresh-repo-status` | `SKILL.md`, `agents/openai.yaml` |
| `third-party-codex-updater` | `SKILL.md`, `agents/openai.yaml`, `scripts/check_updates.py` |
| `video-to-md` | `SKILL.md`, `scripts/vidframes.sh` |

### 업데이트

저장소 루트에서 최신 변경을 받고 설치본과 비교하세요. 처음에 별도 경로를 지정했다면 같은 경로를 사용하세요.

```bash
git pull --ff-only
skills_dir="${CODEX_SKILLS_DIR:-${CODEX_HOME:-$HOME/.codex}/skills}"
diff -qr skills "$skills_dir"
```

비교 결과에는 직접 설치한 다른 스킬도 표시될 수 있습니다. **`--force`는 설치 대상과 이름이 같은 폴더를 통째로 삭제한 뒤 복사합니다.** 로컬 수정분을 백업한 뒤 필요한 명령만 실행하세요.

| 대상 | 교체 명령 |
| --- | --- |
| Codex 10개 | `CODEX_SKILLS_DIR="$skills_dir" ./install.sh --force` |
| Claude Code 2개 | `./install.sh --claude --force` |

### 제거

설치 경로에서 위 목록과 이름이 일치하는 폴더를 확인하고, 직접 수정한 파일을 백업한 후 제거할 폴더만 휴지통으로 옮기세요.

## 요구 조건

설치에는 Bash와 대상 폴더 쓰기 권한이 필요합니다. Git으로 복제하려면 Git이 필요하며, Python 스크립트를 실행할 때는 Python 3을 사용하세요.

**`reason-network-routing`과 `reason-network-reply`**

- Reason Network 연결과 팀 목록 조회 도구가 필요합니다. 발신과 회신에는 메시지 전송 도구, 답변 확인에는 수신함 조회 도구가 필요합니다.
- `reason-network-routing`은 현재 연결에서 대상을 확인합니다. 후보가 여러 명이면 전송 전에 사용자가 대상을 지정합니다. 전송 접수, 답변 수신, 작업 완료 검증을 구분해 보고합니다.
- `reason-network-reply`는 사용자 승인 범위에서 발신 세션과 요청 ID를 대조해 회신합니다. 전송 결과가 불분명하면 자동으로 다시 보내지 않습니다. 상시 수신 서비스는 설치하지 않습니다.

**`refresh-repo-status`**

- 대상 Git 저장소의 현재 checkout, 원격 default branch, README, 테스트·산출물 읽기 권한
- GitHub Issues를 확인·정리하려면 GitHub connector 또는 인증된 `gh` CLI
- Issue·README의 원격 변경은 사용자가 명시적으로 허용한 범위에서만 수행

**`third-party-codex-updater`**

- `gh auth status`로 확인되는 인증된 `gh` CLI와 네트워크 접근
- 업데이트 대상의 로컬 clone과 `codex plugin` 명령
- `ponytail@ponytail-stable`이 활성화되어 있으면 자동 업데이트 없이 버전만 비교
- 기본 clone 위치는 `~/Documents/Codex`이며, 다른 위치는 `CODEX_PERSONAL_SKILLS_ROOT`로 지정

```bash
skills_dir="${CODEX_SKILLS_DIR:-${CODEX_HOME:-$HOME/.codex}/skills}"
python3 "$skills_dir/third-party-codex-updater/scripts/check_updates.py"
```

기본 명령은 점검 결과만 보고합니다. 적용하려면 결과를 검토한 뒤 명령 끝에 `--apply-safe`를 추가하세요. `--apply-safe`는 공식·저위험 경로의 업데이트만 적용하고, 나머지는 수동 검토 목록으로 보고합니다. dirty worktree를 삭제하지 않으며 원격 push도 하지 않습니다. 정책 목록은 스킬의 `SKILL.md`에 있으니 자신의 플러그인 구성에 맞게 수정해 쓰면 됩니다.

**`pair-agent-sync`**

- Python 3와 대상 프로젝트 파일·Git 이력 읽기 권한
- Claude Code 세션을 대조하려면 `~/.claude/projects` 읽기 권한
- 동봉된 `scan_pair.py`는 독립 실행 파일이며 별도의 Claude 스킬 설치나 심볼릭 링크가 필요 없음
- 동작 확인: `python3 <설치경로>/pair-agent-sync/scan_pair.py --selftest`

**`aside-workflow`**

- Aside Browser와 로그인된 macOS 사용자 세션
- Codex에 연결된 Aside MCP 또는 `PATH`의 `aside` CLI
- 기존 탭을 조작하기 전에 현재 페이지 상태를 읽을 수 있는 권한

**`project-outline-update`**

- 같은 프로젝트의 로컬 파일, 기존 Codex App 작업, 메모리와 Git 이력을 읽을 수 있는 권한
- Claude Code·goose 세션과 Notion은 로컬 자료 또는 연결이 있을 때만 읽기 전용으로 사용
- 개요서 편집 전에 근거·변경안·제외 항목 표를 제시하고 별도 승인을 받아야 함

**`general-review-loop`**

- 같은 프로젝트(`cwd`, repository/worktree, branch, `HEAD`)에 이미 존재하는 Developer·Review Team 스레드와 그 thread ID
- 새 스레드 생성·fork·subagent 대체 없이 기존 스레드만 재사용하며, 없으면 `BLOCKED`로 멈춤
- 실제 산출물과 테스트를 읽어 `reported`, `observed`, `not verified`를 구분
- 한 사이클의 fixback과 재검토 뒤 `PASS`, `NEEDS_WORK`, `BLOCKED` 중 하나로 종료
- Review Team이 코드 리뷰를 내부 분할할 때만 선택적으로 `open-code-review-delegate` 스킬과 `ocr` CLI를 사용. 없으면 해당 절차를 생략하고 기존 Review Team 스레드가 직접 리뷰

**`route-developer-review`**

- 같은 프로젝트의 Planner·Developer·Review Team 스레드
- 프로젝트별 `git status`, diff, 테스트, 산출물, 현재 문서 읽기 권한
- Codex thread 도구가 없으면 실제 전송 대신 준비된 프롬프트와 triage 기록만 생성
- Review `PASS`와 commit·push·promotion·deploy 권한은 분리해 관리

**`video-to-md`**

- 단순 첨부, 일반 요약, 장면·소리 질문, 피드백은 기본 영상 기능이 처리합니다. 문서화나 정밀 분석에는 이 스킬이 기본 영상 인식(지원되는 Codex 환경에서는 `video-understanding`)을 활용해 조작과 수치를 검증합니다.
- 정밀 분석 결과는 대화로 답하고, 문서화를 요청할 때만 `.md` 파일을 만듭니다.
- 오프라인 요청, 외부 전송 제한, 지원되지 않는 형식 또는 기본 도구를 쓸 수 없는 경우에는 접근 가능한 로컬 원본을 `ffmpeg`/`ffprobe`로 분석합니다. 로컬 경로를 영상 도구에 넘기면 메타데이터 조회만으로도 업로드될 수 있습니다.
- 필요한 음성은 직접 확인하고, 로컬 전사가 필요할 때는 설치된 Whisper 계열 도구를 사용합니다. 오디오 트랙이 없는 경우와 음성 내용을 확인하지 못한 경우를 구분합니다.
- Claude Code·Codex·goose 공용이며 런타임별 변형본을 두지 않습니다. 스킬 실행 중 자신이나 다른 스킬 사본을 수정하지 않습니다.

## 포함하지 않는 것

`ponytail`, `agency-router`, `codex-fable5`, Archify, Graphify, Open Code Review 같은 제3자 플러그인·스킬은 이 저장소에 복제하지 않습니다. 각자의 공식 배포 경로에서 설치하고 버전을 관리하세요. `third-party-codex-updater`는 이런 제3자 설치본을 관리하는 쪽입니다.

## 개인 정보 보호와 안전한 사용

- 공개할 문서와 화면 캡처에서 실명, 이메일, 로컬 절대 경로, 세션 주소, 초대 링크, 인증 코드를 가리세요. 예시에는 가상 데이터만 사용하세요.
- 영상의 외부 전송이 제한되면 처음부터 로컬 분석을 지정하세요. 추출한 프레임과 전사문에도 원본과 같은 제한을 적용하세요.
- 공개 저장소에 푸시하기 전에 변경 파일과 커밋 작성자 이메일을 모두 확인하세요. 이메일을 숨기려면 GitHub의 비공개 커밋 이메일을 사용하세요.

- 개인 세션 원문, 토큰, credential, private key, `.env` 파일은 이 저장소에 넣지 않습니다.
- `pair-agent-sync`가 읽은 대화 원문은 외부로 보내지 않으며, 결과에서 확인된 사실·대화상 주장·미확인을 분리합니다.
- `project-outline-update`는 다른 작업과 문서를 자료로만 취급하고, 개요서 이외의 파일이나 외부 서비스를 변경하지 않습니다.
- `general-review-loop`와 `route-developer-review`는 구현 스레드의 최종 답변만 믿지 않고 live repository 증거를 다시 확인합니다.
- `route-developer-review`는 한 번에 `Developer fixback` 또는 `Review Team review` 중 하나만 선택합니다.
- 리뷰 문서는 기존 파일을 덮어쓰지 않고 고유한 timestamp 경로에 저장합니다.
- updater가 만든 clone과 로컬 변경사항은 사용자가 검토하기 전까지 삭제·대체하지 않습니다.

## 저장소 관리

이 저장소는 개인 스킬의 공개 기준점입니다. 변경 시 권장 순서:

1. 스킬 본문과 의존 파일을 함께 수정
2. `bash -n install.sh`, 스킬 구조 검사, `scan_pair.py --selftest`, Python compile 검사 실행
3. 개인 경로·credential·세션 원문 검색
4. 의도한 파일만 commit하고 push

## 라이선스

이 저장소의 개인 스킬과 보조 파일은 MIT 라이선스를 따릅니다. 제3자 플러그인의 라이선스·업데이트 정책은 각 원격 저장소를 따릅니다.
