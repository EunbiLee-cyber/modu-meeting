# Design System — Toss (toss.im) Style

> toss.im 홈페이지와 공개된 TDS(Toss Design System) 정보를 기반으로 정리한 스타일 가이드.
> AI 코딩 도구(Claude Code 등)가 UI를 생성할 때 이 문서를 디자인 기준으로 참조할 것.

---

## 1. 디자인 철학

- **Calm & Confident**: 금융 서비스지만 차갑지 않게. 밝고 낙관적인 블루, 넉넉한 여백, 담백한 카피.
- **Deceptively Simple**: 화면당 하나의 메시지. 설명이 필요 없는 직관적 구성.
- **콘텐츠가 주인공**: 장식적 요소 최소화. 그림자보다 배경색 레이어링으로 깊이를 표현.
- **모바일 퍼스트**: 큰 타이포, 큰 터치 타겟, 세로 스크롤 중심의 섹션 구성.

---

## 2. Color Tokens

### Primary (Interactive)
```css
--blue-50:  #E8F3FF;  /* 정보성 배경, 연한 블루 서피스 */
--blue-500: #3182F6;  /* ★ 핵심 인터랙션 컬러 — 버튼, 링크, 토글, 선택 상태 */
--blue-600: #2272EB;  /* hover / pressed 상태 */
```

### Grayscale
```css
--grey-50:  #F9FAFB;  /* 섹션 구분용 배경 */
--grey-100: #F2F4F6;  /* 카드/입력 필드 배경 */
--grey-200: #E5E8EB;  /* 보더, 디바이더 */
--grey-300: #D1D6DB;
--grey-400: #B0B8C1;  /* placeholder */
--grey-500: #8B95A1;  /* 보조 텍스트 */
--grey-600: #6B7684;  /* 서브 텍스트 */
--grey-700: #4E5968;  /* 본문 텍스트 */
--grey-800: #333D4B;
--grey-900: #191F28;  /* ★ 헤딩, 가장 강한 텍스트 (푸른 기 도는 웜 차콜) */
```

### Semantic
```css
--red-500:   #F04452;  /* 에러, 파괴적 액션, 손실(마이너스) 수치 */
--green-500: #03B26C;  /* 성공, 상승(플러스) 수치 */
--white:     #FFFFFF;  /* 페이지 배경, 카드 서피스 */
```

### Brand (UI에 사용 금지)
```css
--brand-blue: #0064FF;  /* 로고·마케팅 전용 (Pantone 2175C). UI 버튼에 쓰지 말 것 */
--brand-gray: #202632;  /* 기업 컨텍스트 전용 (Pantone 433C) */
```

**규칙**
- 인터랙티브 요소(버튼, 링크, 토글, 선택)는 오직 `--blue-500` 하나만 사용. 오렌지/핑크 등 웜 컬러를 primary 액션에 쓰지 않는다.
- 금융 수치: 상승/이익 = green, 하락/손실 = red.
- Brand Blue(#0064FF)와 UI Blue(#3182F6)를 혼동하지 않는다.

---

## 3. Typography

### Font Stack
```css
font-family: "Toss Product Sans", "Pretendard", -apple-system,
  BlinkMacSystemFont, "Apple SD Gothic Neo", "Segoe UI", "Noto Sans KR",
  sans-serif;
```
- Toss Product Sans는 비공개 폰트 → 외부 프로젝트에서는 **Pretendard**가 가장 근접한 대체재.
- 숫자(금액, 거래내역)에는 **tabular numerals** 필수: `font-variant-numeric: tabular-nums;`
- 이모지는 Tossface 스타일의 3D 이모지 감성 (또는 시스템 이모지).

### Weight 규칙
| 용도 | Weight |
|---|---|
| 헤딩, 금액 | 700 (Bold) |
| 강조 | 600 (Semibold) |
| 본문 | 400 (Regular) — 본문에 700 쓰지 말 것 |

### Type Scale (참고값, 데스크톱 기준)
| 토큰 | Size / Line-height | 용도 |
|---|---|---|
| display | 48–56px / 1.3 | 히어로 헤드라인 |
| h1 | 36–40px / 1.35 | 섹션 타이틀 |
| h2 | 26–28px / 1.4 | 서브 섹션 |
| h3 | 20–22px / 1.45 | 카드 타이틀 |
| body-lg | 17–18px / 1.6 | 리드 문단 |
| body | 15–16px / 1.6 | 본문 |
| caption | 13px / 1.5 | 보조 정보 |

- 헤딩 색: `--grey-900`, 본문: `--grey-700`, 보조: `--grey-500~600`.
- 한국어 줄바꿈: 의미 단위로 `<br>` 처리하는 토스 특유의 감성 (예: "금융의 모든 것,<br>토스에서 쉽고 간편하게").
- letter-spacing: 헤딩에 `-0.02em` 정도의 타이트한 자간.

---

## 4. Spacing & Layout

```css
--space-unit: 4px;  /* 4px 배수 시스템: 4, 8, 12, 16, 24, 32, 48, 64, 96 */
--container-max: 1140px;
--section-padding-y: 120px;   /* 데스크톱 섹션 상하 여백 — 넉넉하게 */
--section-padding-y-mobile: 64px;
```

- 섹션 사이 여백을 아끼지 않는다. 여백 자체가 토스 스타일의 핵심.
- 섹션 배경을 `white ↔ grey-50`으로 교차시켜 구분 (보더/그림자 대신).
- 히어로: 중앙 정렬 대형 타이포 + 디바이스 목업 이미지 조합.

---

## 5. Components

### Border Radius
```css
--radius-sm: 8px;    /* 칩, 작은 요소 */
--radius-md: 12px;   /* 버튼, 입력 필드 */
--radius-lg: 16px;   /* 카드 */
--radius-xl: 20-24px; /* 대형 카드, 모달 */
```

### Button
```css
.btn-primary {
  background: var(--blue-500);
  color: #fff;
  font-weight: 600;
  font-size: 15-17px;
  padding: 12px 24px;      /* lg: 16px 32px */
  border-radius: 12px;
  border: none;
  transition: background 0.2s ease;
}
.btn-primary:hover { background: var(--blue-600); }

.btn-secondary {
  background: var(--grey-100);
  color: var(--grey-800);
}
.btn-ghost-blue {          /* 토스에서 자주 쓰는 연블루 버튼 */
  background: var(--blue-50);
  color: var(--blue-500);
}
```

### Card
```css
.card {
  background: #fff;
  border-radius: 16-20px;
  padding: 24-32px;
  /* 그림자는 매우 절제: 없거나 아주 옅게 */
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
}
```
- 무거운 drop shadow 금지. 깊이감은 배경색 레이어(white 카드 on grey-50 섹션)로.

### Input
```css
.input {
  background: var(--grey-100);
  border: none;             /* 보더 대신 배경색으로 영역 구분 */
  border-radius: 12px;
  padding: 14px 16px;
  font-size: 15px;
}
.input:focus {
  outline: 2px solid var(--blue-500);
  background: #fff;
}
```

### List Item (금융 앱 특유의 행)
- 좌: 아이콘(원형 배경) + 타이틀/서브타이틀 2줄, 우: 금액(tabular, bold) + 상태 컬러.
- 행 높이 56–64px, hover 시 `--grey-50` 배경.

---

## 6. Motion

```css
--ease-default: cubic-bezier(0.22, 1, 0.36, 1);  /* ease-out 계열 */
--duration-fast: 0.2s;
--duration-base: 0.4s;
--duration-slow: 0.7s;
```

- **스크롤 트리거 등장**: 섹션 진입 시 `translateY(20~30px) + opacity 0 → 1`, 요소 간 80–120ms stagger.
- 히어로 텍스트는 줄 단위 순차 페이드업.
- hover는 색상 전환 + 미세한 `scale(1.02)` 정도로 절제.
- 과한 패럴랙스/회전 애니메이션 금지. 부드럽고 조용하게.

---

## 7. Voice & Tone (카피)

- 존댓말 해요체: "~해보세요", "~할 수 있어요", "~해드릴게요".
- 혜택을 사용자 관점 문장으로: "수수료 걱정 없이 송금하세요" (기능 나열 X).
- 헤드라인 공식: `[큰 약속/감성 문구]` + `[구체적 설명 1–2문장]`.
- 전문 용어 회피, 쉬운 단어 사용 ("이해하기 쉬운 용어" 원칙).

---

## 8. Do & Don't 요약

**Do**
- 인터랙션 컬러는 `#3182F6` 단일 사용
- 금액·수치에 tabular-nums + 700 weight
- 배경색 레이어링으로 깊이 표현
- 8–20px radius, 4px 배수 spacing
- 넉넉한 섹션 여백 (데스크톱 100px+)

**Don't**
- 본문 텍스트에 bold 사용
- 무거운 그림자, 그라데이션 남용
- primary 액션에 웜 컬러(오렌지/핑크)
- Brand Blue(#0064FF)를 UI 버튼에 사용
- 같은 데이터 영역에서 가변폭/고정폭 숫자 혼용
