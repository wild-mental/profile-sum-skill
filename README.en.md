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

### 4. It never guesses the photo, the direction, or the extra sections — it **asks with multiple choice**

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

Q3. 아래 섹션도 넣을까요? (다중 선택)       ← when the source can fill extra sections (multi-select)
  [ ] 1) [candidate section A] — evidence: [item found in the source]
  [ ] 2) [candidate section B] — evidence: [item found in the source]
  [ ] 3) [candidate section C] — evidence: [item found in the source]
  [ ] 4) 추가하지 않음                      (required sections only)
  [ ] 5) 직접 입력                          (enter your own)
```

Q2's and Q3's options are not fixed lists — they are **extracted from your source resume with evidence, every time**, so a section with no basis in the source never even appears as an option. Q3 is a **multi-select checkbox** question, so you can pick as many as you need in one pass, and it is skipped entirely when nothing can be filled. Questions already answered in your prompt are skipped too, so if you supply the direction, the photo, and the sections up front, the card comes back with no questions at all.

**Sections Q3 can recommend** — each appears only when the source backs it up.

| Candidate section | Appears when | Placement |
|-------------------|--------------|-----------|
| Contact & links | Email, GitHub, LinkedIn, or a personal site is in the source | Below Positioning |
| Education & credentials | Degrees, majors, or certifications are in the source | After 주요 경력 |
| Tech stack | 3+ tools/languages/platforms are in the source | After 전문 분야 |
| Selected projects | Project names, roles, and outcomes are in the source | After 주요 성과 |
| Awards & certifications | Awards or certifications are in the source | After 주요 성과 |
| Talks, writing & teaching | Speaking, writing, or teaching history is in the source | After 주요 성과 |

### 5. Give it a plan and it writes a **future-point profile** (Projection mode)

Attach a study roadmap, a career plan, or a project plan — or state an explicit assumption like "assume this project succeeded and reached the operating stage" — and the skill writes the profile **as of N years from now**, on the premise that the plan was carried out.

- Values come **only from the documents and assumptions you supplied** — target figures, milestones, and market numbers in the plan are the evidence. Anything absent from both the resume and the plan is still never invented.
- The card carries the **reference point, the source documents, and a "not confirmed history" note**. That disclosure is what lets a projection pass the Fidelity Pillar.
- One card = one reference point. Ask for several and you get one card per point in time.
- Ask for a future profile with no basis at all and it asks for the roadmap/plan/assumption in one line instead of guessing.

### 6. The section structure is fixed; the delivery format is yours to pick

What stays fixed is the **section structure of the Standard Card Template**. How you receive it depends on what you ask for.

| Delivery format | Ask for it like this | What you get |
|-----------------|----------------------|--------------|
| **Markdown card** (default) | "Summarize this resume into one page" | A single markdown code block — paste straight into GitHub or Notion |
| **HTML profile document** | "Write it as a **Profile Summary HTML document**" | One self-contained `.html` file with `<style>` included — open it in a browser and the profile page is done |

Either way the section structure (photo → name & title → Role Line → Positioning → 주요 경력 → 전문 분야 및 핵심 역량 → 주요 성과 → quote) and the Three Pillars apply identically, and every output separates four areas — 의도 재진술 (restated intent) / 요약 이력 카드 (summary profile card) / Self-Check / 생략·보완 노트 (omission & supplement note) — with three `---` horizontal rules.

---

## Standard Card Template

```
[profile photo slot — one of the 3 Photo Mode forms below]

# [이름] · [직함]
**[Role Line — 직무를 압축한 짧은 명칭]**

[Positioning — 핵심 전문성 / 연차·정체성 / 전략적 강점 한 줄]

## 주요 경력
- **현) [조직 — 역할]**
  [방향성에 맞춘 핵심 성과·범위 — 수치 포함]
- **전) [조직 — 역할]**
  [핵심 성과·범위 — 수치 포함]

## 전문 분야 및 핵심 역량
- [역량 1]
- [역량 2]

## 주요 성과
- [수치 기반 대표 성과 1]
- [수치 기반 대표 성과 2]

> "[1인칭 직업 철학 / 비전 — 사용자 제공 또는 확인된 문장]"
```

| Section | Rule |
|------|------|
| Profile photo slot | Card's first line. One of 3 Photo Modes (table below) — never invent a path |
| Header / Role Line / Positioning | Name & title + a compressed role label + a one-line headline that reveals the direction |
| 주요 경력 (Key Experience) | Reverse order (newest→oldest), `현)`/`전)` (current/former) markers, 4–7 by default. **Dates are always included, but where they sit is decided per card for readability** and kept uniform within that card |
| 전문 분야 및 핵심 역량 (Areas of Expertise & Core Competencies) | 3–6 by default, hard skills first (adjust labels to fit the domain) |
| 주요 성과 (Key Achievements) | 2–4 representative number-based achievements |
| Philosophy quote | Optional. Only user-provided/confirmed sentences, no fabrication |

**Photo Mode — the 3 forms that can occupy the card's first line**

| Mode | Inserted form |
|------|-----------|
| `provided` | `<img src="[your path/URL]" width="120" alt="[이름] 프로필 사진" />` |
| `placeholder` (default) | `> 🖼️ **[프로필 사진 자리]** — 1:1 비율(400×400px 이상) 이미지 경로를 이 줄에 넣으세요.` |
| `none` | Nothing inserted — the Header is the first line |

A missing photo never blocks output. The default is **not omission but keeping the area with a placeholder**; the area disappears entirely only when you pick `none`. If you say to include a photo but give no path, it downgrades to `placeholder` rather than inventing one.

### When you ask for an HTML profile document

Say "**write it as a Profile Summary HTML document**" and the same section structure comes back as **one self-contained `.html` file, styling included**. The section contract is unchanged; only the presentation gains a document theme.

| Standard Card section | How it looks in the HTML document |
|-----------------------|-----------------------------------|
| Profile photo slot | Hero `<img>` at the top (with a status badge when useful) |
| `# [이름] · [직함]` | `<h1>` (romanized name can sit alongside) |
| Role Line | Highlighted pill badge |
| Positioning | Lead paragraph |
| `## 주요 경력` | `현)`/`전)` marker blocks with period labels and highlighted figures |
| `## 전문 분야 및 핵심 역량` | Bullet list (skill chips optional) |
| `## 주요 성과` | Bullet list with the numbers emphasized |
| `> Philosophy quote` | `<blockquote>` |

The `<style>` ships inside `<head>` so the file stands alone, with a dark-mode-, responsive-, and print-aware theme. No external CSS, fonts, or scripts — just open the file.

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

### Prompt example — future-projection profile (HTML document)

Feed your current resume together with a **study roadmap** and a **project plan**, and get back an HTML document showing what your profile could look like N years after you execute that plan.

```
/profile-sum

Here is my profile.
{{attach your profile}}

Considering how my profile could develop N years from now — by the point where I have deepened
my expertise along the study roadmap below, faithfully carried out the project plan, succeeded
in commercializing it, and settled into the expertise that comes from operating that solution —
write me a Profile Summary HTML document.

Career study roadmap : {{@my-career-study-roadmap.md}}
Project plan : {{@my-project-plan.md}}
```

This prompt works because it pins down three things at once — the **direction** (the role the roadmap and plan point at), the **delivery format** (an HTML document), and the **evidence** (three attached documents). Since the direction is derivable from those documents, `Intake Gate Q2` is skipped too.

> **A projection is not confirmed fact.** Future affiliations and figures are a scenario derived from the target values in your roadmap and plan. The skill handles this through `Projection mode`, putting the reference point, the source documents, and a "not confirmed history" note into the card itself. (Fidelity Pillar)

---

## Output example

### Example A — markdown card (default)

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

```markdown
<img src="./author/wildmental-bjpark.png" width="120" alt="박병준 프로필 사진" />

# 박병준 · 대표 컨설턴트
**Principal Consultant — Global Biz-Dev Strategist**

AI 파인튜닝·멀티에이전트 연구 기반 / 10년차 엔지니어 출신 글로벌 사업개발(Biz-Dev) 전략가

## 주요 경력
- **현) 메이커스월드 — 대표**
  AI 멀티에이전트 시스템 및 도메인 특화형 컴퓨팅 비용 최적화 연구
- **전) KOICA 협력 스리랑카 커리어 플랫폼 — 초청 특강**
  플랫폼 운영 실무자 대상 생성형 AI 기반 AX 특강
- **전) 글로벌 대기업 기술 교육·컨설팅**
  KT·하나금융·SDI Innovations(US)·Almotahida Education(UAE) 임직원 대상
- **전) 카카오 키즈노트 — 백엔드 개발**
  광고 알고리즘 고도화로 재직 기간 매출 2배 견인, MSA 광고 서버 2년 무장애

## 전문 분야 및 핵심 역량
- LLM 파인튜닝 / AI 멀티에이전트 시스템 설계
- 글로벌 SW·HW 융합 비즈니스 확장 전략
- 국가 주도 SW 비즈니스 컨설팅

## 주요 성과
- 300만 트래픽 무장애 운영 + 재직 기간 매출 2배 성장
- KT·하나금융 등 국내외 대기업 기술 교육·컨설팅 수행
- 한국생산성본부 SW 고성장 클럽 글로벌 진출 지원

> "앞서가는 AI 활용이 곧 비즈니스의 경쟁력이 되는 시대입니다. AI 연구자의 시선으로 설계하고, 현장 경험을 갖춘 전문 컨설턴트로서 여러분의 커리어 성장과 비즈니스 성공을 돕겠습니다."
```

---

**[Self-Check]**

- [x] Alignment — Role Line·경력·역량이 Biz-Dev 방향에 정렬됨
- [x] Evidence — 매출 2배·300만 트래픽·2년 무장애 등 수치로 증명
- [x] Fidelity — 원본 경력 외 추가 없음, 사진 경로는 제공값 그대로
- [x] Format — Standard Card Template 준수
- [x] Photo — Photo Mode `provided`로 확인 후 반영

---

**[생략·보완 노트]** 삼육대 1,000시간 전임강사 등 교육 세부 이력은 방향성과 거리가 있어 압축했습니다. KOICA 특강의 청중 규모·시점 수치가 있으면 더 강해집니다.
````

> The output example above is a demo wrapped in a 4-backtick fence within this README. In actual skill output, it renders as plain markdown for the user, and only the summary profile card body sits inside a 3-backtick `` ```markdown ... ``` `` code block so it can be copied as one block.

### Example B — HTML profile document

**Input (summary):** the same source resume + a study roadmap + a project plan, asked for as a "Profile Summary **HTML document**" (the prompt example above)

**Output:** a single `.html` file you open in a browser. Stripped to its structure:

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>박병준 · 2031 프로젝션 Profile Summary</title>
  <style> /* card layout, dark mode, typography — shipped inside the document */ </style>
</head>
<body>
  <article class="card">
    <div class="hero">
      <img src="imgs/wildmental-bjpark.png" alt="박병준 프로필 이미지" />
      <span class="badge">2031 프로젝션 · 로드맵+프로젝트 이행 가정 시나리오</span>
    </div>

    <div class="body">
      <h1>박병준 <span class="en">ByungJun Park</span></h1>
      <span class="roleline">AI-Native Wealthtech PM &amp; Founder</span>
      <p class="positioning">규제·데이터 아키텍처를 제품으로 번역하는 AI-Native 웰스테크 프로덕트 리더 — …</p>

      <section>
        <h2>주요 경력</h2>
        <div class="exp">
          <div class="top">
            <span class="marker">현)</span>
            <span class="org">(가칭) rich-comm — Founder &amp; Head of Product</span>
            <span class="when">2027–2031</span>
          </div>
          <p>국내 <span class="n">최초</span>의 "10억+ 자산검증 온라인 HNW 피어 커뮤니티"를 상업화·운영 …</p>
        </div>
        <!-- 전) entries continue -->
      </section>

      <section><h2>전문 분야 및 핵심 역량</h2><ul class="clean">…</ul></section>
      <section><h2>주요 성과</h2><ul class="clean">…</ul></section>

      <blockquote>"AI Excellence &amp; Ownership for Everyone."</blockquote>
    </div>
  </article>

  <p class="foot"><b>※ 본 문서는 2031년 시점의 프로젝션입니다.</b> … 현재의 확정 경력이 아닙니다.</p>
</body>
</html>
```

Same sections, same markers, same Three Pillars as the markdown card — only the presentation layer differs. Figures are emphasized with `<span class="n">`, and a projection gets a disclaimer paragraph at the bottom.

---

## Skill structure

```
.cursor/skills/profile-sum/SKILL.md   # Cursor용
.claude/skills/profile-sum/SKILL.md   # Claude Code용
.agents/skills/profile-sum/SKILL.md   # Codex용
```

| Section | Contents |
|------|------|
| Core principles | Format compliance · direction alignment · numeric evidence · no fabrication · ask instead of guess · tone matching · conciseness · **delivery-format fidelity** · line separators |
| Three Pillars | Alignment / Evidence / Fidelity definitions & checklist table (Fidelity covers image paths and **projection disclosure**) |
| Standard Card Template | Profile photo slot + card structure + per-section rules + **extra-section candidate table** + omission rules |
| Intake Gate | Q1 photo (3 options, non-blocking) · Q2 direction (source-derived candidates, blocking) · **Q3 extra sections (multi-select checkbox, non-blocking)** + 3 sufficiency criteria |
| Projection mode | Future-point profiles from plan/assumption documents — trigger, evidence limits, reference-point/source/"not confirmed" disclosure, one time point per card |
| Workflow | 5 stages: Intake → Extraction·Alignment → Quantify·Reframe → Compose → Output |
| Refusal & supplement | Handling missing direction, insufficient material, fabrication requests, multiple directions, missing photo/path, **delivery-format requests**, and **projections with or without evidence** |
| Output format | Restated intent + card code block + 5-item Self-Check + omission & supplement note (separated by three `---`). Delivered as a markdown card by default, or a single HTML document on request |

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
  never_guess_ask_instead=[photo_mode, target_direction, extra_sections]
  refuse_until_present=[raw_resume_content, target_direction]  # photo_mode / extra_sections never block output
  delivery_format=follow the user's request (markdown card | HTML document | save to a given path); default markdown card
  output_must_contain=[restated_intent, single markdown card codeblock following Standard Card Template, 5-item Self-Check, omission/gap note]
  output_must_separate_areas_with=3 horizontal rules (---) between [intent | card | Self-Check | omission note]
  card_sections=[photo slot, # 이름 · 직함, **Role Line**, Positioning line, ## 주요 경력, ## 전문 분야 및 핵심 역량, ## 주요 성과, optional > 철학 인용구]
  self_check_items=[Alignment, Evidence, Fidelity, Format, Photo]
  pillars=[Alignment (slant to target_direction), Evidence (numbers/proper-nouns/timeframes), Fidelity (no fabrication)]
  must_not_fabricate=[소속, 직함, 수치, 기간, 철학 인용구, 이미지 경로]
  must_reject_adjectives_without_evidence=[우수한, 다양한, 많은, 풍부한, 최고의]
  one_card_per_direction=true  # split multiple directions into separate cards
  card_block_fence=```markdown ... ```  # default delivery: single fenced code block, copy-friendly

delivery_formats:  # section contract is identical across both; only presentation differs
  markdown_card=default — single fenced markdown code block
  html_document=when the user asks for an HTML document (e.g. "Profile Summary HTML 문서로 작성해 줘")
  html_document.shape=one self-contained .html file; <style> inlined in <head>; no external CSS/font/script
  html_document.mapping=[photo→hero <img>, 이름·직함→<h1>, Role Line→badge, Positioning→lead <p>, 주요 경력→현)/전) marker blocks with period labels, 역량/성과→bullet lists, 인용구→<blockquote>]
  projection_note=if the card projects a future state from a roadmap/plan, append a disclaimer that it is a scenario, not confirmed history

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

ask_gate.q3_extra_sections:
  blocking=false
  multi_select=true  # checkbox UI when the tool has one
  question=아래 섹션도 넣을까요? (해당하는 것 모두 선택)
  candidate_pool=[연락처·링크, 학력·자격, 기술 스택, 대표 프로젝트, 수상·인증, 발표·집필·강의]  # starting point, not a closed list
  candidates_must_be_source_derived=true  # each option carries one piece of source evidence
  max_options=5  # strongest evidence first; ties → 연락처 > 학력 > 기술 스택
  skip_when=no candidate can be filled from the source
  default_on_no_answer=no extra sections (noted in 생략·보완 노트)
  always_include=[추가하지 않음, 직접 입력]

projection_mode:
  trigger=user supplies a study/career/project plan document OR states an explicit assumption and asks to reflect it
  behavior=follow that instruction and write the profile as of the future point in time
  evidence_limit=values must come from the supplied plan/assumption only; nothing else is invented
  must_disclose=[기준 시점 (N years / year), 근거 문서, "확정 경력 아님"]  # required to pass Fidelity
  one_timepoint_per_card=true
  missing_evidence=ask for the roadmap/plan/assumption in one line; never guess

photo_slot:
  position=card first line, above `# 이름 · 직함`
  provided=<img src="[user-supplied path/URL verbatim]" width="120" alt="[이름] 프로필 사진" />
  placeholder="> 🖼️ **[프로필 사진 자리]** — 1:1 비율(400×400px 이상) 이미지 경로를 이 줄에 넣으세요."
  none=omit entirely
  missing_path_behavior=downgrade to placeholder + note it; never invent a path
  absent_photo_never_blocks_output=true
```

---

## License

[MIT License](LICENSE)
