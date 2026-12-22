# 📐 브랜드에 맞는 편집 디자인 다이어그램을 HTML·SVG 한 장으로 — 54종 다이어그램 스킬 (Diagram Design 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) (License: MIT, Copyright (c) 2025 Cathryn Lavery) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** AI 코딩 에이전트가 **아키텍처·플로우차트·시퀀스·ER·간트·히트맵·Sankey** 등 54가지 다이어그램을 **자체 완결형 HTML + 인라인 SVG 파일 하나**로 그려 주는 에이전트 스킬입니다. 그림자 없음, 4px 그리드, 포인트 컬러 1~2개 — 블로그·발표자료·문서에 바로 넣을 수 있는 '편집 디자인' 스타일로 맞춰 줍니다. 웹사이트 URL을 알려 주면 그 사이트의 **색·폰트를 읽어 와** 모든 다이어그램에 브랜드 스킨을 입힙니다. 이미 있는 **draw.io·Mermaid·Excalidraw·PlantUML** 도면도 같은 스타일로 다시 그려 줍니다(노드·연결·방향은 유지, 자동 레이아웃 감각은 버림).
- **3초 사용법:** 에이전트에게 말로 요청하면 됩니다 — *"내 앱 아키텍처 다이어그램 그려 줘: 프론트엔드, 백엔드, DB, Redis 캐시"*, *"Q2 프로젝트를 영향도×노력으로 쿼드런트에 그려 줘"*. 브랜드 맞추기는 *"onboard diagram-design to https://yoursite.com"*, 기존 도면은 `/diagram-design:import-mermaid README.md --diagram=all`, 내보내기는 `/diagram-design:export-diagram path/to/diagram.html --svg-only`.
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI) — 이 저장소(한국어판)
  npx skills add pyojeonglim/diagram-design-ko

  # 원본 저장소에서 설치
  npx skills add cathrynlavery/diagram-design
  ```

  ```text
  # Claude Code 플러그인으로 설치 (한국어판)
  /plugin marketplace add pyojeonglim/diagram-design-ko
  /plugin install diagram-design@diagram-design
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 문서 `skills/diagram-design/SKILL.md`를 한국어로 번역했습니다. 원문은 `README.en.md`와 `skills/diagram-design/SKILL.en.md`에 그대로 보존했습니다. `references/`·`assets/`·`scripts/`·`commands/`·`prompts/`·`docs/`·플러그인 매니페스트는 원본 그대로(영문)입니다. 스킬 이름(`diagram-design`)·슬래시 명령·경로·코드 예제·CSS/SVG 값은 원본과 동일합니다. CI 실패 메일을 막기 위해 `.github/workflows/`만 제외했습니다. 한국어 라벨용 글꼴 규칙(Noto Sans/Serif KR, 12px 하한)은 원본 `references/style-guide.md`의 Korean labels 절에 이미 들어 있습니다.

---

<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero/hero-dark.webp">
    <img alt="Diagram Design. 디자이너가 싫어하지 않는 편집 디자인 다이어그램." src="docs/hero/hero-light.webp">
  </picture>
</h1>

**브랜드에 맞는 다이어그램을 자체 완결형 HTML + SVG 파일 하나로 그려 주는 에이전트 스킬.<br>54가지 다이어그램 유형. 그림자 없음. Mermaid 티 안 나는 편집 디자인.**

[![GitHub stars](https://img.shields.io/github/stars/cathrynlavery/diagram-design?style=flat-square&color=bf4520)](https://github.com/cathrynlavery/diagram-design/stargazers)
[![skills.sh installs](https://skills.sh/b/cathrynlavery/diagram-design?style=flat-square)](https://skills.sh/cathrynlavery/diagram-design/diagram-design)
[![CI](https://img.shields.io/github/actions/workflow/status/cathrynlavery/diagram-design/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/cathrynlavery/diagram-design/actions/workflows/ci.yml)
[![Plugin version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fcathrynlavery%2Fdiagram-design%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&style=flat-square&color=555555)](CHANGELOG.md)
[![MIT license](https://img.shields.io/badge/license-MIT-555555?style=flat-square)](LICENSE)

<a href="https://trendshift.io/repositories/26141" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/26141" alt="cathrynlavery/diagram-design on Trendshift" width="250" height="55"/></a>

**[웹사이트](https://diagramdesign.dev) · [갤러리](https://cathrynlavery.github.io/diagram-design/) · [체인지로그](CHANGELOG.md)**

[설치](#설치) · [무엇을 만드나](#무엇을-만드나) · [빠른 시작](#빠른-시작) · [브랜드 맞추기](#온보딩-내-브랜드처럼-보이게-만들기) · [가져오기](#drawiomermaidexcalidrawplantuml-가져오기) · [내보내기](#png--svg로-내보내기) · [기여하기](#기여하기)

<code>npx skills add cathrynlavery/diagram-design</code>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero/demo.gif">
  <source media="(prefers-color-scheme: light)" srcset="docs/hero/demo-light.gif">
  <img src="docs/hero/demo.gif" alt="에이전트 세션에 입력한 요청이 완성된 아키텍처 다이어그램이 되고, 밋밋한 초안 다이어그램이 이 스킬로 다시 그려지며, 여러 유형의 다이어그램 갤러리가 이어지는 모습" width="900">
</picture>

</div>

<br>

에이전트에게 평범한 말로 요청하세요:

- *"내 앱 아키텍처 다이어그램을 그려 줘: 프론트엔드, 백엔드, 데이터베이스, Redis 캐시."*
- *"Q2 프로젝트를 영향도 대비 노력으로 보여 주는 쿼드런트가 필요해."*
- *"401에서 토큰을 갱신하는 bearer 호출의 시퀀스를 그려 줘."*
- *"onboard diagram-design to https://yoursite.com"* (팔레트와 폰트를 읽어 와, 이후 모든 다이어그램이 사이트와 같은 모습이 됩니다)

에이전트가 유형을 고르고, 계획을 한 줄로 밝힌 뒤, 두 번 클릭해 열 수 있는 `.html` 파일 하나를 써 줍니다.

---

## 설치

Cursor, Claude Code, Codex, Qoder, GitHub Copilot, Gemini CLI, Cline, Windsurf, Amp 등 Agent Skills를 읽는 모든 호스트에서 동작합니다:

```bash
npx skills add cathrynlavery/diagram-design
```

Claude Code에서는 플러그인 마켓플레이스로 업데이트와 슬래시 명령까지 쓸 수 있습니다:

```text
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

공식 빌드는 이 저장소에서만 나옵니다. Cathryn Lavery의 회사 LittleMight가 플러그인 디렉터리 목록을 게시합니다. 다른 이름으로 올라온 목록은 비공식 복사본입니다. 스킬이 네트워크로 보내는 내용은 [PRIVACY.md](PRIVACY.md)에 정리되어 있습니다.

<details>
<summary><b>Claude Code</b>: 자동 업데이트 켜기</summary>

설치 후 `/plugin`을 실행하고 **Marketplaces**를 열고 **diagram-design**을 선택한 다음 **Enable auto-update**를 고르세요. Claude Code는 서드파티 마켓플레이스의 자동 업데이트를 기본으로 꺼 둡니다. 이 토글을 켜면 시작 후 백그라운드에서 마켓플레이스와 설치된 플러그인을 새로 고칩니다. 안내가 나오면 `/reload-plugins`를 실행하거나, 다음 세션에서 업데이트를 불러오게 두세요.

</details>

<details>
<summary><b>Claude Desktop</b></summary>

Claude Desktop의 스킬 업로드는 파일이 200개를 넘는 ZIP을 거부하므로 전체 `skills/diagram-design/` 트리를 그대로 가져올 수 없습니다. 체크아웃에서 파일 수를 제한한 ZIP을 만드세요:

```bash
python3 scripts/build-claude-skill-zip.py
```

그러면 `dist/diagram-design-claude-skill.zip`이 만들어집니다(gitignore 대상). Claude Desktop에서 **Customize → Skills**를 열고 **Upload a skill**을 선택한 뒤 그 파일을 고르세요. 압축 파일은 루트에 `SKILL.md`가 있는 최상위 `diagram-design/` 폴더입니다. 스킬이 복사하거나 여는 참조 문서, 패키징된 스크립트, 템플릿, 기본 라이트 예제를 담고, 웹사이트와 CI가 쓰는 갤러리 페이지와 다크·풀·애니메이션 예제 변형은 뺍니다.

나중에 GitHub 릴리스가 이 ZIP을 첨부하면 직접 빌드하지 않고 내려받아도 됩니다. 업데이트를 받은 뒤에는 이 저장소에서 다시 빌드하세요.

</details>

<details>
<summary><b>Cursor</b>, Cline, Gemini CLI, Windsurf, Amp, Zed, Warp, Roo, Kilo 및 기타 Agent Skills 호스트</summary>

크로스 에이전트 [`skills` CLI](https://skills.sh)가 이 저장소를 찾아 `skills/diagram-design/SKILL.md`를 감지하고, 선택한 모든 호스트 루트(Cursor 포함)에 스킬 전체(`references/`, `assets/`, `scripts/`)를 설치합니다:

```bash
npx skills add cathrynlavery/diagram-design
```

선택한 루트가 여러 스킬 디렉터리로 이어지면 CLI가 설치 방식을 묻고 **Symlink**를 추천합니다. 정본 복사본 하나를 각 루트에 링크해 두면 나중에 업데이트가 한 번에 모두에 닿기 때문입니다. 호스트마다 독립 복사본을 원하면 `--copy`를 넘기세요. 하나의 디렉터리로 이어지는 선택은 구분이 의미 없으므로 복사합니다. 심볼릭 링크를 쓸 수 없는 환경(개발자 모드가 꺼진 Windows)에서는 CLI가 복사로 대체하고 어느 루트에 복사했는지 알려 줍니다.

이 설치는 아래 마켓플레이스와 별개라 마켓플레이스 업데이트를 자동으로 따라가지 않습니다. 병합된 업데이트는 `npx skills update diagram-design`으로 받으세요. Agent Skill만 설치하므로 `/export-diagram`, `/import-mermaid`, `/import-plantuml`, `/profile`, `/doctor` 명령 표면은 네이티브 패키지에 남습니다. 아래 마켓플레이스 중 하나가 있는 호스트라면 마켓플레이스를 쓰는 편이 좋습니다.

> **일회성 이전 안내:** 이미 독립 설치한 `npx skills add` 복사본은 Codex 마켓플레이스를 자동으로 따르기 시작하지 않습니다. 독립 복사본을 지우고 Codex 마켓플레이스 명령을 쓰세요. 마찬가지로 개인 Cowork 복사본을 제거하고 조직 마켓플레이스에서 Diagram Design을 다시 설치하세요. 이후 마켓플레이스 버전이 올라가면 각 클라이언트의 네이티브 업데이트 경로로 흐릅니다.

</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex plugin marketplace add cathrynlavery/diagram-design
codex plugin add diagram-design@diagram-design
```

Codex는 시작할 때 설정된 Git 마켓플레이스를 새로 고칩니다. 바로 받으려면 `codex plugin marketplace upgrade diagram-design`을 실행하고 새 세션을 시작하세요.

</details>

<details>
<summary><b>Qoder</b></summary>

저장소를 클론하고 네이티브 플러그인을 검증한 뒤 로컬에 설치합니다:

```bash
git clone https://github.com/cathrynlavery/diagram-design.git
qoder plugins validate ./diagram-design
qoder plugins install ./diagram-design
qoder plugins list
```

Qoder는 정본 `skills/diagram-design/` 트리와 공유 명령 정의를 직접 읽습니다. Qoder 전용 복사본은 따로 두지 않습니다. Qoder IDE에서는 추적 중인 플러그인 표면으로 파일 수를 제한한 ZIP을 빌드해 **Extensions → Plugins → Add Plugins → Upload Plugin**에서 가져오세요:

```bash
git -C diagram-design archive --format=zip \
  --output=../diagram-design-qoder.zip HEAD \
  .qoder-plugin commands skills LICENSE
```

플러그인을 설치하거나 업데이트한 뒤에는 새 작업을 시작하세요.

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

```bash
copilot plugin marketplace add cathrynlavery/diagram-design
copilot plugin install diagram-design@diagram-design
```

Copilot은 기존 저장소 마켓플레이스에서 공유 Diagram Design 스킬과 doctor·export·import·profile 기능을 함께 설치합니다. `copilot skill list`(대화형 세션에서는 `/skills`)로 인식 여부를 확인한 뒤, 자연어로 다이어그램을 요청하세요. 병합된 업데이트를 받으려면 `copilot plugin marketplace update diagram-design`을 실행한 다음 `copilot plugin update diagram-design@diagram-design`을 실행하세요.

</details>

<details>
<summary><b>Factory Droid</b></summary>

```bash
droid plugin marketplace add https://github.com/cathrynlavery/diagram-design
droid plugin install diagram-design@diagram-design --scope user
```

Droid는 매니페스트의 표시 버전이 아니라 커밋으로 Git 플러그인을 추적합니다. 병합된 업데이트를 받으려면 `droid plugin marketplace update diagram-design`을 실행한 다음 `droid plugin update diagram-design@diagram-design --scope user`를 실행하고 새 세션을 시작하세요.

</details>

<details>
<summary><b>Claude Cowork</b> (조직 마켓플레이스)</summary>

조직 GitHub 마켓플레이스는 현재 비공개 또는 내부 저장소가 필요하므로, 먼저 이 공개 저장소를 조직 소유 저장소로 미러링하세요. **Organization settings → Plugins**에서 **Add plugin → GitHub**를 골라 그 미러를 연결하고, 마켓플레이스 메뉴에서 **Sync automatically**를 켜세요. 자동 동기화는 플러그인 버전 범프가 들어간 풀 리퀘스트가 미러 기본 브랜치에 병합될 때 실행됩니다. 직접 푸시는 웹훅을 트리거하지 않습니다. 그런 다음 만들어진 조직 마켓플레이스에서 Diagram Design을 설치하세요.

</details>

<details>
<summary><b>Pi</b></summary>

```bash
pi install https://github.com/cathrynlavery/diagram-design
```

열려 있는 Pi 세션에서 `/reload`를 실행하세요. Pi는 다이어그램 요청에 맞을 때 이 스킬을 쓸 수 있게 하고, 명시적으로 부르려면 `/skill:diagram-design`을 쓰세요. Pi는 `/export-diagram`, `/import-mermaid`, `/import-excalidraw`, `/import-plantuml`, `/profile`, `/doctor` 프롬프트 템플릿도 불러옵니다. 버전을 고정하지 않은 Git 설치는 의도한 것입니다. Pi에는 자동 패키지 새로 고침이 없으므로 `pi update --extensions`로 병합된 업데이트를 받으세요.

</details>

<details>
<summary><b>Kiro</b></summary>

저장소 하위 디렉터리 URL로 Agent Skill을 가져오세요:

```text
https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design
```

Kiro는 가져온 스킬을 워크스페이스의 `.kiro/skills/` 또는 전역 `~/.kiro/skills/`로 복사하므로 업데이트를 받으려면 URL을 다시 가져오세요. 리소스를 선언하는 커스텀 에이전트는 `skill://diagram-design/**/SKILL.md`를 포함해야 합니다.

</details>

<details>
<summary><b>OpenCode</b></summary>

`skills/diagram-design/`을 프로젝트의 `.opencode/skills/diagram-design` 또는 전역 `~/.config/opencode/skills/diagram-design`으로 복사하거나 심볼릭 링크하세요. OpenCode에는 Diagram Design 마켓플레이스 패키지가 없으므로 복사 설치는 더 새 체크아웃에서 디렉터리를 바꿔야 업데이트됩니다.

</details>

<details>
<summary><b>설치 문제 해결</b></summary>

PNG 내보내기가 조용히 실패하거나 설치 후 스킬이 로드되지 않으면 doctor를 실행하세요. Claude Code·Codex에서는 `/diagram-design:doctor`, Pi에서는 `/doctor`, 그 밖의 호스트에서는 `run diagram-design doctor`라고 요청하면 됩니다. 읽기 전용(패키지 설치·파일 수정 없음)이며 한 번에 볼 수 있는 `Next actions` 목록을 출력합니다.

doctor는 호스트를 인식합니다. 실행 중인 호스트를 자동으로 감지하고, `--host claude-code|cowork|codex|cursor|pi`로 프로필을 강제할 수 있습니다. PNG 내보내기용 Python·Playwright+Chromium 검사 외에도 Diagram Design이 어떻게 설치됐는지(마켓플레이스·git·복사)를 감지해 이 절의 해당 업데이트·재설치 레시피를 출력하고, 활성 마켓플레이스 플러그인 버전을 설치된 플러그인 매니페스트의 전체 버전과 대조해 확인하라고 권하며, `SKILL.md`의 `metadata.version`은 MAJOR.MINOR까지만 대조합니다. Pi git 설치가 버전 고정 없는 브랜치를 추적하면 경고하고, Cowork에서는 설치가 공개 저장소가 아닌 비공개 조직 미러를 거쳤는지 확인합니다. `--strict`를 붙이면 경고를 실패 종료로 바꾸고 `--json`은 기계가 읽을 수 있는 보고서를 냅니다. 전체 규약은 [`references/doctor.md`](skills/diagram-design/references/doctor.md)에 있습니다.

</details>

<details>
<summary><b>편집 가능한 설치</b> (클론에서 스타일 가이드 직접 커스터마이즈)</summary>

관리형 설치는 편리하지만 `references/style-guide.md`의 변경이 패키지 업데이트로 덮일 수 있습니다. `~/.diagram-design/profiles/`에 저장한 프로필은 업데이트 후에도 남고, `.diagram-design` 마커가 있는 프로젝트는 영향을 받지 않습니다. 작업용 스타일 가이드를 직접 고치려면 저장소를 클론해 로컬 경로를 설치하세요:

```bash
git clone git@github.com:cathrynlavery/diagram-design.git ~/code/diagram-design

# Pi: register the checkout as a local package
pi install ~/code/diagram-design

# Claude Code: symlink the inner skill
ln -s ~/code/diagram-design/skills/diagram-design ~/.claude/skills/diagram-design

# Other Agent Skills hosts: create only the roots you use
mkdir -p ~/.agents/skills ~/.cursor/skills ~/.cline/skills ~/.kiro/skills ~/.config/opencode/skills ~/.copilot/skills
ln -s ~/code/diagram-design/skills/diagram-design ~/.agents/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.cursor/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.cline/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.kiro/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.config/opencode/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.copilot/skills/diagram-design
```

공유 스킬은 `skills/diagram-design/`에 있습니다. Pi는 저장소의 표준 `skills/` 패키지 디렉터리로 이를 찾고, Claude Code·GitHub Copilot·Codex·Factory Droid·Cursor 등 Agent Skills 호환 도구도 같은 파일을 씁니다.

</details>

---

## 다른 도구와 비교

| | Mermaid / PlantUML | draw.io / Excalidraw | Diagram Design |
|---|---|---|---|
| 만드는 방법 | 텍스트 작성 | 도형을 손으로 드래그 | 에이전트에게 설명 |
| 레이아웃 | 자동 | 수동 | 에이전트가 4px 그리드에 배치, 겹침·잘림은 CI가 검사 |
| 겉모습 | 렌더러의 테마 | 그린 대로 | 브랜드에 맞춘 하나의 편집 디자인 스타일 |
| 결과물 | GitHub에서 렌더링되는 텍스트 | 편집 가능한 `.drawio` / `.excalidraw` 파일 | 인라인 SVG가 든 HTML 파일 하나, SVG·PNG로 내보내기 가능 |
| 나중에 수정 | 텍스트 수정 | 캔버스 편집 | 에이전트에게 다시 요청하거나 SVG 편집 |
| 기존 도면 | | | Mermaid·draw.io·Excalidraw·PlantUML 파일을 다시 그림 |

단점도 분명합니다. 결과 품질은 함께 쓰는 모델에 달려 있고, 같은 프롬프트라도 두 번 부르면 레이아웃이 다르게 나올 수 있습니다. 편집 가능한 원본 포맷이 아닙니다 — 풀 리퀘스트에서 diff 할 텍스트도, 상자를 드래그할 캔버스도 없습니다. Git에 두고 매 스프린트 바뀌는 문서라면 Mermaid가 여전히 더 맞습니다. Diagram Design은 **발행할 다이어그램**을 위한 것입니다.

---

## 왜 만들었나

[littlemight.com](https://littlemight.com) 블로그 글에 쓸, 정말 마음에 드는 다이어그램을 갖고 싶었습니다. 아키텍처 스케치든, 플로우차트든, 중요한 것의 피라미드든 필요할 때마다 Claude에게 부탁하면 사이트 나머지와 전혀 어울리지 않는 밋밋한 둥근 상자 조형물이 돌아왔습니다. 그럴 때마다 Figma와 30분 씨름하거나 다이어그램을 그냥 건너뛰었습니다.

모델은 이미 내용을 이해하고 있었습니다. 빠진 건 **취향(taste)** 이었습니다. 그래서 취향을 적어 내려갔습니다: 정말 중요한 한두 가지에만 쓰는 포인트 컬러 하나, 1px 머리카락 선, 그림자 없음, 모든 좌표는 4px 그리드 위.

> *가장 품질 높은 선택은 보통 삭제입니다.* 모든 노드는 자기 자리를 벌어야 합니다. 포인트 컬러는 독자가 먼저 봐야 할 한두 가지에만 씁니다. 목표 밀도: 4/10.

---

## 무엇을 만드나

54가지 다이어그램 유형이 있고, 각각 세 가지 정적 변형(미니멀 라이트, 미니멀 다크, 풀 에디토리얼)이 있습니다. 아무거나 브라우저에서 바로 열 수 있습니다. 빌드 단계도, 자바스크립트도, 외부 이미지 의존성도 없습니다.

<table>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/architecture.png"><img src="docs/screenshots/thumbs/architecture.webp" alt="Architecture"></a><br><b>아키텍처</b><br><sub>컴포넌트 + 연결</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/it-state.png"><img src="docs/screenshots/thumbs/it-state.webp" alt="IT current-state"></a><br><b>IT 현황</b><br><sub>레거시 환경 + 현대화</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/flowchart.png"><img src="docs/screenshots/thumbs/flowchart.webp" alt="Flowchart"></a><br><b>플로우차트</b><br><sub>의사결정 논리</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/sequence.png"><img src="docs/screenshots/thumbs/sequence.webp" alt="Sequence"></a><br><b>시퀀스</b><br><sub>시간 순 메시지</sub></td>
  <td align="center"><a href="docs/screenshots/state.png"><img src="docs/screenshots/thumbs/state.webp" alt="State machine"></a><br><b>상태 머신</b><br><sub>상태 + 전이</sub></td>
  <td align="center"><a href="docs/screenshots/er.png"><img src="docs/screenshots/thumbs/er.webp" alt="ER"></a><br><b>ER / 데이터 모델</b><br><sub>엔티티 + 필드</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/timeline.png"><img src="docs/screenshots/thumbs/timeline.webp" alt="Timeline"></a><br><b>타임라인</b><br><sub>축 위의 사건</sub></td>
  <td align="center"><a href="docs/screenshots/swimlane.png"><img src="docs/screenshots/thumbs/swimlane.webp" alt="Swimlane"></a><br><b>스윔레인</b><br><sub>부서 간 프로세스</sub></td>
  <td align="center"><a href="docs/screenshots/quadrant.png"><img src="docs/screenshots/thumbs/quadrant.webp" alt="Quadrant"></a><br><b>쿼드런트</b><br><sub>2축 포지셔닝</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/radar.png"><img src="docs/screenshots/thumbs/radar.webp" alt="Radar chart"></a><br><b>레이더 / 스파이더</b><br><sub>다축 비교</sub></td>
  <td align="center"><a href="docs/screenshots/loop.png"><img src="docs/screenshots/thumbs/loop.webp" alt="Loop"></a><br><b>루프 / 플라이휠</b><br><sub>되먹임 순환 + 공유 허브</sub></td>
  <td align="center"><a href="docs/screenshots/nested.png"><img src="docs/screenshots/thumbs/nested.webp" alt="Nested"></a><br><b>내포</b><br><sub>포함 관계로 그린 계층</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/tree.png"><img src="docs/screenshots/thumbs/tree.webp" alt="Tree"></a><br><b>트리</b><br><sub>부모 → 자식</sub></td>
  <td align="center"><a href="docs/screenshots/org-chart.png"><img src="docs/screenshots/thumbs/org-chart.webp" alt="Org chart"></a><br><b>조직도</b><br><sub>소유권 + 라우팅</sub></td>
  <td align="center"><a href="docs/screenshots/layers.png"><img src="docs/screenshots/thumbs/layers.webp" alt="Layer stack"></a><br><b>레이어 스택</b><br><sub>쌓인 추상화 층</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/venn.png"><img src="docs/screenshots/thumbs/venn.webp" alt="Venn"></a><br><b>벤 다이어그램</b><br><sub>집합의 겹침</sub></td>
  <td align="center"><a href="docs/screenshots/pyramid.png"><img src="docs/screenshots/thumbs/pyramid.webp" alt="Pyramid / funnel"></a><br><b>피라미드 / 깔때기</b><br><sub>순위 계층 또는 이탈률</sub></td>
  <td align="center"><a href="docs/screenshots/bar.png"><img src="docs/screenshots/thumbs/bar.webp" alt="Bar chart"></a><br><b>막대 차트</b><br><sub>범주별 비교</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/treemap.png"><img src="docs/screenshots/thumbs/treemap.webp" alt="Treemap"></a><br><b>트리맵</b><br><sub>면적으로 보는 전체 대비 부분</sub></td>
  <td align="center"><a href="docs/screenshots/line.png"><img src="docs/screenshots/thumbs/line.webp" alt="Line chart"></a><br><b>라인 차트</b><br><sub>시간에 따른 추세</sub></td>
  <td align="center"><a href="docs/screenshots/gantt.png"><img src="docs/screenshots/thumbs/gantt.webp" alt="Gantt"></a><br><b>간트 차트</b><br><sub>타임라인 위의 작업 + 단계</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/scatter.png"><img src="docs/screenshots/thumbs/scatter.webp" alt="Scatter plot"></a><br><b>산점도</b><br><sub>분포 + 상관관계</sub></td>
  <td align="center"><a href="docs/screenshots/high-level.png"><img src="docs/screenshots/thumbs/high-level.webp" alt="High-Level"></a><br><b>하이레벨</b><br><sub>클러스터 위의 엔드투엔드 스택</sub></td>
  <td align="center"><a href="docs/screenshots/process.png"><img src="docs/screenshots/thumbs/process.webp" alt="Process"></a><br><b>프로세스</b><br><sub>다중 주체 순차 워크플로</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/medallion.png"><img src="docs/screenshots/thumbs/medallion.webp" alt="Medallion"></a><br><b>메달리온</b><br><sub>다계층 데이터 저장</sub></td>
  <td align="center"><a href="docs/screenshots/data-flow.png"><img src="docs/screenshots/thumbs/data-flow.webp" alt="Data flow"></a><br><b>데이터 흐름</b><br><sub>역할별 파이프라인 단계</sub></td>
  <td align="center"><a href="docs/screenshots/dp-integration.png"><img src="docs/screenshots/thumbs/dp-integration.webp" alt="DP integration"></a><br><b>DP 통합</b><br><sub>소스 → 코어 → 소비자</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/dp-security-matrix.png"><img src="docs/screenshots/thumbs/dp-security-matrix.webp" alt="DP security matrix"></a><br><b>DP 보안 매트릭스</b><br><sub>역할별 접근 권한</sub></td>
  <td align="center"><a href="docs/screenshots/sankey.png"><img src="docs/screenshots/thumbs/sankey.webp" alt="Sankey"></a><br><b>산키 다이어그램</b><br><sub>나뉘고 합쳐지는 양</sub></td>
  <td align="center"><a href="docs/screenshots/fishbone.png"><img src="docs/screenshots/thumbs/fishbone.webp" alt="Fishbone"></a><br><b>피시본</b><br><sub>묶인 원인 → 하나의 결과</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/wardley.png"><img src="docs/screenshots/thumbs/wardley.webp" alt="Wardley map"></a><br><b>워들리 맵</b><br><sub>가치 사슬 × 진화</sub></td>
  <td align="center"><a href="docs/screenshots/kanban.png"><img src="docs/screenshots/thumbs/kanban.webp" alt="Kanban"></a><br><b>칸반</b><br><sub>상태별 진행 중 작업</sub></td>
  <td align="center"><a href="docs/screenshots/journey.png"><img src="docs/screenshots/thumbs/journey.webp" alt="User journey"></a><br><b>사용자 여정</b><br><sub>단계·행동·감정</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/deployment.png"><img src="docs/screenshots/thumbs/deployment.webp" alt="Deployment"></a><br><b>배포</b><br><sub>존·호스트·아티팩트</sub></td>
  <td align="center"><a href="docs/screenshots/dependency.png"><img src="docs/screenshots/thumbs/dependency.webp" alt="Dependency graph"></a><br><b>의존성 그래프</b><br><sub>팬인·랭크·순환</sub></td>
  <td align="center"><a href="docs/screenshots/uml-class.png"><img src="docs/screenshots/thumbs/uml-class.webp" alt="UML class"></a><br><b>UML 클래스</b><br><sub>클래스·연산·타입 있는 관계</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/story-map.png"><img src="docs/screenshots/thumbs/story-map.webp" alt="Story map"></a><br><b>스토리 맵</b><br><sub>백본 × 릴리스 조각</sub></td>
  <td align="center"><a href="docs/screenshots/db-schema.png"><img src="docs/screenshots/thumbs/db-schema.webp" alt="Database schema"></a><br><b>데이터베이스 스키마</b><br><sub>물리 테이블 + 컬럼 FK</sub></td>
  <td align="center"><a href="docs/screenshots/polar.png"><img src="docs/screenshots/thumbs/polar.webp" alt="Polar chart"></a><br><b>극좌표 차트</b><br><sub>순환 범주 · 선형 반지름</sub></td>
</tr>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/waterfall.png"><img src="docs/screenshots/thumbs/waterfall.webp" alt="Waterfall"></a><br><b>워터폴</b><br><sub>누계 + 부호 있는 변화량</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/architecture-delta.png"><img src="docs/screenshots/thumbs/architecture-delta.webp" alt="Architecture delta"></a><br><b>아키텍처 델타</b><br><sub>Before · Changes · After 토폴로지</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/exploded.png"><img src="docs/screenshots/thumbs/exploded.webp" alt="Exploded axonometric"></a><br><b>분해도(액소노메트릭)</b><br><sub>한 축을 따라 분리된 부품</sub></td>
</tr>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/axonometric-plan.png"><img src="docs/screenshots/thumbs/axonometric-plan.webp" alt="Axonometric plan"></a><br><b>액소노메트릭 평면도</b><br><sub>한 판 위의 방과 건물</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/heatmap.png"><img src="docs/screenshots/thumbs/heatmap.webp" alt="Heatmap"></a><br><b>히트맵</b><br><sub>행 × 열 칸의 값</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/service-blueprint.png"><img src="docs/screenshots/thumbs/service-blueprint.webp" alt="Service blueprint"></a><br><b>서비스 블루프린트</b><br><sub>공유 무대 위의 프론트·백스테이지</sub></td>
</tr>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/sbgn.png"><img src="docs/screenshots/thumbs/sbgn.webp" alt="SBGN"></a><br><b>SBGN</b><br><sub>종(species)·프로세스·구획</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/requirement-traceability.png"><img src="docs/screenshots/thumbs/requirement-traceability.webp" alt="Requirement traceability"></a><br><b>요구사항 추적성</b><br><sub>요구사항 → 설계 → 검증</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/event-modeling.png"><img src="docs/screenshots/thumbs/event-modeling.webp" alt="Event modeling"></a><br><b>이벤트 모델링</b><br><sub>명령 → 이벤트 → 읽기 모델</sub></td>
</tr>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/steps.png"><img src="docs/screenshots/thumbs/steps.webp" alt="Steps"></a><br><b>단계</b><br><sub>한 줄 순서 레일 위의 번호 단계</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/unit-grid.png"><img src="docs/screenshots/thumbs/unit-grid.webp" alt="Unit Grid"></a><br><b>유닛 그리드</b><br><sub>100칸 중 같은 단위 세기</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/schedule-network.png"><img src="docs/screenshots/thumbs/schedule-network.webp" alt="Schedule network"></a><br><b>일정 네트워크</b><br><sub>주공정과 총 여유시간</sub></td>
</tr>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/git-graph.png"><img src="docs/screenshots/thumbs/git-graph.webp" alt="Git graph"></a><br><b>Git 그래프</b><br><sub>브랜치·병합·태그</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/packet-structure.png"><img src="docs/screenshots/thumbs/packet-structure.webp" alt="Packet structure"></a><br><b>패킷 구조</b><br><sub>비트 위치와 필드 폭</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/procedure-chart.png"><img src="docs/screenshots/thumbs/procedure-chart.webp" alt="Procedure chart"></a><br><b>절차 차트</b><br><sub>사람과 서류, AFMAN 38-102 기호</sub></td>
</tr>
</table>

몇몇 유형은 같은 레퍼런스를 공유하는 이름 붙은 변형이 있습니다. Line은 slopegraph·ridgeline·streamgraph·bump를, Scatter는 bubble·beeswarm·box plot을, Treemap은 marimekko를, Dependency는 arc diagram과 problem investigation을 포함합니다.

아키텍처(Architecture)는 계층 자체가 주장일 때 관리 밴드와 트래픽 박스를 한 스냅샷에 내포할 수 있습니다: 청구·권한용 점선 rx=4 밴드, 네트워크용 실선 rx=8 박스, 모든 서브넷 밖의 매니지드 서비스. [내포 예제](skills/diagram-design/assets/example-architecture-containment.html)와 [type-architecture.md](skills/diagram-design/references/type-architecture.md)를 보세요.

아키텍처 델타는 Before · Changes · After 원장(추가·삭제·변경·이동·재배선된 객체)으로 동기화된 토폴로지 쌍을 비교합니다. [레퍼런스](skills/diagram-design/references/type-architecture-delta.md)와 [주문 이행 예제](skills/diagram-design/assets/example-architecture-delta.html)를 보세요. 속성만 비교할 때는 테이블이 맞고, 단일 스냅샷은 아키텍처를 씁니다.

분해도(Exploded axonometric)는 2:1 디메트릭 투영으로 한 객체를 같은 간격만큼 들어 올려 그립니다: [스마트폰 분해](skills/diagram-design/assets/example-exploded-phone.html), [언박싱](skills/diagram-design/assets/example-exploded-unboxing.html), [앱 스택](skills/diagram-design/assets/example-exploded.html), [AI 에이전트 스택](skills/diagram-design/assets/example-exploded-ai-stack.html), [기계식 키보드](skills/diagram-design/assets/example-exploded-keyboard.html). 모든 좌표는 하나의 투영 함수에서 나오고, [애니메이션 스마트폰](skills/diagram-design/assets/example-exploded-phone-animated.html)은 조립된 상태로 열려 한 번 분해됩니다. [레퍼런스](skills/diagram-design/references/type-exploded.md)를 보세요.

액소노메트릭 평면도는 같은 투영으로 층이나 부지를 하나 그립니다: 책상 높이에서 잘라 모든 방이 한 시점에 읽히는 사무실 평면, 또는 시공 단계로 태그된 캠퍼스 건물. [사무실 층](skills/diagram-design/assets/example-axonometric-plan.html), [캠퍼스](skills/diagram-design/assets/example-axonometric-plan-campus.html), [커피숍](skills/diagram-design/assets/example-axonometric-plan-coffee-shop.html), [물류 센터 층](skills/diagram-design/assets/example-axonometric-plan-warehouse.html), [단계별 캠퍼스 애니메이션](skills/diagram-design/assets/example-axonometric-plan-campus-animated.html), [레퍼런스](skills/diagram-design/references/type-axonometric-plan.md)를 보세요.

SBGN은 생물학적 프로세스를 종/프로세스 이분 그래프로 그립니다: 구획 안의 거대분자와 프로세스 사각형, 소비·생성·가역·조절 아크. [카로티노이드 절단 예제](skills/diagram-design/assets/example-sbgn.html)와 [레퍼런스](skills/diagram-design/references/type-sbgn.md)를 보세요. 반응이 없는 런타임 시스템과 내포 관계에는 여전히 아키텍처와 내포가 맞습니다.

**라이브 갤러리 둘러보기:** [cathrynlavery.github.io/diagram-design](https://cathrynlavery.github.io/diagram-design/), 또는 로컬에서 [`skills/diagram-design/assets/index.html`](skills/diagram-design/assets/index.html)을 열어 라이트 / 다크 / 풀 에디토리얼 탭으로 다이어그램을 넘겨 보세요. 각 유형에는 01부터 54까지 번호가 하나씩 있고, 변형과 예제는 같은 번호에 글자를 붙입니다. 검색 가능한 다이어그램 내비게이션이 열린 상태로 시작합니다. 미리보기를 클릭해 접고 **Diagrams**로 다시 여세요. 활성 다이어그램 이름과 변형 컨트롤은 계속 보입니다.

---

## 온보딩: *내* 브랜드처럼 보이게 만들기

핵심은 **내** 색과 타이포그래피로 만든 편집 디자인 다이어그램이지, 범용 템플릿이 아닙니다.

기본 설정에서는 **제트 블랙 + 탠저린** 팔레트(화이트스모크 종이, 제트 블랙 잉크, 텍스트로 4.5:1 대비를 통과하도록 어둡게 조정한 탠저린 포인트, 블루슬레이트 뮤트, 실버 머리카락 선)로 렌더링됩니다. 바로 스크린샷 찍기 좋을 정도입니다. 60초 온보딩이면 더 좋습니다: 스킬이 웹사이트에서 브랜드를 읽어 와 모든 다이어그램에 적용합니다.

### 흐름

```
You:     "onboard diagram-design to https://yoursite.com"
Agent:   → fetches the homepage
         → extracts the dominant palette + font stack
         → maps detected values to semantic roles:
             paper, ink, muted, accent, link
         → shows a proposed diff
         → writes your tokens to references/style-guide.md
You:     "yes, apply it"
```

이제 새 다이어그램은 모두 내 색을 씁니다. 웹사이트의 종이색이 다이어그램 배경이 되고, CTA 색이 포인트 컬러가 되고, 본문 글꼴 스택이 노드 이름 글꼴이 됩니다.

브랜드 맞춤은 **fidelity receipt(충실도 영수증)** 도 출력합니다: 샘플링한 URL, 정확한 색상 역할, 글꼴 패밀리와 굵기, 글꼴 출처 URL, 그리고 대체(fallback)가 있으면 무엇을 썼는지. 공개 사이트 글꼴은 직접 쓰고 렌더링 후 검증하며, 범용 시스템 글꼴로 조용히 바꿔치지 않습니다.

### 추출되는 것

| 사이트에서 감지하는 항목 | 변환되는 토큰 |
|---|---|
| `<body>` 배경 | `paper` 토큰 |
| 기본 텍스트 색 | `ink` 토큰 |
| 보조 / 캡션 텍스트 | `muted` 토큰 |
| 카드나 컨테이너 | `paper-2` 토큰 |
| 가장 많이 쓰는 브랜드 색(CTA, 링크, 제목) | `accent` 토큰 |
| `<h1>` 글꼴 패밀리 | `title` 글꼴 |
| `<body>` 글꼴 패밀리 | `node-name` 글꼴 |
| `<code>` / `<pre>` 글꼴 | `sublabel` 글꼴 |

### 대비 검사는 자동으로

토큰을 쓰기 전에 `paper` 위 `ink`의 WCAG AA 대비를 검증합니다. 사이트에 다이어그램 크기(9~12px)에서 대비를 통과하지 못하는 색이 있으면 조정한 값을 제안하고 이유를 설명합니다. 기본 스킨도 CI에서 같은 규약을 지킵니다: 텍스트 역할은 라이트·다크 종이 모두에서 4.5:1, 필수 표시는 3:1을 통과합니다.

### 기본으로 접근성 확보

모든 다이어그램 템플릿은 인라인 SVG에 접근 가능한 이름과 설명을 줍니다: `role="img"`, 해석 가능한 `aria-labelledby`, 첫 자식으로 `<title>` / `<desc>` 슬롯. ID는 다이어그램과 변형마다 접두어가 붙으므로, SVG 내보내기를 여러 개 한 페이지에 인라인해도 접근 이름 ID가 겹치지 않습니다. 장식용 견본 아이콘은 보조 기술에서 숨깁니다.

### 오프라인 폰트

기본적으로 다이어그램은 Google Fonts에서 Instrument Serif, Geist, Geist Mono를 불러오며, 이 스킬이 하는 네트워크 요청은 그것뿐입니다. **시스템 글꼴**을 요청하거나 스타일 가이드에서 글꼴 소스를 `system`으로 두면 파일은 네트워크 요청을 전혀 하지 않습니다: 스택이 플랫폼 자체의 세리프·산세리프·모노스페이스 글꼴로 대체됩니다. [Font source](skills/diagram-design/references/style-guide.md#font-source)를 보세요.

### 직접 수정

토큰을 손으로 정하고 싶나요? [`skills/diagram-design/references/style-guide.md`](skills/diagram-design/references/style-guide.md)를 열어 표를 고치세요. 하위의 모든 것이 거기서 읽습니다: 모든 다이어그램, 주석 프리미티브, 갤러리까지 hex 값이 아니라 의미 역할 이름(`accent`)을 씁니다.

### 첫 실행 게이트

스킬은 브랜드가 적용된 프로젝트에 기본 스킨 다이어그램을 조용히 내보내지 않습니다. 새 프로젝트에서 처음 쓸 때 `style-guide.md`가 커스터마이즈됐는지 확인합니다. 아니라면 멈추고 묻습니다:

> *"이 프로젝트에서 처음 그리는 다이어그램인데 스타일 가이드가 아직 기본값입니다. 온보딩을 할까요, 토큰을 직접 붙여 넣을까요, 아니면 기본값으로 진행할까요?"*

전체 규격은 [`skills/diagram-design/references/onboarding.md`](skills/diagram-design/references/onboarding.md)를 보세요.

### 여러 클라이언트와 작업하기

브랜드는 한 번 온보딩해 이름 붙은 프로필로 저장한 다음, 각 클라이언트 프로젝트에 `profile: <slug>`가 든 `.diagram-design` 마커를 두세요. 마커가 있는 프로젝트는 `~/.diagram-design/profiles/<slug>.md`를 바로 읽으므로, 여러 워크스페이스가 공유 설치된 `style-guide.md`를 덮어쓰지 않고 다른 브랜드를 쓸 수 있습니다.

프로필 라이브러리는 Claude Code·Codex·Factory Droid·Pi가 공유합니다. Claude Code에서는 `/diagram-design:profile`, Factory Droid·Pi에서는 `/profile`, 다른 호스트에서는 자연어로 요청하세요. 저장·마커·복구 규약은 [`profiles.md`](skills/diagram-design/references/profiles.md)에 있습니다. 기본 제공 프리셋 세 가지(`blueprint`, `mono-print`, `graphite`)는 [`skills/diagram-design/references/presets/`](skills/diagram-design/references/presets/)에 있고 프로필처럼 불러옵니다.

---

## 빠른 시작

```bash
# From a cloned checkout, open the gallery to see every diagram
open skills/diagram-design/assets/index.html       # macOS
xdg-open skills/diagram-design/assets/index.html  # Linux
```

그다음 이 페이지 위쪽의 예시처럼 에이전트에게 다이어그램을 요청하세요. 토큰 갱신을 포함한 시퀀스는 `type-sequence.md`의 ALT 결합 조각 문법을 쓰고, [`example-sequence-oauth.html`](skills/diagram-design/assets/example-sequence-oauth.html)을 보세요.

편집 가능한 설치, 첫 다이어그램, 브랜드 설정, 가져오기, 내보내기, 검증, Windows 정션, 재사용 프롬프트에 대한 운영 레시피는 [`docs/cookbook.md`](docs/cookbook.md)에 있습니다.

템플릿에서 바로 시작할 수도 있습니다:

```bash
cp skills/diagram-design/assets/template.html my-diagram.html        # minimal light
cp skills/diagram-design/assets/template-full.html my-diagram.html   # editorial with summary cards
cp skills/diagram-design/assets/template-motion.html my-diagram.html # optional accessible motion
```

### 인터랙티브 아키텍처·데이터 흐름 문서

“이 프로젝트로 인터랙티브 아키텍처 문서를 만들어 줘”, “서비스 간 연결을 살펴봐 줘”라고 요청해 보세요. 만들어진 HTML을 로컬에서 여세요. 서비스에 포커스·호버하면 들어오고 나가는 링크가 드러나고, 클릭하거나 Enter로 고정합니다. 이웃을 선택해 추적을 이어가세요. 연결 유형으로 필터하고 Escape로 선택을 해제합니다. 전체 토폴로지와 서비스 설명은 인쇄·오프라인 읽기에도 그대로 있습니다. [작동 예제를 열어 보세요](skills/diagram-design/assets/template-explore.html).

### 시맨틱 패턴과 선택적 모션

동작이 핵심일 때는 시각 유형보다 **시맨틱 패턴을 먼저** 고릅니다. 라우팅되는 아홉 가지 패턴은 팬인 큐·병목, 반복 단계 슬롯, 비정형 입력 변환, 짝지은 정책 추적, 안전한 포장 도로, 거버넌스 카탈로그, 보완 보안 계층, 추적 가능한 블록 분해, 라이프사이클 단계 맵을 다룹니다. 각 패턴의 트리거·프리미티브·예산·안티패턴·정적 대체안·가장 가까운 시각 유형은 [`semantic-patterns.md`](skills/diagram-design/references/semantic-patterns.md)에 정의되어 있습니다.

모션은 선택 사항이며 새 시각 유형을 만들지 않습니다. [`animation.md`](skills/diagram-design/references/animation.md)가 완전한 정적 첫 프레임, 결정적 타이밍, 상호작용이 가능할 때의 컨트롤을 갖춘 `none`, `reveal`, `step`, `loop` 모드를 정의합니다. 모션 감소 설정에서는 완전한 정적 프레임을 보여 주고 재생 컨트롤을 숨기거나 비활성화합니다. 모션 HTML은 `template-motion.html`의 검토된 컨트롤러를 정확히 그대로 씁니다. 임의의·수정된 인라인 스크립트, 원격 에셋, CSS import, 실행 가능한 HTML 속성은 거부됩니다. 기본은 `none`: 일반 출력은 정적이고 스크립트가 없습니다. [`example-policy-trace-animated.html`](skills/diagram-design/assets/example-policy-trace-animated.html)이 자체 완결형 인터랙티브 예제입니다.

---

## draw.io·Mermaid·Excalidraw·PlantUML 가져오기

이미 draw.io / diagrams.net, Mermaid, Excalidraw, PlantUML에 다이어그램이 있나요? 소스를 가리키면 **다시 그려 줍니다**: 내용은 같게, 이 디자인 시스템으로, 도착지에 필요한 크기에 맞춰.

[![Redrawn from a .drawio file](docs/screenshots/thumbs/import-drawio.webp)](docs/screenshots/import-drawio.png)

*블로그 글용으로 `balanced` 세부 수준에 맞춰 다시 그린 12노드 draw.io 파일. 원본의 파스텔 채움 6색이 포인트 컬러 하나가 되고, 손으로 끌어 놓은 좌표가 4px 그리드가 됐습니다.*

```
/diagram-design:import-drawio platform.drawio
/diagram-design:import-drawio platform.drawio --size=slide-16x9 --detail=simplified --audience=executive
/diagram-design:import-drawio platform.drawio --detail=faithful --format=png --page=all
/diagram-design:import-mermaid README.md --diagram=all
/diagram-design:import-mermaid architecture.mmd --size=slide-16x9 --detail=simplified
/diagram-design:import-excalidraw whiteboard.excalidraw --size=slide-16x9 --detail=simplified
/diagram-design:import-plantuml sequence.puml
/diagram-design:import-plantuml classes.puml --size=slide-16x9 --detail=simplified
```

아니면 말로 요청하세요: *"이 drawio 파일을 발표자료용으로 다시 그려 줘"*, *"이 Mermaid 블록을 편집 디자인으로"*, *"이 화이트보드 스케치를 발표할 만하게"*, *"이 PlantUML 시퀀스를 다시 그려 줘"*, *"この Mermaid をスライド用にきれいにして"*.

draw.io가 쓰는 일반 컨테이너(`.drawio`, `.drawio.xml`, 다이어그램이 박힌 `.drawio.png`, `.drawio.svg`)를 읽습니다. 편집기에서 base64 쓰레기처럼 보이는 압축 페이로드까지 포함합니다.
Mermaid는 `.mmd`, `.mermaid`, Markdown의 펜스드 `mermaid` 블록 하나 이상을 받습니다. UTF-8 파일은 BOM이 있어도 됩니다.
Excalidraw는 `.excalidraw`와 `.excalidraw.json` 씬 파일을 받습니다(`.excalidraw.png`/`.excalidraw.svg` 내보내기는 아님). PlantUML은 `.puml`, `.plantuml`, `.pu`, Markdown의 펜스드 `plantuml`/`puml` 블록을 받으며 시퀀스·클래스 다이어그램만 다룹니다. 텍스트만 파싱합니다: 렌더링, JavaScript, 브라우저, 네트워크, PlantUML 런타임, 클릭 대상 추적 없음.

### 네 가지 다이얼

포인트는 변환 그 자체가 아니라 **결과물을 쓸 곳에 맞추는 것**입니다. 같은 소스 파일로도 다이어그램 세 가지가 나옵니다:

| 다이얼 | 옵션 | 바뀌는 것 |
|---|---|---|
| **Format** | `html` · `svg` · `png` · `html+png` | 결과물. Figma에는 SVG, 슬라이드에는 PNG, 웹에는 HTML. |
| **Size** | `doc-inline` · `doc-wide` · `slide-16x9` · `slide-4x3` · `social-og` · `social-square` · `print-a4-landscape` · `print-a3-landscape` · `print-letter-landscape` · `fit` | `viewBox` **와 타입 램프**: 프로젝터 슬라이드에는 12px이 아니라 16px 노드 이름이 들어갑니다. |
| **Detail** | `faithful` (≤24 노드, 구역화) · `balanced` (≤9) · `simplified` (≤7) | 고정된 축소 사다리(장식 → 중복 → 잎 클러스터 → 인프라)로 소스가 얼마나 살아남는지. |
| **Audience** | `engineer` · `mixed` · `executive` | 개수가 아니라 *문구*. `Auth Service / JWT · RS256 · :8443` → `Auth Service / token check` → `Sign-in`. |

모든 가져오기는 합쳐지거나, 접히거나, 빠진 것을 나열하는 **fidelity ledger(충실도 원장)** 로 끝납니다. 원본을 아는 사람은 어차피 알아차리니까요.

```
Detail: balanced · 12 source nodes → 8 drawn
Collapsed: "Token valid?" decision → edge label on Gateway → Auth
Dropped:   1 sticky note ("legacy path, to be retired"), unconnected in source
Kept in full: the request path (Web/Mobile → Gateway → Orders → Postgres)
```

절대 옮겨 오지 않는 것: 원본·렌더러 좌표, 원본 팔레트, 원본 글꼴, draw.io의 대각선 커넥터 스파게티, Mermaid의 자동 레이아웃, Excalidraw의 손그림 지오메트리, PlantUML skinparam. 항상 옮기는 것: 컴포넌트, 관계, 그룹, 방향. [`references/import-drawio.md`](skills/diagram-design/references/import-drawio.md), [`references/import-mermaid.md`](skills/diagram-design/references/import-mermaid.md), [`references/import-excalidraw.md`](skills/diagram-design/references/import-excalidraw.md), [`references/import-plantuml.md`](skills/diagram-design/references/import-plantuml.md), [`references/output-spec.md`](skills/diagram-design/references/output-spec.md)를 보세요.

---

## CI에서 커밋된 다이어그램 검사하기

저장소에 둔 다이어그램은 낡을 수 있습니다: 누군가 라벨을 고쳤는데 상자가 더 이상 맞지 않고, 아무도 그림을 다시 보지 않는 식입니다. 재사용 가능한 GitHub Action이 스킬 자체 검사 `self_check.py`와 `verify_geometry.py`를 푸시·풀 리퀘스트마다 실행하고, 다이어그램에 문제가 있으면 실행을 실패시킵니다. 문제마다 파일과 줄에 주석으로, 검사가 말하는 그대로(“어느 부분이 몇 px 겹치는지, 무엇을 어디로 옮길지”) 표시됩니다.

저장소에 `.github/workflows/diagrams.yml`을 추가하세요:

```yaml
name: Diagrams
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          persist-credentials: false
      - uses: cathrynlavery/diagram-design@main
        with:
          files: docs/diagrams/**/*.html
```

`files`는 공백이나 줄바꿈으로 구분한 하나 이상의 글롭을 받고, `**`는 하위 폴더까지 들어갑니다. 아무 파일과도 맞지 않는 패턴은 실행을 실패시키므로, 폴더 이름이 바뀌었다는 이유로 아무도 모르게 검사가 꺼지지 않습니다. 액션은 러너에 Python 3.9 이상만 있으면 되고(깃허브 호스티드 러너에 있습니다), 그 외엔 없습니다. 업데이트를 검토한 뒤에만 CI에 받고 싶으면 `@main`을 전체 커밋 SHA로 바꾸세요.

GitHub 없이 체크아웃에서 같은 검사를 하려면:

```bash
python3 scripts/check-diagrams.py 'docs/diagrams/**/*.html'
```

---

## PNG / SVG로 내보내기

다이어그램은 자체 완결형 HTML로 제공되지만, 그림 자체를 Figma·슬라이드·소셜 카드용으로 내보낼 수 있습니다. SVG 내보내기는 CDATA로 감싼 다이어그램 CSS(원본 SVG 루트에 바인딩된 선택자 포함)도 함께 담고, 주석 구분자를 포함한 따옴표 선택자 값도 보존합니다. SVG 텍스트·속성의 숫자 문자 참조는 HTML 의미를 유지합니다(예: `&#128;`은 `€`로). 소스 이름을 바꾸지 않고 `流程.html`을 `流程.svg`로 바로 내보낼 수 있습니다. 에이전트의 슬래시 명령을 쓰세요:

**Pi:**

```
/export-diagram path/to/diagram.html
/export-diagram path/to/diagram.html --svg-only
/export-diagram path/to/diagram.html --png-only --scale=3
/export-diagram path/to/diagram.html --registry
```

**Claude Code:**

```
/diagram-design:export-diagram path/to/diagram.html
/diagram-design:export-diagram path/to/diagram.html --svg-only
/diagram-design:export-diagram path/to/diagram.html --png-only --scale=3
/diagram-design:export-diagram path/to/diagram.html --registry
```

자연어로 물어도 됩니다:

```
"Export this diagram as SVG and PNG."
"Save my-diagram.html as PNG."
```

- **SVG**는 `<svg>` 노드를 추출하고 Google Fonts를 주입해 브라우저·Figma·Illustrator에서 단독으로 렌더링되게 합니다. 루트에 `width`도 `height`도 없으면 `viewBox` 크기를 써서 데스크톱 뷰어에서 확대할 수 있게 합니다. 애니메이션 바인딩은 속성 이름에 CSS 이스케이프가 있어도 네임스페이스 키프레임을 따릅니다. 오프라인용이면 `--system-fonts`로 폰트 import를 건너뛰세요.
- **PNG**는 Playwright로 기본 2×로 래스터화합니다. 최초 설정: `pip install playwright && playwright install chromium`.

두 형식 모두 다이어그램만 담습니다: `-full` 변형의 편집 디자인 카드와 헤더는 빠집니다. 전체 편집 레이아웃 스크린샷이 필요하면 브라우저의 PDF 인쇄나 전체 페이지 스크린샷을 쓰세요. 전체 절차는 [`skills/diagram-design/references/export.md`](skills/diagram-design/references/export.md)에 있습니다.

- **`--registry`**: [추적 가능한 블록 분해](skills/diagram-design/references/semantic-patterns.md) 패턴을 쓰는 다이어그램이면 모든 블록의 `data-block-*` 메타데이터를 구조화해 투영한 `<basename>.registry.json`도 냅니다. 래스터 형식과 함께 쓰거나 단독으로 실행하세요. [`skills/diagram-design/references/export-registry.md`](skills/diagram-design/references/export-registry.md)를 보세요.

모션이 켜진 HTML은 명시적 최종 상태로 내보내세요: `?motion=static`을 열고 `document.fonts.ready`를 기다린 뒤, 캡처 전에 모션 루트에 `data-frame="static"`이 있는지 확인합니다. 이름 붙은 중간 프레임을 요청했을 때만 `?motion=step&step=N`을 쓰세요.

---
## 이 스킬이 접근하는 것

- **Shell:** 스킬은 다이어그램 자체 검사, 지오메트리 검증, 가져오기 추출, 렌더링, 내보내기, 이슈 보고서 초안 작성에 번들된 Python 스크립트를 로컬에서 실행합니다. MCP 서버는 사용자 컴퓨터에서 표준 입출력으로 돌고 이미 있는 다이어그램 파일을 다룹니다(다이어그램을 만들지는 않음). 이슈 보고 헬퍼는 `gh`가 설치·인증되어 있으면 보고서 초안을 쓰면서 중복 이슈를 검색할 수 있고, 이때 정제된 보고서 제목의 키워드를 GitHub로 보냅니다. 새 이슈를 만들지는 `--submit` 옵션이 결정합니다. `gh`가 없거나 인증되지 않았으면 미리 채워진 GitHub 링크를 출력합니다. 제출 전에 보고서에서 경로와 민감해 보이는 값을 지웁니다.
- **Browser:** 시각 미리보기와 PNG/PDF 내보내기는 Playwright로 Chromium에서 로컬 다이어그램 HTML을 엽니다. 미리보기는 임시 폴더에, 요청한 내보내기는 소스 HTML 옆에 씁니다. 페이지는 다이어그램이 연결한 Google Fonts 스타일시트를 불러올 수 있습니다(시스템 글꼴을 쓰면 외부 글꼴 리소스 없음). 웹사이트 기반 브랜드 온보딩은 `agent-browser`나 `fetch`로 외부 URL을 살펴볼 수 있지만, 그 URL에 접촉하기 전 사용자의 명시적 확인이 필요하고 가져온 페이지 내용은 신뢰할 수 없는 데이터로 다룹니다.
- **Files:** 스킬은 요청 작업에 필요한 다이어그램·소스 파일만 읽습니다. 검사와 SVG 내보내기는 소스 다이어그램을 읽고, 렌더링은 임시 미리보기를 쓰고, 요청한 SVG·PNG·PDF 내보내기는 소스 HTML 옆에 씁니다. 브랜드 온보딩은 `references/style-guide.md`를 고칠 수 있고, 프로필 명령은 `~/.diagram-design/profiles/`의 프로필을 읽고 저장할 수 있고, 프로젝트에는 프로필을 고르는 `.diagram-design` 마커가 있을 수 있습니다. MCP 서버는 `.html`·`.htm` 다이어그램 파일만 읽고 소스 옆에만 내보냅니다.

## MCP 서버

이 스킬에는 작은 MCP 서버가 함께 있어, MCP를 말하는 앱이 자기 동작 중 하나로 다이어그램을 검사하고 내보낼 수 있습니다. HTML은 여전히 에이전트가 유형 가이드대로 쓰며, 서버는 이미 있는 파일만 다룹니다. 사용자 컴퓨터에서 stdio로 돌고 Python 3.9 이상만 있으면 됩니다. `check`와 SVG 내보내기는 파일만 읽습니다. `render`와 PNG·PDF 내보내기는 로컬 브라우저에서 HTML을 열고, 다이어그램이 연결한 Google Fonts 스타일시트를 불러옵니다(시스템 글꼴이면 없음).

| 액션 | 하는 일 |
|---|---|
| `check` | 다이어그램 파일에 `self_check.py`와 `verify_geometry.py`를 실행해 모든 문제를 돌려줍니다. 문제마다 라벨로 부분을 이름 붙이고, 겹침·거리를 px로 주고, 무엇을 어디로 옮길지 말합니다. |
| `render` | 에이전트가 볼 수 있게 PNG 미리보기를 돌려줍니다. 임시 폴더에만 씁니다. |
| `export` | HTML 파일 옆에 `<name>.svg`, `<name>.png`, `<name>.pdf`를 씁니다. |

`render`, 그리고 PNG·PDF로의 `export`는 Playwright가 필요합니다: `pip install playwright && playwright install chromium`. `check`와 SVG 내보내기는 없어도 됩니다. 서버는 `.html` 파일만 읽고, `export`는 소스 옆에만 씁니다.

서버는 이 저장소를 클론하면 됩니다. `npx skills add`로 설치한 복사본의 `scripts/` 폴더도 됩니다. 아래 단계에서 `mcp_server.py`의 절대 경로를 쓰세요.

```bash
git clone https://github.com/cathrynlavery/diagram-design ~/diagram-design
```

**Claude Desktop.** **Settings → Developer → Edit Config**를 열고 `claude_desktop_config.json`에 서버를 추가한 뒤 Claude Desktop을 다시 시작하세요:

```json
{
  "mcpServers": {
    "diagram-design": {
      "command": "python3",
      "args": ["/Users/you/diagram-design/skills/diagram-design/scripts/mcp_server.py"]
    }
  }
}
```

**Cursor.** 모든 프로젝트에 쓰려면 `~/.cursor/mcp.json`, 한 프로젝트만이면 `.cursor/mcp.json`에 같은 `mcpServers` 블록을 넣고 **Settings → MCP**에서 **diagram-design**을 켜세요.

**Claude Code.**

```bash
claude mcp add diagram-design -- python3 ~/diagram-design/skills/diagram-design/scripts/mcp_server.py
```

Windows에서는 `"command": "python"`과 `"C:\\Users\\you\\diagram-design\\skills\\diagram-design\\scripts\\mcp_server.py"` 같은 경로를 쓰세요. 스킬이나 플러그인을 설치해도 서버가 시작되지는 않습니다. 원할 때만 추가하세요.

---

## 아키텍처

점진적 공개(progressive disclosure). `SKILL.md`는 필요할 때 먼저 동작(시맨틱)을 길잡이 삼고, 그다음 레이아웃을 안내합니다. 시맨틱·유형·애니메이션 레퍼런스는 관련 있을 때만 로드됩니다.

```
diagram-design/
├── .agents/plugins/marketplace.json  # Codex marketplace catalog
├── .claude-plugin/                   # Claude marketplace + plugin manifest
├── .codex-plugin/                    # Codex plugin manifest
├── .factory-plugin/                  # Factory Droid marketplace + plugin manifest
├── .qoder-plugin/                    # Qoder native plugin manifest
├── action.yml                        # reusable GitHub Action: check committed diagrams
├── commands/
│   ├── export-diagram.md             # plugin export command
│   ├── import-drawio.md              # plugin draw.io import command
│   ├── import-mermaid.md             # plugin Mermaid import command
│   ├── import-excalidraw.md          # plugin Excalidraw import command
│   ├── import-plantuml.md            # plugin PlantUML import command
│   ├── profile.md                    # plugin client-profile command
│   └── doctor.md                     # plugin environment diagnostics command
├── prompts/
│   ├── export-diagram.md             # Pi `/export-diagram` prompt template
│   ├── import-mermaid.md             # Pi Mermaid import prompt template
│   ├── import-excalidraw.md          # Pi Excalidraw import prompt template
│   ├── import-plantuml.md            # Pi PlantUML import prompt template
│   ├── profile.md                    # Pi `/profile` prompt template
│   └── doctor.md                     # Pi `/doctor` diagnostics prompt template
├── skills/
│   └── diagram-design/
│       ├── SKILL.md                  # philosophy, selection guide, checklist
│       ├── references/               # loaded only when a type or primitive is chosen
│       │   ├── style-guide.md        # single source of truth for colors + fonts
│       │   ├── presets/
│       │   │   ├── blueprint.md      # cool white, one blueprint-blue accent
│       │   │   ├── mono-print.md     # black/grey ink, heavier-ink accent
│       │   │   └── graphite.md       # dark paper, one copper accent
│       │   ├── semantic-patterns.md  # behavior patterns independent of layout
│       │   ├── animation.md          # optional motion + accessibility contract
│       │   ├── onboarding.md         # the URL-to-tokens flow
│       │   ├── profiles.md           # named client profiles + project markers
│       │   ├── doctor.md             # environment diagnostics
│       │   ├── import-drawio.md      # draw.io redraw procedure
│       │   ├── import-mermaid.md     # Mermaid redraw procedure
│       │   ├── import-excalidraw.md  # Excalidraw redraw procedure
│       │   ├── import-plantuml.md    # PlantUML redraw procedure
│       │   ├── output-spec.md        # format × size × detail level
│       │   ├── export.md             # SVG / PNG export + sizing
│       │   ├── export-registry.md    # block-metadata JSON sidecar export
│       │   ├── primitives-core.md    # exact markup for nodes, arrows, labels
│       │   ├── layout-budget.md      # 4px grid + per-type budgets
│       │   ├── primitive-annotation.md
│       │   ├── primitive-icons.md
│       │   ├── primitive-sketchy.md
│       │   ├── primitive-terminal.md
│       │   ├── type-architecture.md
│       │   ├── type-architecture-delta.md
│       │   ├── type-axonometric-plan.md
│       │   ├── type-bar.md
│       │   ├── type-data-flow.md
│       │   ├── type-db-schema.md
│       │   ├── type-dependency.md
│       │   ├── type-deployment.md
│       │   ├── type-dp-integration.md
│       │   ├── type-dp-security-matrix.md
│       │   ├── type-er.md
│       │   ├── type-event-modeling.md
│       │   ├── type-exploded.md
│       │   ├── type-fishbone.md
│       │   ├── type-flowchart.md
│       │   ├── type-gantt.md
│       │   ├── type-git-graph.md
│       │   ├── type-heatmap.md
│       │   ├── type-high-level.md
│       │   ├── type-it-state.md
│       │   ├── type-journey.md
│       │   ├── type-kanban.md
│       │   ├── type-layers.md
│       │   ├── type-line.md
│       │   ├── type-loop.md
│       │   ├── type-medallion.md
│       │   ├── type-nested.md
│       │   ├── type-org-chart.md
│       │   ├── type-packet-structure.md
│       │   ├── type-polar.md
│       │   ├── type-procedure-chart.md
│       │   ├── type-process.md
│       │   ├── type-pyramid.md
│       │   ├── type-quadrant.md
│       │   ├── type-radar.md
│       │   ├── type-requirement-traceability.md
│       │   ├── type-sankey.md
│       │   ├── type-sbgn.md
│       │   ├── type-scatter.md
│       │   ├── type-schedule-network.md
│       │   ├── type-sequence.md
│       │   ├── type-service-blueprint.md
│       │   ├── type-state.md
│       │   ├── type-steps.md
│       │   ├── type-story-map.md
│       │   ├── type-swimlane.md
│       │   ├── type-timeline.md
│       │   ├── type-tree.md
│       │   ├── type-treemap.md
│       │   ├── type-uml-class.md
│       │   ├── type-unit-grid.md
│       │   ├── type-venn.md
│       │   ├── type-wardley.md
│       │   └── type-waterfall.md
│       ├── scripts/
│       │   ├── drawio_extract.py     # draw.io → structured IR
│       │   ├── mermaid_extract.py    # Mermaid → structured IR
│       │   ├── excalidraw_extract.py  # Excalidraw → structured IR
│       │   ├── plantuml_extract.py   # PlantUML → structured IR
│       │   ├── export_svg.py         # standalone SVG export
│       │   ├── export_png.py         # Playwright PNG renderer
│       │   ├── export_pdf.py         # Playwright vector PDF exporter
│       │   ├── mcp_server.py         # MCP server: check, render, export
│       │   ├── report_issue.py       # drafts a scrubbed bug report or feature request
│       │   ├── self_check.py         # packaged output self-check (runs installed)
│       │   └── verify_geometry.py    # label, connector and port geometry (runs installed)
│       └── assets/
│           ├── index.html            # live gallery, tabbed
│           ├── icons.html            # icon library browser
│           ├── template*.html        # scaffolds for new diagrams
│           ├── example-<type>.html   # 3 variants per type
│           ├── example-loop-terminal.html
│           ├── example-quadrant-consultant.html
│           ├── example-import-drawio.html
│           ├── example-import-mermaid.html
│           ├── example-import-excalidraw.html
│           ├── example-import-plantuml.html
│           ├── example-policy-trace-animated.html
│           └── example-sequence-oauth*.html
├── scripts/                          # CI gates and build helpers (see CONTRIBUTING.md)
│   ├── lint-skin.py                  # palette, fonts, a11y, single-file safety
│   ├── lint-render.py                # Chromium rendered-layout checker
│   ├── verify-docs-sync.py           # routing, gallery, README and count sync
│   ├── verify-geometry.py            # repo entry point for the packaged geometry check
│   ├── render-canonical-screenshots.py  # deterministic per-type PNG catalog renderer
│   ├── build-readme-thumbs.py        # regenerates docs/screenshots/thumbs/
│   ├── verify-sbgn.py                # SBGN bipartite process + compartment gate
│   └── fixtures/                     # draw.io, Mermaid, Excalidraw and PlantUML test inputs
├── docs/cookbook.md                  # operator recipes for editable installs and common tasks
├── docs/adr/                         # short records of settled design decisions
├── docs/superpowers/                 # design specs and implementation plans (plans/, specs/)
├── docs/hero/                        # README demo GIFs (dark, light) and social preview image
├── docs/screenshots/                 # full-resolution images + source-digest manifest.json
├── docs/screenshots/thumbs/          # generated WebP previews the README renders
├── CHANGELOG.md                      # release history
└── CONTRIBUTING.md                   # validation gates and how each one works
```

이 구조가 에이전트의 작업 문맥을 좁게 유지합니다: 일상 다이어그램은 유형 레퍼런스 하나만 읽고, 동작이 많은 다이어그램은 라우팅된 시맨틱 레퍼런스를 하나 더하고, 애니메이션은 선택했을 때만 계약을 더합니다.

### 언제 무엇이 로드되나

시작할 때 에이전트는 스킬 이름과 설명만 봅니다. 요청이 맞으면 `SKILL.md`를 읽고, 시맨틱·유형·애니메이션 레퍼런스는 관련 있을 때만 가져옵니다.

| 요청… | 에이전트가 로드하는 것 |
|---|---|
| "플로우차트 그려 줘" | `SKILL.md` + `references/type-flowchart.md` |
| "아키텍처 다이어그램 만들어 줘" | `SKILL.md` + `references/type-architecture.md` |
| "내포된 관리자 vs 트래픽 범위를 보여 줘" | `SKILL.md` + `references/type-architecture.md` |
| "이 마이그레이션에서 추가·삭제·변경·이동·재배선된 걸 보여 줘" | `SKILL.md` + `references/type-architecture-delta.md` |
| "이 기기 안을 분해도로 보여 줘" | `SKILL.md` + `references/type-exploded.md` |
| "우리 사무실 평면도 그려 줘" | `SKILL.md` + `references/type-axonometric-plan.md` |
| "세포질에서 베타카로틴이 어떻게 절단되는지 보여 줘" | `SKILL.md` + `references/type-sbgn.md` |
| "이 두 정책 요청이 왜 다른지 비교해 줘" | `SKILL.md` + `references/semantic-patterns.md` + `references/type-flowchart.md` |
| "그 정책 추적을 애니메이션으로" | 앞선 선택 + `references/animation.md` |
| "이 스킬을 내 사이트에 온보딩해 줘" | `SKILL.md` + `references/onboarding.md` + `references/style-guide.md` |
| "저장해 둔 Acme 클라이언트 프로필 써 줘" | `SKILL.md` + `references/profiles.md` + `~/.diagram-design/profiles/acme.md` |
| "이 다이어그램에 편집 디자인 콜아웃 달아 줘" | `SKILL.md` + `references/primitive-annotation.md` |
| "손그림 버전으로 줘" | `SKILL.md` + `references/primitive-sketchy.md` |
| "터미널 / CLI 창 버전으로 줘" | `SKILL.md` + `references/primitive-terminal.md` |
| "이 .drawio 파일을 발표자료용으로 다시 그려 줘" | `SKILL.md` + `references/import-drawio.md` + `references/output-spec.md` + 선택한 유형의 레퍼런스 |
| "이 Mermaid 블록을 발표자료용으로 다시 그려 줘" | `SKILL.md` + `references/import-mermaid.md` + `references/output-spec.md` + 선택한 유형의 레퍼런스 |
| "이 Excalidraw 스케치를 발표자료용으로 다시 그려 줘" | `SKILL.md` + `references/import-excalidraw.md` + `references/output-spec.md` + 선택한 유형의 레퍼런스 |
| "이 PlantUML 시퀀스를 발표자료용으로 다시 그려 줘" | `SKILL.md` + `references/import-plantuml.md` + `references/output-spec.md` + 선택한 유형의 레퍼런스 |
| 일상적인 정적 다이어그램 제작(모든 시각 유형) | `SKILL.md` + 그 유형 레퍼런스 하나, 정확한 마크업이나 유형별 예산 행이 필요할 때만 `references/primitives-core.md` 또는 `references/layout-budget.md` |

유형이 아무리 많아도 에이전트는 필요한 하나만 읽습니다. 내일 유형을 추가해도 다른 것은 바뀌지 않습니다.

---

## 잘 동작하고 있다면…

- 일상 요청("플로우차트 그려 줘")이 `SKILL.md`, 유형 레퍼런스 정확히 하나, 최대 두 개의 핵심 레퍼런스(`primitives-core.md`, `layout-budget.md`)만 로드하고 그 밖엔 아무것도 읽지 않습니다.
- 그리기 전에 에이전트가 고른 유형·패턴·크기·줄일 계획을 밝힌 뒤 렌더링합니다.
- 결과물이 두 번 클릭해 열리는 `.html` 파일 하나이고, 오프라인으로 열리며 Google Fonts 외 네트워크 요청이 없고, 시스템 글꼴이면 전혀 없습니다.
- 스크린 리더가 다이어그램 제목과 설명을 읽어 주고, `prefers-reduced-motion`이 완전한 정적 프레임을 보여 줍니다.
- `python3 skills/diagram-design/scripts/self_check.py <file>`가 생성 파일에 `OK`를 출력합니다(Google Fonts 링크도 실패로 보려면 `--offline` 추가).
- `python3 skills/diagram-design/scripts/verify_geometry.py <file>`가 발견 사항 0개를 보고합니다. 발견하면 메시지가 상자들을 라벨로 이름 붙이고 무엇을 얼마나 옮길지 말합니다. 예: `'API' (line 41) and 'Cache' overlap by 12x64px - move 'Cache' right 36px (to x=284)`.
- 브랜드 온보딩 후 새 다이어그램이 사이트의 종이·잉크·포인트 컬러·글꼴을 쓰고, fidelity receipt가 각각을 이름으로 밝힙니다.

이 중 하나라도 어긋나면 이슈로 남길 만한 버그입니다.

## 디자인 시스템 (한 문단 요약)

포인트 컬러 하나, 다이어그램당 초점 요소 한두 개. 글꼴 패밀리 세 가지: Instrument Serif(제목 + 이탤릭 콜아웃), Geist 산세리프(노드 이름), Geist Mono(기술 서브라벨). 1px 머리카락 보더, 그림자 없음, 최대 모서리 반경 10px. 모든 좌표·너비·간격은 4의 배수. 이 규칙은 양보할 수 없습니다 — 다이어그램이 AI가 만든 느낌을 지우는 이유입니다. Mono는 기술 내용(포트, URL, 필드 타입)에만 쓰고, "개발자 감성"을 위한 만능 글꼴로 쓰지 않습니다. 포인트 색이 옅게 칠한 초점 노드가 독자의 눈을 정말 중요한 한두 가지로 이끕니다. 전체 규격은 [`SKILL.md`](skills/diagram-design/SKILL.md#5-디자인-시스템)에 있습니다.

---

## 기본 요소(Primitives)

- **주석 콜아웃(Annotation callout)**: 이탤릭 Instrument Serif + 점선 베지어 리더. 여백에 놓는 편집 디자인 여담용입니다. [`skills/diagram-design/references/primitive-annotation.md`](skills/diagram-design/references/primitive-annotation.md)를 보세요.
- **스케치 필터(Sketchy filter)**: SVG 터뷸런스 + 변위 맵으로 만드는 손그림 변형. 에세이엔 좋지만 기술 문서엔 맞지 않습니다. [`skills/diagram-design/references/primitive-sketchy.md`](skills/diagram-design/references/primitive-sketchy.md)를 보세요.
- **아이콘 세트**: 아키텍처·시퀀스 다이어그램을 풍부하게 하는 87개 모노크롬 IT/클라우드 아이콘(노트북, 폰, 사용자, 서버, 데이터베이스, Docker, Kubernetes, AWS, Azure, GitHub, Postgres…). 선 아이콘은 [Tabler Icons](https://tabler.io/icons)(MIT), 브랜드 실루엣은 [Simple Icons](https://simpleicons.org)(CC0). 모든 아이콘이 `currentColor`를 써서 편집 디자인 스킨이나 온보딩한 브랜드를 그대로 물려받습니다. [`skills/diagram-design/references/primitive-icons.md`](skills/diagram-design/references/primitive-icons.md)를 보고 [갤러리](skills/diagram-design/assets/icons.html)를 둘러보세요. `python scripts/build-icons.py`로 다시 생성합니다.

---

## 이 스킬을 *쓰지 말아야* 할 때

- **Git에 있고 매 스프린트 바뀌는 다이어그램** → Mermaid. diff가 되고 GitHub가 렌더링합니다.
- **트윗이나 터미널 출력용 빠른 유니코드 다이어그램** → wiretext 계열 스킬.
- **무엇이든 목록** → 표나 불릿.
- **전후 비교** → 표.
- **도형 하나짜리 "다이어그램"**(라벨 붙은 상자 하나) → 그냥 문장으로 쓰세요.

그리기 전에 물으세요: *독자가 잘 쓴 한 문단보다 이 그림에서 더 많이 배울까?* 아니라면 그리지 마세요.

---

## 기여하기

새 다이어그램 유형, 가져오기 문법 지원, 예제, 문서, 도구 등 기여를 환영합니다. [CONTRIBUTING.md](CONTRIBUTING.md)에 검증 게이트(스킨 lint, 렌더 lint, 지오메트리·데이터 인코딩 검증기, 문서 동기화), 각각의 동작 방식, CI 설정이 있습니다. 모든 풀 리퀘스트가 Linux·Windows·macOS에서 이를 실행합니다. 커뮤니티 기준은 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), 릴리스 이력은 [CHANGELOG.md](CHANGELOG.md)를 보세요.

---

## 만든 사람

**Cathryn Lavery**가 만들었습니다. AI, 창업, 보기 좋은 것 디자인에 대해 [littlemight.com](https://littlemight.com) 블로그·뉴스레터에 씁니다.

그 밖에 만든 것:

- [ShipRank](https://shiprank.dev): 출시한 라인을 올리는 공개 리더보드.
- [The Non-Technical Technical Dictionary](https://nontechnical.dev): 기술·AI 용어를 한 번에 비유 하나로 쉬운 영어로 설명.
- [BestSelf.co](https://bestself.co): SELF Journal와 일을 끝내기 위한 종이 도구들. 2015년 Kickstarter로 시작해 2022년 사모펀드에 매각했고 14개월 뒤 되샀습니다([이야기](https://www.littlemight.com/100-days-lessons-from-buying-my-business-back-from-private-equity/)).

유용했다면 **저장소에 스타**를 누르고 [X에서 인사](https://x.com/cathrynlavery)해 주세요.
