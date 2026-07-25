![AI Skills for Everyone](author/wildmental-bjpark.png)

# profile-sum
> Skill for Cursor, Claude, Codex agents

**Language / 언어:** [한국어](README.md) · [English](README.en.md)

**장문의 원본 이력을 특정 방향성에 맞춰 일정한 "Leadership Card" 포맷의 요약 이력 페이지로 추출해 주는 Skill입니다. Cursor, Claude Code, Codex 모두 지원합니다.**

여러 콘텐츠가 섞인 긴 이력서를 들고 매번 "이번엔 이 직무/관점으로 한 페이지만 정리"하려면, 포맷을 다시 잡고 강조점을 고르고 수치를 다듬는 일이 번거롭습니다. 이 스킬은 **원본 이력 + 요약 방향성**만 주면, 정해진 카드 포맷에 맞춰 **방향성에 정렬되고(Alignment)**, **수치로 증명되며(Evidence)**, **원본에 충실한(Fidelity)** 요약 이력 페이지를 산출합니다.

---

## 이 스킬이 해결하는 것

### 1. "방향성"을 한 번만 말하면 카드가 그 방향으로 정렬된다

같은 이력이라도 "글로벌 Biz-Dev 전략가"로 볼 때와 "백엔드 엔지니어 이직"으로 볼 때 강조점이 다릅니다. 방향성을 지정하면 Role Line·Positioning·경력 선별·키워드가 모두 그 방향을 향합니다. 무관한 이력은 과감히 압축·생략합니다.

### 2. 성과를 '숫자'로 강제한다

`다양한 프로젝트 수행` 같은 막연한 형용사는 거부하고, **수치·고유명사·기간**으로 환원합니다.

```
아쉬운 예: "마케팅 캠페인 기획 및 운영"
좋은 예:   "신규 캠페인 기획 총괄, 전년 대비 방문자 30% 증가 달성"
```

### 3. 원본에 없는 사실은 만들지 않는다 (No Fabrication)

소속·직함·수치·철학 인용구·이미지 경로를 창작하지 않습니다. 근거가 불명확하면 사용자에게 묻거나 생략합니다. 이 스킬은 이력을 **재구성·재배치·강조**할 뿐입니다.

### 4. 사진·방향성은 추측하지 않고 **객관식으로 묻는다**

애매한 채로 카드를 뽑아 놓고 다시 고치는 왕복을 없앴습니다. 호출 시 확인이 필요한 항목만 골라 **한 번에 번호 보기**로 묻습니다.

```
Q1. 프로필 사진을 카드에 넣을까요?          ← 사진 정보가 없을 때 확인 (답 없으면 placeholder로 진행)
  1) 넣습니다 — 경로/URL을 알려주세요
  2) 자리만 비워 둡니다 (기본값)
  3) 넣지 않습니다

Q2. 어떤 방향으로 정렬할까요?               ← 방향성이 불충분할 때만 (답 없으면 카드 미출력)
  1) [원본에서 뽑은 후보 A] — 근거: …
  2) [원본에서 뽑은 후보 B] — 근거: …
  3) [원본에서 뽑은 후보 C] — 근거: …
  4) 직접 입력
```

Q2의 보기는 고정 목록이 아니라 **매번 원본 이력에서 근거와 함께 추출**합니다. 이미 답이 프롬프트에 있는 문항은 건너뛰므로, 방향성과 사진을 함께 주면 질문 없이 바로 카드가 나옵니다.

### 5. 출력은 항상 같은 카드 포맷 + 복사 가능한 한 덩어리

매 출력은 `---` 가로줄 3개로 4개 영역(의도 재진술 / 요약 이력 카드 / Self-Check / 생략·보완 노트)을 분리하며, 카드 본문은 단일 HTML 코드블록 안에 들어가 그대로 복사할 수 있습니다.

카드 골격은 `<h1>`·`<h2>`·`<ul>`·`<blockquote>` 같은 **시맨틱 HTML 태그**로 만듭니다. 덕분에 GitHub·Notion·Confluence·워드/구글 문서·이메일 편집기 어디에 붙여도 같은 구조로 렌더됩니다. 스타일이 필요하면 요청하시면 `style` 속성·래퍼 태그로 입혀 드립니다.

---

## Standard Card Template

```html
[프로필 사진 슬롯 — 아래 Photo Mode 3형태 중 하나]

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

| 섹션 | 규칙 |
|------|------|
| 프로필 사진 슬롯 | 카드 최상단. Photo Mode 3형태 (아래 표) — 경로 창작 금지 |
| Header / Role Line / Positioning | `<h1>` 이름·직함 + `<p><strong>` 직무 압축 명칭 + `<p>` 방향성을 드러내는 한 줄 헤드라인 |
| 주요 경력 | `<h2>` + `<ul>`. 역순(최신→과거), `현)`/`전)` 마커, `<li>` 하나 안에서 `<br />`로 2줄, 기본 4–7개 |
| 전문 분야 및 핵심 역량 | `<h2>` + `<ul>`. 기본 3–6개, 하드 스킬 우선 (라벨은 도메인에 맞게 조정) |
| 주요 성과 | `<h2>` + `<ul>`. 수치 기반 대표 성과 2–4개 |
| 철학 인용구 | 선택. `<blockquote>` 하나. 사용자 제공/확인 문장만, 창작 금지 |

**HTML 마크업 규칙 — 붙여넣는 곳마다 구조가 깨지지 않게 하는 최소 규칙**

| 항목 | 규칙 |
|------|------|
| 기본 태그 | `<img>` · `<h1>` · `<h2>` · `<p>` · `<strong>` · `<em>` · `<ul>` · `<li>` · `<br />` · `<blockquote>` · `<a href>` — 카드 골격은 이 태그들로 |
| 넣지 않는 것 | `<script>` · `on*` 이벤트 속성 (붙여넣는 문서에서 대부분 제거되고 보안상으로도 차단됨) |
| 마크다운 혼용 | 금지 — 카드 안에서는 `#`, `- `, `**…**`, `> `를 쓰지 않습니다 |
| 빈 줄 | 블록 사이 1개. `<ul>`…`</ul>` **내부에는 넣지 않습니다** (마크다운 렌더러가 HTML 블록을 끊는 것 방지) |
| 특수문자 | 본문의 `&` `<` `>` 는 `&amp;` `&lt;` `&gt;` 로 이스케이프 |

**스타일은 막지 않습니다.** 색·테두리·여백·원형 사진 같은 꾸밈을 요청하시면 `style` 속성이나 래퍼 태그로 반영합니다 — 다만 GitHub은 `style` 속성을 제거하므로 GitHub에 붙일 카드라면 그 점을 함께 알려 드립니다. 요청이 없으면 기본은 골격 태그만으로 출력합니다. 순수 마크다운만 되는 환경이라면 **요청하실 때만** 동일한 섹션 구성의 마크다운 카드로 바꿔 드립니다.

**Photo Mode — 카드 첫 줄에 들어가는 3형태**

| Mode | 삽입 형태 |
|------|-----------|
| `provided` | `<img src="[제공한 경로/URL]" width="120" alt="[이름] 프로필 사진" />` |
| `placeholder` (기본값) | `<blockquote>🖼️ <strong>[프로필 사진 자리]</strong> — 1:1 비율(400×400px 이상) 이미지 경로를 이 줄에 넣으세요.</blockquote>` |
| `none` | 삽입 없음 — `<h1>`이 첫 줄 |

사진이 없다는 이유로 출력이 막히지 않습니다. 기본 동작은 **생략이 아니라 placeholder로 영역 유지**이고, 영역을 완전히 없애는 건 `none`을 고른 경우뿐입니다. 경로를 안 주면 임의 경로를 지어내지 않고 `placeholder`로 강등합니다. `width="120"`은 인라인 `style`이 아닌 HTML 속성이라 GitHub에서도 유지됩니다.

---

## Three Pillars (필수 통과 기준)

```
Alignment   — Role Line·경력·역량이 지정한 방향성에 정렬되는가?
Evidence    — 모든 성과가 수치·고유명사·기간으로 뒷받침되는가?
Fidelity    — 원본 근거 없는 사실(소속·직함·수치·인용구·이미지 경로) 추가가 없는가?
```

세 기둥을 모두 통과한 카드만 사용자에게 전달됩니다.

---

## 빠른 시작

### 사전 요구사항

- Cursor, Claude Code, 또는 Codex
- 요약할 **원본 이력 콘텐츠**(필수)
- **요약 방향성**(어떤 직무/관점/산업으로 정리할지) — 없거나 모호하면 스킬이 원본 기반 후보를 객관식으로 제시합니다
- **프로필 사진 경로/URL**(선택) — 없으면 placeholder로 자리만 확보합니다

### 스킬 설치

스킬은 **개인** 또는 **프로젝트** 범위 중 하나를 골라 설치합니다. 두 범위 모두 `curl`로 `SKILL.md`만 받습니다. **이 저장소 전체를 작업 repo에 clone하지 마세요.**

| | 개인 스킬 | 프로젝트 스킬 |
|---|----------|--------------|
| **적용 범위** | 내가 여는 모든 프로젝트 | 현재 repo에서만 |
| **경로** | `~/…/skills/profile-sum/` | `<repo-root>/.cursor/skills/profile-sum/` 등 |
| **Git 영향** | 작업 repo에 파일 추가 없음 | repo에 스킬 파일 commit 가능 (팀 공유) |
| **언제 쓰나** | 혼자 모든 프로젝트에서 쓸 때 | 팀 repo에 스킬을 고정·공유할 때 |

| 도구 | 개인 경로 | 프로젝트 경로 |
|------|-----------|---------------|
| Cursor | `~/.cursor/skills/profile-sum/` | `.cursor/skills/profile-sum/` |
| Claude Code | `~/.claude/skills/profile-sum/` | `.claude/skills/profile-sum/` |
| Codex | `~/.agents/skills/profile-sum/` | `.agents/skills/profile-sum/` |

#### 개인 스킬 (권장 — Git repo 무변경)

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

#### 프로젝트 스킬 (프로젝트 경로에 설치)

AI 스킬 설정을 repo에 포함·공유하려는 경우에만 사용하세요.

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

필요한 도구(Cursor / Claude Code / Codex)만 골라 실행하면 됩니다.

#### 설치 후

- **Cursor**: **Reload Window** 한 번
- **Claude Code**: 스킬 수정은 세션 중 live 반영; 세션 시작 후 새 top-level `.claude/skills/`는 재시작 필요할 수 있음
- **Codex**: 스킬이 안 보이면 Codex 재시작

### 사용 방법

원본 이력을 붙여넣고 "이 이력을 〈방향성〉으로 한 페이지 요약해줘"라고 요청하면 Agent가 스킬을 자동으로 적용합니다.

| 도구 | 수동 호출 |
|------|-----------|
| Cursor | `/profile-sum` |
| Claude Code | `/profile-sum` |
| Codex | `/skills` 또는 `$profile-sum` |

**적용되는 요청 예시:**

- "내 경력 노트야. 글로벌 Biz-Dev 전략가 관점으로 한 페이지 요약 카드 만들어줘"
- "이 장문 이력서를 백엔드 엔지니어 이직용으로 정리해줘"
- "사내 강사 소개용으로 교육 경력 중심 요약 프로필 뽑아줘"
- "투자자 대상으로 성과 수치 위주의 요약 이력 페이지로 정리해줘"

---

## 출력 예시

**입력 (요약):** 박병준 대표의 장문 경력(대표/강사/특강/대기업 컨설팅/카카오 키즈노트 백엔드/생산성본부 컨설턴트…) + 방향성 `"글로벌 사업개발(Biz-Dev) 전략가"`

방향성이 이미 충분하므로 Q2는 건너뛰고, 사진 문항만 확인합니다.

```
Q1. 프로필 사진을 카드에 넣을까요?
  1) 넣습니다 — 이미지 경로 또는 URL을 함께 알려주세요
  2) 자리만 비워 둡니다 — placeholder 줄을 넣어 두고 나중에 교체 (기본값)
  3) 넣지 않습니다

→ 사용자 답: 1) ./author/wildmental-bjpark.png
```

**출력 (요약):**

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

> 위 출력 예시는 README에서 4-backtick fence로 감싼 데모입니다. 실제 스킬 출력 시 카드 밖 4영역(의도 재진술 · Self-Check · 생략·보완 노트)은 일반 마크다운으로 렌더링되고, **요약 이력 카드 본문만** 3-backtick `` ```html ... ``` `` 코드블록 안에 들어가 한 덩어리로 복사할 수 있습니다.

---

## 스킬 구성

```
.cursor/skills/profile-sum/SKILL.md   # Cursor용
.claude/skills/profile-sum/SKILL.md   # Claude Code용
.agents/skills/profile-sum/SKILL.md   # Codex용
```

| 섹션 | 내용 |
|------|------|
| 기본 원칙 | 포맷 준수 · 방향성 정렬 · 수치 증명 · 창작 금지 · 추측 대신 객관식 · 톤 일치 · 간결성 · **시맨틱 HTML 단일 포맷** · 행 구분자 |
| Three Pillars | Alignment / Evidence / Fidelity 정의·점검 표 (Fidelity에 이미지 경로 포함) |
| Standard Card Template | 프로필 사진 슬롯 + HTML 카드 구조 + **HTML 마크업 규칙**(허용 태그·금지 목록) + 섹션별 규칙 + 생략 규칙 |
| Intake Gate | Q1 사진(3지선다·non-blocking) · Q2 방향성(원본 근거 기반 후보·blocking) + 충분성 판정 3기준 |
| Workflow | Intake → Extraction·Alignment → Quantify·Reframe → Compose(+마크업 점검) → Output 5단계 |
| Refusal & 보충 | 방향성 누락·자료 부족·창작 요구·복수 방향성·사진 미제공/경로 없음 · 마크다운 대체 요청 · 스타일 요청 반영 |
| 출력 형식 | 의도 재진술 + 카드 HTML 코드블록 + Self-Check 5항목 + 생략·보완 노트 (3개의 `---`로 분리) |

---

## 이런 분께 추천합니다

- 길고 누적된 경력 자료를 **상황·직무마다 다른 한 페이지**로 자주 다시 써야 하는 분
- 이력 요약 때마다 **포맷·강조점·수치 다듬기**가 번거로웠던 분
- 사업개발·이직·강사 소개·투자 IR 등 **목적별 프로필**이 필요한 컨설턴트·프리랜서·전문가
- 팀 구성원 프로필을 **일관된 카드 포맷**으로 정리·관리하려는 조직

---

## 참고

- 출력 카드 포맷 기준: [MakersRound Team — Leadership 섹션](https://www.makersround.world/team)
- 요약·키워드·수치화 전략 참고: [링크드인 프로필 최적화 전략 — 센텐시파이](https://sentencify.ai/blog/linkedin-profile-optimization-strategies)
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

## 라이선스

[MIT License](LICENSE)
