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

### 4. 사진·방향성·추가 섹션은 추측하지 않고 **객관식으로 묻는다**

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

Q3. 아래 섹션도 넣을까요? (다중 선택)       ← 원본에서 채울 수 있는 섹션이 있을 때
  [ ] 1) [후보 섹션 A] — 근거: [원본에서 확인된 항목]
  [ ] 2) [후보 섹션 B] — 근거: [원본에서 확인된 항목]
  [ ] 3) [후보 섹션 C] — 근거: [원본에서 확인된 항목]
  [ ] 4) 추가하지 않음 — 필수 섹션만
  [ ] 5) 직접 입력
```

Q2·Q3의 보기는 고정 목록이 아니라 **매번 원본 이력에서 근거와 함께 추출**합니다 — 원본에 근거가 없는 섹션은 애초에 보기에 오르지 않습니다. Q3은 **체크박스 다중 선택**이라 필요한 만큼 한 번에 고를 수 있고, 채울 후보가 하나도 없으면 질문 자체를 건너뜁니다. 이미 답이 프롬프트에 있는 문항도 건너뛰므로, 방향성·사진·섹션을 함께 주면 질문 없이 바로 카드가 나옵니다.

**Q3이 추천하는 후보 섹션** — 원본 근거가 있을 때만 보기에 오릅니다.

| 후보 섹션 | 보기에 오르는 조건 | 배치 |
|-----------|-------------------|------|
| 연락처·링크 | 이메일·GitHub·LinkedIn·개인 사이트가 원본에 있음 | Positioning 아래 |
| 학력·자격 | 학위·전공·자격증이 원본에 있음 | 주요 경력 뒤 |
| 기술 스택 | 도구·언어·플랫폼이 3개 이상 원본에 있음 | 전문 분야 뒤 |
| 대표 프로젝트 | 프로젝트명·역할·결과가 원본에 있음 | 주요 성과 뒤 |
| 수상·인증 | 수상·인증 이력이 원본에 있음 | 주요 성과 뒤 |
| 발표·집필·강의 | 강연·기고·강의 이력이 원본에 있음 | 주요 성과 뒤 |

### 5. 계획을 주면 **미래 시점 프로필**도 만든다 (Projection 모드)

학습 로드맵·커리어 계획·프로젝트 계획을 함께 주거나 "이 프로젝트가 성공해 운영 단계에 들어갔다고 가정하고"처럼 **명시적 가정**을 지시하면, 그 계획을 이행했을 때의 **N년 후 프로필**을 작성합니다.

- 값은 **제시한 문서·가정에서만** 가져옵니다 — 계획서의 목표값·마일스톤·시장 수치가 근거이고, 어느 문서에도 없는 소속·수치는 여전히 만들지 않습니다.
- 카드 안에 **기준 시점 · 근거 문서 · "확정 경력 아님"**을 함께 표기합니다. 이 표기가 있어야 Fidelity Pillar를 통과합니다.
- 한 카드 = 한 기준 시점입니다. 여러 시점을 원하면 시점별로 나눠 나옵니다.
- 근거 없이 미래형만 요구하면 추측으로 채우지 않고 필요한 자료를 한 줄로 되묻습니다.

### 6. 섹션 구성은 고정, 전달 형태는 골라 쓴다

고정되는 것은 **Standard Card Template의 섹션 구성**입니다. 그 위에 어떤 형태로 받을지는 요청에 따라 달라집니다.

| 전달 형태 | 이렇게 요청하면 | 결과물 |
|-----------|----------------|--------|
| **마크다운 카드** (기본) | "이 이력 한 페이지로 요약해줘" | 단일 마크다운 코드블록 — GitHub·Notion에 그대로 붙여넣기 |
| **HTML 프로필 문서** | "**Profile Summary HTML 문서로** 작성해 줘" | `<style>`까지 포함한 단일 `.html` 파일 — 브라우저로 열면 바로 완성된 프로필 페이지 |

어느 쪽이든 섹션 구성(사진 → 이름·직함 → Role Line → Positioning → 주요 경력 → 전문 분야 및 핵심 역량 → 주요 성과 → 인용구)과 Three Pillars는 동일하게 적용되고, 매 출력은 `---` 가로줄 3개로 4개 영역(의도 재진술 / 요약 이력 카드 / Self-Check / 생략·보완 노트)을 분리합니다.

---

## Standard Card Template

```
[프로필 사진 슬롯 — 아래 Photo Mode 3형태 중 하나]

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

| 섹션 | 규칙 |
|------|------|
| 프로필 사진 슬롯 | 카드 최상단. Photo Mode 3형태 (아래 표) — 경로 창작 금지 |
| Header / Role Line / Positioning | 이름·직함 + 직무 압축 명칭 + 방향성을 드러내는 한 줄 헤드라인 |
| 주요 경력 | 역순(최신→과거), `현)`/`전)` 마커, 기본 4–7개. **기간은 반드시 넣되 배치는 가독성 기준으로 그때그때 결정**하고 한 카드 안에서 통일 |
| 전문 분야 및 핵심 역량 | 기본 3–6개, 하드 스킬 우선 (라벨은 도메인에 맞게 조정) |
| 주요 성과 | 수치 기반 대표 성과 2–4개 |
| 철학 인용구 | 선택. 사용자 제공/확인 문장만, 창작 금지 |

**Photo Mode — 카드 첫 줄에 들어가는 3형태**

| Mode | 삽입 형태 |
|------|-----------|
| `provided` | `<img src="[제공한 경로/URL]" width="120" alt="[이름] 프로필 사진" />` |
| `placeholder` (기본값) | `> 🖼️ **[프로필 사진 자리]** — 1:1 비율(400×400px 이상) 이미지 경로를 이 줄에 넣으세요.` |
| `none` | 삽입 없음 — Header가 첫 줄 |

사진이 없다는 이유로 출력이 막히지 않습니다. 기본 동작은 **생략이 아니라 placeholder로 영역 유지**이고, 영역을 완전히 없애는 건 `none`을 고른 경우뿐입니다. 경로를 안 주면 임의 경로를 지어내지 않고 `placeholder`로 강등합니다.

### HTML 프로필 문서로 받을 때

"**Profile Summary HTML 문서로 작성해 줘**"처럼 형태를 지정하면, 위 섹션 구성이 **스타일까지 포함된 단일 `.html` 파일**로 나옵니다. 섹션 계약은 그대로이고 표현만 문서 테마를 갖습니다.

| Standard Card 섹션 | HTML 문서에서의 모습 |
|--------------------|---------------------|
| 프로필 사진 슬롯 | 상단 hero `<img>` (필요 시 상태 배지) |
| `# [이름] · [직함]` | `<h1>` (영문명 병기 가능) |
| Role Line | 강조 배지(pill) |
| Positioning | 리드 문단 |
| `## 주요 경력` | `현)`/`전)` 마커 + 기간 라벨을 단 항목 블록, 수치 하이라이트 |
| `## 전문 분야 및 핵심 역량` | 불릿 목록 (스킬 칩으로 보강 가능) |
| `## 주요 성과` | 수치를 강조한 불릿 목록 |
| `> 철학 인용구` | `<blockquote>` |

문서 하나로 완결되도록 `<style>`이 `<head>`에 함께 들어가고, 다크모드·반응형·인쇄를 고려한 테마가 붙습니다. 별도 CSS 파일이나 외부 폰트·스크립트 없이 그 파일만 열면 됩니다.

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

### 프롬프트 예제 — 미래 프로젝션 프로필 (HTML 문서)

현재 이력에 **학습 로드맵**과 **프로젝트 계획**을 함께 물려, 그 계획을 이행했을 때 N년 후 프로필이 어떤 모습일지를 HTML 문서로 받는 예제입니다.

```
/profile-sum

다음은 내 프로필이야.
{{프로필 첨부}}

나의 프로필이 다음의 학습 로드맵에 따른 전문성의 확충과 프로젝트 계획을 충실히 이행하여 상업화에 성공하고
해당 솔루션의 운영으로 인한 전문성이 자리잡았을 무렵인 N년 후에 어떤 형태로 발전할 수 있는지를 고려해서,
Profile Summary HTML 문서를 작성해 줘

커리어 학습 로드맵 : {{@my-career-study-roadmap.md}}
프로젝트 계획 : {{@my-project-plan.md}}
```

이 프롬프트가 성립하는 이유는 세 가지가 한 번에 지정되기 때문입니다 — **방향성**(로드맵·계획서가 가리키는 직무), **전달 형태**(HTML 문서), **근거 자료**(첨부 3종). 방향성이 문서에서 도출되므로 `Intake Gate Q2`도 건너뜁니다.

> **프로젝션은 사실 확정이 아닙니다.** 미래 소속·수치는 첨부한 로드맵·계획서의 목표값에서 나온 시나리오입니다. 스킬이 `Projection 모드`로 처리하면서 기준 시점·근거 문서·"확정 경력 아님" 고지를 카드 안에 함께 넣습니다. (Fidelity Pillar)

---

## 출력 예시

### 예시 A — 마크다운 카드 (기본)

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

> 위 출력 예시는 README에서 4-backtick fence로 감싼 데모입니다. 실제 스킬 출력 시 사용자에게는 일반 마크다운으로 렌더링되며, 요약 이력 카드 본문만 3-backtick `` ```markdown ... ``` `` 코드블록 안에 들어가 한 덩어리로 복사할 수 있습니다.

### 예시 B — HTML 프로필 문서

**입력 (요약):** 같은 원본 이력 + 학습 로드맵 + 프로젝트 계획, 그리고 "Profile Summary **HTML 문서**로 작성해 줘" (위 프롬프트 예제)

**출력:** 브라우저로 바로 여는 단일 `.html` 파일. 구조만 추리면 이렇습니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>박병준 · 2031 프로젝션 Profile Summary</title>
  <style> /* 카드 레이아웃·다크모드·타이포 — 문서에 함께 포함 */ </style>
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
        <!-- 전) 항목 계속 -->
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

마크다운 카드와 **같은 섹션·같은 마커·같은 Three Pillars**를 쓰고, 달라지는 건 표현 계층뿐입니다. 수치는 `<span class="n">`으로 강조되고, 프로젝션이면 하단 고지 문단이 붙습니다.

---

## 스킬 구성

```
.cursor/skills/profile-sum/SKILL.md   # Cursor용
.claude/skills/profile-sum/SKILL.md   # Claude Code용
.agents/skills/profile-sum/SKILL.md   # Codex용
```

| 섹션 | 내용 |
|------|------|
| 기본 원칙 | 포맷 준수 · 방향성 정렬 · 수치 증명 · 창작 금지 · 추측 대신 객관식 · 톤 일치 · 간결성 · **전달 형태 충실** · 행 구분자 |
| Three Pillars | Alignment / Evidence / Fidelity 정의·점검 표 (Fidelity에 이미지 경로 · **프로젝션 표기** 포함) |
| Standard Card Template | 프로필 사진 슬롯 + 카드 구조 + 섹션별 규칙 + **추가 섹션 후보 표** + 생략 규칙 |
| Intake Gate | Q1 사진(3지선다·non-blocking) · Q2 방향성(원본 근거 기반 후보·blocking) · **Q3 추가 섹션(체크박스 다중 선택·non-blocking)** + 충분성 판정 3기준 |
| Projection 모드 | 계획·가정 문서 기반 미래 시점 프로필 — 작동 조건 · 근거 제한 · 기준 시점/근거/확정 아님 표기 · 한 카드 한 시점 |
| Workflow | Intake → Extraction·Alignment → Quantify·Reframe → Compose → Output 5단계 |
| Refusal & 보충 | 방향성 누락·자료 부족·창작 요구·복수 방향성·사진 미제공/경로 없음 · **전달 형태 지정** · **근거 유무별 프로젝션** 처리 |
| 출력 형식 | 의도 재진술 + 카드 코드블록 + Self-Check 5항목 + 생략·보완 노트 (3개의 `---`로 분리). 전달 형태는 마크다운 카드(기본) 또는 요청 시 단일 HTML 문서 |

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

## 라이선스

[MIT License](LICENSE)
