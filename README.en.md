![AI Skills for Everyone](author/wildmental-bjpark.png)

# profile-sum
> Skill for Cursor, Claude, Codex agents

**Language / 언어:** [한국어](README.md) · [English](README.en.md)

**A Skill that extracts a long, raw resume into a consistently formatted "Leadership Card" summary profile page aligned to a specific direction. Supports Cursor, Claude Code, and Codex.**

When you carry a long resume mixing many kinds of content and want to "summarize just one page for this particular role/perspective this time," it's tedious to re-establish the format, choose the emphasis points, and polish the numbers every single time. Give this skill just the **raw resume + summary direction**, and it produces a summary profile page that is **aligned to the direction (Alignment)**, **proven with numbers (Evidence)**, and **faithful to the original (Fidelity)**, following a fixed card format.

---

## What this skill solves

### 1. State the "direction" once and the card aligns to it

The same career history is emphasized differently when viewed as a "Global Biz-Dev Strategist" versus a "move to backend engineer." Once you specify the direction, the Role Line, Positioning, career selection, and keywords all point that way. Irrelevant history is boldly compressed or omitted.

### 2. Force achievements into 'numbers'

It rejects vague adjectives like `performed various projects` and reduces them to **numbers, proper nouns, and timeframes**.

```
아쉬운 예: "마케팅 캠페인 기획 및 운영"
좋은 예:   "신규 캠페인 기획 총괄, 전년 대비 방문자 30% 증가 달성"
```

### 3. Never invent facts not in the original (No Fabrication)

It does not fabricate affiliations, titles, numbers, philosophy quotes, or image paths. When the basis is unclear, it asks the user or omits. This skill only **restructures, rearranges, and emphasizes** the resume.

### 4. It never guesses the photo or the direction — it **asks with multiple choice**

No more producing a card on a hunch and then reworking it. At invocation it picks only the questions it actually needs and asks them **in one batch** as numbered options.

```
Q1. 프로필 사진을 카드에 넣을까요?          ← asked when no photo info is given (no answer → placeholder)
  1) 넣습니다 — 경로/URL을 알려주세요       (include it — give a path/URL)
  2) 자리만 비워 둡니다 (기본값)            (leave a placeholder — default)
  3) 넣지 않습니다                          (omit the photo area)

Q2. 어떤 방향으로 정렬할까요?               ← only when the direction is insufficient (no answer → no card)
  1) [candidate A derived from the resume] — evidence: …
  2) [candidate B derived from the resume] — evidence: …
  3) [candidate C derived from the resume] — evidence: …
  4) 직접 입력                              (enter your own)
```

Q2's options are not a fixed list — they are **extracted from your source resume with evidence, every time**. Questions already answered in your prompt are skipped, so if you supply both the direction and the photo, the card comes back with no questions at all.

### 5. Output is always the same card format + one copy-ready block

Every output separates four areas — 의도 재진술 (restated intent) / 요약 이력 카드 (summary profile card) / Self-Check / 생략·보완 노트 (omission & supplement note) — with three `---` horizontal rules, and the card body sits inside a single HTML code block so you can copy it as is.

The card's skeleton is built from **semantic HTML tags** — `<h1>`, `<h2>`, `<ul>`, `<blockquote>` and friends. That way it renders with the same structure wherever you paste it (GitHub, Notion, Confluence, Word/Google Docs, email editors). Want it styled? Ask, and the skill applies it via `style` attributes or wrapper tags.

---

## Standard Card Template

```html
[profile photo slot — one of the 3 Photo Mode forms below]

<h1>[이름] · [직함]</h1>
<p><strong>[Role Line — 직무를 압축한 짧은 명칭]</strong></p>

<p>[Positioning — 핵심 전문성 / 연차·정체성 / 전략적 강점 한 줄]</p>

<h2>주요 경력</h2>
<ul>
  <li><strong>현) [조직 — 역할]</strong><br />
      [방향성에 맞춘 핵심 성과·범위 — 수치 포함]</li>
  <li><strong>전) [조직 — 역할]</strong><br />
      [핵심 성과·범위 — 수치 포함]</li>
</ul>

<h2>전문 분야 및 핵심 역량</h2>
<ul>
  <li>[역량 1]</li>
  <li>[역량 2]</li>
</ul>

<h2>주요 성과</h2>
<ul>
  <li>[수치 기반 대표 성과 1]</li>
  <li>[수치 기반 대표 성과 2]</li>
</ul>

<blockquote>"[1인칭 직업 철학 / 비전 — 사용자 제공 또는 확인된 문장]"</blockquote>
```

| Section | Rule |
|------|------|
| Profile photo slot | Card's first line. One of 3 Photo Modes (table below) — never invent a path |
| Header / Role Line / Positioning | `<h1>` name & title + `<p><strong>` compressed role label + `<p>` one-line headline that reveals the direction |
| 주요 경력 (Key Experience) | `<h2>` + `<ul>`. Reverse order (newest→oldest), `현)`/`전)` (current/former) markers, two lines inside one `<li>` split by `<br />`, 4–7 by default |
| 전문 분야 및 핵심 역량 (Areas of Expertise & Core Competencies) | `<h2>` + `<ul>`. 3–6 by default, hard skills first (adjust labels to fit the domain) |
| 주요 성과 (Key Achievements) | `<h2>` + `<ul>`. 2–4 representative number-based achievements |
| Philosophy quote | Optional. A single `<blockquote>`. Only user-provided/confirmed sentences, no fabrication |

**HTML markup rules — the minimum that keeps the structure intact wherever you paste it**

| Item | Rule |
|------|------|
| Skeleton tags | `<img>` · `<h1>` · `<h2>` · `<p>` · `<strong>` · `<em>` · `<ul>` · `<li>` · `<br />` · `<blockquote>` · `<a href>` — the card frame is built from these |
| Never emitted | `<script>` · `on*` handlers (stripped by most host documents and blocked for security anyway) |
| Mixing markdown | Not allowed — `#`, `- `, `**…**`, `> ` never appear inside the card |
| Blank lines | One between blocks. **Never inside `<ul>`…`</ul>`** (keeps markdown renderers from cutting the HTML block) |
| Special characters | Escape `&` `<` `>` in body text as `&amp;` `&lt;` `&gt;` |

**Styling is not blocked.** Ask for colors, borders, spacing, or a circular photo and the skill applies them via `style` attributes or wrapper tags — it just tells you that GitHub strips `style` if that's where the card is headed. With no styling request, the default output is skeleton tags only. And if your environment accepts plain markdown only, the skill converts the card to markdown with the identical section structure — **but only when you ask for it**.

**Photo Mode — the 3 forms that can occupy the card's first line**

| Mode | Inserted form |
|------|-----------|
| `provided` | `<img src="[your path/URL]" width="120" alt="[이름] 프로필 사진" />` |
| `placeholder` (default) | `<blockquote>🖼️ <strong>[프로필 사진 자리]</strong> — 1:1 비율(400×400px 이상) 이미지 경로를 이 줄에 넣으세요.</blockquote>` |
| `none` | Nothing inserted — `<h1>` is the first line |

A missing photo never blocks output. The default is **not omission but keeping the area with a placeholder**; the area disappears entirely only when you pick `none`. If you say to include a photo but give no path, it downgrades to `placeholder` rather than inventing one. `width="120"` is an HTML attribute rather than inline `style`, so it survives GitHub's sanitizer.

---

## Three Pillars (mandatory pass criteria)

```
Alignment   — Role Line·경력·역량이 지정한 방향성에 정렬되는가?
Evidence    — 모든 성과가 수치·고유명사·기간으로 뒷받침되는가?
Fidelity    — 원본 근거 없는 사실(소속·직함·수치·인용구·이미지 경로) 추가가 없는가?
```

Only cards that pass all three pillars are delivered to the user.

---

## Quick Start

### Prerequisites

- Cursor, Claude Code, or Codex
- The **raw resume content** to summarize (required)
- The **summary direction** (which role/perspective/industry to organize it for) — if missing or vague, the skill offers source-derived candidates as multiple choice
- A **profile photo path/URL** (optional) — without one it keeps the area as a placeholder

### Installing the skill

Install the skill in either **personal** or **project** scope. Both scopes fetch only `SKILL.md` via `curl`. **Do not clone this entire repository into your working repo.**

| | Personal skill | Project skill |
|---|----------|--------------|
| **Scope** | Every project I open | The current repo only |
| **Path** | `~/…/skills/profile-sum/` | `<repo-root>/.cursor/skills/profile-sum/`, etc. |
| **Git impact** | No files added to the working repo | Skill files can be committed to the repo (team sharing) |
| **When to use** | When using it solo across all projects | When pinning & sharing the skill in a team repo |

| Tool | Personal path | Project path |
|------|-----------|---------------|
| Cursor | `~/.cursor/skills/profile-sum/` | `.cursor/skills/profile-sum/` |
| Claude Code | `~/.claude/skills/profile-sum/` | `.claude/skills/profile-sum/` |
| Codex | `~/.agents/skills/profile-sum/` | `.agents/skills/profile-sum/` |

#### Personal skill (recommended — no change to the Git repo)

```bash
# Cursor
mkdir -p ~/.cursor/skills/profile-sum
curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.cursor/skills/profile-sum/SKILL.md \
  -o ~/.cursor/skills/profile-sum/SKILL.md

# Claude Code
mkdir -p ~/.claude/skills/profile-sum
curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.claude/skills/profile-sum/SKILL.md \
  -o ~/.claude/skills/profile-sum/SKILL.md

# Codex
mkdir -p ~/.agents/skills/profile-sum
curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.agents/skills/profile-sum/SKILL.md \
  -o ~/.agents/skills/profile-sum/SKILL.md
```

#### Project skill (install to the project path)

Use this only when you want to include & share the AI skill configuration in the repo.

```bash
# Cursor
mkdir -p .cursor/skills/profile-sum
curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.cursor/skills/profile-sum/SKILL.md \
  -o .cursor/skills/profile-sum/SKILL.md

# Claude Code
mkdir -p .claude/skills/profile-sum
curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.claude/skills/profile-sum/SKILL.md \
  -o .claude/skills/profile-sum/SKILL.md

# Codex
mkdir -p .agents/skills/profile-sum
curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.agents/skills/profile-sum/SKILL.md \
  -o .agents/skills/profile-sum/SKILL.md
```

Just pick and run the tool(s) you need (Cursor / Claude Code / Codex).

#### After installation

- **Cursor**: **Reload Window** once
- **Claude Code**: Skill edits reflect live during the session; a new top-level `.claude/skills/` added after the session starts may require a restart
- **Codex**: If the skill doesn't appear, restart Codex

### How to use

Paste your raw resume and ask "summarize this resume into one page for 〈direction〉," and the Agent applies the skill automatically.

| Tool | Manual invocation |
|------|-----------|
| Cursor | `/profile-sum` |
| Claude Code | `/profile-sum` |
| Codex | `/skills` or `$profile-sum` |

**Example requests that trigger it:**

- "Here are my career notes. Make a one-page summary card from the perspective of a Global Biz-Dev Strategist"
- "Organize this long resume for a move to backend engineer"
- "Produce a summary profile focused on teaching experience for an internal instructor introduction"
- "Organize a summary profile page centered on achievement numbers, targeted at investors"

---

## Output example

**Input (summary):** 박병준 (Byeongjun Park)'s long career as CEO (CEO / instructor / guest lectures / enterprise consulting / Kakao Kidsnote backend / Korea Productivity Center consultant…) + direction `"글로벌 사업개발(Biz-Dev) 전략가"` (Global Business Development (Biz-Dev) Strategist)

The direction is already sufficient, so Q2 is skipped and only the photo question is asked.

```
Q1. 프로필 사진을 카드에 넣을까요?
  1) 넣습니다 — 이미지 경로 또는 URL을 함께 알려주세요
  2) 자리만 비워 둡니다 — placeholder 줄을 넣어 두고 나중에 교체 (기본값)
  3) 넣지 않습니다

→ user answers: 1) ./author/wildmental-bjpark.png
```

**Output (summary):**

````
**[의도 재진술]** "글로벌 Biz-Dev 전략가" 방향으로 정렬 — 사업개발·글로벌 확장·매출 성과를 전면 배치하고, 세부 강의 회차는 압축했습니다. 사진은 제공된 경로로 삽입했습니다.

---

**[요약 이력 카드 — 아래 코드블록 전체를 그대로 복사하세요]**

```html
<img src="./author/wildmental-bjpark.png" width="120" alt="박병준 프로필 사진" />

<h1>박병준 · 대표 컨설턴트</h1>
<p><strong>Principal Consultant — Global Biz-Dev Strategist</strong></p>

<p>AI 파인튜닝·멀티에이전트 연구 기반 / 10년차 엔지니어 출신 글로벌 사업개발(Biz-Dev) 전략가</p>

<h2>주요 경력</h2>
<ul>
  <li><strong>현) 메이커스월드 — 대표</strong><br />
      AI 멀티에이전트 시스템 및 도메인 특화형 컴퓨팅 비용 최적화 연구</li>
  <li><strong>전) KOICA 협력 스리랑카 커리어 플랫폼 — 초청 특강</strong><br />
      플랫폼 운영 실무자 대상 생성형 AI 기반 AX 특강</li>
  <li><strong>전) 글로벌 대기업 기술 교육·컨설팅</strong><br />
      KT·하나금융·SDI Innovations(US)·Almotahida Education(UAE) 임직원 대상</li>
  <li><strong>전) 카카오 키즈노트 — 백엔드 개발</strong><br />
      광고 알고리즘 고도화로 재직 기간 매출 2배 견인, MSA 광고 서버 2년 무장애</li>
</ul>

<h2>전문 분야 및 핵심 역량</h2>
<ul>
  <li>LLM 파인튜닝 / AI 멀티에이전트 시스템 설계</li>
  <li>글로벌 SW·HW 융합 비즈니스 확장 전략</li>
  <li>국가 주도 SW 비즈니스 컨설팅</li>
</ul>

<h2>주요 성과</h2>
<ul>
  <li>300만 트래픽 무장애 운영 + 재직 기간 매출 2배 성장</li>
  <li>KT·하나금융 등 국내외 대기업 기술 교육·컨설팅 수행</li>
  <li>한국생산성본부 SW 고성장 클럽 글로벌 진출 지원</li>
</ul>

<blockquote>"앞서가는 AI 활용이 곧 비즈니스의 경쟁력이 되는 시대입니다. AI 연구자의 시선으로 설계하고, 현장 경험을 갖춘 전문 컨설턴트로서 여러분의 커리어 성장과 비즈니스 성공을 돕겠습니다."</blockquote>
```

---

**[Self-Check]**

- [x] Alignment — Role Line·경력·역량이 Biz-Dev 방향에 정렬됨
- [x] Evidence — 매출 2배·300만 트래픽·2년 무장애 등 수치로 증명
- [x] Fidelity — 원본 경력 외 추가 없음, 사진 경로는 제공값 그대로
- [x] Format — Standard Card Template 섹션 구성 + 시맨틱 HTML 마크업 규칙 준수
- [x] Photo — Photo Mode `provided`로 확인 후 반영

---

**[생략·보완 노트]** 삼육대 1,000시간 전임강사 등 교육 세부 이력은 방향성과 거리가 있어 압축했습니다. KOICA 특강의 청중 규모·시점 수치가 있으면 더 강해집니다.
````

> The output example above is a demo wrapped in a 4-backtick fence within this README. In actual skill output, the four areas around the card (restated intent · Self-Check · omission note) render as plain markdown, and **only the summary profile card body** sits inside a 3-backtick `` ```html ... ``` `` code block so it can be copied as one block.

---

## Skill structure

```
.cursor/skills/profile-sum/SKILL.md   # Cursor용
.claude/skills/profile-sum/SKILL.md   # Claude Code용
.agents/skills/profile-sum/SKILL.md   # Codex용
```

| Section | Contents |
|------|------|
| Core principles | Format compliance · direction alignment · numeric evidence · no fabrication · ask instead of guess · tone matching · conciseness · **semantic-HTML single format** · line separators |
| Three Pillars | Alignment / Evidence / Fidelity definitions & checklist table (Fidelity now covers image paths) |
| Standard Card Template | Profile photo slot + HTML card structure + **HTML markup rules** (allowed/forbidden tags) + per-section rules + omission rules |
| Intake Gate | Q1 photo (3 options, non-blocking) · Q2 direction (source-derived candidates, blocking) + 3 sufficiency criteria |
| Workflow | 5 stages: Intake → Extraction·Alignment → Quantify·Reframe → Compose (+ markup check) → Output |
| Refusal & supplement | Handling missing direction, insufficient material, fabrication requests, multiple directions, missing photo/path, markdown-fallback requests, and applying styling requests |
| Output format | Restated intent + card HTML code block + 5-item Self-Check + omission & supplement note (separated by three `---`) |

---

## Recommended for

- People who frequently need to rewrite long, accumulated career materials into **a different one-pager for each situation/role**
- People who found **polishing the format, emphasis, and numbers** tedious every time they summarize a resume
- Consultants, freelancers, and experts who need **purpose-specific profiles** for business development, job changes, instructor introductions, investor IR, and more
- Organizations that want to organize and manage team-member profiles in **a consistent card format**

---

## References

- Output card format reference: [MakersRound Team — Leadership section](https://www.makersround.world/team)
- Summary, keyword & quantification strategy reference: [LinkedIn Profile Optimization Strategies — Sentencify](https://sentencify.ai/blog/linkedin-profile-optimization-strategies)
- Cursor Agent Skills: [Creating Skills](https://docs.cursor.com)
- Claude Code Skills: [Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills)
- Codex Agent Skills: [Agent Skills](https://developers.openai.com/codex/skills/)

---

## For LLMs

<!-- install-only; operational rules live in SKILL.md — load skill after install -->

```
skill=profile-sum
repo=https://github.com/wild-mental/profile-sum-skill
install.method=curl-only  # never clone this repo into user's project

flow:
  1. ask scope: "개인 스킬(~/, 모든 프로젝트) vs 프로젝트 스킬(./, 현재 repo만) 중 어디에 설치할까요?"
  2. ask tools: "Cursor / Claude Code / Codex 중 어떤 도구에 설치할까요?" (복수 선택 가능)
  3. run matching curl commands below; do not install both scopes unless user asks
  4. post_install steps; then load SKILL.md — do not infer rules from README

scope.user.paths:
  cursor=~/.cursor/skills/profile-sum/SKILL.md
  claude=~/.claude/skills/profile-sum/SKILL.md
  codex=~/.agents/skills/profile-sum/SKILL.md

scope.project.paths:
  cursor=.cursor/skills/profile-sum/SKILL.md
  claude=.claude/skills/profile-sum/SKILL.md
  codex=.agents/skills/profile-sum/SKILL.md

install.user.cursor=mkdir -p ~/.cursor/skills/profile-sum && curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.cursor/skills/profile-sum/SKILL.md -o ~/.cursor/skills/profile-sum/SKILL.md
install.user.claude=mkdir -p ~/.claude/skills/profile-sum && curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.claude/skills/profile-sum/SKILL.md -o ~/.claude/skills/profile-sum/SKILL.md
install.user.codex=mkdir -p ~/.agents/skills/profile-sum && curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.agents/skills/profile-sum/SKILL.md -o ~/.agents/skills/profile-sum/SKILL.md

install.project.cursor=mkdir -p .cursor/skills/profile-sum && curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.cursor/skills/profile-sum/SKILL.md -o .cursor/skills/profile-sum/SKILL.md
install.project.claude=mkdir -p .claude/skills/profile-sum && curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.claude/skills/profile-sum/SKILL.md -o .claude/skills/profile-sum/SKILL.md
install.project.codex=mkdir -p .agents/skills/profile-sum && curl -fsSL https://raw.githubusercontent.com/wild-mental/profile-sum-skill/main/.agents/skills/profile-sum/SKILL.md -o .agents/skills/profile-sum/SKILL.md

install.project.note=run from repo root; adds tracked files — confirm user chose project scope

invoke.cursor=/profile-sum
invoke.claude=/profile-sum
invoke.codex=/skills|$profile-sum

post_install.cursor=Reload Window
post_install.claude=live reload; restart if new top-level .claude/skills/ after session start
post_install.codex=restart if skill not detected

contract:
  input_required=[raw_resume_content]
  never_guess_ask_instead=[photo_mode, target_direction]
  refuse_until_present=[raw_resume_content, target_direction]  # photo_mode never blocks output
  output_must_contain=[restated_intent, single semantic-HTML card codeblock following Standard Card Template, 5-item Self-Check, omission/gap note]
  output_must_separate_areas_with=3 horizontal rules (---) between [intent | card | Self-Check | omission note]
  card_sections=[photo slot, <h1>이름 · 직함</h1>, <p><strong>Role Line</strong></p>, <p>Positioning</p>, <h2>주요 경력</h2>+<ul>, <h2>전문 분야 및 핵심 역량</h2>+<ul>, <h2>주요 성과</h2>+<ul>, optional <blockquote>철학 인용구</blockquote>]
  self_check_items=[Alignment, Evidence, Fidelity, Format, Photo]
  pillars=[Alignment (slant to target_direction), Evidence (numbers/proper-nouns/timeframes), Fidelity (no fabrication)]
  must_not_fabricate=[소속, 직함, 수치, 기간, 철학 인용구, 이미지 경로]
  must_reject_adjectives_without_evidence=[우수한, 다양한, 많은, 풍부한, 최고의]
  one_card_per_direction=true  # split multiple directions into separate cards
  card_block_fence=```html ... ```  # single fenced code block, copy-friendly

card_markup:
  format=semantic HTML; markdown syntax (#, -, **, >) never appears inside the card
  skeleton_tags=[img, h1, h2, p, strong, em, ul, li, br, blockquote, a]
  never_emit=[script, on* handlers]
  experience_item=<li><strong>현)/전) 조직 — 역할</strong><br />성과(수치)</li>
  blank_lines=one between blocks; never inside <ul>…</ul>
  self_closing=[<img … />, <br />]
  escape=[& → &amp;, < → &lt;, > → &gt;]
  markdown_card_fallback=only on explicit user request; same sections/order/wording
  styling_requests=allowed — apply requested styling via style attributes / wrapper tags; note that GitHub strips style
  styling_default=skeleton tags only when the user asks for no particular styling

ask_gate:
  style=numbered multiple-choice; last option always "직접 입력"; use native choice UI when the tool has one
  batching=ask all needed questions in ONE turn; skip any question already answered in the prompt
  max_rounds=2  # initial ask + at most 1 re-ask; then photo_mode→placeholder default, target_direction→no card
  no_card_on_question_turn=true

ask_gate.q1_photo:
  blocking=false
  question=프로필 사진을 카드에 넣을까요?
  options=[1) 넣습니다 (경로/URL 필요), 2) 자리만 비워 둡니다 — placeholder (기본값), 3) 넣지 않습니다]
  result=photo_mode in {provided, placeholder, none}

ask_gate.q2_direction:
  blocking=true
  sufficiency_criteria=[구체성 (직무·산업·용도 중 최소 1개 구체 명사구), 단일성 (방향 1개), 정렬가능성 (원본 근거 ≥2개)]
  trigger=any criterion fails
  options=3 candidates derived from the source resume WITH evidence + 4) 직접 입력
  candidates_must_be_source_derived=true  # never a fixed list, never fabricated

photo_slot:
  position=card first line, above <h1>이름 · 직함</h1>
  provided=<img src="[user-supplied path/URL verbatim]" width="120" alt="[이름] 프로필 사진" />
  placeholder=<blockquote>🖼️ <strong>[프로필 사진 자리]</strong> — 1:1 비율(400×400px 이상) 이미지 경로를 이 줄에 넣으세요.</blockquote>
  none=omit entirely
  width_attr=HTML attribute, not inline style — survives GitHub sanitization
  missing_path_behavior=downgrade to placeholder + note it; never invent a path
  absent_photo_never_blocks_output=true
```

---

## License

[MIT License](LICENSE)
