# 제값 사이트 디자인 수정 요청 자료

## 부탁하는 일
첨부한 화면 사진(home-pc.jpg 등)과 아래 코드를 보고 디자인을 더 고급스럽고 사람이 만든 것처럼 다듬어 주세요.

## 지켜야 할 조건
- 기술: Next.js(App Router) + React + Tailwind CSS 4. 색·글꼴·버튼 같은 공통 모양은 globals.css 에 있습니다.
- 기능과 문구의 뜻, 링크 주소(href), 폼 동작은 바꾸지 마세요. 모양(className, CSS, 배치)만 바꿔 주세요.
- 다른 사이트의 로고·사진·문구를 가져오지 마세요. 실제로 없는 고객 후기·판매 사례·수상 내역도 만들지 마세요.
- 「최고가 매입」「업계 최저」「1위」 같은 표현은 쓰지 않습니다.
- 답은 바꾼 파일을 파일 단위로 통째로 주세요(일부만 잘라서 주지 말고). 파일 이름을 꼭 적어 주세요.

## 지금 디자인
- 따뜻한 회베이지 바탕, 짙은 청회색 글자, 포인트는 짙은 초록과 금색.
- 제목은 나눔명조, 본문은 프리텐다드.
- 사진이 아직 없어 홈 첫 화면에는 다이아 선 그림이 들어가 있습니다.



---
## 파일: src/app/globals.css

```css
@import "tailwindcss";

@theme {
  --font-sans: "Pretendard Variable", Pretendard, -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
  --font-serif: "Nanum Myeongjo", "Noto Serif KR", "AppleMyungjo", "Batang", Georgia, serif;
  --color-paper: #f3f1ee;
  --color-paper-deep: #e9e4de;
  --color-ink: #27323a;
  --color-ink-2: #4b5760;
  --color-ink-3: #7c868d;
  --color-slate: #27323a;
  --color-slate-2: #313d46;
  --color-line: #d8d2cb;
  --color-line-soft: #e5e0da;
  --color-brand: #0e4a43;
  --color-brand-deep: #093530;
  --color-brand-soft: #dfe9e6;
  --color-brand-tint: #ecf1ef;
  --color-gold: #9a7434;
  --color-gold-soft: #f1e8d6;
  --color-danger: #b3261e;
  --color-danger-soft: #fdecea;
  --shadow-card: 0 1px 2px rgb(39 50 58 / 0.04);
  --shadow-lift: 0 2px 4px rgb(39 50 58 / 0.05), 0 24px 48px -24px rgb(39 50 58 / 0.3);
  --radius-xl: 0.5rem;
  --radius-2xl: 0.625rem;
  --radius-3xl: 0.75rem;
}

html { font-size: 17px; scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }
body {
  background: var(--color-paper);
  color: var(--color-ink);
  font-family: var(--font-sans);
  line-height: 1.65;
  letter-spacing: -0.005em;
  word-break: keep-all;
  overflow-wrap: anywhere;
  -webkit-font-smoothing: antialiased;
}
h1, h2, h3 { letter-spacing: -0.03em; line-height: 1.25; }
/* Public site: light serif headings, quiet weights. (Unlayered on purpose: it must win over utility classes.) */
.site :is(h1, h2) { font-family: var(--font-serif); font-weight: 400 !important; letter-spacing: -0.035em; line-height: 1.32; }
.site h3 { font-family: var(--font-serif); font-weight: 400 !important; letter-spacing: -0.03em; }
.site :not(h1, h2, h3).font-extrabold { font-weight: 700; }
.site .serif { font-family: var(--font-serif); }
.no-scrollbar { scrollbar-width: none; }
.no-scrollbar::-webkit-scrollbar { display: none; }
.tnum { font-variant-numeric: tabular-nums; }
:focus-visible { outline: 2px solid color-mix(in srgb, var(--color-brand) 60%, transparent); outline-offset: 2px; border-radius: 4px; }
::selection { background: var(--color-brand-soft); }
input, select, textarea, button { font: inherit; letter-spacing: inherit; }
input[type="number"]::-webkit-inner-spin-button { -webkit-appearance: none; }
summary { cursor: pointer; list-style: none; }
summary::-webkit-details-marker { display: none; }

@layer components {
  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 0.5rem;
    min-height: 50px; padding: 0 1.6rem; border-radius: 8px; font-weight: 600; font-size: 1rem;
    transition: background-color .15s, box-shadow .15s, transform .05s, border-color .15s; cursor: pointer; white-space: nowrap;
  }
  .btn:active { transform: translateY(1px); }
  .btn[disabled], .btn[aria-disabled="true"] { opacity: .45; cursor: not-allowed; }
  .btn-primary { background: var(--color-brand); color: #fff; }
  .btn-primary:hover { background: var(--color-brand-deep); }
  .btn-ghost { background: #fff; color: var(--color-ink); border: 1px solid var(--color-line); }
  .btn-ghost:hover { border-color: var(--color-ink); }
  .btn-quiet { color: var(--color-ink); min-height: 44px; padding: 0 .75rem; font-weight: 500; }
  .btn-quiet:hover { background: rgb(39 50 58 / .06); }
  .btn-sm { min-height: 40px; padding: 0 1.1rem; border-radius: 6px; font-size: .92rem; }

  .chip {
    display: inline-flex; align-items: center; justify-content: center; min-height: 48px; padding: 0 1.2rem;
    border-radius: 8px; border: 1px solid var(--color-line); background: #fff; color: var(--color-ink);
    font-weight: 600; font-size: .97rem; cursor: pointer; transition: all .12s; user-select: none;
  }
  .chip:hover { border-color: var(--color-ink); }
  /* hero choice buttons: warm fill, hairline dark border */
  .chip-hero { background: var(--color-paper-deep); border-color: var(--color-ink); min-width: 7.5rem; min-height: 46px; }
  .chip-hero:hover { background: #fff; }
  /* two-line choice: plain description first, trade term small underneath */
  .chip-2 { flex-direction: column; align-items: flex-start; justify-content: center; text-align: left; border-radius: 8px; padding: .55rem 1.05rem; min-height: 58px; line-height: 1.3; }
  .chip small { font-weight: 500; font-size: .8rem; color: var(--color-ink-3); }
  .chip[aria-checked="true"] small { color: rgb(255 255 255 / .8); }
  /* picture choice (stone shapes) */
  .chip-tile { flex-direction: column; gap: .2rem; width: 6.4rem; min-height: 104px; padding: .7rem .4rem .6rem; border-radius: 8px; line-height: 1.25; text-align: center; }
  .chip-tile svg { color: var(--color-ink); margin-bottom: .15rem; }
  .chip-tile[aria-checked="true"] svg { color: #fff; }
  .chip[aria-pressed="true"], .chip[aria-checked="true"] { background: var(--color-slate); border-color: var(--color-slate); color: #fff; }

  .card { background: #fff; border: 1px solid var(--color-line-soft); border-radius: var(--radius-2xl); box-shadow: var(--shadow-card); }
  .input {
    width: 100%; min-height: 52px; padding: 0 1rem; border-radius: 8px; border: 1px solid var(--color-line); background: #fff;
    color: var(--color-ink); transition: border-color .12s, box-shadow .12s;
  }
  .input::placeholder { color: #a7afb8; }
  .input:focus { outline: none; border-color: var(--color-ink); box-shadow: 0 0 0 3px rgb(39 50 58 / .1); }
  textarea.input { padding: .75rem 1rem; min-height: 96px; }
  .label { display: block; font-weight: 600; margin-bottom: .5rem; }
  .hint { color: var(--color-ink-3); font-size: .88rem; }
  .eyebrow { color: var(--color-gold); font-weight: 600; font-size: .8rem; letter-spacing: .14em; }
  .wrap { width: 100%; max-width: 1180px; margin-inline: auto; padding-inline: 1.5rem; }
  .wrap-narrow { width: 100%; max-width: 640px; margin-inline: auto; padding-inline: 1.5rem; }
  .prose-ko p { margin-top: .75rem; color: var(--color-ink-2); }
  .prose-ko h2 { font-size: 1.3rem; margin-top: 2.25rem; }
  .prose-ko h3 { margin-top: 1.5rem; }
  .prose-ko ul { margin-top: .5rem; padding-left: 1.1rem; list-style: disc; color: var(--color-ink-2); }
  .prose-ko li { margin-top: .25rem; }
  .table { width: 100%; border-collapse: collapse; font-size: .9rem; }
  .table th { text-align: left; font-weight: 600; color: var(--color-ink-3); padding: .6rem .75rem; border-bottom: 1px solid var(--color-line); white-space: nowrap; }
  .table td { padding: .7rem .75rem; border-bottom: 1px solid var(--color-line-soft); vertical-align: top; }
  .badge { display: inline-flex; align-items: center; padding: .12rem .55rem; border-radius: 4px; font-size: .78rem; font-weight: 600; background: var(--color-paper-deep); color: var(--color-ink-2); white-space: nowrap; }
  .badge-green { background: var(--color-brand-soft); color: var(--color-brand); }
  .badge-gold { background: var(--color-gold-soft); color: #6f5220; }
  .badge-red { background: var(--color-danger-soft); color: var(--color-danger); }
  .badge-dark { background: var(--color-slate); color: #fff; }
}

@keyframes rise { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
.rise { animation: rise .35s ease-out both; }
@media (prefers-reduced-motion: reduce) { .rise { animation: none; } html { scroll-behavior: auto; } }

```


---
## 파일: src/components/brand.tsx

```tsx
// Brand marks and the gem illustration. All artwork is original SVG.
export function LogoMark({ size = 32 }: { size?: number }) {
  return (
    <svg width={size} height={size} viewBox="0 0 32 32" aria-hidden className="shrink-0">
      <defs>
        <linearGradient id="lm-bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#17675c" /><stop offset="1" stopColor="#08302b" /></linearGradient>
        <linearGradient id="lm-gold" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#f1d79c" /><stop offset="1" stopColor="#c99a45" /></linearGradient>
      </defs>
      <rect width="32" height="32" rx="9.5" fill="url(#lm-bg)" />
      <g stroke="#0c3d37" strokeWidth=".7" strokeLinejoin="round">
        <path d="M11 8.500 6 14h6.200L11 8.500Z" fill="#faf8f4" fillOpacity=".62" />
        <path d="M11 8.500h10L19.800 14h-7.600L11 8.500Z" fill="#faf8f4" />
        <path d="M21 8.500 26 14h-6.200L21 8.500Z" fill="#faf8f4" fillOpacity=".78" />
        <path d="M6 14h6.200L16 25 6 14Z" fill="#faf8f4" fillOpacity=".8" />
        <path d="M12.200 14h7.600L16 25l-3.800-11Z" fill="url(#lm-gold)" />
        <path d="M26 14h-6.200L16 25l10-11Z" fill="#faf8f4" fillOpacity=".5" />
      </g>
    </svg>
  );
}
export function Logo({ className = "", light = false }: { className?: string; light?: boolean }) {
  return (
    <span className={`inline-flex items-center gap-2.5 ${light ? "text-paper" : "text-ink"} ${className}`}>
      <LogoMark size={28} />
      <span className="serif text-[1.45rem] font-medium leading-none tracking-[.14em]">제값</span>
    </span>
  );
}

/** Four-point sparkle used as a section ornament. */
export function Sparkle({ size = 18, className = "" }: { size?: number; className?: string }) {
  return (
    <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.1" strokeLinejoin="round" aria-hidden className={className}>
      <path d="M12 2.500c.7 5.200 4.300 8.800 9.500 9.500-5.200.7-8.800 4.300-9.500 9.500-.7-5.200-4.300-8.800-9.500-9.500 5.200-.7 8.800-4.300 9.500-9.500Z" />
    </svg>
  );
}

/** Line drawing of a round brilliant cut seen from above (crown facets). Original artwork. */
export function BrilliantArt({ className = "" }: { className?: string }) {
  const R = 190, C = 200;
  const pt = (r: number, deg: number) => { const a = ((deg - 90) * Math.PI) / 180; return [C + r * Math.cos(a), C + r * Math.sin(a)] as const; };
  const f = (p: readonly [number, number]) => `${p[0].toFixed(1)} ${p[1].toFixed(1)}`;
  const tri = (a: readonly [number, number], b: readonly [number, number], c: readonly [number, number]) => `M${f(a)}L${f(b)}L${f(c)}Z`;
  const lines: string[] = [], star: string[] = [], kite: string[] = [], upper: string[] = [];
  for (let i = 0; i < 8; i++) {
    const T = pt(R * 0.53, i * 45), T2 = pt(R * 0.53, (i + 1) * 45), S = pt(R * 0.74, i * 45 + 22.5);
    const G = pt(R, i * 45), G2 = pt(R, (i + 1) * 45), Gm = pt(R, i * 45 + 22.5), Sp = pt(R * 0.74, i * 45 - 22.5);
    star.push(tri(T, S, T2));
    kite.push(`M${f(T)}L${f(Sp)}L${f(G)}L${f(S)}Z`);
    upper.push(tri(S, G, Gm), tri(S, Gm, G2));
    lines.push(`M${f(T)}L${f(T2)}`);
  }
  return (
    <svg viewBox="0 0 400 400" className={className} aria-hidden fill="none">
      <defs>
        <radialGradient id="ba-glow" cx=".42" cy=".36" r=".7"><stop offset="0" stopColor="#fff" stopOpacity=".95" /><stop offset=".55" stopColor="#fff" stopOpacity=".35" /><stop offset="1" stopColor="#fff" stopOpacity="0" /></radialGradient>
        <linearGradient id="ba-a" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#fff" stopOpacity=".9" /><stop offset="1" stopColor="#cfd6d8" stopOpacity=".35" /></linearGradient>
        <linearGradient id="ba-b" x1="1" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#e8dcd4" stopOpacity=".7" /><stop offset="1" stopColor="#fff" stopOpacity=".15" /></linearGradient>
      </defs>
      <circle cx={C} cy={C} r={R} fill="url(#ba-glow)" />
      <path d={star.join("")} fill="url(#ba-a)" />
      <path d={kite.filter((_, i) => i % 2 === 0).join("")} fill="url(#ba-b)" />
      <path d={upper.filter((_, i) => i % 4 === 1).join("")} fill="url(#ba-a)" opacity=".7" />
      <g stroke="#27323a" strokeOpacity=".5" strokeWidth=".8" strokeLinejoin="round">
        <circle cx={C} cy={C} r={R} />
        <path d={[...star, ...kite, ...upper, ...lines].join("")} />
      </g>
    </svg>
  );
}

export function GemArt({ className = "" }: { className?: string }) {
  return (
    <svg viewBox="0 0 420 380" className={className} aria-hidden>
      <defs>
        <linearGradient id="g1" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#ffffff" /><stop offset="1" stopColor="#cfe3de" /></linearGradient>
        <linearGradient id="g2" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#bcd8d1" /><stop offset="1" stopColor="#6ea79b" /></linearGradient>
        <linearGradient id="g3" x1="1" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#e9f3f0" /><stop offset="1" stopColor="#8fbdb2" /></linearGradient>
        <linearGradient id="g4" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#3f8377" /><stop offset="1" stopColor="#0e4a43" /></linearGradient>
        <radialGradient id="glow" cx=".5" cy=".45" r=".6"><stop offset="0" stopColor="#f7efdd" /><stop offset="1" stopColor="#f7efdd" stopOpacity="0" /></radialGradient>
      </defs>
      <ellipse cx="210" cy="190" rx="200" ry="180" fill="url(#glow)" />
      <ellipse cx="210" cy="338" rx="110" ry="12" fill="#17212b" opacity=".07" />
      <g strokeLinejoin="round" stroke="#ffffff" strokeWidth="1.5">
        <path d="M130 70h160l60 70H70l60-70Z" fill="url(#g1)" />
        <path d="M130 70l30 70H70l60-70Z" fill="url(#g3)" />
        <path d="M290 70l-30 70h90l-60-70Z" fill="url(#g2)" />
        <path d="M160 140 210 70l50 70H160Z" fill="#ffffff" />
        <path d="M70 140h90l50 180L70 140Z" fill="url(#g2)" />
        <path d="M350 140h-90l-50 180 140-180Z" fill="url(#g4)" />
        <path d="M160 140h100l-50 180-50-180Z" fill="url(#g3)" />
      </g>
      <g fill="#a9792b">
        <path d="M352 52l4 11 11 4-11 4-4 11-4-11-11-4 11-4 4-11Z" opacity=".9" />
        <path d="M62 214l2.6 7 7 2.6-7 2.6-2.6 7-2.6-7-7-2.6 7-2.6 2.6-7Z" opacity=".6" />
        <circle cx="96" cy="64" r="3" opacity=".5" />
      </g>
    </svg>
  );
}

const paths: Record<string, string> = {
  shield: "M12 3l7 3v5c0 4.5-3 8.3-7 10-4-1.7-7-5.5-7-10V6l7-3Zm-3 9 2 2 4-4",
  lock: "M7 11V8a5 5 0 0 1 10 0v3M5.5 11h13v9h-13v-9Zm6.5 4v2",
  truck: "M3 6h11v10H3V6Zm11 4h4l3 3v3h-7v-6ZM7 19a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Zm10 0a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z",
  doc: "M7 3h7l4 4v14H7V3Zm7 0v4h4M10 12h5M10 16h5",
  gavel: "M13 5l5 5M10 8l5 5M11.5 6.5l-6 6 2.5 2.5 6-6M14 16h6v3h-6v-3Z",
  coins: "M9 6c3.3 0 6 1 6 2.5S12.300 11 9 11 3 10 3 8.500 5.700 6 9 6Zm-6 2.500V13c0 1.500 2.700 2.500 6 2.500s6-1 6-2.500V8.500M9 15.500V18c0 1.400 2.700 2.500 6 2.500s6-1.100 6-2.500v-4.500c0-1.100-1.700-2-4-2.300",
  person: "M12 12a4 4 0 1 0 0-8 4 4 0 0 0 0 8Zm-7 8c.6-3.500 3.500-5.500 7-5.500s6.400 2 7 5.500",
  globe: "M12 3a9 9 0 1 0 0 18 9 9 0 0 0 0-18Zm-9 9h18M12 3c2.500 2.500 3.800 5.500 3.800 9s-1.300 6.500-3.800 9c-2.500-2.500-3.800-5.500-3.800-9S9.500 5.500 12 3Z",
  clock: "M12 3a9 9 0 1 0 0 18 9 9 0 0 0 0-18Zm0 4.500V12l3 2",
  check: "M5 12.500l4.500 4.500L19 7.500",
  phone: "M6 3h4l1.500 5-2.500 1.500a12 12 0 0 0 5.500 5.500L16 12.500l5 1.500v4c0 1.100-.9 2-2 2C10.700 20 4 13.300 4 5c0-1.100.9-2 2-2Z",
  chat: "M4 5h16v11H9l-5 4V5Zm4 4.500h8M8 12.500h5",
  eye: "M2.500 12S6 5.500 12 5.500 21.500 12 21.500 12 18 18.500 12 18.500 2.500 12 2.500 12Zm9.500 3a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z",
  ring: "M12 9a6 6 0 1 0 0 12 6 6 0 0 0 0-12Zm-3-6h6l2 3-5 3-5-3 2-3Z",
  arrow: "M5 12h14m-5-5 5 5-5 5",
};
export function Icon({ name, size = 24, className = "" }: { name: keyof typeof paths | string; size?: number; className?: string }) {
  return (
    <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.7" strokeLinecap="round" strokeLinejoin="round" className={className} aria-hidden>
      <path d={paths[name] ?? paths.check} />
    </svg>
  );
}

```


---
## 파일: src/components/site-chrome.tsx

```tsx
import Link from "next/link";
import { Logo, Sparkle } from "./brand";
import { getSettings, loanLive, lenderIsValid } from "@/server/settings";
import { getSessionUser, isStaff } from "@/server/auth/session";
import { CallbackButton } from "./callback";
import { hasPublicGoldPrice } from "@/server/prices";
import { NavAutoClose } from "./nav-auto-close";
import { STORE } from "@/domain/store";

type NavLink = { href: string; label: string; sub?: string };
type NavItem = NavLink | { label: string; items: NavLink[] };

export async function SiteHeader() {
  const [s, user, gold] = await Promise.all([getSettings(), getSessionUser(), hasPublicGoldPrice()]);
  const showLoan = loanLive(s) || s["toggle.loanInterestEnabled"];
  const extras: NavLink[] = [
    ...(s["toggle.appraisalEnabled"] ? [{ href: "/appraisal", label: "감정 대행", sub: "감정서를 대신 받아 드려요" }] : []),
    ...(gold ? [{ href: "/prices", label: s["toggle.goldBuyEnabled"] ? "금 시세·매입" : "금 시세", sub: s["toggle.goldBuyEnabled"] ? "오늘 금값 · 매장 금 매입" : "오늘 금값과 계산기" }] : []),
    ...(showLoan ? [{ href: "/loan", label: "담보대출", sub: "보석을 맡기고 빌리기" }] : []),
  ];
  const nav: NavItem[] = [
    { href: "/how-it-works", label: "이용 방법" },
    { href: "/fees", label: "수수료" },
    ...(extras.length > 1 ? [{ label: "부가 서비스", items: extras }] : extras),
    { label: "고객 안내", items: [
      { href: "/protection", label: "판매자 보호", sub: "보험·보관·반환 약속" },
      { href: "/faq", label: "자주 묻는 질문", sub: "많이 물어보시는 내용" },
    ] },
  ];
  const account = user ? { href: isStaff(user) ? "/admin" : "/me", label: isStaff(user) ? "관리자" : "내 견적" } : { href: "/login", label: "내 견적" };
  const quiet = "btn-quiet btn !min-h-10 !rounded-md text-[.97rem]";
  return (
    <header className="sticky top-0 z-40 border-b border-line-soft/70 bg-paper/85 backdrop-blur-md">
      <NavAutoClose />
      <div className="wrap flex h-[68px] items-center gap-6">
        <Link href="/" aria-label="제값 홈"><Logo /></Link>
        <nav className="ml-auto hidden items-center gap-1 md:flex" aria-label="주 메뉴">
          {nav.map((n) => "href" in n ? (
            <Link key={n.href} href={n.href} className={quiet}>{n.label}</Link>
          ) : (
            <div key={n.label} className="group relative">
              <button type="button" aria-haspopup="true" className={`${quiet} !gap-1`}>
                {n.label}
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.4" strokeLinecap="round" strokeLinejoin="round" aria-hidden className="opacity-60 transition-transform group-hover:rotate-180 group-focus-within:rotate-180"><path d="m6 9 6 6 6-6" /></svg>
              </button>
              <div className="invisible absolute right-0 top-full z-50 w-64 pt-2 opacity-0 transition-opacity group-hover:visible group-hover:opacity-100 group-focus-within:visible group-focus-within:opacity-100">
                <ul className="rounded-lg border border-line bg-white p-1.5 shadow-[var(--shadow-lift)]">
                  {n.items.map((i) => (
                    <li key={i.href}>
                      <Link href={i.href} className="block rounded-md px-3 py-2.5 hover:bg-paper">
                        <span className="block text-[.95rem] font-semibold text-ink">{i.label}</span>
                        {i.sub && <span className="block text-[.82rem] text-ink-3">{i.sub}</span>}
                      </Link>
                    </li>
                  ))}
                </ul>
              </div>
            </div>
          ))}
        </nav>
        <div className="ml-auto flex items-center gap-2 md:ml-2">
          <Link href={account.href} className="btn btn-quiet !min-h-10 hidden text-[.95rem] md:inline-flex">{account.label}</Link>
          <Link href="/sell" className="btn btn-sm bg-slate text-white hover:bg-slate-2">무료 예상가 받기</Link>
          <details data-nav className="md:hidden">
            <summary aria-label="메뉴 열기" className="flex h-10 w-10 cursor-pointer list-none items-center justify-center rounded-lg text-ink [&::-webkit-details-marker]:hidden">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2" strokeLinecap="round" aria-hidden><path d="M4 7h16M4 12h16M4 17h16" /></svg>
            </summary>
            <nav aria-label="주 메뉴" className="absolute inset-x-0 top-[68px] max-h-[calc(100dvh-68px)] overflow-y-auto border-b border-line bg-paper shadow-[0_24px_40px_-24px_rgb(23_33_43/.4)]">
              <div className="wrap py-3">
                {nav.map((n) => "href" in n ? (
                  <Link key={n.href} href={n.href} className="serif block px-3 py-3 text-[1.15rem] text-ink">{n.label}</Link>
                ) : (
                  <div key={n.label} className="mt-2 border-t border-line-soft pt-3">
                    <p className="px-3 text-[.8rem] font-bold text-ink-3">{n.label}</p>
                    {n.items.map((i) => <Link key={i.href} href={i.href} className="serif block px-3 py-3 text-[1.15rem] text-ink">{i.label}</Link>)}
                  </div>
                ))}
                <div className="mt-2 border-t border-line-soft pt-3">
                  <Link href={account.href} className="serif block px-3 py-3 text-[1.15rem] text-ink">{account.label}</Link>
                </div>
              </div>
            </nav>
          </details>
        </div>
      </div>
    </header>
  );
}

export async function SiteFooter() {
  const [s, gold] = await Promise.all([getSettings(), hasPublicGoldPrice()]);
  const b = s["site.business"], c = s["site.contact"];
  const showLoan = loanLive(s) || s["toggle.loanInterestEnabled"];
  const rows = [
    b.name && `상호 ${b.name}`, b.ceo && `대표 ${b.ceo}`, b.bizRegNo && `사업자등록번호 ${b.bizRegNo}`, b.mailOrderNo && `통신판매업 신고 ${b.mailOrderNo}`,
    b.address && `주소 ${b.address}`, b.email && `이메일 ${b.email}`, c.phone && `전화 ${c.phone}`, b.privacyOfficer && `개인정보 보호책임자 ${b.privacyOfficer}`,
  ].filter(Boolean) as string[];
  const extra: [string, string][] = [
    ...(s["toggle.appraisalEnabled"] ? [["/appraisal", "감정 대행"] as [string, string]] : []),
    ...(gold ? [["/prices", s["toggle.goldBuyEnabled"] ? "금 시세·매입" : "금 시세"] as [string, string]] : []),
    ...(showLoan ? [["/loan", "담보대출"] as [string, string]] : []),
  ];
  return (
    <footer className="mt-auto bg-slate px-4 pb-6 pt-10 md:px-8 md:pt-14">
      <div className="mx-auto max-w-[1180px] rounded-xl bg-paper px-6 py-10 md:px-12 md:py-14">
        <div className="grid gap-10 md:grid-cols-[1.3fr_2fr]">
          <div>
            <Logo />
            <p className="serif mt-7 text-[1.5rem] leading-snug">아직 고민되시나요?</p>
            <p className="mt-2 max-w-xs text-[.93rem] text-ink-2">궁금한 점은 매니저에게 편하게 물어보세요. 묻기만 하셔도 괜찮습니다.</p>
            <div className="mt-5"><CallbackButton screen="footer" phone={c.phone} smsPhone={c.smsPhone} hours={c.hours} variant="ghost" /></div>
            <p className="mt-6 text-[.82rem] font-semibold text-ink">매장</p>
            <p className="mt-1 max-w-xs text-[.9rem] text-ink-2">{STORE.address} {STORE.name}</p>
          </div>
          <div className="grid grid-cols-2 gap-8 sm:grid-cols-3">
            <FooterCol title="판매" links={[["/sell", "무료 예상가 받기"], ["/how-it-works", "이용 방법"], ["/fees", "수수료"], ["/protection", "판매자 보호"]]} />
            {extra.length > 0 && <FooterCol title="부가 서비스" links={extra} />}
            <FooterCol title="안내" links={[["/faq", "자주 묻는 질문"], ["/terms", "이용약관"], ["/privacy", "개인정보 처리방침"], ["/login", "내 견적 보기"]]} />
          </div>
        </div>
        <div className="mt-12 border-t border-line pt-6 text-[.8rem] leading-relaxed text-ink-3">
          {rows.length > 0 && <p>{rows.join(" · ")}</p>}
          <p className="mt-1">예상가는 실물 감정 전 참고 범위이며 확정 금액이 아닙니다. 제값은 위탁 판매를 중개하며, 낙찰가는 바이어 입찰로 정해집니다.</p>
          {lenderIsValid(s.lender) && loanLive(s) && s.lender && (
            <p className="mt-1">대부업 등록: {s.lender.name} · 등록번호 {s.lender.registrationNo} · {s.lender.registrar} ({s.lender.registrarPhone})</p>
          )}
          <p className="mt-4 text-center">© {new Date().getFullYear()} 제값</p>
        </div>
      </div>
    </footer>
  );
}
function FooterCol({ title, links }: { title: string; links: [string, string][] }) {
  return (
    <div>
      <p className="serif text-[1.05rem] text-ink">{title}</p>
      <ul className="mt-4 space-y-2.5 text-[.93rem]">
        {links.map(([href, label]) => <li key={href}><Link href={href} className="text-ink-2 hover:text-ink hover:underline">{label}</Link></li>)}
      </ul>
    </div>
  );
}

export function PageHero({ eyebrow, title, lead }: { eyebrow?: string; title: string; lead?: string }) {
  return (
    <section className="border-b border-line-soft bg-[radial-gradient(70%_120%_at_85%_0%,#e9ddd6_0%,transparent_60%)]">
      <div className="wrap py-14 text-center md:py-20">
        {eyebrow && <p className="eyebrow">{eyebrow}</p>}
        <h1 className="mx-auto mt-3 max-w-3xl text-[2rem] md:text-[2.75rem]">{title}</h1>
        {lead && <p className="mx-auto mt-5 max-w-2xl text-[1.05rem] text-ink-2">{lead}</p>}
      </div>
    </section>
  );
}

/** Light call-to-action card. Sits on dark or light sections alike. */
export function CtaCard({ title = "내 보석, 얼마에 팔릴까요?", sub }: { title?: string; sub?: string }) {
  return (
    <div className="relative mx-auto flex max-w-3xl flex-wrap items-center justify-center gap-x-8 gap-y-4 overflow-hidden rounded-xl border border-line-soft bg-[linear-gradient(115deg,#fff_0%,#e6e9ec_45%,#fff_60%,#efe6e0_100%)] px-6 py-10 text-center text-ink md:py-12">
      <div>
        <p className="serif text-[1.7rem] leading-tight md:text-[2rem]">{title}</p>
        {sub && <p className="mt-2 text-[.95rem] text-ink-2">{sub}</p>}
      </div>
      <Link href="/sell" className="btn btn-primary">무료 예상가 받기</Link>
    </div>
  );
}
export function CtaBand({ title, sub = "1분이면 예상가를 받아 볼 수 있어요. 비용은 없습니다." }: { title?: string; sub?: string }) {
  return (
    <section className="wrap my-16 md:my-20">
      <div className="mb-8 flex justify-center text-gold"><Sparkle /></div>
      <CtaCard title={title} sub={sub} />
    </section>
  );
}

```


---
## 파일: src/app/(site)/page.tsx

```tsx
import Link from "next/link";
import { STORE } from "@/domain/store";
import { BrilliantArt, Icon, Sparkle } from "@/components/brand";
import { CtaCard } from "@/components/site-chrome";
import { FeeCalculator } from "@/components/fee-calculator";
import { CallbackButton } from "@/components/callback";
import { getSettings } from "@/server/settings";
import { FORMS } from "@/domain/catalog";
import { dateTimeKst, pct } from "@/lib/format";
import { latestPublicPrices } from "@/server/prices";

const STEPS = [
  { icon: "doc", title: "무료 예상가", body: "보석 정보를 몇 가지 고르면 예상 범위를 알려 드려요. 모르는 항목은 ‘잘 모름’으로 두셔도 됩니다." },
  { icon: "truck", title: "보내기", body: "서울 남대문 매장에 직접 오시거나 택배로 보내 주세요. 일정은 매니저가 함께 잡아 드려요." },
  { icon: "eye", title: "감정과 리저브", body: "감정사가 실물을 확인하고 추천 리저브(최저 판매가)를 알려 드려요. 리저브는 판매자가 정합니다." },
  { icon: "gavel", title: "72시간 밀봉 입찰", body: "국내외 전문 바이어가 서로의 금액을 모른 채 입찰합니다. 판매자는 들어온 입찰을 바로 볼 수 있어요." },
  { icon: "coins", title: "정산", body: "리저브 이상이면 자동으로 판매되고, 바이어 입금이 확인되면 수수료를 뺀 금액을 보내 드려요." },
];
const DIFF = [
  { icon: "coins", title: "팔려야만 수수료", body: "예상가, 감정, 촬영, 보관에 비용이 없어요. 팔리지 않으면 수수료도 없고 첫 반송도 무료입니다." },
  { icon: "lock", title: "서로 모르는 밀봉 입찰", body: "바이어는 다른 바이어의 입찰을 볼 수 없어요. 눈치 보기 없이 각자 낼 수 있는 값을 적어 냅니다." },
  { icon: "eye", title: "손에 남는 돈을 먼저", body: "모든 화면에서 수수료를 뺀 금액을 가장 크게 보여 드리고, 빠지는 항목을 같은 화면에 적습니다." },
  { icon: "person", title: "전담 매니저", body: "접수부터 정산까지 한 사람이 맡아요. 화면이 어려우면 전화나 문자로 진행하셔도 됩니다." },
  { icon: "shield", title: "리저브 아래로는 팔리지 않아요", body: "내가 정한 최저 판매가에 못 미치면 팔지 않고 돌려받을 수 있어요. 거절해도 비용이 없습니다." },
  { icon: "globe", title: "국내외 바이어 경쟁", body: "한 곳의 매입가가 아니라 심사를 거친 여러 바이어의 경쟁으로 값이 정해집니다." },
];
const ACCEPT = [
  { title: "다이아몬드", body: "가장 큰 알이 1캐럿 이상인 천연 다이아몬드. 작은 알 합계 2캐럿 이상도 받아요.", tag: "즉시 예상가" },
  { title: "색 보석", body: "루비, 사파이어, 에메랄드 등 1캐럿 이상. 산지와 처리 여부에 따라 값 차이가 커서 전문가가 직접 봅니다.", tag: "전문가 견적" },
  { title: "브랜드 주얼리·시계", body: "티파니, 까르띠에, 반클리프 아펠, 불가리, 롤렉스 등. 보증서나 영수증이 있으면 더 좋아요.", tag: "전문가 견적" },
];
const FAQ = [
  { q: "어떤 물건을 받나요?", a: "가장 큰 알이 1캐럿 이상인 천연 다이아몬드, 1캐럿 이상 색 보석(루비·사파이어·에메랄드 등), 주요 브랜드 주얼리를 받습니다. 랩그로운(합성) 다이아몬드와 금·은 제품만 있는 경우는 받지 않아요." },
  { q: "수수료는 얼마인가요?", a: "팔렸을 때만 낙찰가에서 수수료를 뺍니다. 낙찰가가 높을수록 요율이 낮아지며, 감정·촬영·보관·첫 반송 비용은 없습니다. 자세한 요율은 수수료 안내에서 확인하세요." },
  { q: "얼마나 걸리나요?", a: "물건이 도착하면 감정과 촬영을 거쳐 경매에 올리고, 입찰은 72시간 동안 받습니다. 해외 감정서가 새로 필요하면 그만큼 더 걸리며, 단계마다 예상 날짜를 알려 드려요." },
  { q: "중간에 취소할 수 있나요?", a: "감정 결과가 나오기 전까지는 언제든 무료로 취소하고 돌려받을 수 있어요. 경매가 시작되어 리저브 이상 입찰이 들어오면 판매가 확정되므로, 리저브는 신중하게 정해 주세요." },
];

export default async function Home() {
  const [s, prices] = await Promise.all([getSettings(), latestPublicPrices()]);
  const gold = prices.find((p) => p.metal === "GOLD");
  const tiers = s["fees.sellerTiers"];
  const c = s["site.contact"];
  const minRate = Math.min(...tiers.map((t) => t.bps)), maxRate = Math.max(...tiers.map((t) => t.bps));
  return (
    <>
      {/* hero */}
      <section className="relative -mt-[68px] overflow-hidden bg-[radial-gradient(55%_75%_at_78%_38%,#ead9d0_0%,transparent_62%),radial-gradient(45%_60%_at_58%_0%,#c9ced1_0%,transparent_70%),radial-gradient(40%_50%_at_100%_100%,#dccfc6_0%,transparent_70%)] pt-[68px]">
        <BrilliantArt className="pointer-events-none absolute -right-[48%] top-[78%] w-[105%] max-w-none -translate-y-1/2 opacity-35 sm:-right-[14%] sm:top-1/2 sm:w-[62%] sm:opacity-60 md:right-[2%] md:top-[52%] md:w-[40%] md:max-w-[560px] md:opacity-100" />
        <div className="wrap relative flex min-h-[560px] items-center py-16 md:min-h-[640px]">
          <div className="rise max-w-[640px]">
            <h1 className="text-[2.3rem] md:text-[3.35rem]">집에 있는 보석,<br />바이어 경쟁으로 제값에</h1>
            <p className="mt-6 max-w-lg text-[1.05rem] text-ink-2">
              한 곳의 매입가로 정하지 않습니다. 감정사가 확인한 내 보석에 전문 바이어가 72시간 동안 밀봉 입찰하고, 팔렸을 때만 수수료를 받습니다.
            </p>
            <p className="mt-10 font-semibold">무엇을 파시나요?</p>
            <div className="mt-4 flex flex-wrap gap-3">
              {FORMS.filter((f) => f.id !== "OTHER").map((f) => <Link key={f.id} href={`/sell?form=${f.id}`} className="chip chip-hero">{f.id === "LOOSE" ? "보석 알만" : f.label}</Link>)}
              <Link href="/sell?gem=BRANDED" className="chip chip-hero">명품 브랜드 주얼리·시계</Link>
            </div>
            <p className="hint mt-5">1분이면 예상가를 받아 볼 수 있어요 · 비용 없음</p>
          </div>
        </div>
      </section>

      {/* trust strip */}
      <section className="border-y border-line-soft">
        <div className="wrap flex flex-wrap items-center justify-between gap-x-10 gap-y-4 py-6">
          <p className="serif text-[1.05rem]">남대문에서 {STORE.years}년, {STORE.name}가 직접 운영합니다</p>
          <ul className="flex flex-wrap gap-x-8 gap-y-2 text-[.9rem] text-ink-2">
            {[["doc", "무료 예상가·무료 감정"], ["lock", "72시간 밀봉 입찰"], ["shield", "리저브 미달이면 판매 안 함"], ["coins", `수수료 ${pct(minRate)}~${pct(maxRate)}, 팔렸을 때만`]].map(([i, t]) => (
              <li key={t} className="flex items-center gap-2"><Icon name={i} size={18} className="shrink-0 text-ink-3" />{t}</li>
            ))}
          </ul>
        </div>
      </section>

      {/* difference */}
      <section className="wrap py-20 text-center md:py-28">
        <h2 className="text-[1.9rem] md:text-[2.55rem]">제값은 무엇이 다른가요?</h2>
        <p className="mx-auto mt-4 max-w-xl text-ink-2">매입 가게 한 곳이 부르는 값이 아니라, 경쟁이 정하는 값입니다.</p>
        <div className="mt-14 grid gap-x-12 gap-y-14 sm:grid-cols-2 lg:grid-cols-3">
          {DIFF.map((d) => (
            <div key={d.title} className="mx-auto max-w-[19rem]">
              <Sparkle className="mx-auto text-gold" />
              <h3 className="mt-4 text-[1.4rem]">{d.title}</h3>
              <p className="mt-3 text-[.95rem] text-ink-2">{d.body}</p>
            </div>
          ))}
        </div>
      </section>

      {/* steps */}
      <section className="bg-slate py-20 text-paper md:py-28">
        <div className="wrap text-center">
          <h2 className="text-[1.9rem] md:text-[2.55rem]">이용 방법</h2>
          <p className="serif mt-7 text-[1.25rem] tracking-[.18em] text-paper/90" aria-hidden>1 → 2 → 3 → 4 → 5</p>
        </div>
        <ol className="no-scrollbar mt-8 flex snap-x snap-mandatory gap-5 overflow-x-auto px-[max(1.5rem,calc(50vw-330px))] pb-2 md:gap-8">
          {STEPS.map((st, i) => (
            <li key={st.title} className="w-[86vw] max-w-[660px] shrink-0 snap-center rounded-xl bg-paper p-7 text-ink md:p-10">
              <div className="grid gap-4 md:grid-cols-[.8fr_1.2fr] md:gap-8">
                <h3 className="text-[1.6rem] leading-snug text-brand md:text-[1.8rem]">{st.title}</h3>
                <p className="text-[.97rem] text-ink-2">{st.body}</p>
              </div>
              <div className="mt-8 flex h-44 items-center justify-between overflow-hidden rounded-lg bg-[linear-gradient(120deg,#e9e4de_0%,#f6f3f0_45%,#e3e6e8_100%)] px-8 md:h-56 md:px-12">
                <span className="serif text-[5.5rem] font-light leading-none text-ink/25 md:text-[7.5rem]">{i + 1}</span>
                <Icon name={st.icon} size={72} className="text-ink/45 [&]:stroke-[1]" />
              </div>
            </li>
          ))}
        </ol>
        <p className="mt-4 text-center text-[.85rem] text-paper/60 md:hidden">옆으로 밀어서 다음 단계 보기</p>
        <div className="wrap mt-8 text-center"><Link href="/how-it-works" className="text-[.95rem] text-paper/85 underline underline-offset-4 hover:text-white">단계별로 자세히 보기</Link></div>
        <div className="wrap mt-14"><CtaCard title="내 보석, 얼마에 팔릴까요?" /></div>
      </section>

      {/* accept */}
      <section className="wrap py-20 md:py-28">
        <h2 className="text-center text-[1.9rem] md:text-[2.55rem]">이런 보석을 받습니다</h2>
        <div className="mt-12 grid gap-5 md:grid-cols-3">
          {ACCEPT.map((a) => (
            <div key={a.title} className="rounded-lg bg-white p-6 md:p-7">
              <span className="badge badge-dark">{a.tag}</span>
              <h3 className="mt-10 text-[1.55rem]">{a.title}</h3>
              <p className="mt-3 text-[.95rem] text-ink-2">{a.body}</p>
              <p className="mt-6 flex items-center gap-2 border-t border-line-soft pt-4 text-[.88rem] text-ink-2"><Sparkle size={15} className="text-ink" />{a.tag === "즉시 예상가" ? "1분 안에 예상 범위를 알려 드려요" : "전문가가 직접 보고 견적을 드려요"}</p>
            </div>
          ))}
        </div>
      </section>

      {/* fees */}
      <section className="border-t border-line-soft">
        <div className="wrap grid items-start gap-12 py-20 md:grid-cols-2 md:py-28">
          <div>
            <h2 className="text-[1.9rem] md:text-[2.4rem]">얼마가 남는지<br />미리 계산해 보세요</h2>
            <p className="mt-5 text-ink-2">수수료는 팔렸을 때 낙찰가에서 한 번만 뺍니다. 낙찰가가 높을수록 요율이 낮아져요.</p>
            <table className="table mt-7 !text-[.95rem]">
              <thead><tr><th>낙찰가</th><th className="!text-right">수수료율</th></tr></thead>
              <tbody>
                {tiers.map((t, i) => (
                  <tr key={i}>
                    <td>{t.upTo === null ? `${(tiers[i - 1]?.upTo ?? 0) / 10_000 > 0 ? ((tiers[i - 1].upTo as number) / 10_000).toLocaleString("ko-KR") + "만 원 초과" : "전체"}` : `${(t.upTo / 10_000).toLocaleString("ko-KR")}만 원 이하`}</td>
                    <td className="tnum text-right font-bold">{pct(t.bps)}</td>
                  </tr>
                ))}
              </tbody>
            </table>
            <Link href="/fees" className="mt-6 inline-flex items-center gap-2 text-[.95rem] text-brand underline-offset-4 hover:underline">수수료 자세히 보기 <Icon name="arrow" size={18} /></Link>
          </div>
          <FeeCalculator tiers={tiers} />
        </div>
      </section>

      {/* who runs it */}
      <section className="wrap pb-20 md:pb-28">
        <h2 className="text-center text-[1.9rem] md:text-[2.55rem]">남대문에서 {STORE.years}년, {STORE.name}가 직접 합니다</h2>
        <div className="mt-12 grid overflow-hidden rounded-lg border border-line md:grid-cols-2">
          <div className="flex flex-col p-7 md:p-10">
            <p className="serif text-[1.3rem] leading-relaxed md:text-[1.45rem]">신청은 온라인으로 하시지만, 보석을 받고, 확인하고, 돌려 드리는 일은 실제 매장에서 사람이 합니다.</p>
            <p className="mt-5 text-[.97rem] text-ink-2">제값은 남대문시장에서 {STORE.years}년 동안 보석을 사고팔아 온 {STORE.name}에서 시작했습니다. 남대문에서 오래 거래해 온 보석·시계 전문 바이어들이 입찰에 참여합니다.</p>
            <ul className="mt-6 space-y-2 text-[.95rem] text-ink-2">
              <li className="flex gap-2"><Icon name="check" size={18} className="mt-1 shrink-0 text-brand" />택배가 불안하시면 매장에 가져오세요. 보는 앞에서 확인하고 봉인합니다.</li>
              <li className="flex gap-2"><Icon name="check" size={18} className="mt-1 shrink-0 text-brand" />화면이 어려우면 매니저가 전화로 함께 진행해 드려요.</li>
            </ul>
            <div className="mt-auto pt-8">
              <p className="font-semibold">{STORE.name}</p>
              <p className="text-[.9rem] text-ink-2">{STORE.address}</p>
              <div className="mt-4 flex flex-wrap gap-2">
                <a href={STORE.naverMap} target="_blank" rel="noopener noreferrer" className="btn btn-ghost btn-sm">네이버 지도에서 보기</a>
                <a href={STORE.kakaoMap} target="_blank" rel="noopener noreferrer" className="btn btn-ghost btn-sm">카카오맵에서 보기</a>
              </div>
            </div>
          </div>
          <figure className="relative min-h-[300px] border-t border-line md:border-l md:border-t-0">
            {/* eslint-disable-next-line @next/next/no-img-element */}
            <img src="/store/map.webp" alt={`${STORE.name} 위치 지도. ${STORE.address}`} width={1100} height={620} loading="lazy" className="absolute inset-0 h-full w-full object-cover" />
            <figcaption className="absolute bottom-0 right-0 bg-white/85 px-2 py-0.5 text-[.7rem] text-ink-2">지도 © OpenStreetMap contributors</figcaption>
          </figure>
        </div>
      </section>

      {(s["toggle.appraisalEnabled"] || gold) && (
        <section className="wrap grid gap-5 pb-20 md:grid-cols-2 md:pb-28">
          {s["toggle.appraisalEnabled"] && (
            <Link href="/appraisal" className="group rounded-lg bg-white p-7 md:p-9">
              <p className="eyebrow">감정 대행</p>
              <p className="serif mt-3 text-[1.45rem] leading-snug">팔 생각은 없고,<br />무엇인지만 알고 싶으신가요?</p>
              <p className="mt-3 text-[.95rem] text-ink-2">감정원에 대신 맡겨 감정서와 함께 돌려 드려요. 비용은 맡기기 전에 먼저 알려 드립니다.</p>
              <p className="mt-6 inline-flex items-center gap-2 text-[.95rem] text-brand group-hover:underline">감정 대행 알아보기 <Icon name="arrow" size={18} /></p>
            </Link>
          )}
          {gold && (
            <Link href="/prices" className="group rounded-lg bg-white p-7 md:p-9">
              <p className="eyebrow">{s["toggle.goldBuyEnabled"] ? "금 시세·매입" : "금 시세"}</p>
              <p className="serif tnum mt-3 text-[1.45rem] leading-snug">순금 1g<br />{gold.pricePerGram.toLocaleString("ko-KR")}원</p>
              <p className="mt-3 text-[.95rem] text-ink-2">{dateTimeKst(new Date(gold.asOf))} 기준.{s["toggle.goldBuyEnabled"] ? " 금은 남대문 매장에서 보는 앞에서 달아 바로 사 드립니다." : " 금 장신구가 순금으로 얼마쯤인지 계산해 보세요."}</p>
              <p className="mt-6 inline-flex items-center gap-2 text-[.95rem] text-brand group-hover:underline">{s["toggle.goldBuyEnabled"] ? "금값 계산하고 방문 예약하기" : "금 장신구 계산해 보기"} <Icon name="arrow" size={18} /></p>
            </Link>
          )}
        </section>
      )}

      {/* faq */}
      <section className="bg-slate py-20 text-paper md:py-28">
        <div className="wrap">
          <h2 className="text-center text-[1.9rem] md:text-[2.55rem]">자주 묻는 질문</h2>
          <div className="mt-12 border-t border-paper/15">
            {FAQ.map((f) => (
              <details key={f.q} className="group border-b border-paper/15">
                <summary className="serif flex min-h-[72px] items-center justify-between gap-6 py-4 text-[1.2rem] text-[#c9d8e4] md:text-[1.4rem]">{f.q}
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round" aria-hidden className="shrink-0 transition-transform group-open:rotate-180"><path d="m5 9 7 7 7-7" /></svg>
                </summary>
                <p className="max-w-3xl pb-7 text-[.98rem] text-paper/80">{f.a}</p>
              </details>
            ))}
          </div>
          <div className="mt-10 flex flex-wrap items-center justify-center gap-3">
            <Link href="/faq" className="btn btn-ghost btn-sm">질문 더 보기</Link>
            <CallbackButton screen="home" phone={c.phone} smsPhone={c.smsPhone} hours={c.hours} />
          </div>
        </div>
      </section>
    </>
  );
}

```


---
## 파일: src/app/(site)/how-it-works/page.tsx

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { CtaBand, PageHero } from "@/components/site-chrome";
import { Icon } from "@/components/brand";

export const metadata: Metadata = { title: "이용 방법", description: "무료 예상가부터 감정, 72시간 밀봉 입찰, 정산까지 제값의 판매 과정을 단계별로 안내합니다." };

const STEPS = [
  { icon: "doc", title: "무료 예상가 받기", time: "1분", body: ["보석 종류, 무게, 등급을 고르면 수수료를 뺀 예상 범위를 알려 드려요.", "색 보석과 브랜드 주얼리처럼 값 차이가 큰 물건은 숫자를 억지로 내지 않고, 전문가가 직접 보고 24시간 안에 견적을 보냅니다.", "예상가는 실물을 보기 전 참고 범위입니다. 그래서 범위를 보수적으로 잡습니다."] },
  { icon: "truck", title: "보내기", time: "예약한 날", body: ["서울 남대문 매장(성명사)에 직접 오시면 감정사가 그 자리에서 확인하고, 내 앞에서 봉인합니다.", "택배는 보험 한도 안의 물건만 받습니다. 한도를 넘는 고액품은 매장 방문으로 안내드려요.", "배송비와 보험료는 받지 않습니다."] },
  { icon: "eye", title: "감정·촬영", time: "도착 후", body: ["감정사가 무게, 등급, 천연 여부를 확인하고 내가 알려 준 내용과 대조합니다.", "해외 바이어에게 필요한 감정서가 없으면 감정서 발급을 진행합니다. 이 단계가 있으면 기간이 더 걸려요.", "감정 결과가 나오기 전까지는 언제든 무료로 취소하고 돌려받을 수 있습니다."] },
  { icon: "shield", title: "리저브 정하기", time: "감정 직후", body: ["감정 결과를 바탕으로 추천 리저브(이 금액 아래로는 팔지 않는 최저 판매가)를 알려 드려요.", "리저브는 판매자가 직접 정합니다. 화면에서 리저브를 바꾸면 손에 남는 돈이 바로 다시 계산됩니다.", "리저브 이상 입찰이 들어오면 자동으로 판매가 확정되고 취소할 수 없습니다. 신중하게 정해 주세요."] },
  { icon: "gavel", title: "72시간 밀봉 입찰", time: "3일", body: ["심사를 거친 국내외 전문 바이어가 사진과 감정 내용을 보고 입찰합니다.", "바이어는 다른 바이어의 입찰 금액도, 입찰 수도 볼 수 없습니다. 각자 낼 수 있는 값을 적어 냅니다.", "판매자는 관심 바이어 수와 들어온 입찰을 바로 볼 수 있어요. 바이어 이름 대신 ‘홍콩 바이어 A’처럼 표시합니다."] },
  { icon: "coins", title: "결과와 정산", time: "마감 후", body: ["최고 입찰이 리저브 이상이면 판매가 확정됩니다.", "리저브에 못 미치면 최고 입찰을 받을지, 거절하고 돌려받을지 고릅니다. 거절해도 비용이 없고 첫 반송은 무료예요.", "바이어 입금이 확인되면 수수료를 뺀 금액을 본인 명의 계좌로 보내 드립니다."] },
];

export default function HowItWorks() {
  return (
    <>
      <PageHero eyebrow="이용 방법" title="예상가부터 정산까지 이렇게 진행돼요" lead="단계가 바뀔 때마다 알려 드리고, 다음 단계가 언제쯤인지 늘 보여 드립니다. 화면이 어려우면 매니저가 전화로 함께 진행해요." />
      <section className="wrap-narrow py-12 md:py-16">
        <ol className="relative space-y-6 before:absolute before:left-[21px] before:top-4 before:h-[calc(100%-2rem)] before:w-px before:bg-line">
          {STEPS.map((s, i) => (
            <li key={s.title} className="relative flex gap-5">
              <span className="z-10 flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-brand text-white shadow-[0_0_0_6px_var(--color-paper)]"><Icon name={s.icon} size={22} /></span>
              <div className="card flex-1 p-6">
                <div className="flex flex-wrap items-baseline justify-between gap-2">
                  <h2 className="text-[1.2rem] font-extrabold"><span className="tnum mr-2 text-gold">{i + 1}</span>{s.title}</h2>
                  <span className="badge">{s.time}</span>
                </div>
                <ul className="mt-3 space-y-2 text-[.97rem] text-ink-2">
                  {s.body.map((b) => <li key={b} className="flex gap-2"><Icon name="check" size={18} className="mt-1 shrink-0 text-brand" />{b}</li>)}
                </ul>
              </div>
            </li>
          ))}
        </ol>
        <div className="mt-10 grid gap-3 sm:grid-cols-2">
          <Link href="/fees" className="card p-5 font-bold hover:border-brand/40">수수료 안내 <span className="mt-1 block text-[.92rem] font-normal text-ink-2">얼마가 남는지 미리 계산해 보세요.</span></Link>
          <Link href="/protection" className="card p-5 font-bold hover:border-brand/40">판매자 보호 <span className="mt-1 block text-[.92rem] font-normal text-ink-2">내 보석이 단계마다 어떻게 지켜지는지.</span></Link>
        </div>
      </section>
      <CtaBand />
    </>
  );
}

```


---
## 파일: src/app/(site)/fees/page.tsx

```tsx
import type { Metadata } from "next";
import { CtaBand, PageHero } from "@/components/site-chrome";
import { FeeCalculator } from "@/components/fee-calculator";
import { getSettings } from "@/server/settings";
import { pct } from "@/lib/format";

export const metadata: Metadata = { title: "수수료", description: "제값 수수료는 팔렸을 때만, 낙찰가 전체에 한 가지 요율로 적용합니다. 감정·촬영·보관·첫 반송은 무료입니다." };

const man = (n: number) => `${(n / 10_000).toLocaleString("ko-KR")}만 원`;

export default async function FeesPage() {
  const s = await getSettings();
  const tiers = s["fees.sellerTiers"];
  return (
    <>
      <PageHero eyebrow="수수료" title="팔렸을 때만, 한 번만 받습니다" lead="수수료는 낙찰가에서 한 번 뺍니다. 그 밖에 판매자가 내는 돈은 없어요. 모든 화면에서 수수료를 뺀 금액을 먼저 보여 드립니다." />
      <section className="wrap grid items-start gap-10 py-12 md:grid-cols-2 md:py-16">
        <div>
          <h2 className="text-[1.4rem] font-extrabold">판매 수수료</h2>
          <table className="table mt-4 !text-[1rem]">
            <thead><tr><th>낙찰가</th><th className="!text-right">수수료율</th></tr></thead>
            <tbody>
              {tiers.map((t, i) => (
                <tr key={i}>
                  <td>{t.upTo === null ? (i > 0 && tiers[i - 1].upTo ? `${man(tiers[i - 1].upTo as number)} 초과` : "전체") : `${man(t.upTo)} 이하`}</td>
                  <td className="tnum text-right text-[1.1rem] font-extrabold">{pct(t.bps)}</td>
                </tr>
              ))}
            </tbody>
          </table>
          <p className="hint mt-3">요율은 낙찰가 전체에 한 가지로 적용합니다(구간별로 나눠 계산하지 않아요). 부가가치세는 포함하지 않은 요율입니다.</p>

          <h2 className="mt-10 text-[1.4rem] font-extrabold">판매자가 내지 않는 것</h2>
          <ul className="mt-4 divide-y divide-line-soft rounded-2xl border border-line bg-white text-[.97rem]">
            {[["예상가·전문가 견적", "0원"], ["감정·촬영·금고 보관", "0원"], ["보내는 배송비·운송 보험", "0원"], ["팔리지 않았을 때 수수료", "0원"], ["첫 반송", "0원"], ["감정 결과 전 취소", "0원"]].map(([k, v]) => (
              <li key={k} className="flex justify-between px-5 py-3.5"><span className="text-ink-2">{k}</span><b className="tnum">{v}</b></li>
            ))}
          </ul>
          <details className="mt-4 rounded-2xl border border-line bg-white px-5">
            <summary className="flex min-h-[56px] items-center justify-between font-bold">비용이 생길 수 있는 경우<span className="text-ink-3">＋</span></summary>
            <ul className="space-y-2 pb-5 text-[.95rem] text-ink-2">
              <li>· 돌려받은 뒤 다시 보내고 또 반송하는 경우, 두 번째 반송부터는 실비를 안내드릴 수 있어요.</li>
              <li>· 반송·수령 안내 뒤 60일 동안 연락이 닿지 않으면 약관에 따라 보관료가 생길 수 있어요.</li>
              <li>· 해당하는 경우 사전에 금액을 알려 드리고, 동의 없이 청구하지 않습니다.</li>
            </ul>
          </details>
          <h2 className="mt-10 text-[1.4rem] font-extrabold">바이어가 내는 수수료</h2>
          <p className="mt-2 text-ink-2">바이어는 낙찰가와 별도로 {pct(s["fees.buyerBps"])}의 수수료를 냅니다. 판매자가 받는 돈에서 빠지지 않아요.</p>
        </div>
        <div className="md:sticky md:top-24"><FeeCalculator tiers={tiers} /></div>
      </section>
      <CtaBand />
    </>
  );
}

```


---
## 파일: src/app/(site)/appraisal/page.tsx

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { notFound } from "next/navigation";
import { PageHero } from "@/components/site-chrome";
import { Icon } from "@/components/brand";
import { LoanInterestForm } from "@/components/loan-interest-form";
import { getSettings } from "@/server/settings";
import { STORE } from "@/domain/store";

export const metadata: Metadata = { title: "감정 대행", description: "팔지 않아도 됩니다. 가지고 계신 보석을 감정원에 대신 맡겨 감정서를 받아 드립니다." };

// Appraisal agency (owner request 2026-12-07): the customer keeps the stone; 제값 carries it to a grading lab and back.
// [가정] Lab fees and the handling fee are not fixed yet, so no amount is shown: the manager quotes before anything is sent.
const STEPS = [
  { title: "신청하기", body: "아래에 연락처와 보석 종류만 남겨 주세요. 1분이면 됩니다." },
  { title: "매니저가 연락드려요", body: "어느 감정원이 맞는지, 비용과 기간이 얼마나 되는지 먼저 알려 드립니다. 듣고 나서 결정하시면 됩니다." },
  { title: "보석 맡기기", body: "남대문 매장(성명사)에 직접 가져오시거나 보험이 적용되는 택배로 보내 주세요. 받는 즉시 무게와 상태를 확인해 접수증을 드립니다." },
  { title: "감정원에서 감정", body: "제값이 감정원에 접수하고, 끝나면 찾아옵니다. 진행 상황은 문자로 알려 드려요." },
  { title: "감정서와 함께 돌려받기", body: "보석과 감정서를 함께 돌려 드립니다. 팔고 싶어지면 그대로 경매로 이어갈 수도 있어요." },
];
const WHEN = [
  ["물려받았거나 선물받은 보석이 진짜인지, 어떤 등급인지 알고 싶을 때", "gem"],
  ["감정서를 잃어버렸거나 오래돼서 새로 받고 싶을 때", "doc"],
  ["보험 가입, 상속·증여 정리처럼 근거 서류가 필요할 때", "shield"],
  ["언젠가 팔 생각이라 미리 준비해 두고 싶을 때", "check"],
] as const;

// Why an appraisal can change the price. These are explanations of typical situations, NOT trade records:
// 제값 has no completed cases yet, and invented "before/after" amounts would be fake testimonials (README: no made-up records).
// Replace with real, consented cases (with amounts) once they exist.
const WHY = [
  { tag: "감정서가 없던 다이아 반지", before: "등급을 알 수 없어 바이어가 가장 낮은 등급을 가정하고 값을 부릅니다.", after: "색·투명도 등급이 문서로 확인되면 바이어가 그 등급에 맞는 값을 부를 수 있습니다." },
  { tag: "매장 보증서만 있던 보석", before: "판매한 곳이 써 준 보증서는 다른 바이어가 그대로 믿기 어렵습니다.", after: "국제적으로 통용되는 감정서가 있으면 해외 바이어도 실물을 보지 않고 입찰할 수 있어 경쟁이 늘어납니다." },
  { tag: "루비·사파이어 같은 색 보석", before: "산지와 열처리 여부를 모르면 처리한 돌로 보고 값을 매깁니다.", after: "처리하지 않은 돌로 확인되면 같은 크기라도 평가가 크게 달라집니다." },
];

export default async function AppraisalPage() {
  const s = await getSettings();
  if (!s["toggle.appraisalEnabled"]) notFound();
  return (
    <>
      <PageHero eyebrow="감정 대행" title="팔지 않아도 괜찮아요. 감정서만 받아 드립니다" lead="가지고 계신 보석을 전문 감정원에 대신 맡기고, 감정서와 함께 돌려 드리는 서비스입니다. 감정원을 고르고, 접수하고, 찾아오는 일을 제값이 대신합니다." />
      <section className="wrap grid items-start gap-10 py-12 md:grid-cols-[1fr_1.05fr] md:py-16">
        <div>
          <h2 className="text-[1.3rem] font-extrabold">이럴 때 쓰세요</h2>
          <ul className="mt-4 space-y-3 text-[.97rem]">
            {WHEN.map(([t, icon]) => (
              <li key={t} className="flex gap-3"><Icon name={icon} size={20} className="mt-0.5 shrink-0 text-brand" /><span className="text-ink-2">{t}</span></li>
            ))}
          </ul>

          <h2 className="mt-10 text-[1.3rem] font-extrabold">이렇게 진행돼요</h2>
          <ol className="mt-4 space-y-3">
            {STEPS.map((st, i) => (
              <li key={st.title} className="card flex gap-4 p-5">
                <span className="tnum flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-brand font-extrabold text-white">{i + 1}</span>
                <div><p className="font-extrabold">{st.title}</p><p className="mt-1 text-[.95rem] text-ink-2">{st.body}</p></div>
              </li>
            ))}
          </ol>

          <div className="mt-8 rounded-2xl border border-gold/30 bg-gold-soft p-5 text-[.95rem] text-ink-2">
            <p className="font-extrabold text-ink">비용은 맡기기 전에 먼저 알려 드려요</p>
            <p className="mt-2">감정 비용은 보석 종류와 무게, 감정원에 따라 달라집니다. 신청하시면 매니저가 정확한 금액과 걸리는 기간을 먼저 안내하고, 동의하신 뒤에만 진행합니다. 안내만 받고 진행하지 않으셔도 비용은 없습니다.</p>
          </div>
          <div className="mt-4 rounded-2xl border border-line bg-white p-5 text-[.92rem] text-ink-2">
            <p className="font-extrabold text-ink">알아 두세요</p>
            <ul className="mt-2 list-disc space-y-1 pl-5">
              <li>감정서는 감정원이 발급합니다. 등급과 결과는 감정원이 정하며 제값이 바꾸거나 보장할 수 없습니다.</li>
              <li>감정서에는 판매 가격이 적히지 않습니다. 팔면 얼마쯤 받을 수 있는지 궁금하시면 <Link href="/sell" className="font-semibold text-brand underline">무료 예상가</Link>를 받아 보세요.</li>
              <li>맡기신 보석은 감정이 끝나면 그대로 돌려 드립니다. 판매를 권하지 않습니다.</li>
              <li>매장: {STORE.address} {STORE.name}</li>
            </ul>
          </div>
        </div>
        <div className="md:sticky md:top-24"><LoanInterestForm kind="APPRAISAL" /></div>
      </section>
      <section className="border-t border-line-soft bg-paper-deep/40">
        <div className="wrap py-12 md:py-16">
          <p className="eyebrow">감정이 값을 바꾸는 경우</p>
          <h2 className="mt-2 text-[1.5rem] font-extrabold md:text-[1.8rem]">같은 보석인데, 감정서가 있으면 왜 더 받을까요?</h2>
          <p className="mt-3 max-w-2xl text-ink-2">바이어는 확인되지 않은 부분을 가장 나쁜 쪽으로 가정하고 값을 부릅니다. 감정은 그 불확실함을 없애 주는 일이에요.</p>
          <div className="mt-8 grid gap-4 md:grid-cols-3">
            {WHY.map((w) => (
              <article key={w.tag} className="card p-6">
                <span className="badge badge-gold">예시</span>
                <h3 className="mt-3 text-[1.1rem] font-extrabold">{w.tag}</h3>
                <dl className="mt-4 space-y-3 text-[.95rem]">
                  <div><dt className="font-bold text-ink-3">감정 전</dt><dd className="mt-1 text-ink-2">{w.before}</dd></div>
                  <div className="rounded-xl bg-brand-tint p-3"><dt className="font-bold text-brand">감정 후</dt><dd className="mt-1 text-ink">{w.after}</dd></div>
                </dl>
              </article>
            ))}
          </div>
          <p className="hint mt-6 max-w-3xl">위 내용은 이해를 돕기 위한 설명이며 실제 거래 사례가 아닙니다. 감정 결과가 기대보다 낮게 나오면 값이 내려갈 수도 있습니다. 서비스를 시작한 뒤에는 동의받은 실제 사례로 바꿔 보여 드리겠습니다.</p>
        </div>
      </section>
    </>
  );
}

```


---
## 파일: src/app/(site)/prices/page.tsx

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import { PageHero } from "@/components/site-chrome";
import { GoldCalculator } from "@/components/gold-calculator";
import { latestPublicPrices, publicHistory } from "@/server/prices";
import { METALS } from "@/domain/metal";
import { dateTimeKst } from "@/lib/format";
import { getSettings } from "@/server/settings";
import { LoanInterestForm } from "@/components/loan-interest-form";
import { Icon } from "@/components/brand";
import { STORE } from "@/domain/store";

export const metadata: Metadata = { title: "금 시세", description: "금·백금·은 g당 시세, 금 장신구 순금 환산 계산기, 남대문 매장 방문 금 매입 안내." };

function Spark({ points }: { points: number[] }) {
  if (points.length < 2) return null;
  const min = Math.min(...points), max = Math.max(...points), span = max - min || 1;
  const d = points.map((v, i) => `${i === 0 ? "M" : "L"}${((i / (points.length - 1)) * 200).toFixed(1)},${(36 - ((v - min) / span) * 32).toFixed(1)}`).join(" ");
  return <svg viewBox="0 0 200 40" className="mt-3 h-10 w-full" aria-hidden><path d={d} fill="none" stroke="#a9792b" strokeWidth="2" strokeLinejoin="round" strokeLinecap="round" /></svg>;
}

export default async function PricesPage() {
  const [prices, s] = await Promise.all([latestPublicPrices(), getSettings()]);
  const buy = s["toggle.goldBuyEnabled"];
  const gold = prices.find((p) => p.metal === "GOLD");
  const history = gold ? await publicHistory("GOLD") : [];
  return (
    <>
      <PageHero eyebrow="금 시세" title="오늘 금값, g으로 바로 보기" lead={buy ? "금·백금·은의 g당 시세를 보고, 갖고 계신 금이 얼마쯤인지 계산해 보세요. 금은 남대문 매장에서 바로 사 드립니다." : "금·백금·은의 g당 시세와, 갖고 계신 금 장신구가 순금으로 얼마쯤인지 계산해 볼 수 있어요."} />
      <section className="wrap py-12 md:py-16">
        {prices.length === 0 ? (
          <div className="card mx-auto max-w-xl p-8 text-center">
            <p className="text-[1.15rem] font-extrabold">시세 제공을 준비하고 있어요</p>
            <p className="mt-2 text-ink-2">시세를 준비하는 대로 이 페이지에 표시합니다.</p>
            <Link href="/sell" className="btn btn-primary mt-6">다이아·보석 예상가 받기</Link>
          </div>
        ) : (
          <div className="grid items-start gap-8 md:grid-cols-[1fr_1.05fr]">
            <div className="space-y-3">
              {prices.map((p) => (
                <div key={p.metal} className="card p-6">
                  <div className="flex items-baseline justify-between gap-3">
                    <p className="font-bold text-ink-2">{METALS.find((m) => m.id === p.metal)!.label} <span className="font-normal text-ink-3">순도 99.9% 기준</span></p>
                    {p.stale && <span className="badge badge-gold">최근 값 아님</span>}
                  </div>
                  <p className="tnum mt-1 text-[1.9rem] font-extrabold">{p.pricePerGram.toLocaleString("ko-KR")}<span className="ml-1 text-[1rem] font-bold text-ink-2">원/g</span></p>
                  {p.metal === "GOLD" && <Spark points={history.map((h) => h.pricePerGram)} />}
                  <p className="hint mt-2">{dateTimeKst(new Date(p.asOf))} 기준 · VAT 미포함</p>
                </div>
              ))}
              <div className="rounded-2xl border border-line bg-white p-5 text-[.95rem] text-ink-2">
                {buy ? (
                  <>
                    <p className="font-bold text-ink">금은 남대문 매장에서 바로 사 드려요</p>
                    <p className="mt-1">금 장신구, 돌반지, 골드바는 경매가 아니라 {STORE.name} 매장에서 직접 매입합니다. 다이아몬드나 색 보석이 함께 있으면 보석은 경매로 따로 도와드려요.</p>
                    <div className="mt-3 flex flex-wrap gap-2"><a href="#sell-gold" className="btn btn-primary btn-sm">매장 방문 예약</a><Link href="/sell" className="btn btn-ghost btn-sm">보석 예상가 받기</Link></div>
                  </>
                ) : (
                  <>
                    <p className="font-bold text-ink">제값은 금을 매입하지 않아요</p>
                    <p className="mt-1">이 페이지는 참고용 시세 안내입니다. 1캐럿 이상 다이아몬드, 루비·사파이어 같은 색 보석, 브랜드 주얼리는 경매로 판매를 도와드립니다.</p>
                    <Link href="/sell" className="btn btn-ghost btn-sm mt-3">보석 예상가 받기</Link>
                  </>
                )}
              </div>
            </div>
            {gold && <GoldCalculator pricePerGram={gold.pricePerGram} asOfText={dateTimeKst(new Date(gold.asOf))} />}
          </div>
        )}
      </section>
      {buy && (
        <section id="sell-gold" className="scroll-mt-20 border-t border-line-soft bg-paper-deep/50 py-14 md:py-20">
          <div className="wrap grid items-start gap-10 md:grid-cols-[1fr_1.05fr]">
            <div>
              <p className="eyebrow">금 매입</p>
              <h2 className="mt-2 text-[1.7rem] font-extrabold md:text-[2.1rem]">금은 매장에서,<br />보는 앞에서 달아 드립니다</h2>
              <p className="mt-4 text-ink-2">금은 택배로 받지 않습니다. {STORE.area} {STORE.name} 매장에 가져오시면 보는 앞에서 무게와 순도를 확인하고, 그날 시세를 기준으로 매입 금액을 알려 드립니다.</p>
              <ol className="mt-7 space-y-5">
                {[
                  ["방문 예약", "오른쪽에서 신청하시면 매니저가 전화로 날짜와 시간을 정해 드려요."],
                  ["보는 앞에서 확인", "저울에 올리는 것부터 순도 확인까지 손님이 보는 앞에서 합니다."],
                  ["금액 안내", "그날 금 시세와 무게, 순도로 계산한 매입 금액을 알려 드립니다. 위 계산기로 미리 가늠해 보실 수 있어요."],
                  ["결정은 손님이", "금액이 마음에 들지 않으면 그대로 가져가시면 됩니다. 확인 비용은 없습니다."],
                ].map(([t, d], i) => (
                  <li key={t} className="flex gap-4">
                    <span className="tnum flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-brand font-extrabold text-white">{i + 1}</span>
                    <div><p className="font-extrabold">{t}</p><p className="mt-1 text-[.97rem] text-ink-2">{d}</p></div>
                  </li>
                ))}
              </ol>
              <div className="mt-8 rounded-2xl border border-line bg-white p-5 text-[.95rem] text-ink-2">
                <p className="flex items-center gap-2 font-bold text-ink"><Icon name="shield" size={20} className="text-brand" />매장 위치</p>
                <p className="mt-1">{STORE.address} {STORE.name}</p>
                <p className="mt-3 text-[.88rem] text-ink-3">계산기 금액은 순금 환산 참고값입니다. 실제 매입 금액은 매장에서 실물을 확인한 뒤 정해지며, 큐빅이나 보석, 다른 금속이 섞인 부분은 무게에서 빠집니다.</p>
              </div>
            </div>
            <div className="md:sticky md:top-24"><LoanInterestForm kind="GOLD_BUY" /></div>
          </div>
        </section>
      )}
    </>
  );
}

```
