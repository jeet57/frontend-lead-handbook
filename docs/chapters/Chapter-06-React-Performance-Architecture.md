# Chapter 6 — React Performance & Architecture

> **Navigation:** [Contents](#contents) · [6.1](#t6-1) · [6.2](#t6-2) · [6.3](#t6-3) · [6.4](#t6-4) · [6.5](#t6-5) · [6.6](#t6-6) · [6.7](#t6-7) · [6.8](#t6-8) · [6.9](#t6-9) · [6.10](#t6-10) · [6.11](#t6-11) · [6.12](#t6-12) · [6.13](#t6-13) · [6.14](#t6-14) · [6.15](#t6-15) · [6.16](#t6-16) · [6.17](#t6-17) · [6.18](#t6-18) · [Recap](#recap) · [Verification notes](#verification)

# Lead / Staff Frontend Engineering Handbook

# CHAPTER 6: React Performance & Architecture

> **Language rule:** explanations Hinglish mein (technical terms English mein). **Point 12 ("Senior / Lead / Staff-Level Interview Explanation") har topic ka pure English hai** taaki seedha interview mein bol sako.
>
> **Per-topic structure (13 points):** 1 Conceptual Explanation · 2 Why It Exists · 3 Internal Working · 4 ASCII Diagrams · 5 Production-Grade Code · 6 Enterprise Scenarios · 7 Common Mistakes · 8 Performance · 9 Security · 10 Alternatives & Trade-Offs · 11 Best Practices & When NOT to Use · 12 Interview Explanation · 13 Official Docs & Further Reading

> **Notes on this file:** (1) Parts 1–6 ko ek file me combine kiya gaya hai. (2) Master TOC ki exact Chapter 6 listing load nahi thi, isliye numbering Chapter 2 ke forward references (**6.2** inputs, **6.4** memoization, **6.6** bundles/code-splitting, **6.15** virtualization) se anchor ki gayi hai. (3) Chapter 5 ka topic-wise numbering load nahi tha, isliye Ch 5 links `→ 5.x` rakhe gaye hain. (4) **Part 1 correction applied:** 6.1 code (a) me Vite 8 ke liye `build.minify` fix kiya gaya hai (`'esbuild'` ki jagah default). (5) Last verified: December 15, 2026.

### Terminology locks (Chapters 1–2 locks apply, with these additions)

- **render** (alone) = React ka *render phase*: component functions ko call karna aur output compare karna. Isme DOM touch nahi hota. Browser ka style/layout/paint hamesha "**browser rendering**" ya "**rendering pipeline**" (Ch 2) kehlayega.
- **commit** = React ka commit phase: DOM mutations + layout effects. **passive effects** = `useEffect` callbacks.
- **re-render** = kisi component function ka dobara call hona. **wasted render** = aisa render jiska output pichhle jaisa hi ho.
- **bailout** = React ka kisi subtree ka kaam skip karna (same element reference, `memo`, no pending work).
- **urgent update** = discrete input jaisa blocking-priority update. **transition update** = `startTransition` ya `useDeferredValue` se non-blocking update.
- **store** = React ke bahar ki state (Redux, Zustand, custom). **selector** = store state se derived slice nikaalne wala function. **snapshot** = `useSyncExternalStore` ka `getSnapshot` return value.
- **interaction** aur INP phases (input delay, processing, presentation delay) Ch 2.8 ke hisaab se.

<a id="contents"></a>
### Chapter 6 contents

| # | Topic |
|---|---|
| [6.1](#t6-1) | React Performance Mental Model & Profiling Methodology |
| [6.2](#t6-2) | State Placement, Composition, Context Splitting & Input Performance |
| [6.3](#t6-3) | External Stores, Selectors & `useSyncExternalStore` |
| [6.4](#t6-4) | Memoization (`memo`, `useMemo`, `useCallback`) & React Compiler |
| [6.5](#t6-5) | Concurrent Rendering in Practice: Transitions, Deferred Values, Suspense, `<Activity>` |
| [6.6](#t6-6) | Bundle Optimization, Code Splitting, Tree Shaking, Lazy Loading |
| [6.7](#t6-7) | Lists, Keys, Reconciliation Cost & Large-Tree Rendering |
| [6.8](#t6-8) | Effects, Subscriptions & Async Correctness (`useEffectEvent`, races, cleanup) |
| [6.9](#t6-9) | Animation & Gesture Performance in React (FLIP, View Transitions, motion libs) |
| [6.10](#t6-10) | Component Architecture: Composition, Compound Components, Headless UI, Hook Design |
| [6.11](#t6-11) | Frontend DDD & Modularity: Bounded Contexts, Feature Slices, Dependency Rules |
| [6.12](#t6-12) | Scaling the Codebase: Monorepos, Boundary Enforcement, Ownership |
| [6.13](#t6-13) | Data-Intensive UI I: Real-Time Pipelines (WebSocket → Worker → Store → Render) |
| [6.14](#t6-14) | Data-Intensive UI II: Canvas vs SVG vs DOM vs WebGL/WebGPU |
| [6.15](#t6-15) | Virtualization & Windowing Internals |
| [6.16](#t6-16) | Big Data Grids: Architecture, Server-Side Models, Editing, A11y |
| [6.17](#t6-17) | Memory Management in React Apps |
| [6.18](#t6-18) | Performance Governance: Budgets, CI Guards, Regression Playbooks |
| [Recap](#recap) | Mental models, cross-references |
| [Verification](#verification) | Verification notes |

### Version baseline (verified December 2026)

- React 19.3 **September 9, 2026** ko aaya; 19.3.1 (14 Oct 2026) latest hai. React 20 announce nahi hua (search results ke hisaab se).
- React Compiler 1.0 October 2025 me stable hua aur React 17+ ke saath compatible hai.
- React 19.2 (Oct 1, 2025) ne `<Activity />`, `useEffectEvent`, `cacheSignal` aur Performance Tracks add kiye. 19.3 ne `<ViewTransition>` aur Fragment Refs ko stable banaya.
- **19.3 changelog ke perf-relevant items:** Transitions ab independently render hote hain, `resize` event updates next frame tak batch hote hain, `useSyncExternalStore` ke hidden `<Activity>` me miss hue store mutations ka fix, `useDeferredValue` "stuck on old value" bug fix.
- Vite 8 (stable 12 March 2026) Rolldown + Oxc par chalta hai; `build.rollupOptions` ka naam `rolldownOptions` hai; `@vitejs/plugin-react` v6 Babel-free hai.
- GitHub repo ab `github.com/react/react` hai (purana `facebook/react` links redirect honge).

---

<a id="t6-1"></a>
## 6.1 React Performance Mental Model & Profiling Methodology

📍 *Chapter 6 · Topic 1 of 18*

### 1. Detailed Conceptual Explanation

React app ki performance teen alag problems hain, aur confuse karna sabse badi galti hai:

1. **Load cost**: JS download/parse/execute, hydration. Ye 6.6, Ch 7 aur Ch 12 ka topic hai.
2. **Update cost**: ek interaction ke baad screen kitni jaldi update hoti hai. **Ye is topic ka focus hai.**
3. **Steady-state cost**: memory growth, idle CPU, leaks (→ 6.17).

**Ek React update ki 4 stages (cost buckets):**

| Stage | Kya hota hai | Main-thread cost kab bada |
|---|---|---|
| **Render** | Component functions call, reconciliation, nayi fiber tree | Bahut components, ya mehengi render logic |
| **Commit** | DOM mutations + layout effects | Bade DOM changes, `useLayoutEffect` mein layout reads |
| **Browser rendering** | Style → Layout → Paint → Composite (→ 2.4–2.7) | Bada DOM, layout thrashing, mehenge paint effects |
| **Passive effects** | `useEffect` callbacks | Effects jo naya `setState` trigger karein (cascading update) |

**Sabse important mental-model corrections:**

- **Re-render ≠ DOM update.** Component ka dobara call hona sasta ho sakta hai. DOM tabhi touch hota hai jab output badla ho. Isliye "render count" apne aap mein *metric* nahi hai, wo sirf ek *signal* hai.
- **Props change render trigger nahi karte.** Trigger ye hain: apni `setState`/`dispatch`, **parent ka re-render**, jis context ko consume kar rahe ho uski value change, external store ka notification (uSES), aur Suspense/`use` retries. Default behaviour mein parent render hua to saare children render hote hain, chahe props same hon. Is default ko todne wale tools 6.2 aur 6.4 mein hain.
- **Cost = (kitne components render hue) × (har ek ka cost) + commit + browser rendering.** Ek hi component 40 ms ka ho to bhi problem hai, aur 5,000 components jo 0.05 ms lein wo bhi 250 ms ban jaate hain.
- **User-visible metric pehle, React metric baad mein.** INP/LCP/CLS (Ch 12) wahan true hain. "Commit duration" aur "render count" unhe explain karne wale intermediate signals hain.

**Teen diagnostic sawaal (har performance bug yahin se shuru hota hai):**
1. **Kyun render hua?** (kaunsa trigger, kaunsa changed prop/state/context)
2. **Kitni der laga?** (render vs commit vs browser rendering vs effects)
3. **Kitni baar?** (ek interaction mein kitne commits, cascading updates hain?)

**Profiling tools (aur kab kaunsa):**

- **React DevTools Profiler tab**: flamegraph/ranked view, "Record why each component rendered", highlight updates. Component-level debugging ka primary tool.
- **`<Profiler id onRender>` API**: programmatic measurements. Profiling overhead ki wajah se ye production build mein default disabled hai; production mein measure karne ke liye special profiling build chahiye. `onRender` ko `(id, phase, actualDuration, baseDuration, startTime, commitTime)` milta hai. `actualDuration` is update ka asli render time hai, `baseDuration` bina memoization ke poore subtree ka estimated time hai. Dono ko compare karke dekhte hain ki memoization kaam kar raha hai ya nahi.
- **React Performance Tracks (19.2+)**: Chrome Performance panel mein custom tracks. Scheduler track mein Blocking, Transition, Suspense aur Idle subtracks hain, aur Components track component render durations ko flamegraph ki tarah dikhata hai. Ye sirf development aur profiling builds mein milte hain; development mein default on, profiling build mein sirf Scheduler tracks default hote hain. Components track ke liye subtree ko `<Profiler>` mein wrap karo ya React DevTools attach rakho. Ye wahi extensibility mechanism hai jo 2.12 mein custom tracks ke liye dekha tha, isliye React ka kaam *browser ke apne tracks ke saath ek hi timeline* par dikhta hai (network, script, layout, paint sab saath).
- **Chrome Performance panel + LoAF + INP attribution** (→ 2.8, 2.12): user-visible truth.
- **Dev-mode "Cascading update" markers**: render ke dauran schedule hua update React ko completed work discard karke naya pass shuru karne par majboor kar sakta hai, aur ye regressions ka ek common pattern hai. Performance Tracks mein ise "Cascading update" entry ke roop mein pakda ja sakta hai.

**Dev vs production (non-negotiable):**
- Development build mein **Strict Mode double-invoke** hota hai (render functions do baar), isliye dev timings ~2× inflated aur render counts misleading hote hain.
- React Compiler (agar app me on hai, → 6.4) production jaise hi profile karo. Dev build mein compiled output ki memoization aur manual `memo` ke interplay alag dikhte hain.
- Final decision hamesha **production ya profiling build** + CPU throttling (Ch 2.12 methodology) par.

### 2. Why the Concept Exists

React ka deal ye hai: "tum `UI = f(state)` likho, hum updates figure out karenge." Iski keemat ye hai ki **kaam kab, kitna aur kyun hua ye code padhkar nahi dikhta**, kyunki reconciliation internal hai. Isliye React ne apna profiling surface banaya: DevTools Profiler aur `<Profiler>` API (2018 ke aas-paas, 16.x era) pehle aaye, aur concurrent rendering ke baad (jahan ek update kai slices mein toota hota hai) timeline-style visibility ki zarurat badhi, jisse 19.2 ke Performance Tracks aaye. Is wajah se "render count dekhkar optimize karo" ek purana, ab kamzor heuristic hai: concurrent React mein ek logical update multiple render passes mein bant sakta hai aur interrupt ho sakta hai.

### 3. Internal Working & Execution Flow

1. **Trigger**: `setState`/`dispatch`/store notification ek **lane** (priority) ke saath update queue karta hai. Discrete events (click, keypress) blocking/sync-type lane mein jaate hain, `startTransition` wale transition lanes mein (→ 6.5, Ch 5).
2. **Render phase**: React work-in-progress fiber tree banata hai. Har fiber par `beginWork` decide karta hai: **bailout** (kaam skip) ya re-render. Bailout ki conditions: old/new props ka **reference same** hai (isi se "children as props" composition trick kaam karti hai, → 6.2), koi pending update nahi, context value unchanged, ya `memo` ka shallow-compare pass hua.
3. **Commit phase**: DOM mutations synchronous apply hote hain, layout effects chalte hain. Iske baad browser rendering pipeline (Ch 2) aur phir passive effects.
4. **Profiler instrumentation**: DevTools ka hook aur `<Profiler>` render durations record karte hain. 19.2 ke tracks wahi events browser ki performance timeline mein bhejte hain. Isiliye Performance Tracks ko profiling cost ke saath dekho, production mein default off.
5. **Concurrent rendering ka asar**: ek low-priority render beech mein interrupt/discard ho sakta hai agar urgent update aa jaye. Trace mein ek component ka render ek baar se zyada dikh sakta hai bina bug ke (→ 6.5).

### 4. ASCII Diagrams

```
 Ek update ka lifecycle (cost buckets)

 trigger ─► RENDER ───────────► COMMIT ──────► BROWSER RENDERING ───► PASSIVE EFFECTS
 (setState,  call fn components   DOM mutations   style ▸ layout ▸         useEffect callbacks
  parent,    reconcile            layout effects  paint ▸ composite        (setState here =
  context,   (can be interrupted) (synchronous)   (Ch 2.4–2.7)             cascading update)
  store)
   │           ▲ bailout: same element ref / memo / no pending work
   └─ lane (priority): blocking vs transition vs idle
```
```
 "Kyun render hua?" decision flow
 component render hua
   ├ apni state/reducer badli?            ─► state owner hai: scope kam karo (6.2)
   ├ parent render hua (props same)?      ─► default behaviour: composition/memo (6.2, 6.4)
   ├ context value badli?                 ─► context split / selector store (6.2, 6.3)
   ├ store notification?                  ─► selector granularity (6.3)
   └ effect ke andar setState?            ─► cascading update: effect ki zarurat hai? (6.8)
```
```
 Chrome Performance panel (19.2+ tracks, concept)
 Scheduler ⚛   Blocking ▓▓▓│ Transition ░░░░░░░│ Suspense ▒▒│ Idle ·····
 Components ⚛  App ▸ Page ▸ ProductGrid ▸ Row ×N   (flamegraph, width = render time)
 Main thread   Task ▸ Event: input ▸ [React render] ▸ commit ▸ Recalc Style ▸ Layout ▸ Paint
```

### 5. Production-Grade Code Examples

**(a) Profiling build (Vite): production jaisa behaviour + React tracks/Profiler data**

```ts
// vite.config.ts  →  vite build --mode profiling
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig(({ mode }) => ({
  plugins: [react()],
  resolve: {
    alias: mode === 'profiling'
      ? { 'react-dom/client': 'react-dom/profiling' }   // docs ka recommended bundler alias
      : {},
  },
  build: {
    minify: mode === 'profiling' ? false : undefined,    // trace me readable names; undefined = Vite default (Vite 8: Oxc/Rolldown)
    sourcemap: true,
  },
}));
```
Kyun: har import manually badalne ki jagah ek alias. Check karo ki bundle me `react-dom-profiling` aaya (verify; NODE_ENV production hi rehta hai). Is build ko public traffic par mat bhejo (neeche Security). Frameworks ka apna flag ho sakta hai (e.g., Next.js ka production profiling option, version-dependent, verify). **Vite 7 ya purane me** `minify: 'esbuild'` valid tha; Vite 8 me esbuild optional/deprecated fallback hai, isliye default use karo.

**(b) Sampled production-safe Profiler → RUM**

```tsx
import { Profiler, type ProfilerOnRenderCallback, type ReactNode } from 'react';

const SAMPLE_RATE = 0.05;                              // 5% page loads: overhead kam
const sampled = Math.random() < SAMPLE_RATE;           // page load par ek baar: tree shape stable rahe

type Sample = { id: string; phase: string; actual: number; base: number; commitTime: number };
const buffer: Sample[] = [];

function flush() {
  if (!buffer.length) return;
  navigator.sendBeacon('/rum/react-render', JSON.stringify(buffer.splice(0)));   // 2.8 ka beacon pattern
}

const onRender: ProfilerOnRenderCallback = (id, phase, actualDuration, baseDuration, _start, commitTime) => {
  if (actualDuration < 4) return;                      // noise filter: sirf ≥4ms commits
  buffer.push({ id, phase, actual: Math.round(actualDuration), base: Math.round(baseDuration), commitTime: Math.round(commitTime) });
  if (buffer.length >= 20) flush();
};

addEventListener('visibilitychange', () => { if (document.visibilityState === 'hidden') flush(); });

export function ProfiledBoundary({ id, children }: { id: string; children: ReactNode }) {
  return sampled ? <Profiler id={id} onRender={onRender}>{children}</Profiler> : <>{children}</>;
}
// Wrap karo: <ProfiledBoundary id="ProductGrid"><ProductGrid/></ProfiledBoundary>
// Dhyan: normal production build me Profiler no-op hai: ye data sirf profiling build/canary cohort se aayega.
```
Sirf `id`, `phase` aur timings bhejo. Props/state kabhi nahi (PII).

**(c) Render-budget regression test (CI)**

```tsx
import { Profiler, type ReactElement } from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, it } from 'vitest';

function renderWithCommitCounter(ui: ReactElement) {
  const commits: string[] = [];
  const utils = render(
    <Profiler id="budget" onRender={(_id, phase) => commits.push(phase)}>{ui}</Profiler>,
  );
  return { commits, ...utils };
}

it('11 characters type karne par ≤ 2 commits per keystroke', async () => {
  const user = userEvent.setup();
  const { commits } = renderWithCommitCounter(<ProductsPage />);
  commits.length = 0;                                   // mount ke commits hata do

  const text = 'react hooks';
  await user.type(screen.getByRole('searchbox'), text);

  expect(commits.length).toBeLessThanOrEqual(text.length * 2);   // input urgent + transition ka commit
});
```
Kyun commits count karo, function calls nahi: dev/Strict Mode me function calls double hote hain, commits stable rehte hain. Durations par assert mat karo (CI machines noisy): counts deterministic hain. Ye test 6.2 ke `ProductsPage` ke "good" aur "bad" version ke beech fark pakadta hai.

**(d) Dev-only "kyun render hua" helper**

```ts
import { useEffect, useRef } from 'react';

type Props = Record<string, unknown>;

function useWhyRenderImpl(name: string, props: Props) {
  const prev = useRef<Props>(props);
  useEffect(() => {                                    // commit ke baad: render me ref mutate nahi (Rules of React / Compiler-safe)
    const keys = new Set([...Object.keys(prev.current), ...Object.keys(props)]);
    const changed = [...keys].filter((k) => !Object.is(prev.current[k], props[k]));
    if (changed.length) {
      console.debug(`[why-render] ${name}`, changed.map((k) => ({ k, from: prev.current[k], to: props[k] })));
    }
    prev.current = props;
  });
}

export const useWhyRender: typeof useWhyRenderImpl =
  process.env.NODE_ENV === 'production' ? () => {} : useWhyRenderImpl;   // build-time constant: hooks rules safe
```
Ye sirf **props ka diff** dikhata hai. State/context/parent-render ke case ke liye DevTools "Record why each component rendered" ya Performance Tracks ka "changed props" use karo. Console me props log karne se PII leak ho sakta hai, isliye production me no-op.

**(e) Measurement protocol (process, code nahi)**: (1) field data se interaction + device class pakdo (→ 2.8); (2) production/profiling build, CPU 4×–6× throttle, clean profile; (3) **ek interaction** record karo, 3–5 runs, median; (4) Scheduler track me Blocking vs Transition dekho, Components track me hot subtree, main thread me commit/layout/paint; (5) ek change, dobara measure; (6) field p75 me verify.

### 6. Real Enterprise Production Scenarios

- **Dashboards (filters + grids)**: ek filter change par poora page re-render, INP 400–600 ms. Profiler me dikhta hai ki root state owner ke neeche 3,000 components hain: fix 6.2/6.3/6.7.
- **Redux-heavy enterprise apps**: har dispatch par kai `useSelector` re-evaluate. Wasted renders ka asli source "selector returns new array" hota hai (→ 6.3).
- **Cascading updates**: `useEffect` me prop se state derive karke `setState`: har interaction par double render pass. Performance Tracks ka "Cascading update" marker pakadta hai (→ 6.8).
- **Design-system components**: har base component ka dev-time `console.log`/prop-spread overhead low-end devices par jod hota hai.
- **Compiler rollout**: React Compiler on karne ke baad "pehle jaisa hi" ya "behtar" prove karne ke liye before/after profiling build traces (→ 6.4).
- **Post-incident**: release marker + RUM + profiling-build trace se bata sakte ho ki regression render, commit ya browser rendering me thi.

### 7. Common Implementation Mistakes

- **Dev build profile karna** aur Strict Mode double-render ko "bug" samajhna.
- **Render count ko goal banana** ("0 wasted renders"): user-visible metric (INP/LCP) improve na ho to koi fayda nahi.
- **Pehle `memo` sab jagah, phir measure**: isse memo comparison cost + readability dono bigadte hain (→ 6.4).
- Sirf React render dekhna, **commit aur browser rendering ignore** karna (aksar layout/paint hi asli cost hota hai).
- `<Profiler>` ko production me hamesha-on rakhna (overhead + data volume).
- Throttling ke bina laptop par conclude karna (Ch 2.12).
- DevTools "highlight updates" ko performance measure samajhna (wo kaam kaafi mehenga hai aur sirf visual hint hai).
- Interaction ke 1 run par conclusion, JIT/GC variance ignore (→ 1.1, 2.12).
- Production data me `props`/`state` log karna.

### 8. Performance Implications

- **Frame budget**: 60 Hz par ~16.7 ms, jisme React render + commit + style + layout + paint sab shamil (→ 2.6). Isliye React ka practical hissa chhota hota hai.
- **Profiling overhead**: Performance Tracks/Profiler khud cost add karte hain (docs bhi yahi kehte hain), isliye absolute numbers se zyada relative before/after dekho.
- **Sampling**: production profiling build ko 1–5% cohort tak limit karo, aur `actualDuration` threshold se noise filter karo.
- **`baseDuration` vs `actualDuration`**: agar `actualDuration` ≈ `baseDuration` ek update par, to memoization kuch skip nahi kar raha. Agar bahut kam hai to bailouts kaam kar rahe hain.
- Concurrent rendering **throughput nahi badhata**, responsiveness badhata hai: total CPU kaam wahi, bas urgent kaam pehle (→ 6.5).

### 9. Security Implications

- **Profiling builds production me**: thoda zyada instrumentation + readable names. Isse code ka internal structure samajhna aasan hota hai. Sirf internal/canary cohort ya authenticated QA par.
- **React DevTools hook** production me bhi page par expose ho sakta hai aur client state/props user ko dikhte hain hi. Isse yaad rakhna: client state **security boundary nahi** hai, secrets (tokens, internal flags) component state me mat rakho (→ 11.x).
- **RUM payload hygiene**: component `id`s aur timings theek hain. Props/state/URL query (PII, tokens) redact karo. `console.debug` helpers production me strip.
- **Source maps** public mat karo agar IP-sensitive code hai: profiling ke liye private upload (Sentry/Datadog) use karo (→ Ch 13).
- Third-party RUM vendor ko kya data jata hai (GDPR/consent) review karo.

### 10. Alternatives & Architectural Trade-Offs

| Tool | Kab | Limit |
|---|---|---|
| React DevTools Profiler | Component-level "kyun/kitna" | Dev-oriented, single machine |
| React Performance Tracks | Render + browser work ek timeline par, scheduling lanes | Dev/profiling builds only |
| `<Profiler>` API + RUM | Field me regressions track karna | Profiling build chahiye; coarse |
| Chrome Performance + LoAF | User-visible truth, forced layout attribution | React internals ka context kam |
| Community overlays (e.g., React Scan, why-did-you-render) | Wasted-render hunting | Third-party, intrusive, verify per version |
| Lighthouse/WebPageTest | Load-time regressions | Interaction cost nahi dikhata |

### 11. Best Practices & When NOT to Use Them

- **Field → lab repro → trace → ek fix → re-measure → field verify** (Ch 2.12 loop).
- Production/profiling build, throttling, multiple runs, median.
- CI me render-budget tests (commits count), bundle budget (→ 6.18).
- Profiling build ko **canary cohort** tak limit rakho.
- **Kab NOT**: micro-optimize jab trace me wo component hot hi nahi; "0 wasted renders" ka goal; production me always-on profiling; Strict Mode hata dena sirf isliye ki "double render slow dikhata hai".

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I model a React update as four cost buckets: the render phase, where React calls component functions and reconciles; the commit phase, where DOM mutations and layout effects run; the browser's own style, layout and paint work; and passive effects, which can trigger cascading updates. A re-render is not a DOM update, and a prop change doesn't trigger anything by itself; the triggers are state, a parent re-render, a context change, a store notification, or a Suspense retry. So raw render counts are only a signal, and the real question is whether the interaction is slow for users, which I take from field INP with attribution. To diagnose, I reproduce it in a production or profiling build under CPU throttling, then use React DevTools for why a component rendered, the Profiler API for programmatic measurement, and the React Performance Tracks in Chrome's Performance panel, which show scheduler lanes such as blocking, transition and idle next to the main thread, plus a component flamegraph and cascading-update markers. I'm careful that profiling is disabled in normal production builds by default, that dev builds double-invoke renders in Strict Mode, and that the compiler changes what you see. In CI I assert commit counts in tests, not durations, because counts are deterministic. And I treat profiling builds as an internal or canary tool, since they expose more structure than I want in public traffic."

**Likely follow-ups**: *Why isn't a prop change a re-render trigger? How do you tell render cost from commit or layout cost? What does `baseDuration` vs `actualDuration` tell you? What is a cascading update and how do you find it? Why do you profile in production mode?*

### 13. Official Documentation & Further Reading

- react.dev: `<Profiler>`, "React Performance tracks", "React Developer Tools", "Render and Commit"
- Chrome DevTools: Performance panel extensibility API (→ 2.12)
- web.dev: Optimize INP; React DevTools docs (Profiler tab, "Record why each component rendered")
- Mark Erikson, *A (Mostly) Complete Guide to React Rendering Behavior* (community reference; version-check the concurrent-rendering details)

---

<a id="t6-2"></a>
## 6.2 State Placement, Composition, Context Splitting & Input Performance

📍 *Chapter 6 · Topic 2 of 18*

### 1. Detailed Conceptual Explanation

**Core rule:** React me re-render ka scope = **state owner ka poora subtree** (plus jin components ne changed context consume kiya hai). Performance fix aksar "kam karo" nahi, **scope chhota karo** hota hai. Isi liye state placement ek architecture decision hai, optimization trick nahi.

**State ke types aur unka ghar:**

| State type | Ghar | Kyun |
|---|---|---|
| Server data (lists, entities) | Data layer / query cache (→ Ch 10) | Caching, dedupe, invalidation |
| URL state (filters, page, tab) | Router/search params | Shareable, back-button, SSR |
| Form state | Form library ya local component state | High-frequency, local |
| Ephemeral UI (open/closed, hover) | **Us component me jo use karta hai** | Scope minimum |
| Truly global (auth, theme, flags) | Context ya store | Kam badalte hain |

**Patterns (iss order mein try karo):**

1. **Colocation**: state ko us component me le jao jo use karta hai. Agar sirf `<SearchBox>` ko `query` chahiye, to `Page` me mat rakho.
2. **Extract the stateful part**: pura component split karo: ek chhota stateful component + baaki static.
3. **Composition ("children as props")**: stateful wrapper `children` leta hai. Parent (state owner nahi) ne `children` ke elements banaye hain, wo same reference hain, to wrapper re-render par bhi bailout milta hai (6.1 ka reference-equality bailout).
4. **Context splitting**: ek bada `AppContext` ki jagah alag contexts: **state vs dispatch**, **frequent vs rare**, **per-domain**. Consumer ko sirf wohi re-render karna chahiye jo use karta hai.
5. **Selector-based store** jab context ki granularity kaafi na ho (→ 6.3).
6. **Input state ko urgent aur baaki ko deferred rakho** (neeche).

**Context ke exact semantics (interview me yahin pakde jaate ho):**
- Provider `value` `Object.is` se compare hota hai. Badla to **har consumer** re-render hota hai, chahe wo value ka ek hi field use karta ho.
- `memo` context-triggered render ko **block nahi karta**: context consumers ko directly schedule karta hai.
- `value={{ a, b }}` ya `value={[x, y]}` har render par naya reference hai: bina sabab ke saare consumers re-render. Manual `useMemo` ya React Compiler (→ 6.4) isse theek karte hain.
- React 19 me `<Context value={...}>` seedha provider ki tarah use hota hai (`.Provider` ki zarurat nahi), aur `use(Context)` conditional bhi call ho sakta hai.
- Context propagation internally subtree walk karke consumers dhoondhta hai, isliye bade subtree me bar-bar changing context ka cost sirf "consumers ke render" tak limited nahi rehta.

**Input performance (6.2 ka khaas mudda):**
- **Controlled input**: har keystroke par `onChange` → `setState` → owner re-render. Input event discrete/urgent hota hai, aur controlled input ko turant sync update chahiye warna cursor/typing glitch hota hai. Agar owner ke neeche bhari tree hai, to typing lag karti hai: INP ka **processing + presentation delay** (→ 2.8).
- **Fixes (priority order):** (1) state ko input ke paas rakho (colocate), (2) input ka local urgent state + parent ko **transition** se update (neeche code), (3) **uncontrolled inputs** + form library (React Hook Form) jisme har keystroke par React render trigger nahi karta, (4) mehengi derived UI par `useDeferredValue`/transition (→ 6.5), (5) kam kaam: virtualization (→ 6.15).
- **Debounce vs transition**: debounce *feedback* late karta hai (2.8 ka rule: debounce kaam par lagao, feedback par nahi). Transition feedback turant rakhta hai aur heavy update ko interruptible banata hai. Network requests ke liye debounce abhi bhi sahi hai.
- **IME composition** (Hindi/Chinese/Japanese keyboards): composition ke beech `onChange` ke intermediate values par heavy kaam (search, validation) mat chalao. `compositionstart/end` handle karo.
- **React 19 forms**: `<form action={fn}>` ke saath uncontrolled fields use karo. Action successful hone par React uncontrolled form fields ko automatically reset karta hai, is behaviour ko jaan-boojh kar use karo ya `defaultValue` + controlled approach lo. 19.3 changelog me `onReset` event ka fix bhi aaya (action ke baad automatic reset par fire hota hai).

### 2. Why the Concept Exists

- React ka default "parent render → children render" simple aur correct hai, lekin bade trees par scope bada hota hai. **State lifting** React docs ka standard advice tha, aur bahut teams ne state ko "just in case" top par rakh diya.
- **Context** props drilling hatane ke liye bana, "state management" ke liye nahi. Isme selector nahi hai, isliye frequently-changing data ke liye ye galat tool ban jata hai.
- **Controlled inputs** React ka declarative model hain (state = single source of truth), lekin har keystroke React ke through guzarta hai. Isi tension se form libraries (uncontrolled-first) aur transitions dono aaye.
- Interview me ye topic seniority separate karta hai: junior `useMemo` lagata hai, senior **scope** badalta hai.

### 3. Internal Working & Execution Flow

1. `setState` owner fiber par update queue karta hai. Render owner se shuru hota hai.
2. Har child fiber par `beginWork`: agar `oldProps === newProps` (same element reference) aur koi pending work/context change nahi, to **bailout** (poora subtree skip jab tak neeche pending work na ho). Naya element object banne par bailout nahi milta, chahe content same ho. Isliye parent me inline JSX likhna (`<Child />` har render par naya element) aur `children` prop me pass hua JSX (parent ke upar ke component ne banaya) me fark hai.
3. **Context change**: Provider ka value badla to React subtree traverse karke har consumer fiber ko pending-work mark karta hai, aur bailout ke raste me bhi unhe render karwata hai.
4. **Controlled input**: input ka `onChange` discrete event me chalta hai, update urgent lane me hota hai aur event ke end par synchronously flush hota hai. `startTransition` ke andar wala update lower priority transition lane me jata hai, aur agar naya keystroke aaye to purana transition render interrupt/discard ho sakta hai (→ 6.5).
5. **Uncontrolled inputs**: DOM khud value rakhta hai. React sirf event aane par ya submit par value padhta hai, isliye keystroke par React render zero.

### 4. ASCII Diagrams

```
 State kahan rakhein: re-render scope

 ❌ state upar:   Page(state q) ──► SearchBox, ExpensiveReport, Sidebar, Table...   (sab re-render)
 ✅ colocate:     Page ──► SearchBox(state q)  ExpensiveReport  Sidebar              (sirf SearchBox)
 ✅ composition:  <Tracker>{children}</Tracker>  Tracker(state)  children = same ref  (bailout)
```
```
 Context splitting
 ❌ ek context:  AppCtx{ user, theme, cart, dispatch }
      cart badla ─► SAARE consumers re-render (theme-only buttons bhi)
 ✅ split:       UserStateCtx  UserDispatchCtx  ThemeCtx  CartStateCtx  CartDispatchCtx
      cart badla ─► sirf CartStateCtx consumers
      dispatch buttons: kabhi re-render nahi (dispatch stable)
```
```
 Typing pipeline (urgent vs transition)
 keystroke ─► setValue (urgent, input local) ─► input updates immediately (INP safe)
          └► startTransition(onQueryChange)   ─► heavy list render (interruptible)
 next keystroke aaya? ─► purana transition render discard ─► naya start
```

### 5. Production-Grade Code Examples

**(a) State placement: bad vs colocated vs composition**

```tsx
// ❌ V0: query Page me: har keystroke par ExpensiveReport bhi re-render (props nahi, phir bhi)
function Page() {
  const [q, setQ] = useState('');
  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      <ExpensiveReport />                      {/* naya element har render par */}
    </>
  );
}

// ✅ V1: colocation: state sirf SearchBox me
function SearchBox() {
  const [q, setQ] = useState('');
  return <input value={q} onChange={(e) => setQ(e.target.value)} />;
}
function Page() { return (<><SearchBox /><ExpensiveReport /></>); }   // Page ka koi state nahi: kabhi re-render nahi

// ✅ V2: composition: stateful wrapper + children (state ko content se alag rakha)
function HoverCard({ children }: { children: React.ReactNode }) {
  const [hovered, setHovered] = useState(false);
  return (
    <div onPointerEnter={() => setHovered(true)} onPointerLeave={() => setHovered(false)}
         data-hovered={hovered}>
      {children}                              {/* Page ne banaya element: same reference: bailout */}
    </div>
  );
}
function Page2() { return <HoverCard><ExpensiveReport /></HoverCard>; }
```
Note: hover jaisi cheezen CSS (`:hover`) se bhi ho sakti hain, state ki zarurat hi nahi. Pehle poocho: kya ye React state honi chahiye?

**(b) Context split (state/dispatch) + safe hooks**

```tsx
import { createContext, use, useReducer, type Dispatch, type ReactNode, type Context } from 'react';

type User = { id: string; name: string };
type AuthState = { status: 'anonymous' | 'authenticating' | 'authenticated'; user: User | null };
type AuthAction = { type: 'login-start' } | { type: 'login-success'; user: User } | { type: 'logout' };

function reducer(s: AuthState, a: AuthAction): AuthState {
  switch (a.type) {
    case 'login-start':   return { ...s, status: 'authenticating' };
    case 'login-success': return { status: 'authenticated', user: a.user };
    case 'logout':        return { status: 'anonymous', user: null };
  }
}

const AuthStateContext = createContext<AuthState | null>(null);
const AuthDispatchContext = createContext<Dispatch<AuthAction> | null>(null);   // dispatch stable: kabhi re-render trigger nahi

export function AuthProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, { status: 'anonymous', user: null });
  return (
    <AuthDispatchContext value={dispatch}>
      <AuthStateContext value={state}>{children}</AuthStateContext>
    </AuthDispatchContext>
  );
}

function useRequired<T>(ctx: Context<T | null>, name: string): T {
  const v = use(ctx);                                    // React 19: use(Context)
  if (v === null) throw new Error(`${name} must be used inside <AuthProvider>`);   // silent undefined bugs nahi
  return v;
}
export const useAuthState = () => useRequired(AuthStateContext, 'useAuthState');
export const useAuthDispatch = () => useRequired(AuthDispatchContext, 'useAuthDispatch');
// React 18 compat: <Ctx.Provider value=...> aur useContext(ctx)
```
`children` prop se aane ke karan `AuthProvider` ke state change par children ke elements same reference rehte hain, to sirf context consumers re-render hote hain.

**(c) Urgent input + transition parent update (IME-safe)**

```tsx
import { memo, useRef, useState, useTransition } from 'react';

type SearchInputProps = { label: string; defaultValue?: string; onQueryChange: (q: string) => void };

export function SearchInput({ label, defaultValue = '', onQueryChange }: SearchInputProps) {
  const [value, setValue] = useState(defaultValue);   // urgent, local: input hamesha responsive
  const [pending, startTransition] = useTransition();
  const composing = useRef(false);                    // IME composition flag

  const commit = (next: string) => startTransition(() => onQueryChange(next));   // parent/heavy tree: non-urgent

  return (
    <input
      type="search"
      aria-label={label}
      aria-busy={pending}
      value={value}
      onChange={(e) => {
        const next = e.target.value;
        setValue(next);
        if (!composing.current) commit(next);         // composition ke beech heavy kaam nahi
      }}
      onCompositionStart={() => { composing.current = true; }}
      onCompositionEnd={(e) => { composing.current = false; commit(e.currentTarget.value); }}
    />
  );
}

const ProductGrid = memo(function ProductGrid({ query }: { query: string }) { /* heavy list */ return null; });

export function ProductsPage() {
  const [query, setQuery] = useState('');
  return (
    <>
      <SearchInput label="Search products" onQueryChange={setQuery} />
      <ProductGrid query={query} />
    </>
  );
}
```
Agar value prop se aa rahi ho (aap setter ke owner nahi), to `useDeferredValue(value)` use karo (→ 6.5). Server fetch ke liye commit ke baad alag se debounce + `AbortSignal` lagao (→ 6.8).

**(d) Uncontrolled-first forms (React Hook Form) + scoped subscription**

```tsx
import { useForm, useFieldArray, useWatch, type Control } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  email: z.string().email(),
  items: z.array(z.object({ sku: z.string().min(1), qty: z.number().int().min(1) })).min(1),
});
type FormValues = z.infer<typeof schema>;

export function OrderForm({ onSubmit }: { onSubmit: (v: FormValues) => Promise<void> }) {
  const { register, control, handleSubmit, formState: { errors, isSubmitting } } = useForm<FormValues>({
    resolver: zodResolver(schema),
    mode: 'onBlur',                                   // har keystroke par validation nahi
    defaultValues: { email: '', items: [{ sku: '', qty: 1 }] },
  });
  const { fields, append, remove } = useFieldArray({ control, name: 'items' });

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <input {...register('email')} type="email" autoComplete="email" aria-invalid={!!errors.email} />
      {fields.map((f, i) => (
        <div key={f.id}>                              {/* f.id: RHF ki stable key, index nahi */}
          <input {...register(`items.${i}.sku`)} />
          <input {...register(`items.${i}.qty`, { valueAsNumber: true })} type="number" min={1} />
          <button type="button" onClick={() => remove(i)}>Remove</button>
        </div>
      ))}
      <button type="button" onClick={() => append({ sku: '', qty: 1 })}>Add item</button>
      <OrderUnits control={control} />                {/* sirf ye subscribe karta hai */}
      <button disabled={isSubmitting}>Submit</button>
    </form>
  );
}

function OrderUnits({ control }: { control: Control<FormValues> }) {
  const items = useWatch({ control, name: 'items' }); // root form re-render nahi hota
  const units = items.reduce((n, it) => n + (Number.isFinite(it.qty) ? it.qty : 0), 0);
  return <output aria-live="polite">Units: {units}</output>;
}
```
`useWatch` isolation ka pattern hai. Root par `watch()` pure form ko re-render karwata hai, aur `watch()` ka React Compiler ke saath compatibility issue report hua hai, isliye `useWatch` prefer karo (verify apne RHF/compiler versions par). Zod/resolver major versions me import details badalte hain, apne lockfile ke hisaab se check karo.

**(e) Context split ka test (re-render proof)**

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, it } from 'vitest';

it('dispatch-only consumer state change par re-render nahi hota', async () => {
  const renders = { button: 0, label: 0 };

  function LoginButton() {
    const dispatch = useAuthDispatch();
    renders.button++;
    return <button onClick={() => dispatch({ type: 'login-start' })}>login</button>;
  }
  function StatusLabel() {
    const { status } = useAuthState();
    renders.label++;
    return <p>{status}</p>;
  }

  render(<AuthProvider><LoginButton /><StatusLabel /></AuthProvider>);
  await userEvent.click(screen.getByText('login'));

  expect(screen.getByText('authenticating')).toBeTruthy();
  expect(renders.button).toBe(1);        // sirf mount
  expect(renders.label).toBe(2);         // mount + status update
});
```
RTL default me Strict Mode on nahi hota, isliye function-call counts yahan deterministic hain. Strict Mode wale test setup me counts double honge, isliye 6.1 wala commit-count approach safer hai.

### 6. Real Enterprise Production Scenarios

- **Filter panels + big tables**: filter inputs table ke parent me controlled state: har keystroke par 2,000 rows re-render. Fix: local input state + transition ya URL state commit on blur/Enter.
- **200-field enterprise forms** (insurance/banking): controlled React state se typing lag. RHF/uncontrolled + `useWatch` ya field-level components.
- **Global `AppContext` anti-pattern**: user + theme + notifications + cart ek hi value me; ek notification aate hi poora app re-render. Split by domain + frequency.
- **Modal/Toast state global store me** jabki sirf ek page use karta hai (state hoisting bina zarurat).
- **Mouse/scroll-driven values context me**: har pointermove par consumers re-render. Isko ref + CSS variable/`transform` ya store me selector ke saath rakho (→ 6.3, 6.9).
- **Wizard flows**: step state parent me, har step ka data poore wizard ko re-render karta hai. Step-local form state + final merge.

### 7. Common Implementation Mistakes

- State "future use" ke liye upar lift karna aur kabhi neeche na laana.
- Ek giant context, aur `value={{...}}` inline object.
- **High-frequency state** (pointer position, scroll, websocket ticks) context me.
- Derived state ko `useState` + `useEffect` se sync karna (render me compute karo, → 6.8).
- Feedback ko debounce karna (input late dikhna).
- Composition ki jagah `memo` + `useCallback` ke jungle se "fix" karna.
- Controlled input ke har keystroke par pura form schema validate karna.
- IME composition ignore karna (Indian-language keyboards par broken search).
- `key` ko index se rakhna dynamic form rows me (state mismatched).
- `children` pattern me wrapper ke andar hi `children` ke elements `cloneElement` se naye banana (bailout toot jata hai).

### 8. Performance Implications

- **Render cost ≈ (state owner ke subtree ka size) × (per-render cost)**. Placement change se ye N chhota hota hai, jo `memo` se zyada reliable hai kyunki comparison cost bhi nahi lagti.
- Context update cost consumers ki sankhya + subtree traversal pe depend karta hai. Split se consumers kam hote hain.
- Controlled input par keystroke latency = urgent render ka cost. Target: keystroke handler + render + browser rendering **<50 ms** (INP "good" budget ke andar, 2.8).
- Uncontrolled inputs/RHF me keystroke par React render zero, lekin submit/validate par kaam hota hai: validation mode (`onBlur`/`onSubmit`) chuno.
- Transitions kul CPU kaam kam nahi karte, bas urgent input ko jagah dete hain (→ 6.5).

### 9. Security Implications

- **Context/state client trust boundary nahi hai**: auth context me `isAdmin` flag UI gating hai, authorization nahi (server-side enforce, → 11.x). Tokens context/state me rakhne se XSS me chori ka surface badhta hai; HttpOnly cookie + BFF prefer (→ 2.11).
- **Form inputs**: client-side validation UX hai, server validation security hai. Password/OTP fields me `autoComplete` sahi rakho (password managers), aur values ko analytics/`console.log`/error reporters me mat bhejo.
- **Controlled input + logging**: `onChange` par event analytics me raw values (PII/passwords) mat bhejo.
- IME aur paste events par sanitization: `dangerouslySetInnerHTML` ke saath user input kabhi (→ 11.2).
- Form reset behaviour (React 19 actions): sensitive fields ka reset predictable hona chahiye (back/bfcache restore ke saath, → 2.11).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Rarely-changing global | Context (split) | Simple, built-in; no selectors |
| Frequently-changing shared | External store + selectors (→ 6.3) | Extra lib, granularity |
| Shareable UI state | URL/search params | Serialization, router coupling |
| Server data | Query cache (TanStack Query/RTK Query, → Ch 10) | Cache semantics to learn |
| Form state | RHF / uncontrolled / TanStack Form | Less "React-y", API learning |
| Fine-grained reactivity | Signals-style libs (→ 3.8, 10.5) | Different mental model, ecosystem |
| Avoid re-render scope | Composition vs memo | Composition free; memo has compare cost |

### 11. Best Practices & When NOT to Use Them

- **Colocate first, then composition, then context split, then store, then memo.**
- State/dispatch alag contexts; value stable; domain-wise contexts; context sirf kam-badalne wale data ke liye.
- Input: urgent local state + transition parent; composition events handle; network debounce alag.
- Large forms: uncontrolled-first + field-level subscriptions.
- **Kab NOT**: context splitting jab sirf 3–4 consumers hain; uncontrolled inputs jab har keystroke par live dependent UI chahiye; transitions jab update hi sasta hai; global store for local UI state.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "In React, the re-render scope is the subtree under whichever component owns the state, plus any consumers of a context whose value changed, so my first instinct for a slow interaction is to shrink that scope rather than sprinkle memoization. I start by colocating state with the component that uses it, then extract the stateful piece into its own component, and use composition, where a stateful wrapper receives its content as children, because those elements keep the same reference when the wrapper re-renders and React bails out. For shared state I separate server state, URL state and UI state, and for context I split state from dispatch and fast-changing values from slow ones, because any change to a context value re-renders every consumer and memo doesn't block it. If I need selector-level granularity I move to an external store. For inputs, a controlled field must update synchronously, so I keep a small urgent local state in the input, notify the parent inside a transition so the expensive derived UI is interruptible, handle IME composition so I don't run heavy work on intermediate text, and for big forms I use an uncontrolled-first library with field-level subscriptions. I use debounce for network calls but not for visual feedback. And I'll verify any of this with commit counts and a trace instead of assuming."

**Likely follow-ups**: *Why doesn't `memo` stop context re-renders? What's the children-as-props pattern and why does it bail out? When would you pick a store over context? Controlled vs uncontrolled inputs and INP? How does `useTransition` help typing? What breaks with IME input?*

### 13. Official Documentation & Further Reading

- react.dev: "Managing State" (lifting state up, preserving/resetting state, scaling up with reducer and context), `useContext`, `use`, `useTransition`, `useDeferredValue`, `<form>` and `useActionState`
- React Hook Form docs (`useWatch`, `useFormState`, performance guide)
- web.dev: Optimize INP; Chromium/MDN on `compositionstart` and IME events

---

<a id="t6-3"></a>
## 6.3 External Stores, Selectors & `useSyncExternalStore`

📍 *Chapter 6 · Topic 3 of 18*

### 1. Detailed Conceptual Explanation

Jab context ki granularity kaafi na ho (ek field change par sirf uske subscribers update hon), tab **external store + selector** pattern aata hai. Redux, Zustand, Jotai, Valtio aur TanStack Store jaise libraries sab ek hi React primitive par khade hain: **`useSyncExternalStore` (uSES)**.

**`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)`** ka contract:
- `subscribe(callback)`: store me change par `callback` call karo, aur unsubscribe function return karo.
- `getSnapshot()`: store ki current value return kare. Snapshot immutable hona chahiye; store mutable ho to data badalne par naya immutable snapshot return karo, warna cached last snapshot. Har call par naya object return karna "infinite loop / warning" ka classic reason hai.
- `getServerSnapshot()`: SSR aur hydration ke liye. Agar na do to server render error deta hai. Ye client/server me same hona chahiye.
- `subscribe` function render ke andar inline nahi, stable rakho (React new function par re-subscribe karta hai).

**uSES kyun, `useState + useEffect` kyun nahi?** Concurrent rendering me render interrupt/resume ho sakta hai, to ek hi render pass me alag components store ki alag values dekh sakte hain: **tearing**. uSES guarantee deta hai ki ek render me saare components store ka consistent snapshot dekhein. Iske liye React render ke baad/commit se pehle snapshot dobara check karta hai.

**uSES ke important semantics (interview-relevant):**
- **Store updates synchronous/blocking hote hain.** Store ke mutation ko non-blocking Transition mark nahi kiya ja sakta. Agar Transition ke dauran store mutate hota hai aur snapshot badal jata hai, React transition ko shuru se restart karke blocking update ki tarah apply karta hai taaki screen par sab components store ka ek hi version dikhayein. Matlab "store state + `startTransition`" se wo smoothness nahi milti jo `useState` + transition se milti hai.
- Store value ke basis par render ko suspend karna recommended nahi hai, kyunki store mutations Transition nahi ho sakte aur wo nearest Suspense fallback trigger karenge.
- React docs khud kehte hain ki jahan possible ho built-in `useState`/`useReducer` prefer karo; uSES mostly non-React code ya browser APIs integrate karne ke liye hai. Libraries use karti hain, tum application code me shayad hi seedha likho.
- **19.3 note**: changelog me `useSyncExternalStore` ke us bug ka fix listed hai jahan hidden `<Activity>` tree ke dauran hue store mutations miss ho sakte the. Agar 19.2 ya usse pehle par `<Activity>` + store use kar rahe ho to upgrade/verify karo.

**Selector pattern:**
`useStore(s => s.cart.items.length)`: component sirf tab re-render hota hai jab selector ka result badle (Object.is ya custom equality). Isse "ek field badla, sab re-render" wali context problem hat jati hai.

**Selector ke 3 rules:**
1. **Stable output**: same state par same reference (ya primitive) return karo. Naya array/object har call par = har store change par re-render (ya uSES ka infinite-loop warning).
2. **Narrow input**: sabse chhota slice select karo; poora `state` mat select karo.
3. **Derived/expensive**: memoized selector (`createSelector`) ya store ke andar compute (derived state).

**Redux/RTK specifics:**
- React-Redux v9 React 18 aur 19 ko support karta hai, aur `useSelector` `useSyncExternalStore` se implement hai. v9 ke liye React 18 aur Redux Toolkit 2.0/Redux 5.0 chahiye.
- Reselect 5 me `createSelector` ka default memoizer `weakMapMemoize` hai, jiska cache effectively unbounded hai aur jo `lruMemoize` se behtar hit-rate deta hai. Reselect 5 ke dev-mode checks bhi hain (result function jo `x => x` jaisa ho, input selectors ki stability).
- Pattern: **normalized entities** (`createEntityAdapter`) + **list component sirf IDs select kare** + **row component apni entity select kare by id**. Isse ek row update hone par sirf wahi row re-render hoti hai.

**Zustand-style (v5) selectors**: selector se naya object/array return karna loop/extra renders paida karta hai, isliye `useShallow` (ya alag-alag primitive selectors) use hota hai (verify apne zustand version par).

### 2. Why the Concept Exists

- Context me selector nahi, to bade apps me **over-rendering** badhi. Redux (2015) ne subscription + selector model standardize kiya, aur `connect`/`mapState` ne granularity di.
- React 18 ke concurrent rendering ne **tearing** ka naya problem paida kiya: `useEffect`-based subscriptions me consistency guarantee nahi thi. Isliye uSES aaya (shim `use-sync-external-store` ke saath purane React ke liye).
- State libraries ko ek **common, correct primitive** mila: ab Redux, Zustand, Jotai etc. sab uSES (ya uske equivalent) par hain, jisse React ke saath compatibility ka kaam kam hua.

### 3. Internal Working & Execution Flow

1. Render me `getSnapshot()` call hota hai. Dev me React isse **do baar** call karke dekhta hai ki same value aati hai ya nahi (warna "getSnapshot should be cached" warning).
2. Commit ke baad React store se subscribe karta hai (`subscribe(callback)`).
3. Store change par `callback` call hota hai. React **fresh `getSnapshot()` padhta hai aur `Object.is` se pichhli value se compare karta hai**. Same hai to **koi render nahi**. Alag hai to **synchronous (blocking-priority) re-render** schedule hota hai.
4. Selector wrapper (library/`useMemo` closure) isi `getSnapshot` ke andar selector chalata hai: store state same hai to cached selected value return, warna selector chala kar equality check, aur equal hone par purana reference return (taaki React ko "change nahi hua" dikhe).
5. **Consistency check**: transition render ke case me React commit se pehle `getSnapshot` dobara call karta hai. Agar value pehle se alag aayi to transition ko blocking update ki tarah restart karta hai.
6. **SSR/hydration**: hydration me client `getServerSnapshot` use karta hai, phir agar client snapshot alag hai to uSES hydration ke baad re-render karke correct value laata hai (mismatch error ke bina).

### 4. ASCII Diagrams

```
 useSyncExternalStore flow
 store.setState ─► listeners(callback) ─► React: getSnapshot() ─► Object.is(old,new)?
                                                       ├ same ─► koi render nahi
                                                       └ diff ─► sync re-render (subscribers only)

 selector layer
 store state ─► selector(state) ─► (equal to previous? return OLD ref) ─► snapshot
```
```
 Context vs store granularity
 Context:  value{a,b,c}  ── a badla ──► consumers(a)+consumers(b)+consumers(c) sab re-render
 Store:    state{a,b,c}  ── a badla ──► sirf useStore(s=>s.a) wale re-render
```
```
 Normalized list pattern (Redux/RTK)
 <List>  select: visibleIds (array of ids, memoized)      ── ids same ─► List re-render nahi
   └ <Row id=7> select: entities[7]                        ── sirf entity 7 badli ─► sirf Row 7
 ❌ <List> select: state.orders.map(...)  (naya array har baar) ─► har dispatch par re-render
```
```
 Transition + store caveat
 useState update in startTransition  ─► interruptible, UI responsive
 store update (uSES)                 ─► blocking: transition ko restart karke sync apply
```

### 5. Production-Grade Code Examples

**(a) Minimal store + selector hook (uSES ka sahi contract, library ke bina)**

```ts
// store.ts
import { useMemo, useSyncExternalStore } from 'react';

type Listener = () => void;

export interface Store<T> {
  getState: () => T;
  setState: (updater: (s: T) => T) => void;
  subscribe: (l: Listener) => () => void;
}

export function createStore<T>(initial: T): Store<T> {
  let state = initial;
  const listeners = new Set<Listener>();
  return {
    getState: () => state,
    setState(updater) {
      const next = updater(state);
      if (Object.is(next, state)) return;           // no-op update: notify nahi
      state = next;                                  // immutable update: reference badla
      listeners.forEach((l) => l());
    },
    subscribe(l) { listeners.add(l); return () => { listeners.delete(l); }; },   // stable function, cleanup return
  };
}

export const shallow = <T extends object>(a: T, b: T) => {
  if (Object.is(a, b)) return true;
  const ak = Object.keys(a) as (keyof T)[];
  const bk = Object.keys(b);
  return ak.length === bk.length && ak.every((k) => Object.prototype.hasOwnProperty.call(b, k) && Object.is(a[k], b[k as keyof T]));
};

export function useStore<T, S>(
  store: Store<T>,
  selector: (s: T) => S,
  isEqual: (a: S, b: S) => boolean = Object.is,
): S {
  // Closure-level memo: getSnapshot same state par same reference lautaye (uSES ki zarurat)
  const getSnapshot = useMemo(() => {
    let has = false, memoState: T, memoSelected: S;
    return () => {
      const state = store.getState();
      if (!has) { has = true; memoState = state; memoSelected = selector(state); return memoSelected; }
      if (Object.is(memoState, state)) return memoSelected;                 // store same: selector dobara nahi
      const next = selector(state);
      memoState = state;
      if (isEqual(memoSelected, next)) return memoSelected;                 // selected equal: PURANA reference
      memoSelected = next;
      return next;
    };
  }, [store, selector, isEqual]);

  return useSyncExternalStore(store.subscribe, getSnapshot, getSnapshot);   // SSR: server par bhi same snapshot (store request-scoped ho)
}
```
Ye wahi idea hai jo `use-sync-external-store/with-selector` aur state libraries use karti hain. Production me library use karo. Ye code sirf contract samajhne ke liye hai. Derived object return karna ho to `isEqual = shallow` do.

```tsx
const cartStore = createStore({ items: [] as { sku: string; qty: number }[], coupon: null as string | null });

function CartBadge() {
  const count = useStore(cartStore, (s) => s.items.length);                // primitive: stable
  return <span>{count}</span>;
}
function CartSummary() {
  const { n, units } = useStore(
    cartStore,
    (s) => ({ n: s.items.length, units: s.items.reduce((a, i) => a + i.qty, 0) }),
    shallow,                                                               // naya object, lekin shallow-equal: re-render nahi
  );
  return <p>{n} lines / {units} units</p>;
}
```

**(b) Redux Toolkit: normalized rows + memoized selectors**

```ts
// features/orders/ordersSlice.ts
import { createEntityAdapter, createSelector, createSlice, type PayloadAction } from '@reduxjs/toolkit';
import type { RootState } from '../../app/store';

export interface Order { id: string; status: 'open' | 'closed'; total: number; customer: string }

const ordersAdapter = createEntityAdapter<Order>();

const ordersSlice = createSlice({
  name: 'orders',
  initialState: ordersAdapter.getInitialState({ filter: 'open' as 'open' | 'all' }),
  reducers: {
    ordersLoaded: ordersAdapter.setAll,
    orderUpdated: ordersAdapter.updateOne,
    filterChanged(state, action: PayloadAction<'open' | 'all'>) { state.filter = action.payload; },
  },
});
export const { ordersLoaded, orderUpdated, filterChanged } = ordersSlice.actions;
export default ordersSlice.reducer;

export const { selectById: selectOrderById, selectIds: selectOrderIds, selectEntities: selectOrderEntities } =
  ordersAdapter.getSelectors((s: RootState) => s.orders);

const selectFilter = (s: RootState) => s.orders.filter;

// Reselect 5: default weakMapMemoize; inputs badle tabhi result fn chalega
export const selectVisibleOrderIds = createSelector(
  [selectOrderIds, selectOrderEntities, selectFilter],
  (ids, entities, filter) => (filter === 'all' ? ids : ids.filter((id) => entities[id]?.status === 'open')),
);
```
```tsx
// components/OrderList.tsx
import { memo } from 'react';
import { useAppSelector } from '../../app/hooks';        // useSelector.withTypes<RootState>() (react-redux 9.1+, verify)

const OrderRow = memo(function OrderRow({ id }: { id: string }) {
  const order = useAppSelector((s) => selectOrderById(s, id));   // sirf apni entity: doosri rows update par skip
  if (!order) return null;
  return <li>{order.customer}: {order.total}</li>;
});

export function OrderList() {
  const ids = useAppSelector(selectVisibleOrderIds);              // ids same reference jab tak filter/ids na badle
  return <ul>{ids.map((id) => <OrderRow key={id} id={id} />)}</ul>;
}
```
`ids.map` List me hai (render ke andar), selector ke andar nahi: selector stable array return karta hai, aur rows sirf `id` prop leti hain. Anti-pattern: `useSelector(s => s.orders.ids.map(id => s.orders.entities[id]))` har dispatch par naya array banata hai. React-Redux dev-mode checks aise selectors par warn karte hain (stability/identity checks, version-dependent options).

**(c) Browser API ko React me subscribe karna (SSR-safe)**

```ts
import { useCallback, useSyncExternalStore } from 'react';

export function useMediaQuery(query: string, serverDefault = false): boolean {
  const subscribe = useCallback((onChange: () => void) => {
    const mql = window.matchMedia(query);
    mql.addEventListener('change', onChange);
    return () => mql.removeEventListener('change', onChange);       // cleanup contract (→ 1.9, 2.10)
  }, [query]);                                                       // query badla to re-subscribe: intended

  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia(query).matches,                          // client snapshot: boolean (primitive, stable)
    () => serverDefault,                                             // server/hydration snapshot
  );
}
// const isNarrow = useMediaQuery('(max-width: 640px)');
// Hydration: server default aur client value alag ho to hydration ke baad React correct value ke saath re-render karta hai.
```
`navigator.onLine`, `document.visibilityState`, `matchMedia`, `localStorage` (storage event) jaise sources ke liye yahi pattern hai. Isse `useEffect + setState` ke tearing/flash problems nahi aate.

**(d) Zustand v5: action vs state selectors, `useShallow`**

```ts
import { create } from 'zustand';
import { useShallow } from 'zustand/react/shallow';

interface CartState {
  items: { sku: string; qty: number }[];
  add: (sku: string) => void;
}
export const useCart = create<CartState>()((set) => ({
  items: [],
  add: (sku) => set((s) => ({ items: [...s.items, { sku, qty: 1 }] })),
}));

// ✅ primitive selector
const count = useCart((s) => s.items.length);
// ✅ actions alag: action reference stable, state change par re-render trigger nahi
const add = useCart((s) => s.add);
// ✅ derived object: useShallow ke saath (warna naya object har call par)
const { n, units } = useCart(useShallow((s) => ({ n: s.items.length, units: s.items.reduce((a, i) => a + i.qty, 0) })));
```
Zustand v5 me naya object/array return karne wale selector par infinite re-render/warning ka behaviour document hai: apne installed version ke docs verify karo.

**(e) Store ke saath hot-path (process, code nahi)**: (1) selector sabse chhota slice; (2) lists me IDs parent select kare, entities rows; (3) derived data `createSelector`/store-side; (4) store notifications high-frequency ho (websocket) to **store ke andar batch** (rAF/microtask) karo (→ 6.13); (5) profiling build me commits count karo (6.1 ka test pattern).

### 6. Real Enterprise Production Scenarios

- **Trading/analytics dashboards**: har tick store update; row-level selectors ke bina poori grid re-render. ID-list + entity-per-row + batching (→ 6.13, 6.15).
- **RTK-based enterprise apps (multi-team)**: shared selectors library, ek team ka `s => s.slice.items.filter(...)` poore app me wasted renders. Lint/test (6.18) aur `createSelector` convention.
- **Cart/checkout badges**: header badge har cart change par poora header re-render. Primitive selector.
- **Tab/Activity**: `<Activity mode="hidden">` ke andar store-subscribed components. 19.3 me hidden-period mutation miss fix hua: upgrade note (verify).
- **SSR (Next.js)**: module-level singleton store request ke beech data share kar deti hai. Per-request store (neeche Security).
- **Browser-state hooks** (`online`, `visibility`, `media query`) ko uSES par move karke hydration flash/tearing bugs khatam.

### 7. Common Implementation Mistakes

- `getSnapshot` me **naya object/array** return karna (warning/infinite loop).
- Selector me `.map/.filter/.reduce` jo naya array/object return kare, bina memoization/`shallow`.
- **Poora state select** (`useStore(s => s)`): har change par re-render.
- Inline `subscribe` function ya selector-side effects.
- Store me **mutable object** mutate karke notify karna (snapshot compare fail).
- Store state par `startTransition` se smoothness ki ummeed (store updates blocking hain).
- Store value par suspend karna.
- Server par **module-level global store** (cross-request leakage).
- `useEffect` me store se subscribe karke `setState` (tearing + extra render).
- Har chhoti cheez ko global store me daalna (UI-local state, form field).
- Row component me poori list select karna.

### 8. Performance Implications

- **Granular subscriptions = scope ka fine control**: ek field badla to sirf uske subscribers render. Context se bada fayda.
- uSES updates **sync** hain, to high-frequency notifications par har notification ek blocking render ho sakta hai. Batch karo.
- Selector cost har store notification par **har subscriber** ke liye chalta hai: 5,000 row-subscribers × mehenga selector = notification-time jank. Selectors sasta rakho (O(1) lookups, memoized derivations). Normalized data iske liye hai.
- `createSelector` ka cache bounded/unbounded semantics (weakMap vs LRU): parametric selectors per-component instance ya keyed memoization ke saath use karo.
- Dev double-`getSnapshot` call aur dev-mode selector checks sirf development ka overhead hain.
- Store + Compiler: compiler component-level memoization karta hai (→ 6.4), lekin **store selector ki stability** abhi bhi tumhari zimmedari hai.

### 9. Security Implications

- **SSR cross-request state leak**: module scope ka store server par saare requests ke beech share hota hai. User A ka data user B ko render ho sakta hai. Request-scoped store banao (Provider + `createStore()` per request), aur hydrate ke liye serialized state bhejo (XSS-safe serialization, `<` escape).
- **Client state sensitive data**: Redux DevTools/devtools extension aur state serialization (hydration payload `window.__PRELOADED_STATE__`) tokens/PII leak kar sakte hain. Sensitive fields persisted/serialized slices se exclude karo.
- **Redux DevTools production me**: disable ya sanitize (`actionSanitizer`/`stateSanitizer`).
- **Persist middleware (localStorage)**: XSS me readable (→ 2.11). Tokens persist mat karo.
- **Action/analytics middleware** me payloads redact karo.
- Store ko security boundary mat samjho: feature flags/roles UI gating hain, server authorization nahi.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Few rarely-changing values | Context (split) | Built-in, no selectors |
| Fine-grained global state | Zustand / Redux Toolkit | Library + selector discipline |
| Normalized server-ish entities | RTK `createEntityAdapter` / TanStack Query cache | Boilerplate vs structure |
| Atom-based derived graphs | Jotai / Recoil-style | Many atoms, debugging |
| Mutable-proxy ergonomics | Valtio / MobX | Different mental model, tearing/Compiler caveats (verify) |
| Fine-grained reactivity | Signals (→ 3.8, 10.5) | Not React-native model |
| Transition-friendly state | `useState`/`useReducer` + context | Store updates can't be non-blocking |

### 11. Best Practices & When NOT to Use Them

- **Store sirf jahan zaroorat ho**: shared, frequently-changing, cross-tree state. Local UI state `useState`.
- Selectors **narrow + stable**, derived values memoized, lists = IDs + per-row selectors.
- Actions/dispatch alag select karo (stable references).
- Request-scoped stores on server, sensitive slices unpersisted.
- High-frequency sources store ke andar batch.
- **Kab NOT**: global store for form fields/modal-open flags; store ke saath transition-based smoothness expect karna; `useStore(s => s)`; selector-heavy derivation bina memoization ke; uSES seedha application code me likhna jab library ya `useState` kaafi ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "When context isn't granular enough, I use an external store with selectors, and every mainstream library, including Redux, Zustand and Jotai, is built on React's useSyncExternalStore. The contract matters: subscribe must be stable, getSnapshot must return an immutable value and the same reference when nothing changed, and a server snapshot is required for SSR. React reads the snapshot during render and again before commit, which prevents tearing, meaning two components in one render seeing different versions of the store, which was possible with the old effect-based subscriptions under concurrent rendering. On a notification React re-reads the snapshot, compares it with Object.is, and only re-renders subscribers whose selected value actually changed. The trade-off I always mention is that store updates are synchronous, so you can't make them non-blocking transitions; if a store mutates during a transition, React restarts it as a blocking update, and you shouldn't suspend on store values. In practice that means three selector rules: select the smallest slice, return a stable reference or use shallow equality, and memoize derived data; for lists I select only IDs in the parent and let each row select its own entity, so one change re-renders one row. In SSR I create the store per request, because a module-level singleton would leak data between users, and I keep sensitive slices out of persistence and devtools. I'd still start with local state and context and only introduce a store when the re-render profile justifies it."

**Likely follow-ups**: *What is tearing and how does uSES prevent it? Why must `getSnapshot` be cached? Why can't store updates be transitions? How would you make a 10,000-row table update one row efficiently? How do `createSelector` and `useShallow` differ? What's the SSR risk with a global store?*

### 13. Official Documentation & Further Reading

- react.dev: `useSyncExternalStore` (caveats: immutable snapshot, Transition behaviour, don't suspend on store values)
- React 18 Working Group: "useSyncExternalStore" discussion (tearing background)
- Redux docs: "Deriving Data with Selectors", React-Redux hooks & equality, Reselect 5 docs (`weakMapMemoize`, dev-mode checks), RTK `createEntityAdapter`
- Zustand docs: selectors, `useShallow`, "Next.js" / SSR guide (per-request stores); verify against your installed major version

---

<a id="t6-4"></a>
## 6.4 Memoization (`memo`, `useMemo`, `useCallback`) & React Compiler

📍 *Chapter 6 · Topic 4 of 18*

### 1. Detailed Conceptual Explanation

6.1 me dekha: parent render hua to children default me render hote hain. Memoization is default ko **reference equality** ke through todta hai. Teen manual tools:

| Tool | Kya cache karta hai | Kab kaam karta hai |
|---|---|---|
| `React.memo(Component)` | Component ka output: props shallow-equal (`Object.is` per prop) hon to render skip | Child render mehenga ho **aur** props stable hon |
| `useMemo(fn, deps)` | Computed value | Computation mehengi ho, ya value ki *identity* kisi `memo` child / effect dependency ke liye stable chahiye |
| `useCallback(fn, deps)` | Function ki identity (`useMemo(() => fn, deps)` ka shorthand) | Function `memo` child ko prop ya effect/hook dependency ki tarah jaa raha ho |

**Memoization kab kaam NAHI karta (interview ke favourite):**
1. **Unstable props**: `<Row style={{...}} onClick={() => ...} />` har render par naye object/function. `memo` ka compare har baar fail, aur tumne compare ka cost bhi diya.
2. **`children` prop**: parent me likha JSX har render par naya element object hai, to `memo` wale component ko `children` pass karna uska bailout tod deta hai (jab tak wo `children` bhi stable na ho).
3. **Context consumers**: context change `memo` ko bypass karta hai (6.2).
4. **Child sasta hai**: memo compare + memory cost > bachat.
5. **State owner ka apna render**: `memo` sirf *parent-triggered* renders rokta hai.

**`useMemo` ke semantics:** ye **performance hint hai, semantic guarantee nahi**. React future me cache discard kar sakta hai, isliye correctness kabhi memoized value par depend na kare. "Expensive" ka matlab measure karke decide hota hai: docs ka rule of thumb ~1 ms+ (throttled CPU par) hai, aur pehle profile karne ko kehte hain.

**Dependencies ki sachchai:** deps array ek *correctness contract* bhi hai. Missing deps = stale closures (purana state/permission dikhana). Lint rule `react-hooks/exhaustive-deps` ko dabana bug ko chhupana hai.

**React Compiler (1.0 stable, Oct 2025):**
- **Build-time tool** jo components aur hooks ko analyze karke **automatic fine-grained memoization** add karta hai: JSX elements, values, functions, aur wo cases bhi jo manual hooks se possible nahi (conditional memoization, early return ke baad).
- Focus: update performance (existing components ka re-render). Ye initial load ya bundle size ka tool nahi hai.
- **Rules of React assume karta hai**: purity (render me side effects nahi), props/state ko mutate nahi karna, hooks ke rules. Jo code in rules ko todta hai, compiler us component/hook ko **bail out** (skip) kar deta hai, ya (zyada bura) subtle bug dikhata hai. Isliye lint zaroori hai: compiler-powered rules `eslint-plugin-react-hooks` ke recommended preset me ship hote hain.
- **React 17/18 support**: `target` config + `react-compiler-runtime` dependency (version-specific, docs verify).
- **Adoption controls**: `compilationMode: 'infer'` (default heuristic) ya `'annotation'` (sirf `"use memo"` wale), directory-based Babel overrides ya `sources`, `"use no memo"` temporary opt-out, aur runtime gating (feature flags) se A/B rollout.
- **Policy**: naya code compiler par chhodo, purane memoization ko tab tak rehne do jab tak test na kar lo. Practical reason: manual `useMemo/useCallback` aksar **effect dependencies** ke liye identity control dete hain, aur unhe hatane se effect firing badal sakti hai.

**Compiler kya NAHI karta:**
- Context propagation, store selector stability (6.3), derived list ke naye arrays ka algorithmic cost, lambat render logic, bade DOM (6.7, 6.15), network/bundle (6.6).
- Alag-alag components me same expensive function ka cache share nahi karta (memoization per-component-instance scope me hoti hai): shared expensive computation ke liye module-level cache/`useMemo` jahan sahi lage.
- Incompatible libraries: jo library mutable/non-memoizable APIs return karti hain (e.g., kuch table/form libraries ke "function that returns new object each call" patterns) compiler ke saath surprises de sakti hain. TanStack Table (v8) aur React Hook Form ka `watch()` ke reports hain (verify apne versions par; TanStack Table V9 ke baad dobara check karo, 6.16). `react-compiler-healthcheck` incompatibilities scan karta hai.

### 2. Why the Concept Exists

- React ka design: "re-render karo, DOM diff karo." Simple, lekin bade trees par scope bada. **Reference equality + memo** ek escape hatch tha, par manual: har prop ki identity sochna, deps likhna, aur galtiyan (stale closures, over-memoization) aam thi.
- Meta me "React Forget" (2021) naam se compiler research shuru hua: *automatic* memoization taaki developers business logic par rahein. 2024 beta, 2025 me RC aur Oct 2025 me 1.0.
- Is ka matlab ye bhi hai ki **interview me "useCallback kab lagate ho?" ka jawab ab do-hissa hai**: compiler ke bina aur compiler ke saath.

### 3. Internal Working & Execution Flow

**`memo`**: fiber `beginWork` me `memo` component ke liye prev/next props ka shallow compare chalta hai (custom comparator optional). Equal + koi pending update/context change nahi → **bailout**, subtree skip.

**`useMemo`/`useCallback`**: hook state me `[value, deps]` store hota hai. Har render par deps `Object.is` se compare; same to purani value return, warna recompute. Dev me Strict Mode `useMemo` function ko do baar call karta hai (purity check).

**React Compiler**: Babel (ya SWC/Oxc-integrated) plugin ke taur par component ko High-level IR (HIR) me convert karta hai, data-flow aur mutability analyze karta hai, "reactive scopes" bana kar har scope ko cache-slot se guard karta hai. Compiled output `react/compiler-runtime` ka `c()` (memo cache array per component instance) use karta hai. Illustrative (simplified, real output alag hota hai):

```js
// source
function Greeting({ name, items }) {
  const active = items.filter((i) => i.active);
  return <List items={active} title={`Hi ${name}`} />;
}

// compiled (illustrative)
import { c as _c } from 'react/compiler-runtime';
function Greeting(t0) {
  const $ = _c(6);
  const { name, items } = t0;
  let active;
  if ($[0] !== items) { active = items.filter((i) => i.active); $[0] = items; $[1] = active; }
  else { active = $[1]; }
  let t1;
  if ($[2] !== active || $[3] !== name) { t1 = <List items={active} title={`Hi ${name}`} />; $[2] = active; $[3] = name; $[4] = t1; }
  else { t1 = $[4]; }
  return t1;
}
```
Dhyan do: compiled JSX element bhi cached hai. Agar inputs same hain to **same element reference** return hota hai, to child par automatic bailout milta hai. Yahi `memo`-jaisa asar hai, bina `memo` likhe.

**Dev-time**: React DevTools compiled components par badge dikhata hai (verify apne DevTools version me). Compiler Playground se output dekh sakte ho.

### 4. ASCII Diagrams

```
 Memoization decision (manual / pre-compiler)
 child re-render slow dikh raha hai?
   ├ NAHI ─► kuch mat karo
   └ HAAN
      ├ state owner ka scope bada? ─► pehle 6.2 (colocate / composition)
      ├ child ka render mehenga + parent ke renders frequent?
      │     └─► memo(Child) + props stable (useMemo/useCallback ya primitive)
      ├ computation mehengi (≥ ~1ms, measured)? ─► useMemo
      └ context/store ki wajah se? ─► memo kaam nahi karega: 6.2/6.3
```
```
 Compiler ke saath
 source (clean React) ─► babel/oxc plugin ─► memoized output (per-component cache slots)
        ▲                       │
 eslint: Rules of React         └─ rules todne wale components: bail-out (skip) ya "use no memo"
```
```
 Kyun memo toot-ta hai
 <Row style={{color:'red'}} onClick={() => go(id)} />      ❌ har render naye refs ─► memo compare fail
 <Row color="red" onSelect={stableFn} id={id} />            ✅ primitives + stable function
 <Memoized>{<Expensive/>}</Memoized>                        ❌ children = naya element har baar
```

### 5. Production-Grade Code Examples

**(a) Manual memo: sirf jahan kaam kare (stable props, primitives)**

```tsx
import { memo, useCallback, useState } from 'react';

interface Item { id: string; label: string; price: number }

const Row = memo(function Row({ item, selected, onSelect }: {
  item: Item;
  selected: boolean;                       // primitive boolean: poori `selectedId` pass nahi (warna har row compare fail)
  onSelect: (id: string) => void;
}) {
  return (
    <li aria-selected={selected}>
      <button onClick={() => onSelect(item.id)}>{item.label}</button>   {/* inline handler child ke andar: theek, Row memo hai */}
    </li>
  );
});

export function ItemList({ items }: { items: Item[] }) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const onSelect = useCallback((id: string) => setSelectedId(id), []);   // stable: setState function stable hai
  return (
    <ul>
      {items.map((it) => (
        <Row key={it.id} item={it} selected={it.id === selectedId} onSelect={onSelect} />
      ))}
    </ul>
  );
}
// selection badla: sirf purani aur nayi selected row re-render; baaki bailout.
// `item` objects ki identity bhi stable honi chahiye (data layer naye objects har fetch na banaye).
```

**(b) `useMemo` kab: measure karke**

```ts
// dev utility: console me ya test me; CPU throttle ke saath chalao
export function medianMs(fn: () => unknown, runs = 25): number {
  const t: number[] = [];
  for (let i = 0; i < runs; i++) {
    const s = performance.now();
    fn();
    t.push(performance.now() - s);
  }
  t.sort((a, b) => a - b);
  return +t[t.length >> 1].toFixed(2);       // median: JIT warm-up/GC outliers ka asar kam (→ 1.1, 2.12)
}

// console.log(medianMs(() => groupAndSort(rows)));  // ~1ms+ throttled ho to useMemo/compiler ko kaam karne do
```
```tsx
const grouped = useMemo(() => groupAndSort(rows, sortKey), [rows, sortKey]);   // deps poore: stale data nahi
```
`useMemo` ke andar side effects ya network nahi. Pure computation hi.

**(c) Rules of React violations jo compiler ko rok dete hain**

```tsx
// ❌ props mutate: compiler bail-out + real bug (parent ka array badal gaya)
function Leaderboard({ scores }: { scores: number[] }) {
  scores.sort((a, b) => b - a);
  return <ol>{scores.map((s, i) => <li key={i}>{s}</li>)}</ol>;
}
// ✅ copy karke sort
function LeaderboardOk({ scores }: { scores: number[] }) {
  const sorted = [...scores].sort((a, b) => b - a);   // ya scores.toSorted() (ES2023 target ho to)
  return <ol>{sorted.map((s, i) => <li key={i}>{s}</li>)}</ol>;
}

// ❌ render me ref/time read: impure
function Clock() {
  const ref = useRef(Date.now());
  ref.current = Date.now();                  // render me mutation
  return <p>{ref.current}</p>;
}
// ✅ time ko state/store (uSES, 6.3) ya effect se, render pure rakho
```

**(d) Compiler adoption (incremental, measurable)**

```js
// babel/compiler config: pehle ek directory, phir annotation, phir poora app
const ReactCompilerConfig = {
  compilationMode: 'infer',               // default heuristic; 'annotation' = sirf "use memo" wale
  sources: (filename) => filename.includes('/src/features/orders/'),   // pehle ek feature dir
  // target: '18',                         // React 17/18 par: target + react-compiler-runtime dependency (docs verify)
};
```
```tsx
function ProblematicGrid() {
  "use no memo"; // TODO: dynamic row heights bug fix hone par hatao (JIRA-123): reason + ticket zaroor
  return null;
}
```
- **Next.js**: compiler support (SWC-based) enable flag framework version par depend karta hai (15.3.1+ me opt-in, 16 me stable report hui hai); apne `next.config` docs verify karo.
- **Vite 8**: `@vitejs/plugin-react` v6 Babel dependency hata chuka hai, aur compiler ke liye plugin ka helper (`reactCompilerPreset`) `@rolldown/plugin-babel` ke saath use hota hai (plugin README se exact setup verify karo).
- **ESLint**: `eslint-plugin-react-hooks` ka recommended preset (flat/legacy variant version-dependent) lagao. Ye compiler install kiye bina bhi Rules of React violations pakadta hai, isliye **pehle lint, phir compiler**.

**(e) Compiler A/B protocol (profiling build, process)**

1. Same commit, do profiling builds: compiler off / on (ya `compilationMode: 'annotation'` vs `infer`).
2. 6.1 ka render-budget test dono par chalao (commits count).
3. Ek hot interaction (e.g., row select, filter) ka Performance trace: React Components track me render durations aur `actualDuration` vs `baseDuration` compare.
4. RUM cohort (feature flag via runtime gating) se p75 INP compare.
5. Regression ya behaviour change dikhe to us component par `"use no memo"` + ticket.

### 6. Real Enterprise Production Scenarios

- **Legacy codebase me 3,000 `useCallback`/`useMemo`**: pehle lint + healthcheck, phir compiler incremental, **manual memo mat hatao** jab tak profile na ho.
- **Design-system library**: library consumers ko compiled output ship karni ho to compiler library build me hota hai (target config); apps me double memoization aur version skew ka dhyan.
- **Data grids/charts wrappers** jo third-party mutable APIs use karte hain: compiler bail-out ya subtle stale UI. Un components par `"use no memo"` + integration tests.
- **Effect dependencies pe memo**: `useCallback` jo effect dep tha: compiler ke baad bhi rehne do jab tak effect behaviour (kab re-run) test se confirm na ho.
- **Multi-team rollout**: team-wise directory enablement + per-team INP dashboards.
- **Compiler regressions** (bug/behaviour change) ke liye runtime gating se instant rollback (feature flag), redeploy ke bina.

### 7. Common Implementation Mistakes

- Sab kuch `memo/useCallback` mein wrap karna "just in case".
- `memo` par inline object/array/function props, ya `children` pass karna aur phir confuse hona.
- `useMemo` ko semantic cache samajhna (correctness uspar depend).
- Deps array dabana ya galat likhna (`// eslint-disable`), stale closure bugs.
- `useMemo` me side effects/fetch.
- Custom comparator (`memo(C, areEqual)`) me deep-equal: compare cost render se zyada.
- Compiler ko "magic fix" samajhna: context/store/large-list problems waise hi rehti hain.
- Compiler on karke **bina lint** ke rollout, ya `"use no memo"` ko permanent chhod dena.
- Memoized values ko mutate karna.
- Measure kiye bina memoization hatana ya jodna.

### 8. Performance Implications

- Memoization **tradeoff** hai: compare cost + memory (cached values/closures) vs bachaya hua render. Tab hi jeet-ta hai jab child render > compare aur re-render frequency high ho.
- Compiler fine-grained scopes deta hai, par har component instance ke liye cache array memory leta hai. Bade list rows par memory cost measure karo.
- Compiler update performance badhata hai, **initial render nahi**: first mount par cache population extra kaam hai (generally negligible), aur bundle size thoda badh sakta hai (generated cache code).
- `useMemo` ki sabse badi jeet **reference stability** se aati hai (downstream memo/effects), sirf computation saving se nahi.
- Verification: 6.1 ka Profiler `actualDuration` vs `baseDuration` aur commit counts.

### 9. Security Implications

- **Stale closures = stale authorization UI**: missing deps ke saath `useCallback/useMemo` purani `permissions`/`user` capture karke galat button enable/disable dikha sakte hain. UI hint hai, server enforcement zaroori (→ 11.x), lekin stale UI actions galat requests trigger karwa sakta hai.
- **Compiler build supply chain**: Babel/SWC plugin build-time dependency hai. Version pin, lockfile, provenance (→ 11.5). Compiler output code ko transform karta hai, isliye source maps aur security scanners compiled output ke against bhi validate karo.
- **Memoized data memory me**: `useMemo`/compiler cache sensitive derived data (PII) ko component lifetime tak rakhte hain. Logout par tree unmount (6.5 ke `<Activity>` caution) ya `key` reset.
- Debug `console.log(medianMs...)` jaisi utilities production me nahi.

### 10. Alternatives & Architectural Trade-Offs

| Approach | Trade-off |
|---|---|
| Composition / state colocation (6.2) | Free, no compare cost; code restructure |
| Manual `memo/useMemo/useCallback` | Precise control; noise, stale-deps bugs |
| React Compiler | Auto fine-grained; Rules-of-React discipline, build step, library compat |
| Selector stores (6.3) | Subscription-level granularity; extra library |
| Signals-style fine-grained reactivity (→ 3.8, 10.5) | No component re-render model; ecosystem mismatch |
| Virtualization (6.15) | Render count hi kam; complexity |

### 11. Best Practices & When NOT to Use Them

- **Order**: scope kam karo (6.2) → measure → compiler (naye code me) → targeted manual memo jahan control chahiye.
- Lint pehle (Rules of React), phir compiler incremental, A/B with flags.
- Existing memoization rehne do jab tak test na ho; naye code me compiler par bharosa.
- `"use no memo"` sirf reason + ticket ke saath.
- **Kab NOT**: sasti components par memo; `useMemo` side effects ke liye; compiler ko un libraries ke tree par forcefully lagana jahan rules violate hon; manual memo hataana bina A/B ke.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Memoization in React is about reference equality: React.memo skips a child's render if its props are shallow-equal, useMemo caches a value, and useCallback caches a function identity, mostly so that downstream memoized children and effect dependencies see stable references. It only helps when the child's render is expensive, the parent re-renders often and the props are actually stable, and it does nothing for context-triggered renders or for the state owner's own re-render, so I always try to shrink the re-render scope through colocation and composition first. useMemo is a performance hint, not a semantic guarantee, and I'd only add it after measuring something costly. The React Compiler, stable since late 2025, does this automatically at build time: it analyzes data flow, assumes the Rules of React, and wraps reactive scopes in per-component cache slots, including JSX elements, so unchanged inputs return the same element reference and children bail out. It's focused on update performance, not on load time, and it doesn't fix context fan-out, unstable store selectors, huge lists or algorithmic cost. For adoption I run the compiler-powered lint rules first, roll out per directory or behind a feature flag, compare commit counts and INP with the compiler on and off, keep existing manual memoization unless tests show it's safe to remove, and treat any use-no-memo opt-out as a ticketed, temporary exception."

**Likely follow-ups**: *Why does `memo` break with `children` or inline objects? Is `useMemo` guaranteed to cache? What does the compiler compile to and why does it return the same element? What breaks the compiler? Would you remove existing `useCallback`s after enabling it? How do you roll it out safely?*

### 13. Official Documentation & Further Reading

- react.dev: `memo`, `useMemo`, `useCallback`, "React Compiler" (introduction, installation, incremental adoption, directives, debugging), Rules of React
- React blog: "React Compiler v1.0" (Oct 2025); `eslint-plugin-react-hooks` README
- Compiler Playground (playground.react.dev); `react-compiler-healthcheck`
- Framework docs: Next.js and Vite plugin-react compiler setup (version-specific)

---

<a id="t6-5"></a>
## 6.5 Concurrent Rendering in Practice: Transitions, Deferred Values, Suspense, `<Activity>`

📍 *Chapter 6 · Topic 5 of 18*

### 1. Detailed Conceptual Explanation

Chapter 5 me concurrent rendering ka internals (lanes, interruptible render, time slicing) hai. Yahan **application developer ke tools aur unke trade-offs** hain.

**Core idea:** work ko **urgent** (typing, click feedback) aur **non-urgent** (results list, tab content) me baanto. Urgent pehle commit ho, non-urgent background me interruptible tarike se. **Total CPU kaam kam nahi hota, responsiveness badhti hai.**

**1. `startTransition` / `useTransition`**
- Update ko **transition lane** me daalta hai: interruptible, aur naya urgent update aaye to purana transition render discard/restart ho sakta hai.
- `isPending` flag: transition chal raha hai to feedback dikhao (spinner, dimmed UI).
- Transition ke dauran React **purani UI dikhata rehta hai**. Already-revealed Suspense content ko fallback se replace nahi karta jab tak zaroori na ho (isse "unwanted loading indicators" bachte hain).
- **React 19: async transitions (Actions)**: `startTransition(async () => { await save(); ... })` pending state poore async kaam ke liye. **Caveat (docs)**: `await` ke *baad* wale `setState` automatically transition nahi mante, unhe dobara `startTransition` me wrap karo (verify apne version ke docs me, ye improve ho sakta hai).
- **`useOptimistic`**: action ke dauran UI turant expected result dikhaye, fail hone par rollback.

**2. `useDeferredValue(value, initialValue?)`**
- Value ka ek **lagging copy**. Urgent render purani deferred value ke saath hota hai; phir background me nayi value ke saath re-render (interruptible).
- **Debounce nahi hai**: fixed delay nahi, device ki speed ke hisaab se adapt. Fast machine par lag almost zero.
- **Gotcha**: urgent render me bhi child component **purani deferred value ke saath render** hota hai. Agar child `memo`/compiler-memoized nahi hai, to dono renders poora kaam karte hain aur fayda zero. **`useDeferredValue` ko hamesha memoized child ke saath use karo.**
- `initialValue` (React 19): pehle render ke liye alag value (e.g., `''`) taaki initial render halka ho.
- Ye tab use karo jab value *prop/context se aa rahi ho* (aap setter ke owner nahi). Owner ho to `startTransition`.

**3. Suspense (client-side, performance angle)**
- Boundary = **loading UI ki granularity**. Ek bada boundary = poora page fallback. Bahut chhote boundaries = popcorn effect. Strategy: shell → major regions → leaf.
- Waterfalls: parent suspend karta hai to child ka fetch tab tak shuru nahi hota (render-as-you-fetch se parallel karo; data layer/Ch 10).
- `use(promise)`: promise **render ke andar naya mat banao**, cached/stable promise do (query library, framework loader).
- Transitions + Suspense: navigation/tab switch ko transition me daalo taaki existing content na hate.
- **Store values par suspend mat karo** (6.3): store updates transition nahi ho sakte.

**4. `<Activity mode="visible" | "hidden">` (19.2+)**
- Hidden hone par children `display: none` se chhup jaate hain aur unke Effects destroy ho jaate hain (subscriptions cleanup). **State aur DOM preserved**. Wapas visible hone par state restore aur Effects dobara create.
- **Pre-rendering**: initial render me hidden Activity ke children lower priority par render hote hain, bina Effects mount kiye. Next tab/route ko pehle se tayyar karne ka tareeka.
- Hidden rehne par bhi children naye props par lower priority se re-render karte hain: "freeze" nahi hota. Isliye bahut saare hidden Activities = background render cost + memory.
- Effects hidden→visible par dobara run hote hain, isliye Strict Mode se unexpected side effects pakdo; Activity ke andar ka UI lower priority par hydrate hota hai.
- **19.3 note**: hidden Activity ke dauran hue store mutations ka `useSyncExternalStore` fix, errors hidden Activity se bahar na escape karna, aur hidden Activity ke andar portals ko hide karna jaise fixes aaye. Purane versions par `<Activity>` + stores/portals me risk.

**5. 19.3 ka ek important behaviour change:** Transitions ab independently render hote hain, ek slow Transition unrelated Transitions ko hold nahi karta. Isse multi-region dashboards me ek bhaari update dusre non-urgent updates ko block nahi karta. 19.3 ke baad ye re-profile karo agar pehle workarounds lagaye the. Saath hi `resize` event updates next frame tak batch hote hain, aur `useDeferredValue` ke "stuck on old value" bug ka fix bhi listed hai.

**Kab concurrent features madad NAHI karte:**
- Urgent update khud mehenga hai (input ka render hi slow).
- Store/uSES updates (blocking).
- Layout thrashing, bada commit (DOM mutation synchronous hai), browser rendering cost.
- Total CPU time wahi: low-end device par transition lamba ho sakta hai, bas UI "frozen" nahi dikhti.
- Aise renders jo impure hon: interrupted/restarted renders me double side effects ka risk.

### 2. Why the Concept Exists

- React 17 tak render **synchronous aur uninterruptible** tha: ek bada render = frozen UI. Search-as-you-type, tab switches, route transitions me ye INP kharab karta tha.
- Developers ne manual hacks banaye: debounce/throttle, `setTimeout`, `requestIdleCallback`. Sab ya to feedback late karte the ya device-agnostic fixed delays rakhte the.
- Concurrent rendering (React 18) ne ye **framework-level** kar diya: React khud scheduling decide karta hai (Ch 2.6/2.8 ke event loop primitives ke upar), aur React 19 ne async Actions/`useOptimistic`, 19.2 ne Activity/Performance Tracks add kiye.

### 3. Internal Working & Execution Flow

1. Update par React lane assign karta hai: discrete input → blocking-type lane; `startTransition` → transition lane; Suspense retries/idle ke apne lanes. (Performance Tracks me inhe **Blocking / Transition / Suspense / Idle** subtracks se dekh sakte ho, 6.1.)
2. Render **time-sliced** hota hai: React scheduler chhote slices me kaam karta hai aur beech me `shouldYield` check karta hai; yield par browser ko paint/input ka mauka (Ch 2.6). Scheduler traditionally `MessageChannel` se next task schedule karta hai (implementation detail, verify).
3. Transition render ke dauran urgent update aaye → current transition render **abandon**, urgent commit, phir transition **restart**.
4. `useDeferredValue`: do renders: (1) urgent: old deferred value; (2) background transition: new value. Memoized child pehle render me bailout.
5. Suspense: component promise throw/`use` karta hai → nearest boundary fallback (ya transition me purani UI rakhta hai). Resolve par retry render.
6. `<Activity hidden>`: fiber subtree kept, offscreen-type lane me lower priority; Effects unmounted; DOM `display: none`.

### 4. ASCII Diagrams

```
 Typing with transition (time →)
 keystroke 1 ─► [urgent: input render+commit] ─► paint ─► [transition: list render ░░░░ (sliced)]
 keystroke 2 ─► [urgent ...] ─► purana transition ABANDON ─► [transition restart ░░░░] ─► commit
```
```
 useDeferredValue
 query "re" ─► render#1 (urgent):  <Input value="re"/>  <List q="" (old)/>  ← memo: bailout
            └► render#2 (background): <List q="re"/>      ← interruptible
 (List memoized na ho to render#1 me bhi poora List chalta hai: koi fayda nahi)
```
```
 Activity
 visible ──► hidden : DOM display:none, Effects DESTROY, state KEEP, renders low-priority
 hidden  ──► visible: Effects CREATE (state restored), instant tab switch
 hidden at mount    : pre-render low-priority, no Effects
```
```
 Suspense granularity
 ❌ ek boundary (page)         ─► choti cheez slow = poora page spinner
 ✅ shell ▸ region ▸ leaf      ─► progressive reveal; transition ke saath purani UI rehti hai
```

### 5. Production-Grade Code Examples

**(a) Tab navigation: transition + Suspense + pending feedback**

```tsx
import { Suspense, useState, useTransition, type ReactNode } from 'react';

type TabId = 'overview' | 'orders' | 'reports';

export function Dashboard() {
  const [tab, setTab] = useState<TabId>('overview');
  const [isPending, startTransition] = useTransition();

  const select = (next: TabId) => startTransition(() => setTab(next));   // non-urgent: purani tab UI rehti hai

  return (
    <>
      <nav role="tablist" aria-busy={isPending}>
        {(['overview', 'orders', 'reports'] as const).map((id) => (
          <button key={id} role="tab" aria-selected={tab === id} onClick={() => select(id)}>{id}</button>
        ))}
      </nav>
      <div style={{ opacity: isPending ? 0.7 : 1 }}>               {/* chhota, sasta feedback; layout nahi badalta */}
        <Suspense fallback={<TabSkeleton />}>
          <TabPanel tab={tab} />
        </Suspense>
      </div>
    </>
  );
}
declare function TabPanel(props: { tab: TabId }): ReactNode;
declare function TabSkeleton(): ReactNode;
```
Pending feedback me **layout shift mat karo** (CLS, 2.5): opacity/aria-busy, spinner reserved space me.

**(b) Search results: `useDeferredValue` + memoized list + stale indicator**

```tsx
import { memo, useDeferredValue, useState } from 'react';

const Results = memo(function Results({ query }: { query: string }) {   // memo (ya compiler) ZAROORI
  const rows = filterAndRank(query);                                    // heavy pure computation
  return <ul>{rows.map((r) => <li key={r.id}>{r.title}</li>)}</ul>;
});

export function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;                              // background render abhi pending

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} aria-label="Search" />
      <div aria-busy={isStale} style={{ opacity: isStale ? 0.6 : 1 }}>
        <Results query={deferredQuery} />
      </div>
    </>
  );
}
declare function filterAndRank(q: string): { id: string; title: string }[];
```
Yahan owner `SearchPage` setter ka owner hai to 6.2 ka `startTransition` bhi chalta. `useDeferredValue` tab better jab `query` parent se prop aaye.

**(c) Async Action + `useOptimistic` (perceived performance)**

```tsx
import { startTransition, useOptimistic, useState } from 'react';

export function LikeButton({ postId, initialLikes, liked: initialLiked }: { postId: string; initialLikes: number; liked: boolean }) {
  const [state, setState] = useState({ likes: initialLikes, liked: initialLiked });
  const [optimistic, setOptimistic] = useOptimistic(state, (s, nextLiked: boolean) => ({
    liked: nextLiked,
    likes: s.likes + (nextLiked ? 1 : -1),
  }));

  const toggle = () => {
    const next = !optimistic.liked;
    startTransition(async () => {
      setOptimistic(next);                                    // turant UI update (transition ke andar)
      try {
        const server = await api.setLike(postId, next);       // network
        startTransition(() => setState(server));              // await ke baad dobara transition wrap (docs caveat)
      } catch {
        // error par optimistic state automatically revert (transition khatam hote hi)
        toast.error('Could not update like');
      }
    });
  };

  return <button aria-pressed={optimistic.liked} onClick={toggle}>{optimistic.likes}</button>;
}
declare const api: { setLike(id: string, liked: boolean): Promise<{ likes: number; liked: boolean }> };
declare const toast: { error(m: string): void };
```
Optimistic UI sirf **low-risk, reversible** actions ke liye (like, reorder). Payments/permissions me nahi.

**(d) `<Activity>`: tabs jo state rakhein + next tab pre-render**

```tsx
import { Activity, useEffect } from 'react';

export function AdminConsole({ tab }: { tab: 'users' | 'billing' | 'audit' }) {
  return (
    <>
      <Activity mode={tab === 'users' ? 'visible' : 'hidden'}><UsersPanel /></Activity>
      <Activity mode={tab === 'billing' ? 'visible' : 'hidden'}><BillingPanel /></Activity>
      {tab === 'audit' && <AuditPanel />}   {/* heavy/sensitive: Activity me nahi: unmount hi theek (state kho jaye to chalega) */}
    </>
  );
}

function UsersPanel() {
  useEffect(() => {
    const ws = openUsersSocket();                 // hidden hote hi cleanup, visible par dobara connect
    return () => ws.close();
  }, []);
  return <UsersTable />;                          // table ka filter/scroll state hidden me bhi preserved
}
declare function openUsersSocket(): { close(): void };
declare const UsersTable: () => JSX.Element;
declare const BillingPanel: () => JSX.Element;
declare const AuditPanel: () => JSX.Element;
```
Rules: effects **idempotent + cleanup-safe** rakho (hidden→visible par dobara chalenge). Har tab ko Activity me mat daalo (memory + background re-renders).

**(e) Performance Tracks se verification (process)**: profiling build me interaction record karo: (1) Blocking track me sirf input ka chhota kaam hona chahiye; (2) heavy render **Transition** subtrack me; (3) Suspense subtrack me fallback flashes na ho; (4) Components track me `Results` jaise subtree ka duration; (5) "Cascading update" markers na hon. 19.3 ke baad multi-transition scenarios dobara record karo.

### 6. Real Enterprise Production Scenarios

- **Search/filter over 10k-row datasets** (CRM, ERP): urgent input + transition list + virtualization (6.15).
- **Admin consoles with 8+ tabs**: Activity se tab-state preservation; selective use (2–3 hot tabs), baaki unmount.
- **Route transitions in SPAs**: navigation transition me wrap taaki purana page rahe jab tak naya ready na ho (router integration, Ch 7).
- **Wizard/checkout**: optimistic UI sirf non-critical steps me; payment confirmation server-truth.
- **Pre-rendering likely-next UI** (hidden Activity) data fetch trigger kar sakta hai: analytics/audit/cost implications (neeche Security).
- **Multi-widget dashboards**: 19.3 ke "independent transitions" se ek slow widget dusre widgets ke transitions ko hold nahi karta: re-profile.
- **Low-end Android**: transition lamba chal sakta hai, `isPending` UX aur skeletons zaroori.

### 7. Common Implementation Mistakes

- `useDeferredValue` bina `memo`/compiler ke child par (koi fayda nahi).
- Transition ko "debounce replacement" samajhna: network calls ke liye abort/debounce abhi bhi chahiye (6.8).
- Transition ke andar **controlled input ka setState** daalna (typing lag, caret issues): input urgent hi rahe.
- `await` ke baad `setState` bina `startTransition` ke async action me, aur confuse hona ki pending/transition kyun toot gaya.
- Store (uSES) updates ko transition samajhna.
- Suspense: ek global boundary, ya `use(fetch(...))` render ke andar naya promise banake infinite suspend loop.
- `Activity` ko "keep-alive for everything" banana; hidden Activities me bhaari background renders ya subscriptions Effects ke bahar.
- Impure render (side effects/mutation) jo interrupted/restarted renders me double fire ho.
- Pending state par layout shift (spinner jo space leta hai).
- Optimistic UI ko security-sensitive/irreversible actions par.

### 8. Performance Implications

- **Responsiveness ↑, throughput same ya thoda ↓** (restarts me wasted work). Trade-off samjho: abandoned renders ka CPU waste hota hai.
- Transition work 5 ms-type slices me chalta hai (implementation detail), isliye main thread free rehta hai, par commit **synchronous** rehta hai: bada commit = long task.
- `useDeferredValue` bina memo = 2× kaam. Memo ke saath = urgent render sasta.
- Activity: hidden children ki memory (state + DOM) + low-priority re-renders. Pre-rendering ke liye network/CPU cost.
- Suspense fallback batching (SSR, 19.2) aur reveal granularity perceived performance badalte hain (→ Ch 7).
- Measure: Performance Tracks (Blocking vs Transition), INP attribution (processing vs presentation delay).

### 9. Security Implications

- **Hidden Activity ≠ unmounted**: state, DOM (display:none) aur background renders memory me rehte hain. **Logout/session expiry par sensitive trees ko actually unmount karo** (ya `key` badlo), hide mat karo. DevTools/extensions DOM me data dekh sakte hain.
- **Pre-rendering/hidden render side effects**: data fetch, audit-log ("user viewed record"), analytics, rate-limited APIs, GDPR/consent. Pre-render sirf side-effect-free reads ke liye; Chapter 2.2 ki Speculation Rules wali analytics guidance yahan bhi lagu (activation par count karo).
- **Optimistic UI** misleading state dikha sakti hai (payment "done" dikha ke fail). Security/financial flows me server confirmation.
- **Stale UI during pending transitions**: purani permissions/data dikhte rehna. Authorization server-side, UI sirf hint (→ 11.x).
- Interrupted renders me impure code (token fetch, mutation) double-execute ho sakta hai: render me secrets/side effects nahi.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Typing responsiveness | Local urgent state + transition / `useDeferredValue` | Memo discipline; total CPU same |
| Network call throttle | Debounce + `AbortSignal` | Feedback delay (feedback pe nahi lagao) |
| Keep tab state | `<Activity>` / lift state / URL state / unmount | Memory vs simplicity |
| Pre-load next view | hidden Activity / route prefetch (6.6) / Speculation Rules (2.2) | Side effects vs speed |
| CPU-heavy compute | Web Worker (→ 3.4, 6.13) | Transfer cost, no DOM |
| Huge lists | Virtualization (6.15) | Complexity |
| Optimistic updates | `useOptimistic` / query-lib optimistic | Rollback correctness |

### 11. Best Practices & When NOT to Use Them

- Input urgent, derived heavy UI transition/deferred **+ memoized**.
- Navigation/tab changes transition me; skeletons + pending feedback reserved space me.
- Suspense boundaries product-level granularity par; data fetching render-as-you-fetch.
- Activity: 2–3 hot panels, idempotent Effects, logout par unmount.
- 19.3+ me independent transitions ke baad dashboards re-profile.
- **Kab NOT**: transition jab update already sasta; `useDeferredValue` bina memo; Activity har jagah; optimistic UI payments par; concurrent features se bhaari commit/layout problem solve karne ki ummeed.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Concurrent rendering lets me split work into urgent and non-urgent updates, so typing and clicks stay responsive while heavier UI renders in the background in an interruptible way. The total CPU work doesn't shrink; what improves is when the user sees feedback. In practice I use startTransition or useTransition when I own the state setter, keeping the input itself urgent and the expensive derived render as a transition with an isPending signal, and useDeferredValue when the value arrives as a prop. The important gotcha is that useDeferredValue still renders the child once with the old value, so the child must be memoized, manually or by the compiler, otherwise you pay twice. Transitions also pair with Suspense, because React keeps the old UI instead of flashing a fallback, so I put navigation and tab switches in transitions and size Suspense boundaries to product regions. React 19's async transitions track pending state across an action, with the caveat that updates after an await need to be wrapped again, and useOptimistic gives instant feedback for low-risk, reversible actions. Activity, new in 19.2, hides UI with display none, destroys its effects but preserves state and DOM, and can pre-render likely-next content at lower priority, so I use it for a few hot tabs and make effects idempotent. I also know the limits: store updates through useSyncExternalStore are blocking, commits are still synchronous, and hidden Activities keep rendering at low priority and keep data in memory, so on logout I unmount sensitive trees instead of hiding them. I verify all of it in the React Performance Tracks, looking at the blocking versus transition lanes."

**Likely follow-ups**: *Transition vs debounce? Why must the child of `useDeferredValue` be memoized? What happens to a transition render when a new keystroke arrives? Why can't store updates be transitions? What does `<Activity>` preserve and destroy? How do you avoid layout shift in pending states?*

### 13. Official Documentation & Further Reading

- react.dev: `useTransition`, `startTransition`, `useDeferredValue`, `useOptimistic`, `Suspense`, `use`, `<Activity>`, "Updating state with transitions/Actions"
- React 19.2 and 19.3 release posts (Activity, Performance Tracks; independent transitions, `useSyncExternalStore`/Activity fixes)
- React Working Group: concurrent features discussions; Chapter 5 (internals: lanes, time slicing)

---

<a id="t6-6"></a>
## 6.6 Bundle Optimization, Code Splitting, Tree Shaking, Lazy Loading

📍 *Chapter 6 · Topic 6 of 18*

### 1. Detailed Conceptual Explanation

Ch 1.1 aur 2.9 se: JS **sabse mehenga byte** hai, kyunki download ke baad parse/compile/execute bhi hota hai, aur low-end devices (4–6× slower CPU) par ye main thread block karta hai. Bundle optimization ka goal: **initial route ko sirf wohi JS bhejna jo us route ko chahiye**, aur baaki ko intent ke hisaab se load karna.

**Teen lever (priority order):**
1. **Ship less** (dependencies hatao/replace, features cut).
2. **Ship later** (code splitting + lazy loading).
3. **Ship smaller** (tree shaking, minification, compression, modern targets).

**1. Measure pehle**
- Bundle analyzer (treemap): kaun si dependencies kitna jagah le rahi hain, duplicates, accidental imports.
- **Compressed (transfer) size** + **parsed/uncompressed size** + **execution time** teeno dekho. Gzip/Brotli size network batata hai, parse+execute CPU.
- Budget: team ke RUM + device mix se nikaalo. Common starting heuristics (150–200 KB compressed critical JS) sirf shuruat ke liye hain, tumhare users ke p75 device par verify karo.

**2. Tree shaking (dead-code elimination)**
- **ESM static `import/export`** par kaam karta hai. CommonJS (`require`) mostly shake nahi hota.
- Library ke `package.json` me **`sideEffects: false`** (ya specific files) batata hai ki unused imports safely hata sakte ho.
- Module-level side effects (top-level function calls, global patching) shaking rok dete hain; `/*#__PURE__*/` annotations bundler ko call pure batate hain.
- **Barrel files** (`index.ts` jo `export * from` karti ho): bundler ko poora module graph analyze karna padta hai; tooling ke hisaab se unused exports shake ho bhi jayein, par dev server/test startup slow hote hain aur side effects hone par kuch bach nahi paata. Bade libraries (icons, `lodash`) me path imports ya per-method imports prefer.
- `import * as _ from 'lodash'` / `import _ from 'lodash'` poora lodash kheenchta hai. `lodash-es` named imports ya per-function imports.

**3. Code splitting**
- **Route-based** (sabse zyada ROI): har route ka chunk `import()` se.
- **Component-based**: modals, rich-text editors, charts, maps, PDF viewers, admin-only tools: user ke action par.
- **Vendor splitting**: framework (rarely changes) alag, charts alag: HTTP/code cache ke liye (2.9). **Ek mega-vendor chunk mat banao**: har dependency bump par poora invalidate.
- **Shared chunks**: bundler automatically common code nikalta hai; zyada chhote chunks request overhead badhate hain (h2/h3 me kam, par zero nahi).
- `React.lazy(() => import('./Page'))` + `<Suspense>`. Module ka **default export** component hona chahiye. Lazy component ek baar resolve hone ke baad cached rehta hai.

**4. Loading strategies (waterfall rokna)**
- Lazy chunk tab fetch hota hai jab render uspar pahunche: **HTML → main JS → (route render) → lazy chunk** = ek aur round trip (2.3 ka CSR waterfall). Fix: **intent par preload**: link hover/focus/touchstart, viewport me aana (IntersectionObserver), idle time, ya route-data loader ke saath parallel.
- `<link rel="modulepreload">`: current page ke known critical module graph ke liye. `rel=prefetch`: next navigation (low priority) (2.2).
- **Save-Data / slow connection** respect karo (`navigator.connection.saveData`, Chromium-only, feature-detect).
- Above-the-fold/LCP component ko lazy mat karo.

**5. Targets aur polyfills**
- Modern browser targets (browserslist/build target) transpile aur polyfill bytes kam karte hain. Vite 8 ka default browser target Baseline Widely Available feature sets se aligned hai (2026-01-01 snapshot). Apne analytics ke hisaab se target decide karo; zyada purane devices ke liye legacy bundle ya "no support" decision product-level hai.
- Locale/timezone data, `moment` locales, icon sets, aur polyfills bundle size ke common silent bloat hain.

**6. Bundler landscape (Dec 2026)**
- **Vite 8 (stable March 12, 2026)**: Rolldown (Rust) ko single bundler banata hai (esbuild + Rollup dual setup ki jagah), 10–30× faster builds ka claim, plugin compatibility ke saath. Config: `build.rolldownOptions`; `rollupOptions` ka naam deprecated alias hai; Rolldown ka `output.codeSplitting` webpack-style granular chunk control deta hai; object-form `manualChunks` unsupported, function form deprecated (migration guide verify karo).
- **webpack 5** (`splitChunks`, 2.9 ka example), **Rspack**, **Turbopack** (Next.js), **esbuild**: sab me concepts same, config alag.
- **Next.js/RSC** (Ch 7): Server Components client JS bhejte hi nahi. Ye bundle optimization ka sabse bada structural lever hai.
- **Module Federation** (Ch 9): shared dependencies ka duplicate/version-skew risk.

### 2. Why the Concept Exists

- Pehle ek `bundle.js` normal tha (HTTP/1.1 me kam requests = better). HTTP/2/3 (2.2) ne many-small-requests ko viable banaya, aur SPAs ke badhte size ne splitting ko zaroori banaya.
- ESM ne **static analysis** possible kiya, isliye tree shaking aaya. CommonJS dynamic hone ki wajah se shakable nahi.
- Mobile/low-end devices par **parse/execute cost** dominant nikli, isliye "gzip size" akela metric galat guide karta hai.
- Frameworks (Next.js, Remix/React Router, Astro) ne route-level splitting default kar di, aur RSC ne "kya client ko bhejna hai" ko hi sawaal bana diya.

### 3. Internal Working & Execution Flow

1. Bundler entry se **module graph** banata hai (imports follow karte hue).
2. **Tree shaking**: graph me har export ka usage track hota hai. Unused + side-effect-free hai to drop. `sideEffects` flag aur purity annotations is analysis ko enable karte hain. Rolldown/Oxc semantic analysis se behtar shaking ka claim hai.
3. **Code splitting**: `import()` split points; shared modules ka common chunk; config rules se vendor groups. Output: entry chunk + async chunks + manifest (chunk ids → URLs).
4. **Runtime loading**: `import()` browser me module request karta hai; bundler runtime/preload helper dependencies ka `modulepreload` karta hai (Vite `__vitePreload`). Fail hone par Vite `vite:preloadError` event dispatch karta hai (webpack me `ChunkLoadError`).
5. **React.lazy**: pehli render par loader call, promise pending → Suspense fallback; resolve → component cached; re-render.
6. **Caching**: hashed filenames (2.9), stable chunk graph se HTTP + V8 code cache hot rehte hain.

### 4. ASCII Diagrams

```
 Waterfall (lazy without preload) vs parallel
 ❌  HTML ─► main.js ─► [route render] ─► Reports.chunk.js ─► [render]     (extra RTT)
 ✅  HTML ─► main.js ─┬─► [route render] ───────────────► [render]
      hover/idle/loader ─► Reports.chunk.js (parallel, pehle se cache me)
```
```
 Split strategy
 entry (shell + router, tiny)
  ├ react-vendor (stable)             ← long-lived cache
  ├ route: /orders  (lazy)
  ├ route: /reports (lazy) ─ charts-vendor (lazy, heavy)
  └ interactions: editor, pdf, map    ← sirf user action par
```
```
 Tree-shaking kab fail hota hai
 CJS require()                 ✗ shake nahi
 import _ from 'lodash'         ✗ poora lodash
 barrel + side effects          ✗ unused bhi chipke
 import { debounce } from 'lodash-es'   ✓ sirf debounce
 package.json "sideEffects": false      ✓ bundler ko permission
```

### 5. Production-Grade Code Examples

**(a) `lazyWithPreload`: retry-safe + intent preloading**

```tsx
import { lazy, type ComponentType, type LazyExoticComponent } from 'react';

type Loader<T> = () => Promise<{ default: T }>;
export type PreloadableLazy<T extends ComponentType<any>> = LazyExoticComponent<T> & { preload: () => Promise<unknown> };

export function lazyWithPreload<T extends ComponentType<any>>(loader: Loader<T>): PreloadableLazy<T> {
  let promise: Promise<{ default: T }> | undefined;
  const load = () =>
    (promise ??= loader().catch((err) => {
      promise = undefined;                    // fail hua to cache clear: agla attempt retry kar sake
      throw err;
    }));
  const Component = lazy(load) as PreloadableLazy<T>;
  Component.preload = load;                   // hover/focus/idle par call hoga
  return Component;
}

// routes.tsx
export const Reports = lazyWithPreload(() => import('./pages/Reports'));
export const Orders = lazyWithPreload(() => import('./pages/Orders'));
```
```tsx
// NavLink with intent preload
function NavItem({ to, page, children }: { to: string; page: PreloadableLazy<any>; children: React.ReactNode }) {
  const warm = () => { void page.preload().catch(() => {}); };   // preload error silent: asli load par handle hoga
  return <a href={to} onPointerEnter={warm} onFocus={warm} onTouchStart={warm}>{children}</a>;
}
```
Router integration (React Router/TanStack Router) apne `lazy`/loader preload APIs deti hain, framework docs dekho.

**(b) Chunk-load failures: deploy skew ke liye recovery**

```tsx
import { Component, type ReactNode } from 'react';

const isChunkError = (e: unknown) =>
  /ChunkLoadError|Loading chunk|dynamically imported module|Importing a module script failed/i.test(String((e as Error)?.message ?? e));

const RELOAD_KEY = 'chunk-reload-at';
function reloadOnce() {
  const last = Number(sessionStorage.getItem(RELOAD_KEY) ?? 0);
  if (Date.now() - last < 60_000) return false;        // loop se bacho: 1 minute me ek hi reload
  sessionStorage.setItem(RELOAD_KEY, String(Date.now()));
  location.reload();
  return true;
}

// Vite: preload fail event (Vite docs: vite:preloadError)
window.addEventListener('vite:preloadError', (e) => { e.preventDefault(); reloadOnce(); });

export class ChunkErrorBoundary extends Component<{ children: ReactNode; fallback: ReactNode }, { failed: boolean }> {
  state = { failed: false };
  static getDerivedStateFromError(error: unknown) { return { failed: isChunkError(error) }; }
  componentDidCatch(error: unknown) {
    if (isChunkError(error) && reloadOnce()) return;   // naya deploy: fresh HTML + naye hashed chunks
    // doosre errors: reporting (→ Ch 13), non-chunk errors ko upar rethrow karna ho to alag boundary
  }
  render() { return this.state.failed ? this.props.fallback : this.props.children; }
}
```
Ye 2.9 ke "deploy skew" ka client-side half hai. Server-side half: purane hashed assets N din rakhna (→ 13.4, 13.8). Reload se unsaved form state jaata hai: fallback UI me "Update available, reload" prompt better jab user input kar raha ho.

**(c) Vite 8: chunk groups + hidden source maps**

```ts
// vite.config.ts (Vite 8)
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    sourcemap: 'hidden',                      // maps generate hote hain par bundle me reference nahi: error tracker par private upload
    rolldownOptions: {
      output: {
        codeSplitting: {                      // Rolldown ka chunk control (option names version-wise verify karo)
          groups: [
            { name: 'react', test: /[\\/]node_modules[\\/](react|react-dom|scheduler)[\\/]/, priority: 20 },
            { name: 'charts', test: /[\\/]node_modules[\\/](echarts|d3-[^\\/]+)[\\/]/, priority: 15 },
            // ek mega "vendor" group mat banao (2.9): har dependency bump par poora cache invalidate
          ],
        },
      },
    },
  },
});
```
Vite 7/Rollup ya webpack me equivalent `manualChunks`/`splitChunks` hai (2.9 ka webpack example). Rule same: **stable aur rarely-changing code alag, heavy optional libraries alag, baaki bundler par chhodo.**

**(d) Import hygiene guardrails (ESLint + `sideEffects`)**

```js
// eslint.config.js (fragment)
export default [{
  rules: {
    'no-restricted-imports': ['error', {
      paths: [
        { name: 'lodash', message: "Poora lodash bundle hota hai: 'lodash-es' named import ya per-method use karo." },
        { name: '@mui/icons-material', message: "Barrel import mat karo: '@mui/icons-material/<Icon>' use karo." },
      ],
      patterns: [{ group: ['../../*/index'], message: 'Feature internals barrel ke through import mat karo (6.11/6.12)' }],
    }],
  },
}];
```
```json
// library/package.json (apni internal package ke liye)
{ "name": "@acme/ui", "type": "module", "sideEffects": ["**/*.css"] }
```
`sideEffects` ko sahi rakho: galat `false` CSS/polyfill imports ko hata sakta hai (silent breakage).

**(e) Bundle budget guard (CI)**

```json
// package.json (size-limit; options apne version ke docs se verify karo)
{
  "size-limit": [
    { "name": "entry (brotli)", "path": "dist/assets/index-*.js", "limit": "170 kB", "brotli": true },
    { "name": "orders route",   "path": "dist/assets/orders-*.js", "limit": "60 kB",  "brotli": true }
  ],
  "scripts": { "size": "size-limit" }
}
```
170/60 KB numbers illustrative hain: apne RUM aur device mix se set karo. PR me **bundle diff** (analyzer report/Statoscope/Rsdoctor jaisa tool) comment karwao taaki dependency add karne ka cost review me dikhe (→ 6.18).

**(f) Idle/viewport prefetch (connection-aware)**

```ts
type Loader = () => Promise<unknown>;

export function prefetchWhenIdle(loaders: Loader[]) {
  const conn = (navigator as Navigator & { connection?: { saveData?: boolean; effectiveType?: string } }).connection;
  if (conn?.saveData || /(^|-)2g$/.test(conn?.effectiveType ?? '')) return;      // data-saver/slow network respect
  const run = () => loaders.forEach((l) => { void l().catch(() => {}); });
  if ('requestIdleCallback' in window) requestIdleCallback(run, { timeout: 5000 });   // starve na ho (2.8)
  else setTimeout(run, 2000);
}
// first interactive ke baad: prefetchWhenIdle([() => Orders.preload(), () => Reports.preload()]);
```

### 6. Real Enterprise Production Scenarios

- **Admin portal, 80+ routes, role-based features**: route-level lazy + role-based chunks. Ek role ko dusre role ka code download nahi karna (perf), lekin ye **security nahi hai** (neeche).
- **Charts/maps/editors (500 KB–2 MB libs)**: user action par load + skeleton.
- **Legacy `moment`/`lodash`/icon-barrel bloat**: analyzer se pakdo, replace/path-import.
- **i18n**: har locale ka bundle lazily; poori translation files initial bundle me nahi.
- **Micro-frontends**: shared React ki duplicate copies, version skew (→ Ch 9). Analyzer me duplicate dependencies.
- **Deploy skew**: lazy chunk 404 → ChunkErrorBoundary + old assets retention.
- **Third-party scripts** (tag managers, chat) bundle se bahar par main-thread cost badi (2.3): budget + owner.
- **Vite 8 migration**: build times 10×-ish ho sakte hain, lekin `manualChunks` object form, `esbuild`→`oxc` config, `rollupOptions`→`rolldownOptions` migration test karo.

### 7. Common Implementation Mistakes

- **Sab kuch lazy**: spinners ka jungle, waterfalls, aur above-the-fold/LCP component lazy.
- Lazy chunk ke liye **preload strategy nahi**.
- **Barrel imports** icon libs/utility libs se; `import _ from 'lodash'`.
- Libraries ke `sideEffects` ko ignore karna ya apni package me galat `false`.
- Dynamic `import(variable)` jo bundler ko poori directory include karne par majboor kare.
- **Mega-vendor** chunk jo har dependency bump par invalidate ho.
- Sirf gzip size dekhna, parse/execute time ignore.
- Duplicate dependencies (alag versions) aur multiple React copies.
- Dev-only code/test utilities production bundle me (`process.env.NODE_ENV` checks na hone par).
- Source maps public serve karna.
- Chunk-load error handling na hona (deploy ke baad white screen).
- Bundle budget bina CI enforcement ke (regressions silently aate hain).

### 8. Performance Implications

- **Cost model**: network (compressed bytes + RTT, 2.2) + parse/compile (uncompressed bytes) + execution (module top-level work). Mid-range phone par 1 MB uncompressed JS sirf parse/execute me hi seconds la sakta hai (device-dependent, measure karo).
- Splitting **initial** cost kam karta hai par **navigation** cost ko request/waterfall se badha sakta hai: preload on intent iska antidote hai.
- Code cache (2.9) repeat visits par compile cost hatata hai: stable URLs aur stable chunk graph.
- Tree shaking + modern targets bytes kam karte hain, lekin runtime execution (framework init, hydration) alag cost hai (→ Ch 7, Ch 12).
- Chhoti chunks bahut badi quantity me: request overhead aur compression efficiency kam. Heuristic: lazy chunks meaningful (kuch dozen KB+) rakho, aur har 3 KB component alag chunk mat banao.
- Hydration cost lazy components ke saath: SSR + lazy components ke interplay (→ Ch 7).

### 9. Security Implications

- **Supply chain**: har dependency attack surface hai (→ 11.5). Bundle audit sirf size nahi, trust bhi: `npm audit`, lockfile, provenance, new dependency review policy. Bundler plugins bhi build-time code execution hain.
- **Code splitting by role ≠ authorization**: role-based chunk URLs predictable hain aur directly download ho sakte hain. Admin code me secrets/internal endpoints ya business rules mat rakho; sab server-side enforce.
- **`import(userInput)`** kabhi nahi: arbitrary module load/path traversal-type risks, aur bundler poori directory include karta hai.
- **Source maps**: public maps source expose karte hain. `sourcemap: 'hidden'` + private upload.
- **CSP**: dynamic imports `script-src` ke andar aate hain: nonce + `strict-dynamic` trust propagation kaise handle hota hai apne CSP policy me test karo (→ 11.2).
- **SRI** third-party/CDN scripts par (2.3). CDN-hosted shared libs ka cache partitioning ki wajah se perf fayda nahi (2.9), to self-host + hashed assets prefer.
- **Chunk retention vs vulnerable code**: purane chunks N din retain karne ka matlab purani (vulnerable) JS kuch time live reh sakti hai: retention window chhota rakho aur critical security fixes ke liye forced-refresh mechanism (version check) rakho.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Client JS kam karna | **RSC / server rendering** (Next.js, → Ch 7) | Framework coupling, server infra |
| Mostly-static content + sprinkles | Islands (Astro) | Different architecture |
| Heavy optional features | `import()` on interaction | Latency on first use, skeleton |
| Team-independent deploys | Module Federation / micro-frontends (→ Ch 9) | Duplicates, version skew, runtime overhead |
| Bundler | Vite 8 (Rolldown) / webpack 5 / Rspack / Turbopack | Ecosystem, config churn, plugin compat |
| Preloading | Hover/idle/viewport / `modulepreload` / Speculation Rules | Wasted bytes, data-saver |
| Lighter libs | Replace (e.g., smaller date/chart libs) | Migration cost, features |

### 11. Best Practices & When NOT to Use Them

- **Measure** (analyzer + RUM), set **budgets**, enforce in CI.
- Route-level split by default; component-level split for heavy/rare features; LCP/above-fold eager.
- Preload on intent; waterfall check network panel me.
- ESM-only deps prefer; `sideEffects` sahi; barrel imports avoid in heavy libs.
- Stable chunk graph (framework alag, volatile app code alag), hashed filenames, retain old assets, chunk-error recovery.
- Modern build targets as per analytics; hidden source maps.
- **Kab NOT**: har component lazy; vendor mega-chunk; manual chunk micromanagement jab bundler default theek hai; preloading sab kuch (bandwidth contention, Save-Data); bundler migrate karna sirf hype se bina plugin compatibility test ke.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I treat JavaScript as the most expensive byte on the page, because after the network it still has to be parsed, compiled and executed, which on mid-range phones can be four to six times slower than on a laptop. So I attack bundle size in three steps: ship less, ship later, ship smaller. I begin by measuring with a bundle analyzer and field data, looking at compressed size, parsed size and execution time, and I set budgets enforced in CI with a bundle diff on each pull request. Shipping less means removing or replacing heavy dependencies; shipping later means route-level code splitting with import and React.lazy, plus component-level splitting for rare, heavy features like editors, charts and maps, while keeping above-the-fold and LCP code eager. The catch is that lazy loading creates request waterfalls, so I preload on intent, hover, focus, viewport or idle, and I respect data-saver settings. Shipping smaller relies on tree shaking, which needs ESM, accurate sideEffects flags and no barrel imports from big libraries, plus modern build targets. I keep chunk graphs stable, with the framework in its own long-lived chunk and no giant vendor bundle, so HTTP and code caches survive deploys, and I handle chunk-load failures after a deploy with a one-time reload and by retaining old assets for a while. Today the biggest structural lever is moving work to the server with Server Components. And I remember role-based chunks are a performance feature, not an authorization boundary, and that source maps should be hidden and uploaded privately."

**Likely follow-ups**: *How does tree shaking work and what breaks it? Why can lazy loading make navigation slower? How would you stop a deploy from causing chunk-load errors? Why avoid a single vendor chunk? What changed in Vite 8 with Rolldown? How do you enforce a bundle budget?*

### 13. Official Documentation & Further Reading

- react.dev: `lazy`, `Suspense`; Vite docs: "Building for Production", `vite:preloadError`, Vite 8 announcement and migration guide (Rolldown `codeSplitting`, `rolldownOptions`)
- webpack docs: Code Splitting, Tree Shaking, `splitChunks`; Rolldown docs; web.dev: "Reduce JavaScript payloads with tree shaking", "Code splitting"
- Chapter 2.9 (cache strategy, code cache), Chapter 7 (RSC/hydration), Chapter 9 (Module Federation), Chapter 12 (performance budgets)

---

<a id="t6-7"></a>
## 6.7 Lists, Keys, Reconciliation Cost & Large-Tree Rendering

📍 *Chapter 6 · Topic 7 of 18*

### 1. Detailed Conceptual Explanation

**Reconciliation ke 2 heuristics** (React ka O(n) diff isi par khada hai):
1. **Element type**: same position par type badla (`<div>` → `<section>`, ya `ComponentA` → `ComponentB`) to purana subtree **unmount**, naya **mount** (state, DOM, effects sab naye).
2. **`key`**: siblings ke beech identity. Same key + same type = same instance (state preserved, sirf changed props update). Key gayab/naya = unmount/mount.

**Key rules:**
- Key **stable, unique among siblings, data-derived** (server `id`) honi chahiye.
- **Index as key** static, kabhi reorder/insert/delete na hone wali list me hi safe hai. Dynamic list me state (input value, focus, checkbox) galat row se chipak jaati hai aur DOM updates wasted hote hain.
- **`Math.random()`/`crypto.randomUUID()` render me** = har render par naya key = **poori list remount** (state loss + mehenga). IDs data ingestion par ek baar assign karo, render me nahi.
- `key` prop component ko pass nahi hoti (props me nahi aati).
- **Key as reset lever**: `<ProfileForm key={user.id} />` user badalne par poori state reset karta hai: `useEffect` se "state sync" karne se behtar (6.8).

**Component identity bug (sabse common hidden perf killer):** component ko doosre component ke **andar define** karna. Har parent render par naya function = naya *type* = **child har baar unmount + mount**. Fix: component ko module scope me nikaalo, ya JSX ko inline likho.

**Large-tree cost drivers:**

| Driver | Kyun mehenga | Lever |
|---|---|---|
| Fiber count (components + host nodes) | Render + reconcile O(N) | Kam components/rows, virtualization (6.15) |
| Per-row work | Hooks, context, selectors, inline objects | Row ko sasta rakho (6.3, 6.4) |
| DOM node count | Style/layout/paint (2.4, 2.5), memory | Fewer nodes, `content-visibility` |
| Layout algorithm | Auto table layout, nested flex/grid | `table-layout: fixed`, containment |
| Event/observer per row | Listeners, IO/RO instances | Delegation, shared observer (2.10) |

**Techniques ka ladder (pehle upar wala try karo):**
1. **Kam data bhejo**: server-side pagination/filter/sort, cursor pagination. Client par 50k rows ka sawaal hi mat uthao.
2. **Cheap rows**: row ko `memo`/compiler + stable props + per-row selector (6.3, 6.4).
3. **`content-visibility: auto`** (2.5) medium lists (hundreds) ke liye: offscreen rows ka style/layout/paint skip, DOM/find-in-page intact.
4. **Progressive rendering**: pehle N rows, baaki chunks me transition ke saath.
5. **Virtualization** (6.15): hazaron+ rows ke liye.
6. **Streaming/Suspense** (Ch 7) initial load ke liye.

**DOM size budget**: Lighthouse ke historical thresholds ~800 nodes warning / ~1,400 nodes error the (heuristic, apne Lighthouse version me verify karo). Asli limit device aur page ke hisaab se measure karo: 10k rows × 5 cells × 3 elements = 150k nodes, jo low-end phone par seconds me parse/layout leta hai.

### 2. Why the Concept Exists

Generic tree diff O(n³) hota hai. React ne do assumptions se O(n) kiya: "alag type = alag subtree" aur "developer `key` se identity batayega." Isliye keys ek **correctness contract** hain (state kis item ki hai), sirf perf hint nahi. Large data UIs (grids, feeds, trees) me ye contract tootne par visible bugs aur perf cliffs dono aate hain.

### 3. Internal Working & Execution Flow

1. Children array par **`reconcileChildrenArray`** do pass chalata hai: (a) index-by-index jab tak keys match, (b) bacha hua old fibers ka **Map by key** (key na ho to index) bana kar new children ko lookup karta hai.
2. Match mila: fiber reuse (props update). Match nahi mila: naya fiber + DOM create; unmatched old fibers **delete** (effects cleanup, DOM remove).
3. **Moves**: reuse hue fibers ki relative order dekh kar kuch ko DOM me "placement" flag milta hai (`lastPlacedIndex` heuristic). Implementation detail: list ke end ka item front par le jaane se zyada DOM moves ho sakte hain, front se end le jaane se kam (verify, version-dependent).
4. **Commit**: saari insert/remove/move operations ek commit me synchronous apply, phir browser style/layout/paint (Ch 2).
5. **Key change = new instance**: purana effects cleanup, naya mount, naya state: isi se `key` reset kaam karta hai aur isi se `Math.random()` key tabaahi karta hai.
6. **Host props diff**: DOM node par sirf changed props/attributes apply hote hain; isliye "re-render" mehenga hota hai tab jab fiber count bada ho ya nodes recreate ho rahe hon.

### 4. ASCII Diagrams

```
 Index key ka bug (item B delete hua)
 before: [A:0 (input "x")] [B:1 (input "y")] [C:2 (input "z")]
 after : [A:0 ] [C:1 ]          ← C ko key=1 mili: React B ka instance (input "y") reuse karta hai
                                 C ka data aaya par input me "y" dikhta hai ❌
 id key: [A][B][C] → [A][C]     ← B ka fiber delete, C ka fiber (input "z") intact ✅
```
```
 Component inside component
 function Page() {
   const Row = () => <li/>;      ← har Page render par NAYA type
   return <ul><Row/></ul>;       ← React: type badla ⇒ unmount + mount (state loss, DOM recreate)
 }
```
```
 Large list cost ladder
 server-side limit ─► cheap rows ─► content-visibility ─► progressive render ─► virtualization
   (data kam)         (per-row ↓)    (offscreen skip)      (N gradually)         (DOM N ↓↓)
```

### 5. Production-Grade Code Examples

**(a) Key correctness: stateful rows + test**

```tsx
import { useState } from 'react';

interface Todo { id: string; title: string }

function TodoRow({ todo, onRemove }: { todo: Todo; onRemove: (id: string) => void }) {
  const [note, setNote] = useState('');                         // row-local state: key sahi na ho to galat row se chipkegi
  return (
    <li>
      <span>{todo.title}</span>
      <input aria-label={`note for ${todo.title}`} value={note} onChange={(e) => setNote(e.target.value)} />
      <button onClick={() => onRemove(todo.id)}>Remove</button>
    </li>
  );
}

export function TodoList({ todos, onRemove }: { todos: Todo[]; onRemove: (id: string) => void }) {
  return (
    <ul>
      {todos.map((t) => <TodoRow key={t.id} todo={t} onRemove={onRemove} />)}   {/* key = server id, index nahi */}
    </ul>
  );
}
```
```tsx
// TodoList.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { it, expect } from 'vitest';

it('first row remove hone par second row ka note us row ke saath rehta hai', async () => {
  const user = userEvent.setup();
  const todos = [{ id: 'a', title: 'A' }, { id: 'b', title: 'B' }];
  const { rerender } = render(<TodoList todos={todos} onRemove={() => {}} />);
  await user.type(screen.getByLabelText('note for B'), 'keep me');

  rerender(<TodoList todos={[todos[1]]} onRemove={() => {}} />);       // A hata do
  expect(screen.getByLabelText('note for B')).toHaveValue('keep me'); // index key hota to ye fail hota (A ka empty instance reuse hota)
});
```
(`toHaveValue` ke liye `@testing-library/jest-dom` setup chahiye.)

**(b) Component identity bug + fix**

```tsx
// ❌ Row har render par naya type: poori list har baar remount
function BadTable({ rows, dense }: { rows: string[]; dense: boolean }) {
  const Row = ({ label }: { label: string }) => <li style={{ padding: dense ? 2 : 8 }}>{label}</li>;
  return <ul>{rows.map((r) => <Row key={r} label={r} />)}</ul>;
}

// ✅ module scope: stable type, dynamic cheez props se
const Row = ({ label, dense }: { label: string; dense: boolean }) => <li style={{ padding: dense ? 2 : 8 }}>{label}</li>;
function GoodTable({ rows, dense }: { rows: string[]; dense: boolean }) {
  return <ul>{rows.map((r) => <Row key={r} label={r} dense={dense} />)}</ul>;
}
```
Detect: Profiler/DevTools me row ka **mount** phase har update par dikhe, ya row ke `useEffect(() => log('mount'), [])` ka log har render par aaye. ESLint `react/no-unstable-nested-components` bhi pakadta hai.

**(c) State reset: `key`, effect nahi**

```tsx
import { useEffect, useState } from 'react';

interface Doc { id: string; body: string }

// ❌ effect se prop→state sync: extra render pass, stale frame flash
function EditorBad({ doc }: { doc: Doc }) {
  const [draft, setDraft] = useState(doc.body);
  useEffect(() => { setDraft(doc.body); }, [doc.id]);      // cascading update (6.1)
  return <textarea value={draft} onChange={(e) => setDraft(e.target.value)} />;
}

// ✅ parent key se pura subtree fresh instance
function EditorPage({ doc }: { doc: Doc }) { return <Editor key={doc.id} doc={doc} />; }
function Editor({ doc }: { doc: Doc }) {
  const [draft, setDraft] = useState(doc.body);             // initial value ek baar
  return <textarea value={draft} onChange={(e) => setDraft(e.target.value)} />;
}
```

**(d) Stable client ids at ingestion (server rows without id)**

```ts
export interface ApiRow { sku?: string; name: string; qty: number }
export interface Row extends ApiRow { rowId: string }

export function withRowIds(rows: ApiRow[]): Row[] {
  return rows.map((r) => ({ ...r, rowId: r.sku ?? crypto.randomUUID() }));   // data layer me ek baar, render me nahi
}
// Server-side stable ids prefer karo: refetch par client ids badal jaate hain (state loss).
// Refetch merge me purane rowId reuse karo agar natural key match ho.
```

**(e) Progressive rendering (stopgap before virtualization)**

```tsx
import { startTransition, useEffect, useState } from 'react';

export function useProgressiveCount(total: number, { initial = 50, step = 150 } = {}) {
  const [count, setCount] = useState(() => Math.min(initial, total));
  useEffect(() => {
    if (count >= total) return;
    const id = requestAnimationFrame(() => {                // frame-aligned (2.6)
      startTransition(() => setCount((c) => Math.min(c + step, total)));   // interruptible: typing/clicks ko jagah (6.5)
    });
    return () => cancelAnimationFrame(id);
  }, [count, total, step]);
  return Math.min(count, total);
}

export function BigList({ rows }: { rows: Row[] }) {
  const visibleCount = useProgressiveCount(rows.length);
  return <ul>{rows.slice(0, visibleCount).map((r) => <RowItem key={r.rowId} row={r} />)}</ul>;
}
declare function RowItem(p: { row: Row }): JSX.Element;
// Dataset badalne par reset: <BigList key={datasetId} rows={rows} />  (effect se reset nahi, key se)
```
Limits: final DOM size wahi rehta hai (memory/layout), isliye hazaron+ rows par virtualization (6.15) hi sahi hai. Fayda: find-in-page, simple a11y, aur first paint jaldi.

**(f) CSS: medium lists aur tables**

```css
.feed-row { content-visibility: auto; contain-intrinsic-size: auto 72px; }   /* offscreen rows skip (2.5) */
.data-table { table-layout: fixed; width: 100%; }                            /* auto layout poore content ko measure karta hai */
.data-table td { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
```

**(g) Profiling recipe (process)**: (1) Profiler ranked view me row component ke render counts, (2) mount phase har update par to identity/key bug, (3) Components track me N × per-row duration, (4) Performance panel me Recalculate Style/Layout node count, (5) fix ke baad 6.1 ka commit-count test.

### 6. Real Enterprise Production Scenarios

- **Reporting tables 10k–50k rows** (finance/insurance portals): server pagination + virtualization + fixed layout. "Download all" export server-side.
- **Chat/feed**: append-only lists, scroll anchoring, keys = message id, `content-visibility` old messages.
- **Tree views** (file explorers, org charts, permission trees): hazaron nodes; lazy-expand children (render only expanded), keys = node id, virtualized flat list of visible nodes.
- **Kanban boards**: card reorder = key-based moves. Drag state ko list state se alag rakho (6.9).
- **Nested comment threads**: recursion depth, per-comment state, collapse = unmount (key stable).
- **Multi-step wizards with dynamic rows**: index keys se input values ki mismatch bug.
- **Component-in-component** legacy code (HOC/render helper patterns) me hidden remounts jo "random state reset" bug ki wajah hote hain.

### 7. Common Implementation Mistakes

- Index as key dynamic list me; `Math.random()` key; key ka `index + id` jaisa unstable combo.
- Component ko render ke andar define karna.
- Duplicate keys (data me duplicate IDs): undefined behavior, wrong rows update/duplicate.
- Index-bound handlers (`onDelete(index)`) jo reorder ke baad galat record par lagte hain.
- Pura 50k dataset client par laake `.filter().map()` render me.
- Per-row `useEffect`/subscription/IntersectionObserver instance (hazaron observers).
- Row me inline object/function props `memo` ke saath (6.4).
- Auto table layout bade tables par.
- `key` ko prop ki tarah read karne ki koshish.
- Fragment shorthand `<>` list me key ke bina (`<Fragment key>` use karo).

### 8. Performance Implications

- Render/commit cost ≈ **O(N)** fibers + DOM ops. Key stability se updates *incremental* rehte hain, warna recreate cost aata hai.
- **Remount cost** = effects cleanup + setup + DOM create + layout: ek galat key/identity poori list ko long task bana deti hai.
- DOM size style recalc/layout ke base cost ko badhata hai (2.4, 2.5). `content-visibility` iska sasta first step hai.
- Memory: har row = fiber + DOM nodes + closures/hooks. Virtualization memory bhi bachata hai.
- Progressive rendering first paint improve karta hai par total CPU kam nahi karta.

### 9. Security Implications

- **Wrong-record actions**: index-keyed rows + index-bound delete/approve handlers = reorder/refetch ke baad **galat record par destructive action**. Hamesha server ids par act karo (aur server-side authorization/ownership check).
- **Duplicate/attacker-controlled keys**: user-supplied IDs duplicate ho sakte hain, UI spoofing/mis-merge. Server-generated unique IDs, client par dedupe.
- **Unbounded lists = client DoS**: API par hard page-size limit, aur client par render cap. Client-side regex/filter ReDoS (→ 1.2, 11.x).
- **XSS in cells**: `dangerouslySetInnerHTML` rows me user content; sanitize + Trusted Types (19.3 ka Trusted Types support, → 11.2).
- **PII in DOM**: hidden/offscreen rows DOM me hote hain (`content-visibility`), find-in-page/copy se readable. Sensitive columns masking server-side.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Few hundred rows | Plain render + `content-visibility` | Simple; DOM abhi bhi bada |
| Thousands+ rows | Virtualization (6.15) | Measuring, a11y, find-in-page |
| Infinite feed | Cursor pagination + IO sentinel | Scroll restoration, duplicates |
| Huge tables | Server-side row model (6.16) | Backend coupling |
| Deep trees | Flatten visible nodes + virtualize | State shape complexity |
| Re-order UX | FLIP/`<ViewTransition>` (6.9) | Measure/animation cost |

### 11. Best Practices & When NOT to Use Them

- Keys = stable server IDs; ids ingestion par assign.
- Components module scope; `key` se intentional reset.
- Server limits + pagination; cheap rows; `content-visibility`/virtualization ladder.
- Observers shared (2.10); listeners delegated.
- **Kab NOT**: virtualization jab list chhoti (<~100–200 simple rows); progressive rendering ko permanent solution banana; `memo` har row par bina props stability ke.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "React's reconciliation is linear because of two assumptions: elements of different types at the same position produce different subtrees, and keys tell React which sibling is which. So keys are a correctness contract, not just a hint: they should be stable, unique ids from the data, never indexes in dynamic lists and never random values generated during render, because the first leaks state between rows and the second remounts everything on every render. A closely related trap is defining a component inside another component, which creates a new component type each render and remounts the subtree. I also use keys deliberately to reset state, for example keying a form by the entity id, instead of syncing props into state with an effect. For large trees I think in terms of a ladder: send less data from the server with pagination, make rows cheap with memoization and per-row selectors, use content-visibility for a few hundred rows, render progressively when needed, and virtualize for thousands, since fiber count, DOM node count and layout cost all scale with the number of rows. On the safety side, index-keyed lists with index-bound actions can apply a delete or approval to the wrong record after a reorder, so actions are always bound to server ids and enforced on the server. I verify with the Profiler, looking for mounts on update and per-row durations, and with a trace for layout cost."

**Likely follow-ups**: *Why is index a bad key? What happens when a key changes? Why does defining a component inside another remount it every render? How does `content-visibility` differ from virtualization? How would you render 50k rows? How do keys help reset state?*

### 13. Official Documentation & Further Reading

- react.dev: "Rendering Lists", "Preserving and Resetting State", "Rules of React" (components module scope), `Fragment`
- React legacy docs: "Reconciliation" (heuristics explained); web.dev: `content-visibility`, "Avoid an excessive DOM size"
- Chapter 2.5 (containment), Chapter 6.15 (virtualization), Chapter 6.3 (per-row selectors)

---

<a id="t6-8"></a>
## 6.8 Effects, Subscriptions & Async Correctness (`useEffectEvent`, Races, Cleanup)

📍 *Chapter 6 · Topic 8 of 18*

### 1. Detailed Conceptual Explanation

**Effect = external system ke saath synchronize karna**, "render ke baad code chalana" nahi. External system = DOM APIs, network, timers, WebSocket, third-party widgets, analytics. Agar React ke andar hi data flow ho (state → state), to effect galat tool hai.

**"You might not need an effect" checklist (perf + correctness dono):**

| Situation | Galat | Sahi |
|---|---|---|
| Derived value (filtered list, full name) | `useEffect` + `setState` | Render me compute (ya `useMemo`/compiler) |
| Prop badla to state reset | Effect me `setState` | `key` se reset (6.7) |
| User action ka response (submit, click) | Effect jo state dekh kar fire ho | Event handler me hi |
| Parent ko notify | Effect me callback | Event handler me dono update |
| State chain (A→B→C) | Effects ki chain | Ek handler/reducer me compute |
| Data fetching | Raw effect har component me | Framework loader / query library / `use()` + Suspense |
| External store subscribe | Effect + setState | `useSyncExternalStore` (6.3) |

**Effect lifecycle:** setup → (dependency badli) cleanup → setup. Unmount par cleanup. **Strict Mode (dev)** mount ko `setup → cleanup → setup` karke dikhata hai taaki missing cleanup pakda jaye (aur `<Activity>` hide/show ke case me bhi yahi contract kaam aata hai, 6.5). Agar effect ye double-run **tod** deta hai (duplicate connection, double analytics), to wo cleanup/idempotency bug hai, Strict Mode ka nahi.

**Dependencies = correctness contract:** effect me padhe jaane wale har reactive value (props/state/derived) ko deps me hona chahiye. Objects/functions ki identity har render badalti hai (6.4) to effect bar-bar re-run: pehle values ko primitives me todo ya effect ke andar create karo.

**`useEffectEvent` (stable, React 19.2):** effect ke andar "event jaisi" logic jo **latest values** dekhe lekin effect ko re-sync na kare.
- Classic: `roomId` badle to reconnect, lekin `theme` badle to nahi, bas connected notification me latest theme chahiye.
- Sirf Effects (ya doosre Effect Events) ke andar call karo, doosre components/hooks ko pass mat karo, aur dependency array bachane ke shortcut ki tarah use mat karo. Jis value par effect ko re-run karna chahiye wo dependency hi rahe.
- Linter (`eslint-plugin-react-hooks` 6.1.1+) ye restrictions enforce karta hai; custom effect hooks ke liye shared setting `additionalEffectHooks` (regex) hai.

**Effect ke types:**
- `useEffect`: passive, aam taur par paint ke baad. Default.
- `useLayoutEffect`: DOM mutation ke baad, paint se **pehle**, synchronous: sirf measurement/positioning jahan flicker na ho. Heavy kaam yahan = delayed paint.
- `useInsertionEffect`: CSS-in-JS style injection (library authors).

**Async correctness (races):**
- Effect me fetch: `userId` jaldi-jaldi badle to purana (slow) response naye ke baad aa kar **stale data overwrite** kar sakta hai.
- Fix: **`AbortController`** (`cleanup` me abort) + `AbortError` ignore, ya query library (dedupe, cancel, cache).
- `AbortSignal.timeout(ms)` aur `AbortSignal.any([...])` se timeout + user-cancel combine.
- **Fetch-on-render waterfalls**: effects render ke *baad* chalte hain, to parent ka effect fetch → data aaya → child render → child ka effect fetch. Fix: route loaders/prefetch/RSC (Ch 7, Ch 10), parallel fetch.
- **Check → await → act** pattern me state badal jaati hai (2.6): re-validate ya server-side atomic.

**Subscriptions:**
- Event listeners: `AbortController` signal se ek line me cleanup (2.10).
- Observers (IO/RO): React 19 me **ref callback cleanup function return** kar sakta hai: effect ke bina observer lifecycle element ke saath.
- Timers/polling: visibility-aware (2.6 ka background throttling).
- WebSocket: reconnection + backoff + cleanup; cross-tab leader (2.11).

**Perf angle:** effects me heavy sync kaam paint ke baad bhi main thread ko block karta hai (INP). `setState` in effect = cascading update (6.1): extra render pass.

### 2. Why the Concept Exists

React render pure hona chahiye (6.4 ka compiler bhi isi par tika hai). Side effects ke liye alag, **declarative synchronization** API chahiye tha: "jab ye values badlein to external system ko sync karo, aur purana sync saaf karo." Class lifecycle (`componentDidMount/Update/WillUnmount`) me ye logic teen jagah bikhra hota tha aur bugs aam the. Effects ne ise ek jagah rakha. Phir concurrent React me renders interrupt/restart ho sakte hain aur Activity hide/show karta hai, isliye effects ka **idempotent + cleanup-safe** hona ab zaroori contract ban gaya.

### 3. Internal Working & Execution Flow

1. Render phase me effect callbacks sirf **record** hote hain (hook state me, deps ke saath). Execute nahi hote.
2. Commit ke baad: layout effects (sync), phir paint ke baad passive effects (usually). Discrete input ke result me React passive effects ko jaldi flush kar sakta hai.
3. Deps `Object.is` se compare: badle to purana cleanup, phir naya setup. Sab cleanups pehle, phir setups.
4. Strict Mode dev me mount par extra `cleanup → setup`. Activity hidden par cleanup, visible par setup (6.5).
5. `useEffectEvent`: callback latest committed render ka closure dekhta hai; effect ke deps me nahi aata.
6. Effect ke andar `setState` naya render schedule karta hai: kabhi kabhi usi commit ke turant baad, extra pass.

### 4. ASCII Diagrams

```
 Effect lifecycle
 render ─► commit ─► layout effects ─► paint ─► passive effects: setup
 deps badli ─► (cleanup old) ─► (setup new)      unmount ─► cleanup
 Strict Mode dev: setup ─► cleanup ─► setup   (cleanup-safety ka test)
```
```
 Race (bina abort)
 id=1 fetch ───────────────────────────► response (slow) ─┐
 id=2 fetch ─────────► response (fast) ─► setState(2)      └─► setState(1) ❌ stale overwrite
 abort cleanup: id=2 effect start hote hi fetch#1 abort ─► response#1 kabhi apply nahi
```
```
 Kaunsa hook?
 value badle to external system re-sync?  ─► dependency (useEffect)
 sirf latest value padhni hai, re-sync nahi? ─► useEffectEvent (effect ke andar call)
 user action ka response?                  ─► event handler (effect nahi)
 external store?                           ─► useSyncExternalStore
 paint se pehle measure?                   ─► useLayoutEffect (chhota kaam)
```

### 5. Production-Grade Code Examples

**(a) Race-safe fetch effect (samajhne ke liye; production me query library)**

```ts
import { useEffect, useState } from 'react';

type State<T> =
  | { status: 'idle' }
  | { status: 'loading'; data?: T }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error; data?: T };

export class HttpError extends Error { constructor(public status: number) { super(`HTTP ${status}`); } }

export function useJson<T>(url: string | null, timeoutMs = 10_000): State<T> {
  const [state, setState] = useState<State<T>>({ status: 'idle' });

  useEffect(() => {
    if (!url) return;
    const ac = new AbortController();
    const signal = AbortSignal.any([ac.signal, AbortSignal.timeout(timeoutMs)]);   // cleanup abort + timeout

    setState((s) => ({ status: 'loading', data: 'data' in s ? s.data : undefined }));  // stale-while-loading: purana data dikhta rahe
    fetch(url, { signal, credentials: 'same-origin' })
      .then((r) => { if (!r.ok) throw new HttpError(r.status); return r.json() as Promise<T>; })
      .then((data) => setState({ status: 'success', data }))
      .catch((err: unknown) => {
        if (ac.signal.aborted) return;                       // hamari cleanup se abort: ignore (naya effect chal raha hai)
        setState((s) => ({ status: 'error', error: err as Error, data: 'data' in s ? s.data : undefined }));
      });

    return () => ac.abort();                                  // deps badle / unmount: in-flight request cancel
  }, [url, timeoutMs]);

  return state;
}
```
Dhyan: yahan setState effect ke andar hai (loading flag): isliye ye "tutorial" version hai. Production me TanStack Query/RTK Query/loaders (Ch 10): cache, dedupe, retries, devtools. `AbortSignal.any` modern browsers me hai, feature-detect/polyfill version-wise verify karo.

**(b) `useEffectEvent`: reconnect sirf `roomId` par**

```tsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, theme }: { roomId: string; theme: 'light' | 'dark' }) {
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme);          // latest theme dikhega, theme badalne par reconnect nahi
  });

  useEffect(() => {
    const conn = createConnection(roomId);
    conn.on('connected', () => onConnected());      // Effect ke andar call: allowed
    conn.connect();
    return () => conn.disconnect();
  }, [roomId]);                                     // onConnected deps me NAHI (linter 6.1.1+ ise jaanta hai)
  return null;
}
declare function createConnection(id: string): { on(e: string, cb: () => void): void; connect(): void; disconnect(): void };
declare function showNotification(m: string, theme: string): void;
```
```tsx
// ❌ galat use: deps chhupana: pageUrl badle to log nahi hoga
const logVisit = useEffectEvent(() => log(pageUrl));
useEffect(() => { logVisit(); }, []);               // bug: pageUrl missing
// ✅ jo value effect ko re-run karwani hai wo dependency me
useEffect(() => { log(pageUrl); }, [pageUrl]);
```

**(c) Observer lifecycle: ref callback cleanup (React 19) + cheap sizing**

```tsx
import { useState, type RefCallback } from 'react';

export function useInlineSize(): [RefCallback<HTMLElement>, number] {
  const [width, setWidth] = useState(0);
  const ref: RefCallback<HTMLElement> = (el) => {
    if (!el) return;
    const ro = new ResizeObserver(([entry]) => setWidth(Math.round(entry.contentBoxSize[0].inlineSize)));
    ro.observe(el);
    return () => ro.disconnect();                   // React 19: ref callback cleanup return
  };
  return [ref, width];
}
// Inline ref function har render par naya hai: React 19 me purana cleanup + naya setup chalta hai.
// Isliye in production: useCallback/compiler se stable ref ya observer ko module-level shared rakho (2.10, 6.15).
```
Container queries (2.5) se aksar ye JS hi hat jaati hai.

**(d) Effect anti-patterns → replacements**

```tsx
import { useEffect, useState } from 'react';
declare const first: string, last: string, submitted: boolean, value: string, onChange: (v: string) => void;
declare const setValue: (v: string) => void;
declare const api: { save(f: unknown): Promise<void> };
declare const form: unknown;

// ❌ derived state via effect
const [full, setFull] = useState('');
useEffect(() => { setFull(`${first} ${last}`); }, [first, last]);
// ✅ render me compute
const fullName = `${first} ${last}`;

// ❌ event ka kaam effect me
useEffect(() => { if (submitted) api.save(form); }, [submitted]);
// ✅ handler me
function onSubmit(e: React.FormEvent) { e.preventDefault(); void api.save(form); }

// ❌ parent notify via effect
useEffect(() => { onChange(value); }, [value]);
// ✅ jahan value badli wahin dono
function handleChange(next: string) { setValue(next); onChange(next); }
```

**(e) Strict Mode cleanup test (idempotent effects)**

```tsx
import { StrictMode, useEffect } from 'react';
import { render } from '@testing-library/react';
import { expect, it, vi } from 'vitest';

it('effect Strict Mode double-run ke baad bhi balanced rehta hai', () => {
  let active = 0;
  const connect = vi.fn(() => { active++; });
  const disconnect = vi.fn(() => { active--; });

  function Probe() {
    useEffect(() => { connect(); return () => disconnect(); }, []);
    return null;
  }

  const { unmount } = render(<StrictMode><Probe /></StrictMode>);
  expect(active).toBe(1);                // mount: connect, cleanup, connect (dev): ek active
  unmount();
  expect(active).toBe(0);                // koi leak nahi
});
```

### 6. Real Enterprise Production Scenarios

- **Dashboards with effect-fetch per widget**: parent/child waterfalls, har widget 3 sequential requests. Fix: route-level loaders + parallel prefetch + query cache.
- **WebSocket leaks** SPA route changes par: cleanup missing, duplicate connections, server load. Strict Mode + leak tests.
- **Analytics double-fire**: effect me `track('view')` Strict Mode/Activity/bfcache restore (2.11) par duplicate. Idempotent + dedupe token.
- **Token refresh race**: do requests ek saath refresh trigger karti hain. Single-flight promise.
- **Account switch**: purane user ka slow response naye user ke UI me (abort + cache keyed by user id).
- **Autosave**: debounce + abort + latest-wins, `visibilitychange` par flush (2.11).
- **Polling** hidden tab me (2.6 throttle): visibility-aware ya push.

### 7. Common Implementation Mistakes

- Effect jahan handler/derivation chahiye.
- Missing/ignored deps (`eslint-disable`), ya `useEffectEvent` se deps chhupana.
- Object/function/array deps jo har render naye (infinite/extra re-runs).
- Fetch me abort/cancel nahi; `AbortError` ko error maan lena.
- `async` function ko seedha effect callback banana (cleanup return nahi hota): andar async IIFE.
- Cleanup bhoolna (listeners, timers, sockets, observers).
- `setState` after unmount ke worry me `isMounted` flags (abort/cleanup better).
- `useLayoutEffect` me heavy/network kaam.
- Effects ki chain se state machine banana.
- Strict Mode double-run ko hata dena ("bug nahi, feature").

### 8. Performance Implications

- Har effect ek commit ke baad ka main-thread kaam hai: bahut saare effects/subscriptions per row = mounting cost.
- Effect me setState = extra render pass (cascading update).
- Fetch-on-render = serial latency (RTT, 2.2) × depth.
- Cleanup cost bhi real hai (unmount ke time): thousands of listeners ek saath remove hona.
- `useLayoutEffect` ka sync kaam paint rokta hai: sirf measure/position, chhota.
- Observers/listeners: shared + delegated (2.10); high-frequency events rAF me coalesce.

### 9. Security Implications

- **Cross-user data bleed via races/caches**: account switch ya logout ke baad aaya stale response purane user ka data naye session me dikha sakta hai. Abort on user change, cache keys me user/tenant id, logout par cache clear + sockets close.
- **Secrets in URLs**: WebSocket/EventSource query strings me tokens logs/history me leak (2.2 Referer). Cookie/subprotocol/ticket-based auth.
- **`postMessage` listeners**: origin + source check (2.10), cleanup.
- **Effect-driven redirects/open redirects**: user-controlled `returnUrl` ko validate.
- **Credentials**: `fetch` default `credentials` aur CORS semantics; CSRF (SameSite + tokens, 2.11).
- **Third-party script loaders in effects**: dynamically inject `<script>` = trust boundary (2.3, 11.5): SRI/CSP nonce, allow-list.
- Logging effect errors/PII: error reporter me request bodies/tokens redact.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Server data | Query library / framework loaders / RSC | Library concepts, caching rules |
| Suspense-style data | `use(promise)` + cache | Cache design, promise identity |
| External store | `useSyncExternalStore` (6.3) | Sync updates |
| Event-ish logic in effects | `useEffectEvent` | Strict usage rules |
| DOM lifecycle | Ref callback cleanup | Identity/stability care |
| Cross-system sync | Effects (still) | Cleanup/idempotency discipline |
| Server-first | RSC / server actions (Ch 7) | Architecture shift |

### 11. Best Practices & When NOT to Use Them

- Pehle poocho: "kya ye React ke bahar ki cheez se sync hai?" Nahi to effect nahi.
- Har effect: **deps sahi, cleanup, abort, idempotent** (Strict Mode test).
- Fetch libraries/loaders prefer; waterfalls trace me dekho.
- `useEffectEvent` sirf true event logic ke liye; lint 6.1.1+.
- **Kab NOT**: `useEffectEvent` dependencies bachane ke liye; `useLayoutEffect` heavy kaam ke liye; effects me state chains; fetch-in-effect jab framework/query layer available ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I treat an effect as a way to synchronize a component with something outside React, like the network, a socket, a timer or a third-party widget, not as a place to run code after render. So before writing one I check whether it should be a derivation during render, an event handler, a key-based reset, or a useSyncExternalStore subscription, because effects add a commit-then-extra-render cycle and are where most bugs hide. When I do write one, I make it correct under three conditions: dependencies are complete, cleanup undoes setup, and the effect is idempotent, which Strict Mode tests by running setup, cleanup, setup in development, and which also matters for Activity hiding and showing UI. For asynchronous work, the main hazard is races, where a slow older response overwrites a newer one, so I cancel in cleanup with AbortController and ignore the resulting AbortError, or better, delegate to a query library or route loader, which also avoids fetch-on-render waterfalls. useEffectEvent lets an effect read the latest props and state without re-synchronizing, for example not reconnecting a socket when only the theme changes, but it must only be called from inside effects, and it's not a way to hide dependencies. On the security side, stale responses after an account switch can show one user's data to another, so I abort on user change, key caches by user, and close sockets on logout."

**Likely follow-ups**: *Why does Strict Mode run effects twice? How do you prevent stale responses overwriting new ones? When do you use `useEffectEvent` and when not? Why are fetch-in-effect waterfalls slow? What's wrong with `setState` in an effect? `useEffect` vs `useLayoutEffect`?*

### 13. Official Documentation & Further Reading

- react.dev: "Synchronizing with Effects", "You Might Not Need an Effect", "Separating Events from Effects", `useEffect`, `useLayoutEffect`, `useEffectEvent`, `eslint-plugin-react-hooks`
- MDN: `AbortController`, `AbortSignal.timeout()`/`any()`; Chapter 2.10 (listeners/observers), 2.11 (bfcache), 6.3 (stores), Chapter 10 (data fetching/caching)

---

<a id="t6-9"></a>
## 6.9 Animation & Gesture Performance in React (FLIP, View Transitions, Scroll-Driven, Motion Libraries)

📍 *Chapter 6 · Topic 9 of 18*

### 1. Detailed Conceptual Explanation

Chapter 2.7 ne diya ki **kya animate karna sasta hai** (`transform`/`opacity` compositor par). Chapter 2.8/2.6 ne frame budget diya. Is topic me **React ke saath ye kaise combine ho**: asli galti ye hai ki animation ko **React state ke through har frame** chalaya jaye.

**Golden rule:** animation ka *start/stop* React state ho sakta hai. **Per-frame values React state nahi** (60 renders/sec = poora subtree reconcile 60 baar).

**Animation tools ka ladder (sasta → mehenga/flexible):**

1. **CSS transitions/animations** + class/attribute toggle (ek state change, baaki browser): default choice.
2. **Scroll-driven CSS animations** (`animation-timeline: scroll()/view()`): ab sab major browsers me Baseline Newly available (Chrome/Edge 115, Safari 26, Firefox 159, 27 Oct 2026). Compositor thread par chalti hain. Scroll listeners + `setState` ki jagah ye. Fallback ke liye feature detect (`@supports (animation-timeline: scroll())`), aur Baseline "newly" ka matlab hai purane browser versions abhi bhi hain.
3. **Web Animations API** (`el.animate(...)` via ref): imperative, promise-based, compositor-capable (2.7).
4. **`<ViewTransition>` (React 19.3 stable)**: route/tab/list-reorder/shared-element animations.
5. **Animation libraries** (Motion, GSAP, react-spring): physics, gestures, orchestration. Per-frame values library ke internal values me (React state me nahi).
6. **rAF loop → ref/CSS variable**: custom per-frame, React render bypass.
7. **Canvas/WebGL** (6.14): data-dense ya particle-style.

**View Transitions in React (19.3):**
- Update jab Transition (`startTransition`), Suspense reveal ya similar ke andar ho aur `<ViewTransition>` child ka style badle ya wo mount/unmount ho, to React animate karta hai.
- Default animation browser ka **cross-fade** hai. Custom animation CSS classes (`enter`, `exit`, `update`, `share` props) ya event props (`onEnter`, `onExit`, `onShare`, `onUpdate`) se WAAPI ke saath.
- **Pitfall (docs):** enter/exit tabhi fire hote hain jab `<ViewTransition>` component ke andar sabse upar ho; beech me `<div>` wrap kar diya to silently band.
- `name` sirf shared-element transitions ke liye; baaki cases me React unique names khud banata hai.
- Abhi sirf DOM (React Native alag).
- **Browser support**: same-document view transitions: Chrome/Edge 111, Firefox 144, Safari 18. Unsupported browsers me update bina animation ke apply hota hai (progressive enhancement).
- **Perf caveats (verify apne target browsers par):** transition ke dauran browser old/new snapshots capture karta hai (extra render cost), aur animation chalte waqt page ke elements interactive nahi rehte (overlay pseudo-elements ki wajah se). Isliye transitions chhoti (~200–300 ms) rakho aur INP par asar measure karo (2.8): "next paint" ka timing transition capture se shift ho sakta hai.

**Enter/exit animation ka React problem:** unmount par element turant DOM se hat jata hai, exit animation ke liye jagah nahi. Options: `<ViewTransition>` exit, library (AnimatePresence-style), ya CSS `@starting-style` + `transition-behavior: allow-discrete` jisse `display`/`overlay` jaise discrete properties bhi transition hoti hain (browser support apne targets par verify karo).

**FLIP** (First-Last-Invert-Play, 2.7): layout change ko transform animation me badalna. React me traditionally `useLayoutEffect` me measure + `el.animate`. 19.3 ke baad simple reorders/appearance ke liye `<ViewTransition>` zyada simple hai. Complex shared layouts ke liye library.

**Gestures (drag, swipe, pinch):**
- **Pointer Events** (`pointerdown/move/up`) mouse+touch+pen ek hi API. `setPointerCapture` taaki pointer element ke bahar jaye to bhi events milte rahein.
- **`touch-action`** CSS (`none`/`pan-y`) taaki browser scroll/zoom gesture JS `preventDefault` ke bina hand-off kare (passive listeners, 2.10).
- Move par **rAF coalescing** + `transform` ref ke through; **state commit sirf gesture end par** (drop position, order).
- Gesture handlers non-passive sirf jahan zaroori (2.10).

**Library angle (Motion, formerly Framer Motion):** `MotionValue` (e.g., `useMotionValue`, `useTransform`) per-frame values React re-render ke bina update karte hain. Bundle size: `LazyMotion` + `m` component se features lazy load. Layout animations (`layout` prop) measure + transform karte hain: bhaari trees par costly. (Package/export names version-wise verify: `motion/react`.)

**Accessibility + policy:** `prefers-reduced-motion` respect karo (vestibular issues). EU me accessibility regulations (European Accessibility Act, 2025 se lagu) ke context me motion controls ko compliance checklist me rakho (scope apne product/legal team se verify karo).

### 2. Why the Concept Exists

React ka model "state change → re-render" discrete updates ke liye bana hai, continuous 60 fps values ke liye nahi. Isliye animation tooling **React ke render loop ke bahar** ki taraf evolve hui: CSS/WAAPI/compositor, MotionValues, aur ab View Transitions jo React ke commit se integrate hote hain. Browser platform ne bhi catch up kiya: scroll-driven animations (Baseline Oct 2026) ne scroll-linked effects ke liye JS scroll listeners ki zarurat khatam ki.

### 3. Internal Working & Execution Flow

1. **CSS/WAAPI**: React sirf class/style set karta hai (ek commit); animation browser ke animation engine me chalti hai. `transform`/`opacity` compositor par (2.7), main thread busy ho tab bhi smooth.
2. **rAF → ref**: callback rendering step me chalta hai (2.6), `el.style.transform = ...` seedha DOM me: React render/commit skip, style recalc + (agar sirf transform) composite.
3. **`<ViewTransition>`**: commit ke dauran React `document.startViewTransition` ko apne mutation phase ke saath coordinate karta hai: old snapshot → DOM mutate → new snapshot → browser pseudo-elements (`::view-transition-*`) animate karte hain. Isliye ye Transition/Suspense updates ke saath bind hai, plain urgent updates ke saath nahi.
4. **Scroll-driven**: animation timeline scroll offset se drive hoti hai (browser/compositor), JS scroll handler nahi.
5. **Gesture drag**: pointer events main thread par aate hain; move handler rAF me transform likhta hai. Isliye main thread busy ho to drag jank hoga (compositor-only nahi). Heavy kaam gesture ke dauran avoid.

### 4. ASCII Diagrams

```
 Galat vs sahi per-frame animation
 ❌ rAF ─► setState(x) ─► React render+commit ─► style/layout ─► paint   (60× / sec, poora subtree)
 ✅ rAF ─► el.style.transform=... (ref)      ─► composite               (React bypass)
 ✅ CSS/WAAPI transform/opacity               ─► compositor only         (main thread bhi free)
```
```
 <ViewTransition> flow
 startTransition(setState) ─► React render (background) ─► commit:
    old snapshot ─► DOM mutate ─► new snapshot ─► ::view-transition animates (default cross-fade)
 enter/exit: ViewTransition component ke andar sabse upar hona chahiye (beech me <div> nahi)
```
```
 Gesture drag
 pointerdown ─► setPointerCapture ─► pointermove ─► [rAF] transform (ref)
                                            └─ pointerup ─► state commit (final position) + settle animation
 CSS: touch-action: none (drag handle)  → browser scroll hijack nahi
```
```
 Kya choose karein
 hover/state change?        ─► CSS transition
 scroll-linked?             ─► animation-timeline (Baseline) ─► fallback JS
 route/tab/list reorder?    ─► <ViewTransition>
 enter/exit, simple?        ─► CSS @starting-style / ViewTransition
 physics/gestures/orchestration ─► Motion/GSAP (MotionValues, lazy-loaded)
 particles/charts (dense)   ─► canvas/WebGL (6.14)
```

### 5. Production-Grade Code Examples

**(a) CSS-first enter/exit (toast) + reduced motion**

```css
.toast {
  transition: opacity 180ms ease-out, transform 180ms ease-out,
              display 180ms allow-discrete, overlay 180ms allow-discrete;   /* discrete props transition (browser support verify) */
}
.toast[data-state='open'] { opacity: 1; transform: none; }
.toast[data-state='closed'] { opacity: 0; transform: translateY(8px); display: none; }

@starting-style {                                                  /* mount ke pehle frame ki starting values */
  .toast[data-state='open'] { opacity: 0; transform: translateY(8px); }
}

@media (prefers-reduced-motion: reduce) {
  .toast { transition: opacity 120ms linear; transform: none; }    /* motion hatao, accessibility */
}
```
```tsx
function Toast({ open, children }: { open: boolean; children: React.ReactNode }) {
  return <div className="toast" role="status" data-state={open ? 'open' : 'closed'}>{children}</div>;   // React sirf data-state badalta hai
}
```
Agar target browsers me `@starting-style`/`allow-discrete` na ho to library ya `<ViewTransition>` fallback.

**(b) Pointer-driven drag: ref transform + rAF, state sirf end par**

```tsx
import { useRef, type PointerEvent as ReactPointerEvent } from 'react';

export function useDrag<T extends HTMLElement>(onEnd: (dx: number, dy: number) => void) {
  const ref = useRef<T>(null);
  const start = useRef<{ x: number; y: number; id: number } | null>(null);
  const delta = useRef({ dx: 0, dy: 0 });
  const raf = useRef(0);

  const paint = () => {
    raf.current = 0;
    if (ref.current) ref.current.style.transform = `translate3d(${delta.current.dx}px, ${delta.current.dy}px, 0)`;
  };

  return {
    ref,
    handlers: {
      onPointerDown(e: ReactPointerEvent<T>) {
        e.currentTarget.setPointerCapture(e.pointerId);          // pointer bahar jaye tab bhi events milte rahein
        start.current = { x: e.clientX, y: e.clientY, id: e.pointerId };
      },
      onPointerMove(e: ReactPointerEvent<T>) {
        const s = start.current;
        if (!s || s.id !== e.pointerId) return;
        delta.current = { dx: e.clientX - s.x, dy: e.clientY - s.y };
        if (!raf.current) raf.current = requestAnimationFrame(paint);   // frame me ek hi write (coalesce)
      },
      onPointerUp(e: ReactPointerEvent<T>) {
        if (!start.current) return;
        cancelAnimationFrame(raf.current); raf.current = 0;
        e.currentTarget.releasePointerCapture(e.pointerId);
        const { dx, dy } = delta.current;
        start.current = null;
        delta.current = { dx: 0, dy: 0 };
        ref.current?.animate([{ transform: `translate3d(${dx}px, ${dy}px, 0)` }, { transform: 'none' }], { duration: 160, easing: 'ease-out' });   // settle (compositor)
        if (ref.current) ref.current.style.transform = '';
        onEnd(dx, dy);                                            // React state: sirf yahan
      },
    },
  };
}
```
```tsx
function Card({ onDrop }: { onDrop: (dx: number, dy: number) => void }) {
  const { ref, handlers } = useDrag<HTMLDivElement>(onDrop);
  return <div ref={ref} {...handlers} style={{ touchAction: 'none', willChange: 'transform' }} className="card">Drag me</div>;
}
```
`will-change` sirf drag ke dauran lagana better (2.7): yahan simplified. Production me keyboard-accessible alternative (arrow keys) bhi do (a11y), aur `pointercancel` handle karo.

**(c) List reorder: `<ViewTransition>` (19.3)**

```tsx
import { ViewTransition, startTransition, useState } from 'react';

interface Task { id: string; title: string; due: number }

export function Tasks({ tasks }: { tasks: Task[] }) {
  const [sort, setSort] = useState<'title' | 'due'>('title');
  const sorted = [...tasks].sort((a, b) => (sort === 'title' ? a.title.localeCompare(b.title) : a.due - b.due));

  return (
    <>
      <button onClick={() => startTransition(() => setSort((s) => (s === 'title' ? 'due' : 'title')))}>
        Sort by {sort === 'title' ? 'due date' : 'title'}
      </button>
      <ul>
        {sorted.map((t) => (
          <ViewTransition key={t.id}>                      {/* DOM node ke upar: <li> se pehle */}
            <li>{t.title}</li>
          </ViewTransition>
        ))}
      </ul>
    </>
  );
}
```
Zaroori: update **`startTransition` ke andar** ho, warna animation trigger nahi hoti. Default cross-fade/move browser pseudo-elements se. Bade lists (hundreds) me snapshots mehengi ho sakti hain: sirf visible items ya chhoti lists par.

**(d) Motion: MotionValues + lazy features (bundle-aware)**

```tsx
import { LazyMotion, domAnimation, m, useMotionValue, useTransform } from 'motion/react';   // package/exports version-wise verify

export function Swipeable({ children, onDismiss }: { children: React.ReactNode; onDismiss: () => void }) {
  const x = useMotionValue(0);                                   // React state nahi: per-frame re-render nahi
  const opacity = useTransform(x, [-160, 0, 160], [0.2, 1, 0.2]);
  return (
    <LazyMotion features={domAnimation} strict>                 {/* features lazy: initial bundle chhota; strict = sirf `m` allowed */}
      <m.div
        drag="x"
        style={{ x, opacity, touchAction: 'pan-y' }}
        dragConstraints={{ left: 0, right: 0 }}
        onDragEnd={(_, info) => { if (Math.abs(info.offset.x) > 120) onDismiss(); }}   // state/commit sirf end par
      >
        {children}
      </m.div>
    </LazyMotion>
  );
}
```
Library JS-driven transforms main thread par chalte hain (kuch cases me WAAPI-accelerated, library docs verify). Isliye gesture ke dauran main thread free rakho.

**(e) Scroll progress: CSS-only (Baseline) + fallback**

```css
.progress {
  transform-origin: 0 50%;
  transform: scaleX(0);
  animation: grow 1ms linear both;          /* Firefox ko non-zero duration chahiye */
  animation-timeline: scroll(nearest block); /* shorthand ke BAAD likho: shorthand ise reset kar deta hai */
}
@keyframes grow { to { transform: scaleX(1); } }

@supports not (animation-timeline: scroll()) {
  .progress { display: none; }              /* ya JS fallback (rAF + passive scroll) */
}
```
`overflow: hidden` element scroller ban jata hai aur `scroll(nearest)` galat target pakad sakta hai: `overflow: clip` use karo jahan scroll nahi chahiye.

**(f) Animation loop (rAF) jo hidden tab me pause aur React render bypass kare**

```ts
import { useEffect, useEffectEvent } from 'react';

export function useAnimationLoop(onTick: (now: number, dt: number) => void, enabled = true) {
  const tick = useEffectEvent(onTick);                  // latest callback, loop re-start nahi hota (6.8)

  useEffect(() => {
    if (!enabled) return;
    let id = 0;
    let last = 0;

    const frame = (now: number) => {
      tick(now, last ? now - last : 0);
      last = now;
      id = requestAnimationFrame(frame);
    };
    const start = () => { last = 0; id = requestAnimationFrame(frame); };     // dt reset: tab wapas aane par bada jump nahi
    const stop = () => cancelAnimationFrame(id);
    const onVisibility = () => (document.visibilityState === 'visible' ? start() : stop());

    document.addEventListener('visibilitychange', onVisibility);
    if (document.visibilityState === 'visible') start();
    return () => { stop(); document.removeEventListener('visibilitychange', onVisibility); };
  }, [enabled]);
}
// tick me DOM/canvas/ref me likho, setState nahi. Offscreen elements ke liye IntersectionObserver se enabled=false (2.10).
```

**(g) Verification (process)**: Performance panel me animation ke dauran: (1) Layout/Recalculate Style na dikhe (transform/opacity only), (2) Paint flashing minimal, (3) Layers panel me layer count/memory, (4) main thread busy simulate karke (CPU throttle + busy loop) check ki compositor animations smooth rahin, (5) INP/LoAF me animation-start interaction ka processing/presentation delay.

### 6. Real Enterprise Production Scenarios

- **Marketing/landing pages with scroll effects** low-end Android par: JS scroll listeners → scroll-driven CSS (fallbacks ke saath).
- **Kanban/DnD boards**: drag me transform+rAF, drop par state commit; keyboard DnD alternative.
- **Route/tab transitions** in admin apps: `<ViewTransition>` + Transition navigation (6.5), short durations.
- **Live charts/tickers**: per-frame React state ki jagah canvas/ref updates (6.13, 6.14).
- **Accordion/expand-collapse**: `height` animate = layout har frame: `grid-template-rows` trick ya `<ViewTransition>`/FLIP.
- **Skeleton shimmer**: `background-position` animate paint-heavy: transform-based shimmer.
- **Heavy Lottie/GIF animations** onboarding me: bundle + CPU; lazy-load, pause offscreen, reduced-motion me static.
- **Accessibility audits** (public sector/EU clients): reduced-motion, pause controls, no flashing.

### 7. Common Implementation Mistakes

- **Per-frame `setState`** (`requestAnimationFrame(() => setX(...))`).
- Layout properties (`height`, `top`, `left`, `width`) animate karna (2.5/2.7).
- `will-change` hamesha on, ya har element par (layer explosion).
- `<ViewTransition>` ke andar beech me DOM wrapper (enter/exit silent fail), ya update ko transition me wrap na karna.
- `<ViewTransition>` ko bade lists (1000s items) par lagana.
- Gesture handlers non-passive document/window par; `touch-action` na lagana.
- Animation libraries ko poora bundle me import (LazyMotion/code-splitting na karna).
- `prefers-reduced-motion` ignore.
- Infinite animations offscreen/hidden tab me chalte rehna (battery/CPU).
- Drag me state se hi position drive karna aur keyboard alternative na dena.
- Scroll-driven CSS me `animation` shorthand ke pehle `animation-timeline` likhna (reset ho jata hai).

### 8. Performance Implications

- **Compositor-only** (`transform`, `opacity`, scroll-driven timelines) main thread busy hone par bhi smooth; baaki sab per-frame style/layout/paint.
- Per-frame React render = (6.1) poora render+commit 60×/sec: INP/jank.
- View Transitions: snapshot capture + extra compositing layers; short, targeted use.
- Layers memory (area × 4 bytes × tiles, 2.7): bahut saare `will-change`/composited elements mobile par costly.
- Gesture drag main-thread dependent: pointermove par heavy handlers/`getBoundingClientRect` mat karo.
- Library bundle: Motion/GSAP size (6.6): lazy features, route-level splitting.

### 9. Security Implications

- **UI redress / clickjacking via animation**: element ko click ke thik pehle move/fade karke user ko galat button par click karwana. Sensitive actions (payment confirm, permission grant) par **animations/moving targets avoid**, critical buttons ko stable rakho aur short enable-delay; `frame-ancestors` (2.5, 11.x).
- **Untrusted animation assets**: Lottie JSON/SVG user-supplied ho to XSS/DoS (huge files, scripts in SVG): sanitize, size limit, sandbox iframes, `img` tag se SVG load (script nahi chalte).
- **View Transitions snapshots** me page content (sensitive data) temporarily raster ki tarah hold hota hai: sensitive screens (OTP, balances) par transitions ka privacy review; same-origin scope.
- **Fingerprinting** low risk, lekin `prefers-reduced-motion` aur timing APIs fingerprint signals hain (privacy-sensitive apps).
- **A11y/regulatory risk**: bina motion controls ke flashing/parallax compliance issues create karta hai.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Simple state-based motion | CSS transitions | Limited choreography |
| Imperative control | WAAPI | No physics sugar |
| Route/list/shared-element | `<ViewTransition>` (19.3) | Browser support/caveats, snapshot cost |
| Scroll-linked | CSS scroll-driven (Baseline) vs JS (IO/scroll) | New spec details, fallback for older browsers |
| Physics/gestures | Motion / react-spring / GSAP | Bundle size, main-thread JS |
| Dense/real-time visuals | Canvas / WebGL / OffscreenCanvas | A11y/text cost (6.14) |
| Declarative layout animation | Library `layout` / FLIP | Measure cost on big trees |

### 11. Best Practices & When NOT to Use Them

- **CSS/WAAPI/transform+opacity first**; per-frame React state kabhi nahi.
- Start/stop = state; progress = CSS/ref/library values.
- `<ViewTransition>` Transition updates ke saath, chhoti durations, supported-browser progressive enhancement.
- Gestures: pointer events + `touch-action` + rAF + commit at end + keyboard alternative.
- `prefers-reduced-motion`, pause offscreen/hidden, `will-change` lifecycle.
- **Kab NOT**: animation library jab CSS kaafi ho; View Transitions huge lists/security-sensitive screens par; JS scroll listeners jab Baseline scroll-driven CSS available ho aur fallback acceptable ho; auto-playing decorative animation low-power/reduced-motion users par.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "My rule for animation in React is that React state may start or stop an animation, but it must never drive it frame by frame, because updating state sixty times a second re-renders a subtree each time. So I move continuous motion out of the render loop: CSS transitions and animations for state changes, the Web Animations API through refs for imperative control, and values written directly to a ref or CSS variable inside requestAnimationFrame, and I stick to transform and opacity so the compositor can run them even when the main thread is busy. For scroll-linked effects I now use CSS scroll-driven animations, which became Baseline in every major engine this autumn and also run off the main thread, with a feature-detected fallback for older browsers. For route changes, tab switches and list reorders, React 19.3's stable ViewTransition component hooks into the browser's View Transition API: updates wrapped in a transition animate with a cross-fade by default, with custom classes or Web Animations callbacks when needed; I keep those transitions short and avoid them on huge lists because snapshots cost something. For gestures I use pointer events with pointer capture and touch-action, coalesce moves in rAF, write transforms through refs, and only commit React state when the gesture ends, with a keyboard alternative. I load animation libraries lazily, respect prefers-reduced-motion, pause offscreen and hidden animations, and keep moving targets away from security-sensitive buttons to avoid UI redress. I verify with a trace that animations are compositor-only, with no layout or paint work per frame."

**Likely follow-ups**: *Why is per-frame `setState` bad? Which properties are compositor-only? How does `<ViewTransition>` decide when to animate? Why do exit animations need special handling in React? How would you implement drag-and-drop smoothly? When would you choose a library over CSS/WAAPI? What does scroll-driven animation replace?*

### 13. Official Documentation & Further Reading

- react.dev: `<ViewTransition>`, `addTransitionType`, React 19.3 blog; `useTransition`
- MDN: View Transition API, Web Animations API, CSS scroll-driven animations (`animation-timeline`, `scroll()`, `view()`), `@starting-style`, Pointer Events, `touch-action`
- web.dev: "Web platform" monthly posts (Baseline status), animations guide; Chapter 2.7 (compositing), 2.8 (frame pipeline), 2.10 (passive listeners)
- Motion docs (LazyMotion, MotionValues, layout animations); WCAG 2.3.3 (Animation from Interactions)

---

<a id="t6-10"></a>
## 6.10 Component Architecture: Composition, Compound Components, Headless UI, Hook Design

📍 *Chapter 6 · Topic 10 of 18*

### 1. Detailed Conceptual Explanation

Component architecture ka matlab "folder structure" nahi, **API design** hai: ek component ka public contract (props, children, events, refs, accessibility) jo bade teams ke liye stable rahe aur performance (6.2–6.4) ko tod na de.

**Core principle: composition over configuration.**
- **Configuration**: `<DataCard title="..." subtitle="..." showFooter footerText="..." actions={[...]} variant="x" onActionClick={...} />`. Har naye use-case par ek aur prop: **prop explosion**, aur har prop ek branch.
- **Composition**: `<Card><Card.Header>…</Card.Header><Card.Body/>…</Card>`. Consumer structure control karta hai (inversion of control), component sirf behavior + a11y deta hai.

**Patterns (kab kaun sa):**

| Pattern | Kya | Kab |
|---|---|---|
| **Children/slots** | `children` + named slot props (`header`, `footer`) | Simple layouts |
| **Compound components** | Parent state + context, sub-components (`Tabs`, `Tabs.List`, `Tabs.Trigger`, `Tabs.Panel`) | Related parts jo implicit state share karein (tabs, accordion, menu, select) |
| **Headless hook** | Behavior + a11y props return, UI tumhari (`useTabs()` → prop getters) | Custom rendering, multiple frameworks |
| **Headless components** | Unstyled but a11y-complete components (Base UI, React Aria, Radix lineage) | Design systems: style tumhari, behavior library ki |
| **Render prop / `render` prop** | Function/element jo final DOM element decide kare | Polymorphism (`<Button render={<a href/>}/>`), virtualization |
| **Controlled + uncontrolled** | `value/defaultValue/onValueChange` dono | Reusable inputs/widgets |
| **State reducer** | Consumer internal state transitions ko override kare | Libraries/complex widgets |

**Polymorphism ka modern tarika:** `as` prop (type-heavy) ya `asChild` (Radix) ya **`render` prop** (Base UI). Base UI v1.1 ne `mergeProps` public kiya aur `useRender` ke types export kiye: ye wahi utilities hain jo apni library me polymorphic components banane me kaam aati hain (handlers chain, className/style merge, ref merge).

**React 19 ergonomics (API surface chhota kiya):**
- `ref` ab function components me **normal prop** hai (`forwardRef` ki zarurat nahi, aage deprecate hone ki direction).
- `<Context value={...}>` provider shorthand, `use(Context)` (conditional bhi).
- Ref callbacks se **cleanup function** return ho sakta hai (6.8).
- 19.3 me Fragment Refs stable (multi-node observers/focus ke liye useful).

**Headless landscape (Dec 2026, verified):** Base UI 1.x (MUI + ex-Radix/Floating UI maintainers; v1.0 stable Dec 11, 2025; package `@base-ui/react`; 35 accessible components; MUI ne MUI Base ko deprecate karke Base UI ko long-term unstyled foundation bataya), React Aria Components (Adobe; alag API), Radix Primitives (widely used; long-term maintenance par community me uncertainty ki discussion rahi hai, secondary reports ke mutabiq: maintenance status khud evaluate karo), Ariakit, Headless UI. **shadcn/ui** = copy-paste model: components tumhare repo me aate hain (ownership + patching responsibility). Decision framework: maintenance health, a11y depth (keyboard, screen readers, RTL/i18n, IME), bundle size, SSR/RSC support, escape hatches.

**Design system layering:**
```
tokens (color, space, type) → primitives (headless, a11y) → styled components → patterns (forms, tables) → product features
```
Upar wali layer neeche wali ko import kare, ulta nahi (6.11 ke dependency rules).

**Hook design rules (custom hooks):**
1. **Ek hook, ek concern.** Logic share hoti hai, state nahi (har call apna state).
2. **Stable return references** (callbacks `useCallback`/compiler, objects memoized) taaki consumers ke effect deps/memo na tootein (6.4).
3. **Options object** (positional args nahi) + sensible defaults, tuple sirf 2 values tak, warna named object.
4. **No hidden global side effects**, cleanup-safe (6.8), SSR-safe (no `window` in render).
5. **Return prop getters** (headless): a11y attributes + handlers ek jagah.
6. **Naming**: `useXxx`, event props `onXxxChange`, booleans `isX/hasX`.

**Anti-patterns:** `React.Children.map` + `cloneElement` se implicit injection (fragments/wrappers me toot-ta hai, types weak): context use karo. **Premature abstraction**: pehle 2–3 duplicates dekho (rule of three).

### 2. Why the Concept Exists

- 2015–2018 me HOCs aur render props se logic reuse hota tha ("wrapper hell"); hooks (2019) ne wo replace kiya.
- Component libraries me **configuration APIs** (e.g., `columns`, `renderCell`, 40 props) unmaintainable ho gayi.
- **Accessibility** (WAI-ARIA Authoring Practices: keyboard nav, focus, roles) manually har team ke liye dohrana mehenga aur galat hota hai. Isi se **headless** libraries aayi: behavior shared, styling alag.
- Large orgs me design system ek **platform product** ban gaya (versioning, deprecations, codemods → 6.12).

### 3. Internal Working & Execution Flow

1. **Compound components**: parent state + `Context` value; children `use(Context)` se read karte hain. Context change par saare consumers re-render (6.2): isliye value stable, state/dispatch split jahan zaroori.
2. **`useId`**: SSR-safe unique ids (hydration mismatch nahi) `aria-controls`/`aria-labelledby` linking ke liye.
3. **`useControllableState`**: `value !== undefined` = controlled. Internal state sirf uncontrolled me update hoti hai; `onChange` hamesha call.
4. **`render`/`asChild` polymorphism**: library consumer ke element ko clone karke merged props (handlers chain, className/style merge, refs merge) inject karti hai. React 19 me `element.props.ref` se ref padhte hain.
5. **Roving tabindex/focus management**: ek item `tabIndex=0`, baaki `-1`; arrow keys focus move; `Home/End`. Dialogs me focus trap + restore; overlays top layer (`<dialog>`/popover, 2.7).
6. **Floating UI/positioning** layout reads (`getBoundingClientRect`) + `autoUpdate` (ResizeObserver/scroll): layout cost (2.5): lazy-mount popups.

### 4. ASCII Diagrams

```
 Configuration vs Composition
 ❌ <Card title subtitle showFooter footerText actions variant onActionClick … />   (prop explosion)
 ✅ <Card>
      <Card.Header>…</Card.Header>      consumer structure control karta hai
      <Card.Body>…</Card.Body>
    </Card>                              component: behavior + a11y + context
```
```
 Compound components
 <Tabs value onValueChange>            ← state owner (Context.Provider)
    ├ <Tabs.List> (keyboard nav)
    │    ├ <Tabs.Trigger value="a">     ← use(Context): selected? ids? setValue
    │    └ <Tabs.Trigger value="b">
    └ <Tabs.Panel value="a">            ← selected ? children : null/hidden
```
```
 Design system layers (dependency arrows sirf neeche ki taraf)
 product features ─► patterns ─► styled components ─► headless primitives ─► tokens/utils
```
```
 Hook contract
 useThing(options) ─► { state, stable actions, prop getters }   (stable refs, cleanup, SSR-safe)
```

### 5. Production-Grade Code Examples

**(a) Controlled/uncontrolled primitive**

```ts
// useControllableState.ts
import { useCallback, useState } from 'react';

export function useControllableState<T>({ value, defaultValue, onChange }: {
  value?: T;
  defaultValue: T;
  onChange?: (next: T) => void;
}) {
  const [inner, setInner] = useState(defaultValue);
  const controlled = value !== undefined;
  const current = controlled ? (value as T) : inner;

  const setValue = useCallback((next: T) => {
    if (!controlled) setInner(next);       // uncontrolled: internal update
    onChange?.(next);                      // dono modes me notify
  }, [controlled, onChange]);

  return [current, setValue] as const;
}
```

**(b) Compound `Tabs`: context + `useId` + roving focus (keyboard accessible)**

```tsx
import { createContext, use, useId, useMemo, type KeyboardEvent, type ReactNode } from 'react';
import { useControllableState } from './useControllableState';

interface TabsContextValue { value: string; setValue: (v: string) => void; baseId: string }
const TabsContext = createContext<TabsContextValue | null>(null);

function useTabsContext() {
  const ctx = use(TabsContext);
  if (!ctx) throw new Error('Tabs.* components must be used inside <Tabs>');   // loud failure, silent undefined nahi
  return ctx;
}

interface TabsProps { value?: string; defaultValue?: string; onValueChange?: (v: string) => void; children: ReactNode }

export function Tabs({ value, defaultValue = '', onValueChange, children }: TabsProps) {
  const baseId = useId();                                                     // SSR-safe ids
  const [current, setCurrent] = useControllableState({ value, defaultValue, onChange: onValueChange });
  const ctx = useMemo(() => ({ value: current, setValue: setCurrent, baseId }), [current, setCurrent, baseId]);
  return <TabsContext value={ctx}>{children}</TabsContext>;
}

Tabs.List = function TabsList({ label, children }: { label: string; children: ReactNode }) {
  const onKeyDown = (e: KeyboardEvent<HTMLDivElement>) => {
    const tabs = Array.from(e.currentTarget.querySelectorAll<HTMLElement>('[role="tab"]:not([disabled])'));
    const i = tabs.indexOf(document.activeElement as HTMLElement);
    if (i < 0) return;
    const target = ({ ArrowRight: (i + 1) % tabs.length, ArrowLeft: (i - 1 + tabs.length) % tabs.length, Home: 0, End: tabs.length - 1 } as Record<string, number>)[e.key];
    if (target === undefined) return;
    e.preventDefault();
    tabs[target].focus();                                                     // focus par trigger select (automatic activation)
  };
  return <div role="tablist" aria-label={label} onKeyDown={onKeyDown}>{children}</div>;
};

Tabs.Trigger = function TabsTrigger({ value, disabled, children }: { value: string; disabled?: boolean; children: ReactNode }) {
  const { value: active, setValue, baseId } = useTabsContext();
  const selected = active === value;
  return (
    <button
      role="tab" type="button" disabled={disabled}
      id={`${baseId}-tab-${value}`} aria-controls={`${baseId}-panel-${value}`}
      aria-selected={selected}
      tabIndex={selected ? 0 : -1}                                            // roving tabindex
      onClick={() => setValue(value)} onFocus={() => setValue(value)}
    >{children}</button>
  );
};

Tabs.Panel = function TabsPanel({ value, keepMounted = false, children }: { value: string; keepMounted?: boolean; children: ReactNode }) {
  const { value: active, baseId } = useTabsContext();
  const selected = active === value;
  if (!selected && !keepMounted) return null;                                 // heavy panels unmounted: perf
  return (
    <div role="tabpanel" id={`${baseId}-panel-${value}`} aria-labelledby={`${baseId}-tab-${value}`} hidden={!selected} tabIndex={0}>
      {children}
    </div>
  );
};
```
Dhyan: `value` me spaces/special chars ho to id sanitize karo. Is simple version me context value change par saare triggers re-render hote hain (kuch triggers hi hote hain, acceptable). Bade collections (menu items 500+) me split context ya store (6.3). Production me library (Base UI/React Aria) prefer karo: a11y edge cases (RTL, IME, screen readers) bahut hain.

**(c) Polymorphic `render` prop + `mergeProps` (concept; production me library utilities)**

```tsx
import { cloneElement, isValidElement, type ButtonHTMLAttributes, type ReactElement } from 'react';

type AnyProps = Record<string, any>;

export function mergeProps(slot: AnyProps, child: AnyProps): AnyProps {
  const merged: AnyProps = { ...slot, ...child };                              // child props default override
  for (const key of Object.keys(slot)) {
    const s = slot[key], c = child[key];
    if (/^on[A-Z]/.test(key) && typeof s === 'function' && typeof c === 'function') {
      merged[key] = (...args: unknown[]) => { c(...args); s(...args); };       // handlers chain (child pehle)
    } else if (key === 'className') merged.className = [s, c].filter(Boolean).join(' ');
    else if (key === 'style') merged.style = { ...s, ...c };
  }
  return merged;
}

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  render?: ReactElement<AnyProps> | ((props: AnyProps) => ReactElement);
}

export function Button({ render, ...rest }: ButtonProps) {
  const base: AnyProps = { type: render ? undefined : 'button', 'data-ui': 'button', ...rest };
  if (isValidElement(render)) return cloneElement(render, mergeProps(base, render.props));   // <Button render={<a href="/x"/>}>
  if (typeof render === 'function') return render(base);
  return <button {...(base as ButtonHTMLAttributes<HTMLButtonElement>)} />;
}
// <Button render={<Link to="/orders" />}>Orders</Button>   → router Link, button styles/behavior
// Ref merging (React 19: ref prop) aur disabled/aria semantics library utilities se handle karo.
```
Security: `href` jaisi props user-controlled hon to `javascript:` URL validate (neeche Security).

**(d) Hook design: stable API**

```ts
import { useCallback, useMemo, useState } from 'react';

export function useDisclosure(initial = false) {
  const [isOpen, setOpen] = useState(initial);
  const open = useCallback(() => setOpen(true), []);
  const close = useCallback(() => setOpen(false), []);
  const toggle = useCallback(() => setOpen((v) => !v), []);
  return useMemo(() => ({ isOpen, open, close, toggle, set: setOpen }), [isOpen, open, close, toggle]);   // consumers ke deps stable
}
```

**(e) State reducer pattern (inversion of control)**

```ts
import { useReducer } from 'react';

type StepperState = { step: number };
type StepperAction = { type: 'next' } | { type: 'prev' } | { type: 'goto'; step: number };

const defaultReducer = (s: StepperState, a: StepperAction): StepperState => {
  switch (a.type) {
    case 'next': return { step: s.step + 1 };
    case 'prev': return { step: Math.max(0, s.step - 1) };
    case 'goto': return { step: a.step };
  }
};

export function useStepper({ stateReducer = (_s, _a, proposed) => proposed }: {
  stateReducer?: (state: StepperState, action: StepperAction, proposed: StepperState) => StepperState;
} = {}) {
  return useReducer((s: StepperState, a: StepperAction) => stateReducer(s, a, defaultReducer(s, a)), { step: 0 });
}
// Consumer: wizard ko step 3 se aage jaane se rokna (validation fail) bina library fork kiye:
// useStepper({ stateReducer: (s, a, proposed) => (a.type === 'next' && !isValid(s.step) ? s : proposed) })
declare function isValid(step: number): boolean;
```

**(f) Variants type-safe (boolean explosion ke bajay)**

```ts
type ButtonBase = { children: React.ReactNode; size?: 'sm' | 'md' | 'lg' };
type ButtonProps = ButtonBase & (
  | { variant?: 'solid' | 'outline'; href?: never; onClick?: () => void }
  | { variant: 'link'; href: string; onClick?: never }          // link variant ko href mandatory
);
```

**(g) A11y + keyboard test (contract test)**

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { it, expect } from 'vitest';

it('Tabs arrow keys se navigate karte hain aur ARIA wiring sahi hai', async () => {
  const user = userEvent.setup();
  render(
    <Tabs defaultValue="a">
      <Tabs.List label="Sections"><Tabs.Trigger value="a">A</Tabs.Trigger><Tabs.Trigger value="b">B</Tabs.Trigger></Tabs.List>
      <Tabs.Panel value="a">Panel A</Tabs.Panel>
      <Tabs.Panel value="b">Panel B</Tabs.Panel>
    </Tabs>,
  );
  await user.tab();                                   // selected tab par focus
  await user.keyboard('{ArrowRight}');
  expect(screen.getByRole('tab', { name: 'B' })).toHaveAttribute('aria-selected', 'true');
  expect(screen.getByRole('tabpanel')).toHaveTextContent('Panel B');
  expect(screen.getByRole('tab', { name: 'B' })).toHaveAttribute('aria-controls', screen.getByRole('tabpanel').id);
});
// axe automation (jest-axe/vitest-axe) bhi lagao: automated checks a11y ka sirf ek hissa pakadte hain.
```

### 6. Real Enterprise Production Scenarios

- **Design-system team + 8 product teams**: headless primitives (Base UI/React Aria) + company tokens; versioned package, Storybook + visual regression, codemods (6.12).
- **MUI/Radix migration**: Radix-style `asChild` → `render` prop mapping; wrappers ek layer me taaki product code touch na ho.
- **Data tables/pickers** (hard a11y): library lo, khud mat likho (keyboard grid navigation, aria-grid, IME).
- **White-label/multi-brand**: tokens + CSS variables (2.4), component API unchanged.
- **Compliance** (EU accessibility regulations, public-sector/banking clients): keyboard/screen-reader acceptance criteria per component, automated + manual audits.
- **Form systems**: controlled/uncontrolled dual API + RHF integration (6.2).

### 7. Common Implementation Mistakes

- **Boolean/prop explosion** (`isPrimary isLarge isRounded hasIcon iconLeft …`).
- `cloneElement`/`Children.map` se hidden injection; children fragment/wrapper me ho to toot jata hai.
- Compound components ko context ke bina "index" magic se jodna.
- Hard-coded ids (`id="tab-1"`): SSR/multiple instances par collision. `useId` use karo.
- Rest props ko galat element par spread, ref forward na karna, `className` override na dena.
- Hook jo naya object/function har render return kare (consumer memo/effects toot-te hain).
- Hook me global singleton state chhupana, ya side effects mount par bina cleanup.
- Sirf controlled ya sirf uncontrolled support.
- **Premature abstraction** (ek use-case ke liye generic engine), "design system" before 3 real consumers.
- A11y ko afterthought samajhna: keyboard/focus/aria ke bina "headless-less" custom widgets.

### 8. Performance Implications

- **Composition scope**: stateful wrapper + `children` (6.2) re-render scope chhota rakhta hai: compound components me state owner ke andar sirf consumers re-render ho, content nahi.
- **Context value stability** (6.2): inline object value = har consumer re-render. Split state/dispatch jab zaroori.
- Headless libraries tree-shakeable + per-component imports (6.6): bundle me sirf use hue components.
- Polymorphism/cloneElement overhead negligible; asli cost hota hai **positioning/measurement** (Floating UI) aur **portals/overlays** ke mount: lazy mount, `keepMounted` false.
- Large option lists (select/combobox with 10k items): virtualization (6.15) ya server-side search.
- Hook APIs me unstable refs consumers me cascading re-renders/effect re-runs paida karte hain.

### 9. Security Implications

- **URL props**: polymorphic `Link`/`Button` me user-controlled `href` → `javascript:`/`data:` URL XSS. Allow-list schemes (`https:`, `mailto:`, relative), `rel="noopener noreferrer"` jahan `target="_blank"`.
- **Prop spread of untrusted data**: `<div {...userProps} />` me attacker `dangerouslySetInnerHTML` ya event-like props inject kar sake (agar object untrusted JSON se aaya). Props whitelist karo.
- **`dangerouslySetInnerHTML`** ko component API me expose mat karo; rich text ke liye sanitizer + Trusted Types (19.3 integration, → 11.2).
- **Overlays/top layer/focus trap**: UI spoofing/clickjacking (2.5, 2.7): modals ko focus return aur Escape handling; sensitive confirmations ko animations/moving targets se bachao (6.9).
- **Supply chain**: UI libs bahut transitive deps lati hain; copy-paste (shadcn-style) components ka matlab **tum patch karoge** (security fixes auto nahi aate). Internal package ownership (6.12).
- **A11y = legal/security-adjacent**: screen-reader users ke liye misleading ARIA se social-engineering confusion (fake labels) ho sakta hai: labels truthful rakho.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Behavior + a11y, custom look | Base UI / React Aria / Radix / Ariakit | Library API learning, maintenance health check |
| Own the code | shadcn-style copy-paste | You own patches/updates |
| Full styled kit | MUI / Mantine / Chakra-style | Theming limits, bundle, lock-in |
| Cross-framework | Web Components (Lit/Shoelace) | SSR/React integration friction (2.10) |
| Logic only | Custom hooks / headless hooks | You write the UI/a11y wiring |
| Polymorphism | `render` prop / `asChild` / `as` | Type complexity vs ergonomics |
| Custom build | In-house primitives | Highest a11y/maintenance cost |

### 11. Best Practices & When NOT to Use Them

- Composition first; compound components jahan parts implicit state share karte hain.
- Controlled + uncontrolled dono; `useId`; stable context values; loud errors for misuse.
- A11y by default (keyboard, focus, roles): library ya WAI-ARIA APG patterns follow.
- Hook APIs: options object, stable returns, cleanup, SSR-safe.
- API review process + codemods + deprecation policy (6.12).
- **Kab NOT**: compound-component abstraction jab ek hi use hai; headless library ke bina apna combobox/date-picker; render props jab simple hook kaafi ho; design system tab tak mat banao jab tak 3+ consumers aur dedicated owner na ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I design components around composition rather than configuration: instead of a card with forty props, I give consumers a small set of parts that share state through context, so they control the structure while the component owns behavior and accessibility. Compound components work well for tabs, menus and accordions: a root holds state and the parts read it through context, with ids from useId so SSR and multiple instances are safe, roving tabindex and arrow-key handling for keyboard users, and a controlled and uncontrolled API, value, defaultValue and onValueChange, so teams can adopt it either way. For polymorphism I prefer a render prop or asChild with proper prop merging, chaining handlers, merging class names and refs, over an as prop, and in React 19 refs are plain props, so forwardRef mostly disappears. For a design system I layer tokens, headless primitives, styled components and patterns, and I buy the primitives, for example Base UI, React Aria or Radix, because keyboard, focus, RTL and IME edge cases are expensive to get right, while I check maintenance health, bundle impact and escape hatches. Custom hooks follow a few rules: one concern, options object, stable returned references so consumers' memoization and effects don't break, SSR safety and cleanup. On the security side I validate URL schemes on polymorphic links, whitelist spread props, and never expose raw HTML injection in a component API."

**Likely follow-ups**: *Compound components vs render props vs hooks? How do you design controlled/uncontrolled components? Why `useId`? How do you make a component polymorphic safely? How do you avoid re-render storms with context in a compound component? Build vs buy a11y primitives?*

### 13. Official Documentation & Further Reading

- react.dev: "Passing Props", "Reusing Logic with Custom Hooks", `useId`, `use`, React 19 release notes (ref as prop, context shorthand)
- WAI-ARIA Authoring Practices Guide (patterns: tabs, menu, dialog, combobox); Base UI docs (`render` prop, `mergeProps`, `useRender`); React Aria docs; Radix Primitives docs
- Community pattern references (compound components, state reducer, prop getters); Chapter 2.10 (Shadow DOM/custom elements), 6.2 (context), 6.4 (memoization)

---

<a id="t6-11"></a>
## 6.11 Frontend DDD & Modularity: Bounded Contexts, Feature Slices, Dependency Rules

📍 *Chapter 6 · Topic 11 of 18*

### 1. Detailed Conceptual Explanation

Scale par frontend ka asli dushman performance nahi, **coupling** hai: har team har file import karti hai, ek change se 30 files tootti hain, koi owner nahi. **Folder-by-type** structure (`components/`, `hooks/`, `utils/`, `store/`) is problem ko dikhata nahi, badhata hai: "orders ka code" 6 folders me bikhra hota hai.

**DDD ke concepts jo frontend par map hote hain:**

| DDD concept | Matlab | Frontend equivalent |
|---|---|---|
| **Ubiquitous language** | Business aur code ek hi shabdawali | Component/type/route names domain words (`Claim`, `Policy`) |
| **Bounded context** | Ek model, ek vocabulary, apni boundary ("Customer" in Billing ≠ "Customer" in Support) | Feature module/package: apni UI + state + API client + types + tests |
| **Subdomain** (core/supporting/generic) | Kahan competitive advantage, kahan commodity | Core me invest, generic (auth, settings) buy/standardize |
| **Context map** | Contexts ke beech relationships | Kaun kis public API par depend karta hai |
| **Anti-Corruption Layer (ACL)** | Bahari model ko apne model me translate | API DTO → domain model mapper (zod parse + `toOrder`) |
| **Shared kernel** | Chhota, jaan-boojh kar shared model | `shared/` ya `packages/contracts` (kam rakho) |
| **Domain logic** | Business rules, framework-free | Pure TS (`canCancel(order)`) jo React se independent ho |

**Module structure (ek bounded context ke andar):**
```
features/orders/
  index.ts            ← PUBLIC API (sirf yahi bahar se import hoga)
  ui/                 ← components (React)
  model/              ← state, hooks, selectors, domain logic (pure TS)
  api/                ← DTOs, clients, mappers (ACL)
  lib/                ← internal helpers
```
**Dependency rule:** dependencies **ek disha** me: `ui → model → domain`. Domain logic React/HTTP ko nahi jaanta. Isse test aasan, framework migration (Next → Remix etc.) sasti, aur Server/Client split (Ch 7) saaf.

**Ports & adapters (hexagonal) frontend me:** `OrdersPort` interface (`list`, `cancel`), adapters (REST, GraphQL, in-memory mock). App composition root (`app/`) decide karta hai konsa adapter. Fayda: tests (fake adapter), BFF/GraphQL switch, Storybook mocks. Over-engineering se bacho: chhote CRUD apps me direct query hook kaafi.

**Feature-Sliced Design (FSD) v2.1** ek concrete convention hai:
- Layers (upar → neeche): `app`, `pages`, `widgets`, `features`, `entities`, `shared`. Import rule: module sirf strictly lower layers se import kare. `processes/` layer v2.1 me deprecated hai.
- **Slices** (layer ke andar business folders) ek-doosre ko same layer me import nahi karte; entities me zaroorat par `@x` notation (specialized public API) se explicit cross-import.
- **Public API**: slice ke bahar se sirf `index.ts`. Internal files private.
- **"Pages First" (v2.1)**: pehle code pages/widgets me rakho, reuse ki zarurat par hi lower layers (features/entities) me nikaalo: premature extraction rokta hai.
- FSD = **structure convention**, DDD = **modeling approach**. Dono combine ho sakte hain: bounded context ≈ business slice group; ACL = `api/` segment. Lint tooling: Steiger.

**Cross-context communication (prefer order):**
1. **Composition at page/widget level**: parent (composition root) dono contexts ko compose karta hai, props/callbacks se data pass.
2. **URL/route params** (shareable, loosely coupled).
3. **Public API calls** (context ka exported hook/function).
4. **Shared query cache keys** (data layer, Ch 10).
5. **Typed events** (last resort; hidden coupling, debugging mushkil).
**Global state as hidden coupling** se bacho: ek global store jise sab features read/write karein = bounded contexts ka khatam hona.

**Environment boundaries (Next.js/RSC):** server-only code (secrets, DB) aur client code ko modules ke level par alag rakho (`server-only`/`client-only` marker packages), taaki accidental client bundle leak build-time par fail ho.

**Boundary rules (enforce karne layak):** (1) public API only, (2) no circular deps, (3) layer direction, (4) shared kernel chhota, (5) cross-context data contracts typed + validated, (6) har module ka owner.

### 2. Why the Concept Exists

- Frontends ab "UI layer" nahi, **business applications** hain (insurance claims, trading, ERP). Domain complexity UI me aa gayi, aur 50+ developers ek codebase me kaam karte hain.
- Folder-by-type me **change locality** nahi: ek feature badalne ke liye 6 folders. Coupling invisible rehti hai jab tak build/test tootein.
- DDD (Eric Evans, 2003) ne backend complexity ke liye bounded contexts diye; frontend teams ne wahi vocabulary + FSD/Nx jaisi conventions borrow ki.
- Micro-frontends (Ch 9) *organizational* boundary hain; bina modular monolith ke unhe adopt karna distributed monolith banata hai.

### 3. Internal Working & Execution Flow

- **Boundaries enforcement static analysis se hota hai**: linters/graph tools import statements parse karke module graph banate hain (TS path aliases resolve karke) aur rules se compare karte hain. TS `paths` **kuch enforce nahi karta**, sirf resolution hai.
- **Package-level encapsulation**: workspace package me `package.json` `exports` field Node/bundler resolution ko restrict karta hai: `@acme/orders/internal/x` import fail (6.12).
- **Cycles**: A→B→A runtime me partially-initialized exports, tree-shaking gadbad, HMR/test issues. Graph tools (dependency-cruiser, madge) cycles dhoondte hain.
- **ACL runtime**: `zod.parse` unknown keys strip karta hai, types validate: backend contract drift pehle hi boundary par pakda jata hai, UI ke andar `undefined is not a function` nahi.
- **Bundlers**: barrel files (`index.ts` re-export-all) public API ke liye convenient hain par tree-shaking/dev startup (6.6) par asar: named, explicit exports rakho, `sideEffects` sahi.

### 4. ASCII Diagrams

```
 Context map (frontend)
 [Catalog] ──published API──► [Cart] ──► [Checkout] ──ACL──► [Payments (3rd-party model)]
     │                                              ▲
     └──────── shared kernel (Money, Locale) ───────┘      composition root (app/pages) inhe jodta hai
```
```
 FSD v2.1 layers (import sirf neeche ki taraf)
 app ─► pages ─► widgets ─► features ─► entities ─► shared
 same-layer slice ─✖─ same-layer slice      (entities: @x notation se explicit exception)
 slice ke bahar sirf index.ts (public API)
```
```
 Module internals (dependency rule)
 ui (React) ─► model (state/hooks) ─► domain (pure TS rules)
                    │
                    └─► api (DTO ─ACL→ domain mapper) ─► network
 domain React/HTTP ko nahi jaanta
```
```
 Cross-context: kaise baat karein (preferred → last resort)
 composition at page ▸ URL params ▸ public API call ▸ shared cache key ▸ typed event
```

### 5. Production-Grade Code Examples

**(a) Bounded context: public API + private internals**

```ts
// features/orders/index.ts: sirf yahi bahar se import hoga
export { OrdersTable } from './ui/OrdersTable';
export { useOrders, useCancelOrder } from './model/hooks';
export type { Order, OrderStatus } from './model/order';
export { canCancel } from './model/order';            // domain rule public (read-only)
// ui/, model/internal, api/ private: doosre features inhe import nahi karenge
```

**(b) ACL: DTO → domain mapping (validate at the boundary) + pure domain logic**

```ts
// features/orders/api/dto.ts
import { z } from 'zod';

export const OrderDto = z.object({
  order_id: z.string(),
  status_code: z.enum(['O', 'C', 'X']),
  total_cents: z.number().int().nonnegative(),
  currency: z.string().length(3),
  customer: z.object({ id: z.string(), full_name: z.string() }),
});
export type OrderDto = z.infer<typeof OrderDto>;
```
```ts
// features/orders/model/order.ts: domain: React/HTTP-free
export type OrderStatus = 'open' | 'closed' | 'cancelled';
export interface Money { amountMinor: number; currency: string }
export interface Order { id: string; status: OrderStatus; total: Money; customerName: string }

export const canCancel = (o: Order): boolean => o.status === 'open';    // pure business rule: unit-testable
```
```ts
// features/orders/api/mapper.ts: anti-corruption layer
import type { Order, OrderStatus } from '../model/order';
import { OrderDto } from './dto';

const STATUS: Record<OrderDto['status_code'], OrderStatus> = { O: 'open', C: 'closed', X: 'cancelled' };

export function toOrder(raw: unknown): Order {
  const dto = OrderDto.parse(raw);                          // contract drift yahin fail: UI ke andar nahi
  return {
    id: dto.order_id,
    status: STATUS[dto.status_code],
    total: { amountMinor: dto.total_cents, currency: dto.currency },
    customerName: dto.customer.full_name,
  };
}
```
Backend field rename hui to sirf `dto.ts` + `mapper.ts` badlega: UI/domain untouched.

**(c) Ports & adapters with composition root**

```ts
// features/orders/model/port.ts
import type { Order } from './order';
export interface OrdersPort {
  list(params: { status?: string; cursor?: string }, signal?: AbortSignal): Promise<{ items: Order[]; nextCursor?: string }>;
  cancel(id: string): Promise<void>;
}
```
```tsx
// features/orders/model/OrdersProvider.tsx
import { createContext, use, type ReactNode } from 'react';
import type { OrdersPort } from './port';

const OrdersPortContext = createContext<OrdersPort | null>(null);
export const OrdersProvider = ({ port, children }: { port: OrdersPort; children: ReactNode }) =>
  <OrdersPortContext value={port}>{children}</OrdersPortContext>;
export function useOrdersPort() {
  const p = use(OrdersPortContext);
  if (!p) throw new Error('OrdersProvider missing');
  return p;
}
// app/composition.tsx: <OrdersProvider port={restOrdersAdapter}>  |  tests/Storybook: inMemoryOrdersAdapter
```
Chhoti apps me ye layer overkill hai: jab testability/multiple backends/BFF migration real ho tab.

**(d) Rules as code: ESLint (core) + dependency-cruiser**

```js
// eslint.config.js (fragment): feature internals ban
export default [{
  files: ['src/**/*.{ts,tsx}'],
  rules: {
    'no-restricted-imports': ['error', { patterns: [
      { group: ['@/features/*/*', '!@/features/*/index'], message: 'Feature ke sirf public API (index.ts) se import karo.' },
      { group: ['@/widgets/*/*'], message: 'Widget internals private hain.' },
    ] }],
  },
}];
```
```js
// .dependency-cruiser.cjs (fragment; syntax apne version me verify karo)
module.exports = {
  forbidden: [
    { name: 'no-circular', severity: 'error', from: {}, to: { circular: true } },
    {
      name: 'no-cross-feature-internals', severity: 'error',
      from: { path: '^src/features/([^/]+)/' },
      to: { path: '^src/features/[^/]+/(?!index\\.ts$)', pathNot: '^src/features/$1/' },   // $1: same feature allowed
    },
    { name: 'domain-is-framework-free', severity: 'error',
      from: { path: '/model/(order|domain)' }, to: { path: 'node_modules/(react|react-dom)' } },
  ],
};
```
Legacy repo me violations par abhi fail mat karo: **baseline/ratchet** (naye violations error, purane warning list me), phir gradually kam.

**(e) Typed event contract (last-resort cross-context)**

```ts
// packages/contracts/events.ts
export interface AppEvents {
  'cart:item-added': { sku: string; qty: number };
  'auth:logged-out': undefined;
}
export const bus = {
  emit<K extends keyof AppEvents>(type: K, detail: AppEvents[K]) {
    window.dispatchEvent(new CustomEvent(type, { detail }));
  },
  on<K extends keyof AppEvents>(type: K, cb: (detail: AppEvents[K]) => void) {
    const h = (e: Event) => cb((e as CustomEvent<AppEvents[K]>).detail);
    window.addEventListener(type, h);
    return () => window.removeEventListener(type, h);            // cleanup contract (6.8)
  },
};
```
Events se coupling invisible ho jati hai: kam rakho, contract package me document karo, security decisions ke liye kabhi mat use karo.

**(f) Server/client boundary marker (Next.js style)**

```ts
// features/billing/server/invoices.ts
import 'server-only';                       // client bundle me import hua to build fail (package/framework support verify)
import { db } from '@/shared/server/db';
export async function getInvoices(accountId: string) { /* DB + authz */ }
```

**(g) Governance (process)**: ADR template (context, decision, consequences) per boundary decision; module README with "owns / doesn't own / public API"; architecture tests (dependency-cruiser in CI); quarterly review of `shared/` (kya ab sirf ek context use karta hai? wapas move karo).

### 6. Real Enterprise Production Scenarios

- **Insurance/banking portals**: contexts jaise Policy, Claims, Billing, Customer; "Customer" ke 3 alag models; ACL per context.
- **Legacy `components/` + `utils/` monolith ka migration**: strangler approach: naya code feature modules me, linter ratchet, ek-ek flow migrate. Big-bang reorg nahi.
- **Multi-team ownership**: CODEOWNERS per module; cross-team changes public API review se.
- **Backend contract drift**: zod/OpenAPI codegen + contract tests; ACL ek jagah patch.
- **White-label/multi-tenant**: tenant-specific adapters/config composition root me.
- **Micro-frontends**: bounded contexts ko independently deploy tabhi karo jab org structure maange; pehle modular monolith (Ch 9).

### 7. Common Implementation Mistakes

- **Folder-by-type** ko "clean architecture" samajhna.
- **God `shared/` / `utils/`**: sab kuch yahin, ownership zero.
- Features ke beech direct internal imports (`../../cart/model/store`), deep imports.
- **Circular dependencies** (feature A ↔ B).
- API DTO ko UI me seedha use karna (snake_case, nullable chaos, backend leaks).
- Premature extraction (har cheez entity/feature) ya reverse: sab pages me copy.
- Global store jisme sab contexts ka data (hidden coupling).
- Domain logic components ke andar bikhra (testing sirf UI se).
- Barrel files jo poora module (internals + test utils) export karein.
- Boundary rules docs me, CI me nahi.
- Naming "technical" (`Manager`, `Helper`, `Service`) domain words ke bajay.

### 8. Performance Implications

- **Bundle**: context-aligned routes/chunks (6.6); public API explicit exports se tree-shaking behtar; shared kernel bloat sab chunks me jaata hai.
- **Runtime rendering**: context-scoped state (6.2/6.3) global re-render storms rokta hai.
- **Build/CI**: boundaries + project graph se **affected-only** builds/tests (6.12).
- **Dev experience**: barrels aur cycles HMR/test startup slow karte hain; lint/graph checks ka khud ka cost (incremental/caching).
- ACL parsing cost: large payloads par zod parse main thread par: hot paths me lightweight validation ya Worker me parse (6.13), hazaron-row responses par per-row full schema parse avoid.

### 9. Security Implications

- **Boundary = security boundary ka hissa**: `server-only` modules secrets/DB credentials ko client bundle se bachate hain. Env vars: sirf explicitly public prefix wale client me.
- **Authorization logic UI domain me nahi** rakhna: `canCancel(order)` UX hint hai, enforcement server par (→ 11.x).
- **ACL validation** untrusted/changed API data ko boundary par rok deti hai (unexpected shapes, extra keys, type confusion); error messages me PII mat daalo.
- **Event bus** koi bhi script (extension/injected) dispatch kar sakti hai: events ko trust decision na banao.
- **Data minimization per context**: ek context ko doosre ka PII chahiye hi nahi to public API me expose mat karo.
- **Ownership for sensitive modules** (auth, payments): CODEOWNERS + required reviews.
- Internal package names scoped/private registry (dependency confusion, 6.12).

### 10. Alternatives & Architectural Trade-Offs

| Approach | Strength | Weakness |
|---|---|---|
| Folder-by-type | Familiar, simple for tiny apps | Coupling invisible, poor change locality |
| Feature folders (flat) | Locality | No enforced rules |
| **FSD v2.1** | Clear layers + lint tooling (Steiger) | Learning curve, over-slicing risk |
| DDD modules + ports/adapters | Testability, backend independence | Ceremony for CRUD apps |
| Nx/monorepo domain libs (6.12) | Graph + tag enforcement | Tooling investment |
| Micro-frontends (Ch 9) | Independent deploys | Runtime/versions/ops cost |
| Modular monolith | Boundaries bina distributed cost | Needs discipline/enforcement |

### 11. Best Practices & When NOT to Use Them

- **Domain words**, bounded contexts as modules, public API only, direction rules, ACL at the edge, pure domain logic.
- Rules as code in CI with ratchet; ADRs; README per module; owners.
- "Pages first": extract jab reuse real ho.
- `shared/` ko chhota, boring, ownership ke saath.
- **Kab NOT**: chhoti/short-lived apps ya internal tools me full DDD/FSD; ports/adapters jab sirf ek backend aur testing simple; micro-frontends modular monolith ke pehle; 100% layer purity jab delivery slow ho jaye (pragmatic exceptions documented).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "At scale, the main frontend problem is coupling, not render speed, so I organize code by business capability rather than by technical type. I borrow from domain-driven design: each bounded context, say orders or claims, is a module with its own vocabulary, UI, state, API client and tests, exposing a single public API, and everything else is private. Inside a module the dependency direction is one-way, UI to model to pure domain logic, so business rules like canCancel are framework-free and unit-testable. At the network edge I use an anti-corruption layer: backend DTOs are validated with a schema and mapped into domain types, so contract drift fails in one place instead of leaking into components. Cross-module collaboration happens through composition at the page level, URL parameters or public APIs, and only as a last resort through typed events, because a shared global store quietly destroys the boundaries. A convention like Feature-Sliced Design gives a ready layering, app, pages, widgets, features, entities and shared, where a module may only import from lower layers, and its 2.1 'pages first' guidance says not to extract to features and entities until there's real reuse. Rules that aren't enforced decay, so I encode them as lint and dependency-graph checks in CI, with a ratchet for legacy code, and I give each module an owner. I also treat boundaries as security controls: server-only modules keep secrets out of client bundles, and authorization is enforced on the server, not in domain helpers on the client."

**Likely follow-ups**: *What is a bounded context on the frontend? Where does the anti-corruption layer live and why? How do two features communicate without coupling? FSD vs DDD? How would you migrate a `components/utils` monolith? How do you enforce boundaries?*

### 13. Official Documentation & Further Reading

- Eric Evans, *Domain-Driven Design*; Vaughn Vernon, *Domain-Driven Design Distilled*; Martin Fowler: "Bounded Context"
- Feature-Sliced Design docs (v2.1, "Pages First", `@x` notation) and Steiger linter; Alistair Cockburn, "Hexagonal Architecture"
- dependency-cruiser docs; Next.js docs on `server-only`/`client-only`; Chapter 6.6 (barrels/bundles), 6.12 (enforcement at scale), Chapter 9 (micro-frontends), Chapter 11 (security)

---

<a id="t6-12"></a>
## 6.12 Scaling the Codebase: Monorepos, Boundary Enforcement, Ownership

📍 *Chapter 6 · Topic 12 of 18*

### 1. Detailed Conceptual Explanation

6.11 ne boundaries define ki. Ab sawaal: **50–300 developers, 5–20 apps, shared packages** ko kaise organize, build, test, release aur govern karein?

**Monorepo vs polyrepo:**
- **Polyrepo**: har app/library alag repo, shared code npm package se publish. Fayda: independent access/permissions, chhoti repos. Nuksan: cross-repo changes (UI library + 5 apps) painful, version skew, dependency hell.
- **Monorepo**: ek repo, multiple apps/packages. Fayda: atomic cross-package changes, shared tooling, easy refactor, single version policy. Nuksan: CI/tooling scale, access control coarse, "shared everything" dumping ground, tooling investment.
- Monorepo ≠ monolith: apps independently deployable rehti hain.

**Tooling layers (heavier sirf zarurat par):**

| Layer | Tool | Kya deta hai |
|---|---|---|
| Workspaces | pnpm / npm / yarn workspaces | Local package linking, ek lockfile |
| Task orchestration + cache | **Turborepo** | Task graph (`dependsOn`), content-hash cache (local/remote), filter by git range |
| Project graph + generators + boundaries | **Nx** | `affected`, code generators, tag-based module boundaries, graph UI |
| Massive polyglot | Bazel/Buck | Hermetic builds, steep learning curve |

Fewer than ~50 JS/TS packages ke liye pnpm workspaces + Turborepo ya Nx ek reasonable default hai; heavier tool tab lo jab limits dikhein.

**Repo layout (typical):**
```
apps/        ← deployables (portal, admin, marketing)
packages/    ← shared: ui, contracts, config (eslint/tsconfig), domain libs
tooling/     ← generators, codemods, CI scripts
```
**Internal package styles** (Turborepo terms): **Just-in-time** (package TS source export karta hai, consuming app ka bundler transpile karta hai: fastest DX, app config chahiye jaise Next `transpilePackages`), **compiled** (package apna build output deta hai: tsup/tsc, bundler-agnostic, build step), **publishable** (npm par versioned + changesets). Pehle JIT/compiled internal, publish sirf externally zaroori ho.

**Encapsulation at package level:** `package.json` `exports` map public entry points define karta hai; deep imports Node/bundler resolution me block. TS `paths` sirf resolution hai, enforcement nahi.

**Boundary enforcement tools:**
- **Nx tags + `@nx/enforce-module-boundaries`**: projects ko tags (`type:feature`, `scope:orders`), constraints define karo. Nx constraints ke liye tags use karta hai aur JS/TS ke liye ESLint rule deta hai. Tag-less projects kisi aur project par depend nahi kar sakte (jab tak `*` allow na ho). Language-agnostic Conformance rules Enterprise plan chahiye, ESLint rule open-source me.
- `eslint-plugin-boundaries`, `dependency-cruiser` (cycles + custom rules), Sheriff, Steiger (FSD), `knip` (unused exports/deps/files), `no-restricted-imports`.
- Multi-dimensional tags: **type** (app/feature/ui/domain/util) × **scope** (orders/billing/shared): "features sirf ui/domain/util par depend", "scope:orders sirf orders ya shared".

**Ownership:**
- **CODEOWNERS** per package/directory + branch protection ("require review from code owners").
- Shared packages ke liye **API review**, semver/changelogs (internal ho to bhi), deprecation window, codemods (ts-morph/jscodeshift) migration ke liye.
- Conway's law: boundaries team structure ko mirror karti hain; reverse bhi true hai, isliye boundaries team topology ke saath design karo.
- Platform/DX team: tooling, CI, upgrades ki owner.

**CI/CD at scale:**
- **Affected-only**: sirf change se impacted projects. Dependents bhi include karo, sirf changed packages nahi: `packages/ui` badle to usse use karne wali har app test ho (`...pkg` filter syntax ya `nx affected`).
- **Remote cache**: same inputs ka output reuse (local + CI). Cache correctness inputs par depend karti hai: undeclared env vars/files = **galat cache hit**.
- Test sharding, parallelism, required checks chhote; trunk-based development + feature flags; per-app deploy triggers.
- **Version policy**: ek version har third-party dependency ka. pnpm catalogs jaise tools se versions centralize karo (installed pnpm version support verify karo); Renovate/Dependabot grouped updates; `syncpack`-type consistency checks.

**Windows + Docker developer reality (practical):** pnpm symlinks/junctions, long path limits, aur Docker Desktop bind-mounts par slow file watching/`node_modules` I/O: WSL2 filesystem me repo rakho ya `node_modules` ko named volume me; line endings (`.gitattributes`), case-sensitivity differences (Linux CI vs Windows dev) imports me bugs laate hain.

### 2. Why the Concept Exists

- Polyrepo me ek design-system breaking change = 10 repos me PRs, aur apps alag versions par atak jaati hain ("diamond dependency").
- Google/Meta ne monorepo se atomic refactors aur single version policy ke fayde dikhaye, lekin unke paas custom tooling thi. JS ecosystem ke Nx/Turborepo/pnpm ne wo capabilities democratize kiye.
- Bina boundary enforcement ke monorepo "ek bada ball of mud" ban jata hai: sab sab ko import karta hai.

### 3. Internal Working & Execution Flow

1. **Workspace install**: package manager workspace packages ko symlink/link karta hai. pnpm content-addressable store + strict `node_modules` use karta hai, jisse **phantom dependencies** (undeclared package ka accidentally import) fail ho jaate hain.
2. **Graph**: tool package/project graph banata hai (package.json deps + static import analysis). Tasks ka graph = package graph × task dependencies (`^build` = pehle dependencies ka build).
3. **Cache key**: task inputs (source files, dependency hashes, env vars, command, config) ka hash. Hit par outputs restore + logs replay; miss par chalao aur store karo.
4. **Affected**: `git diff` (base..head) se changed files → owning projects → reverse dependency traversal.
5. **Boundary lint**: ESLint/graph rule har import ko source project ke tags/constraints se compare karti hai.
6. **Release**: changesets/Nx release version bump + changelog; apps deploy per app.

### 4. ASCII Diagrams

```
 Repo layout + dependency direction
 apps/portal ─┐
 apps/admin  ─┼─► packages/feature-orders ─► packages/domain ─► packages/util
 apps/shop   ─┘        └──────────────► packages/ui ──────────► packages/tokens
 (arrows sirf neeche; cycles ✖)
```
```
 Task graph + cache
 build(ui) ─► build(feature-orders) ─► build(portal)
   [hash same? ─ cache HIT: outputs restore, 0s]   [changed ─ MISS: run ─ store]
 affected: ui badla ─► ui, feature-orders, portal, admin (dependents bhi)
```
```
 Nx tag matrix (multi-dimension)
 type:app     → feature, ui, domain, util          scope:orders → orders, shared
 type:feature → ui, domain, util                    scope:billing → billing, shared
 type:ui      → ui, util                            scope:shared → shared
 type:domain  → domain, util
 type:util    → util
```

### 5. Production-Grade Code Examples

**(a) pnpm workspace + centralized versions (catalog)**

```yaml
# pnpm-workspace.yaml
packages:
  - apps/*
  - packages/*
catalog:                       # ek jagah version policy (pnpm version support verify karo)
  react: ^19.3.1
  react-dom: ^19.3.1
```
```json
// packages/ui/package.json
{
  "name": "@acme/ui", "private": true, "type": "module", "sideEffects": false,
  "exports": { ".": "./src/index.ts" },
  "peerDependencies": { "react": "catalog:", "react-dom": "catalog:" }
}
```
`private: true` + scoped name (`@acme/*`) dependency confusion se bachata hai (Security).

**(b) Turborepo tasks (cache correctness: inputs/outputs/env declare)**

```json
// turbo.json (Turborepo 2.x `tasks`; keys apne version docs se verify karo)
{
  "$schema": "https://turborepo.com/schema.json",
  "globalEnv": ["CI"],
  "tasks": {
    "build":     { "dependsOn": ["^build"], "inputs": ["$TURBO_DEFAULT$", "!**/*.md"], "outputs": ["dist/**", ".next/**", "!.next/cache/**"], "env": ["NEXT_PUBLIC_API_URL"] },
    "typecheck": { "dependsOn": ["^build"] },
    "lint":      { "dependsOn": ["^build"] },
    "test":      { "dependsOn": ["^build"], "outputs": ["coverage/**"] },
    "dev":       { "cache": false, "persistent": true }
  }
}
```
Rule: jo env var build output badalta hai wo `env` me, warna dev/prod configs ke beech galat cache hit. Secrets ko cached outputs/logs me mat aane do.

**(c) Nx tags + enforced module boundaries**

```jsonc
// libs/orders/feature/package.json (ya project.json): tags
{ "nx": { "tags": ["type:feature", "scope:orders"] } }
// libs/shared/ui/package.json
{ "nx": { "tags": ["type:ui", "scope:shared"] } }
// apps/portal/package.json
{ "nx": { "tags": ["type:app", "scope:portal"] } }
```
```js
// eslint.config.mjs (flat config; Nx docs ke pattern par)
import nx from '@nx/eslint-plugin';

export default [
  ...nx.configs['flat/base'],
  ...nx.configs['flat/typescript'],
  {
    files: ['**/*.ts', '**/*.tsx'],
    rules: {
      '@nx/enforce-module-boundaries': ['error', {
        allow: [],
        depConstraints: [
          // type dimension
          { sourceTag: 'type:app',     onlyDependOnLibsWithTags: ['type:feature', 'type:ui', 'type:domain', 'type:util'] },
          { sourceTag: 'type:feature', onlyDependOnLibsWithTags: ['type:ui', 'type:domain', 'type:util'] },
          { sourceTag: 'type:ui',      onlyDependOnLibsWithTags: ['type:ui', 'type:util'] },
          { sourceTag: 'type:domain',  onlyDependOnLibsWithTags: ['type:domain', 'type:util'] },
          { sourceTag: 'type:util',    onlyDependOnLibsWithTags: ['type:util'] },
          // scope dimension
          { sourceTag: 'scope:orders',  onlyDependOnLibsWithTags: ['scope:orders', 'scope:shared'] },
          { sourceTag: 'scope:billing', onlyDependOnLibsWithTags: ['scope:billing', 'scope:shared'] },
          { sourceTag: 'scope:shared',  onlyDependOnLibsWithTags: ['scope:shared'] },
        ],
      }],
    },
  },
];
```
Dhyan: untagged projects kisi par depend nahi kar sakte (docs), isliye sab projects tag karo. Ek project par multiple tags = dono constraints pass honi chahiye.

**(d) Package encapsulation via `exports`**

```json
// packages/orders/package.json
{
  "name": "@acme/orders", "private": true, "type": "module", "sideEffects": false,
  "exports": {
    ".": "./src/index.ts",
    "./testing": "./src/testing.ts"
  }
}
```
`@acme/orders/src/internal/x` import resolution me fail. JIT style: consuming Next app me `transpilePackages: ['@acme/orders']` jaisi config (framework docs verify).

**(e) CODEOWNERS + enforcement**

```
# .github/CODEOWNERS (last matching pattern jeet-ta hai)
*                         @acme/platform-team
/packages/ui/             @acme/design-system-team
/packages/auth/           @acme/security-team @acme/platform-team
/packages/orders/         @acme/orders-team
/apps/portal/             @acme/portal-team
/turbo.json               @acme/platform-team
/.github/workflows/       @acme/platform-team @acme/security-team
```
Branch protection me "Require review from Code Owners" on karo, warna file sirf suggestion hai.

**(f) CI: affected-only + cache (GitHub Actions)**

```yaml
name: ci
on: { pull_request: {} }
permissions: { contents: read }              # least privilege
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }             # affected ke liye git history chahiye
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run lint typecheck test build --filter="...[origin/main]"   # changed + dependents
        env:
          TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}     # remote cache: fork PRs ko write access mat do
          TURBO_TEAM: ${{ vars.TURBO_TEAM }}
```
Action versions pin by commit SHA (supply-chain); Nx equivalent: `nx affected -t lint test build --base=origin/main`.

**(g) Hygiene scripts + codemod**

```json
// package.json (root)
{
  "scripts": {
    "check:cycles": "depcruise packages apps --config .dependency-cruiser.cjs",
    "check:unused": "knip",
    "check:versions": "syncpack list-mismatches"
  }
}
```
```ts
// tooling/codemods/ui-barrel-to-root.ts: ts-morph: '@acme/ui/Button' → '@acme/ui'
import { Project } from 'ts-morph';

const project = new Project({ tsConfigFilePath: 'tsconfig.base.json' });
let changed = 0;
for (const sf of project.getSourceFiles('apps/**/*.{ts,tsx}')) {
  for (const imp of sf.getImportDeclarations()) {
    if (imp.getModuleSpecifierValue().startsWith('@acme/ui/')) {
      imp.setModuleSpecifier('@acme/ui');
      changed++;
    }
  }
}
project.saveSync();
console.log(`updated ${changed} imports`);        // review diff, tests chalao, phir merge
```
Design system breaking changes = codemod + deprecation warnings + migration guide, taaki 8 teams manually na badlein.

### 6. Real Enterprise Production Scenarios

- **Design-system + 6 apps**: monorepo me atomic breaking change + codemod + affected CI (sirf impacted apps).
- **CI 45 min → 8–10 min**: affected-only + remote cache + test sharding.
- **Polyrepo → monorepo migration**: history-preserving import, ek app pehle, boundaries tags baad me (ratchet).
- **Version skew in micro-frontends** (Ch 9): ek version policy + shared deps governance.
- **Dependency upgrades (React 19 → 19.3)**: catalog me ek bump, Renovate grouped PR, affected tests.
- **Security-sensitive packages** (auth/payments): CODEOWNERS + required reviews + restricted CI permissions.
- **Windows/Docker dev machines**: slow installs/watchers, line endings, path length: repo WSL2 me, `.gitattributes`, devcontainer.

### 7. Common Implementation Mistakes

- Monorepo adopt karna lekin **boundaries enforce na karna** (sab sab ko import).
- `../../other-package/src/...` relative cross-package imports; deep imports.
- **Undeclared cache inputs** (env vars, config files): stale/galat cache hits.
- CI me full rebuild har PR par; ya affected me dependents bhoolna.
- `shared`/`common` package jisme sab kuch (dumping ground), ownership nahi.
- Multiple versions of React/TypeScript across packages.
- Phantom dependencies (hoisting ke bharose).
- Publishing internal packages bina zarurat ke (versioning overhead).
- Circular package dependencies; ek package ka build dusre ke dev server par depend.
- Remote cache me fork/untrusted PRs ko write access.
- Tooling (Nx/Bazel) day-1 par chhoti team ke liye over-engineering.

### 8. Performance Implications (build/dev/CI)

- **Cache hit-rate** CI time ka sabse bada lever; inputs precise rakho (too-broad inputs = low hit rate, too-narrow = wrong hits).
- Task graph parallelism: balanced package sizes; chhote packages ka overhead (task startup) vs bade packages ka rebuild blast radius.
- TS performance: project references/incremental builds; lint/test per-package caching.
- Install time: pnpm store sharing, CI cache; `--frozen-lockfile`.
- Dev server: JIT packages fast iteration; compiled packages watch mode.
- Large repo Git ops: shallow/partial clone, sparse checkout (CI aur local).
- Boundary/graph checks ka khud ka cost: incremental, affected-only.

### 9. Security Implications

- **Remote cache poisoning**: agar untrusted PR (fork) cache me write kar sake to malicious artifact main branch ke builds me restore ho sakta hai. Write sirf trusted branches/CI se, forks read-only ya no-cache; artifact signing (Turborepo remote cache signature feature, verify) ya hermetic CI.
- **Secrets**: build outputs/logs me leak, cache me store; `env` hashing me secrets ke values hash ho kar bhi logs me print na hon; masked logs.
- **Dependency confusion**: internal package names scoped (`@acme/*`) aur registry config (scope → private registry); unscoped internal names kabhi nahi. Lockfile integrity, `--frozen-lockfile`.
- **Install scripts**: dependencies ke postinstall scripts supply-chain vector: package manager ki defaults/allow-list (pnpm ka script-blocking behaviour version-wise verify) use karo.
- **CI permissions**: least privilege tokens, `pull_request_target` se untrusted code mat chalao, actions SHA-pinned, OIDC for deploy credentials.
- **Ownership as control**: CODEOWNERS + branch protection for auth/payments/CI workflows; provenance (npm provenance/trusted publishing), SBOM.
- Phantom dependencies = unreviewed code execution: strict package managers.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Few packages, speed | pnpm workspaces + Turborepo | Less enforcement/generators |
| Enforcement + generators + graph | Nx | More opinionated, learning/config |
| Huge polyglot, hermetic | Bazel/Buck | Steep curve, ecosystem friction |
| Strict team isolation | Polyrepo + published packages | Version skew, slower cross-repo change |
| Independent deploys at org scale | Micro-frontends (Ch 9) on top of monorepo | Runtime complexity |
| Shared UI across repos | Publish design system to registry | Release process, adoption lag |
| Module enforcement | Nx tags / eslint-plugin-boundaries / dependency-cruiser / Sheriff | Config maintenance |

### 11. Best Practices & When NOT to Use Them

- Start simple: **pnpm workspaces + Turborepo/Nx**; enforcement day-1 (tags/exports/lint) kyunki baad me retrofit mehenga.
- Apps vs packages clear; internal packages JIT/compiled; `exports` se encapsulation.
- Affected + remote cache + precise inputs; dependents include.
- Single version policy (catalog) + automated updates; codemods for breaking changes.
- CODEOWNERS + branch protection; ADR/RFC for shared API changes.
- **Kab NOT**: monorepo jab teams ka release/permission model fundamentally alag ho (regulated isolation); Nx/Bazel jab 3 packages hain; compiled+published packages jab internal JIT kaafi; ek "shared" package jisme sab kuch dump ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I choose a monorepo when many apps share code and need atomic cross-cutting changes, like a design system update, and I keep it simple: pnpm workspaces for linking, plus Turborepo or Nx for the task graph and caching. Apps are the deployables, packages are shared libraries, internal packages are consumed as source or compiled, and package.json exports define each package's public surface, since TypeScript path aliases don't enforce anything. The part that keeps a monorepo from becoming a ball of mud is boundary enforcement from day one: in Nx I tag projects by type and scope, such as feature, ui, domain, orders and shared, and an ESLint rule fails the build when a feature imports another team's internals or a lower layer imports upward; for FSD-style repos Steiger or dependency-cruiser do the same, with a ratchet for legacy violations. For speed, CI runs only affected projects including their dependents, with remote caching whose keys are the declared inputs, so I'm careful that environment variables and config files are declared, otherwise you get wrong cache hits. Governance is people as much as tools: CODEOWNERS with required reviews, an owner and API review for shared packages, a single version policy via catalogs, and codemods plus deprecation windows for breaking changes. The security angle is real too: remote caches must not accept writes from untrusted forks, internal packages are scoped to avoid dependency confusion, CI tokens are least-privilege, and auth and payment modules require owner review."

**Likely follow-ups**: *Monorepo vs polyrepo trade-offs? Turborepo vs Nx? How do you stop teams from importing each other's internals? How does remote caching work and how can it go wrong? How do you roll out a breaking change in a shared UI package? What is dependency confusion?*

### 13. Official Documentation & Further Reading

- Nx docs: "Enforce Module Boundaries", project tags, `nx affected`; Turborepo docs: task graph, caching, internal packages, remote cache security; pnpm docs: workspaces, catalogs
- Changesets docs; `dependency-cruiser`, `knip`, `syncpack`, ts-morph docs; GitHub docs: CODEOWNERS, branch protection
- Rachel Potvin & Josh Levenberg, *"Why Google Stores Billions of Lines of Code in a Single Repository"* (CACM 2016); Conway's law; Chapter 6.11, 6.18 (governance), Chapter 9 (micro-frontends), Chapter 11.5 (supply chain)

---

<a id="t6-13"></a>
## 6.13 Data-Intensive UI I: Real-Time Pipelines (WebSocket → Worker → Store → Render)

📍 *Chapter 6 · Topic 13 of 18*

### 1. Detailed Conceptual Explanation

**Problem:** trading ticks, IoT telemetry, log tails, live auctions, collaborative cursors: server **hazaron messages/sec** bhejta hai. Naive code:

```ts
ws.onmessage = (e) => setState((s) => [...s, JSON.parse(e.data)]);   // ❌
```
Har message ek **task** hai (2.6), har `setState` ek render ka invitation, aur array unbounded badhta hai. 5,000 msgs/s × (parse 0.1 ms + render) = main thread saturated, INP bekaar, memory leak.

**Golden rule:** *Insaan 60 Hz se zyada nahi dekh sakta, aur ek screen par ~100–200 cells visible hote hain.* Isliye **data rate ≠ render rate**. Pipeline ka kaam: transport rate ko render rate me convert karna.

**Pipeline stages:**
```
Transport → Decode → Normalize/Conflate → Store (batched) → Render (frame-aligned)
   ▲ reconnect/resume      ▲ off main thread           ▲ backpressure / load shedding
```

**Transport choices:**

| Transport | Fit | Dhyan |
|---|---|---|
| **WebSocket** | Default bidirectional, sab browsers | Receive-side backpressure nahi (classic API); `bufferedAmount` sirf send side |
| **SSE (EventSource)** | One-way server→client, auto-reconnect, simple | Text only; HTTP/1.1 par per-host connection limit (2.2); proxies buffering |
| **WebTransport** | Datagrams + streams over HTTP/3, per-stream no HOL | Baseline Newly available (March 2026; Safari 26.4), par UDP-blocked networks par handshake fail hota hai, WebSocket fallback zaroori; certificate rules strict; server library support uneven |
| gRPC-web/Connect streaming, GraphQL subscriptions | Typed contracts | Gateway/proxy compatibility |
| Polling/long-polling | ~1 update/sec dashboards | Simplest: React Query `refetchInterval` kaafi hai |

**Message design:**
- **Binary** (Protobuf/MessagePack/FlatBuffers) vs JSON: size + parse cost kam, tooling zyada.
- **Snapshot + deltas** with **sequence numbers**: gap mila to resync request.
- **Conflation (latest-value-wins per key)**: server-side aur client-side. Ye sabse bada lever hai: 500 ticks/sec for same symbol ka UI ko sirf last value chahiye.
- Heartbeats (ping/pong) half-open connections pakadne ke liye; schema version field; message size limits.

**Client-side strategies (priority):**
1. **Selective subscription**: sirf visible rows/symbols subscribe (viewport change par subscribe/unsubscribe, 6.15 se link).
2. **Conflate in a buffer** (`Map<key, latest>`), **flush once per frame/interval** (UI tables 4–10 Hz kaafi, charts 30–60 Hz).
3. **Batch store update**: ek flush = ek store notification (6.3: uSES updates sync hote hain, isliye per-message notify = per-message render).
4. **Off main thread**: Dedicated Worker socket + parse + aggregate karta hai, main thread ko compact batches bhejta hai (transferables). Multi-tab me ek connection: SharedWorker ya Web Locks leader (2.11).
5. **Backpressure/load shedding**: queue bounded; slow consumer par drop/conflate/sample; Streams API (`pipeTo`, `highWaterMark`) ya `WebSocketStream` jahan available (Chromium-only, verify).
6. **Bounded memory**: ring buffers / windowed history (last N points), aggregation (OHLC bars).
7. **Visibility-aware**: hidden tab me render rokna, connection ko low-rate pe ya unsubscribe, visible par resync.
8. **Render path**: per-row selectors (6.3), virtualization (6.15), hot cells ko React bypass karke DOM/canvas me (6.9, 6.14).

**Reliability:** reconnect with **exponential backoff + jitter** (thundering herd rokne ke liye), resume from `lastSeq`, dedupe, ordering, idempotent apply. bfcache (2.11): `pagehide` par close, `pageshow(persisted)` par reopen + resync.

**Observability (RUM):** end-to-end latency (server timestamp → painted), queue depth, conflated/dropped counts, reconnect rate, long tasks/LoAF, JS heap.

### 2. Why the Concept Exists

Web UI frameworks "state → render" ke liye bane hain, streaming systems ke liye nahi. Finance/telemetry apps ne seekha ki **UI ko data ki firehose se bachana** padta hai: conflation, throttling, workers. Browser platform ne bhi tools diye: Workers, Streams, transferables, WebTransport. Server-side bhi "market data conflation" standard practice hai.

### 3. Internal Working & Execution Flow

1. Har WebSocket message ek **networking task** hai (2.6). 5,000 msgs/s = 5,000 tasks/s; beech me rendering opportunities aate hain par per-message heavy kaam frames tod deta hai.
2. `JSON.parse` main thread par CPU-bound: payload size ke saath scale. Worker me ye main thread se hat jata hai.
3. **React**: network event ka `setState` default priority par queue hota hai, aur scheduler multiple updates ek render me batch kar sakta hai. Lekin **uSES store notifications sync lane** par aate hain (6.3): agar har message par notify karoge to har task ke end par sync render. Isliye **notify per flush**, per message nahi. (Implementation detail, apne React version me Profiler se verify karo.)
4. **Worker ↔ main**: `postMessage` structured clone karta hai (cost ∝ size); **transferables** (`ArrayBuffer`) zero-copy. Chhote messages ki bauchhaar se bacho: ek frame/interval = ek batch.
5. **GC pressure**: har tick ke liye naya object banana young-gen GC badhata hai (1.9): typed arrays/object reuse hot paths me.
6. **Store update**: keyed store me sirf changed keys ke subscribers notify hote hain (per-row `useSyncExternalStore`), ek task me hue multiple notifications ek sync render pass me flush ho sakte hain.

### 4. ASCII Diagrams

```
 Threads
 [Worker] WebSocket ─► decode ─► conflate Map<key,latest> ─(every 100ms)─► postMessage(batch, transfer)
                                                                          │
 [Main]                                      store.applyBatch(batch) ◄────┘  (1 notify/flush)
                                                 └► Row(id) subscribers (changed keys only) ─► render
```
```
 Conflation: server ne 1000 ticks bheje, UI ko kitne chahiye?
 t=0ms  AAPL 101.1 ┐
 t=3ms  AAPL 101.2 ├─ buffer["AAPL"] = latest (101.4)   → flush @100ms: 1 update, 999 absorbed
 t=7ms  AAPL 101.4 ┘
```
```
 Backpressure options
 producer faster than consumer?
   ├ conflate by key (latest wins)      ← market data, positions
   ├ sample (every Nth / time window)   ← telemetry charts
   ├ drop oldest (bounded queue)        ← log tail
   └ pause producer (streams/credit)    ← lossless needs (rare in UI)
```
```
 Reconnect
 close ─► wait min(30s, 500ms·2^n)·jitter ─► connect ─► send {resumeFrom: lastSeq}
          gap/duplicate? ─► snapshot resync
```

### 5. Production-Grade Code Examples

**(a) Worker: socket owner + conflation + resilient reconnect**

```ts
// ticker.worker.ts
/// <reference lib="webworker" />
interface Tick { s: string; p: number; t: number }            // symbol, price, server timestamp
type ServerMsg =
  | { type: 'ticks'; seq: number; ticks: Tick[] }
  | { type: 'snapshot'; seq: number; ticks: Tick[] };
type Cmd = { cmd: 'start'; url: string; symbols: string[] } | { cmd: 'subscribe'; symbols: string[] } | { cmd: 'stop' } | { cmd: 'rate'; ms: number };

let ws: WebSocket | null = null, url = '', symbols = new Set<string>();
let attempt = 0, lastSeq = -1, lastMsgAt = 0, stopped = true;
let flushMs = 100, conflated = 0, flushTimer: ReturnType<typeof setInterval> | undefined;
const latest = new Map<string, Tick>();                        // conflation buffer: key → latest

function connect() {
  if (stopped) return;
  ws = new WebSocket(url);
  ws.onopen = () => {
    attempt = 0; lastMsgAt = Date.now();
    ws!.send(JSON.stringify({ op: 'subscribe', symbols: [...symbols], resumeFrom: lastSeq }));
  };
  ws.onmessage = (e) => {
    lastMsgAt = Date.now();
    let msg: ServerMsg;
    try { msg = JSON.parse(e.data as string); } catch { return; }          // malformed frame: ignore, crash nahi
    if (msg.type === 'ticks' && lastSeq >= 0 && msg.seq !== lastSeq + 1) {
      ws!.send(JSON.stringify({ op: 'resync' }));                          // gap: snapshot maango
      return;
    }
    lastSeq = msg.seq;
    for (const t of msg.ticks) {
      if (!symbols.has(t.s)) continue;                                     // unsubscribed symbol: server bug/late message
      if (latest.has(t.s)) conflated++;
      latest.set(t.s, t);
    }
  };
  ws.onclose = () => {
    if (stopped) return;
    const backoff = Math.min(30_000, 500 * 2 ** attempt++) * (0.5 + Math.random() / 2);   // exponential + jitter
    setTimeout(connect, backoff);
  };
  ws.onerror = () => ws?.close();
}

function flush() {
  if (Date.now() - lastMsgAt > 15_000 && ws?.readyState === WebSocket.OPEN) ws.close();   // half-open watchdog → reconnect
  if (!latest.size) return;
  const batch = [...latest.values()];
  latest.clear();
  postMessage({ type: 'batch', batch, conflated, queuedAt: performance.timeOrigin + performance.now() });
  conflated = 0;
}

self.onmessage = (e: MessageEvent<Cmd>) => {
  const c = e.data;
  if (c.cmd === 'start') {
    url = c.url; symbols = new Set(c.symbols); stopped = false; lastSeq = -1;
    clearInterval(flushTimer); flushTimer = setInterval(flush, flushMs);
    connect();
  } else if (c.cmd === 'subscribe') {
    symbols = new Set(c.symbols);                                           // viewport badla: nayi list
    ws?.readyState === WebSocket.OPEN && ws.send(JSON.stringify({ op: 'subscribe', symbols: c.symbols }));
  } else if (c.cmd === 'rate') {
    flushMs = c.ms; clearInterval(flushTimer); flushTimer = setInterval(flush, flushMs);   // hidden tab: slow rate
  } else if (c.cmd === 'stop') {
    stopped = true; clearInterval(flushTimer); ws?.close(); latest.clear();
  }
};
```
10k+ updates/batch par `Array<Tick>` ki jagah typed arrays + `postMessage(buf, [buf])` (transfer) use karo (symbol → index dictionary ek baar bhejo).

**(b) Keyed store + per-row subscriptions (uSES)**

```ts
// quoteStore.ts
export interface Quote { symbol: string; price: number; prev: number; ts: number }

class QuoteStore {
  #data = new Map<string, Quote>();
  #listeners = new Map<string, Set<() => void>>();

  get = (id: string) => this.#data.get(id);                    // same reference jab tak changed nahi (uSES contract)
  subscribe = (id: string, cb: () => void) => {
    let set = this.#listeners.get(id);
    if (!set) this.#listeners.set(id, (set = new Set()));
    set.add(cb);
    return () => { set!.delete(cb); };
  };

  applyBatch(batch: { s: string; p: number; t: number }[]) {
    const toNotify = new Set<() => void>();
    for (const { s, p, t } of batch) {
      const old = this.#data.get(s);
      if (old && old.price === p) continue;                    // value same: notification nahi
      this.#data.set(s, { symbol: s, price: p, prev: old?.price ?? p, ts: t });
      this.#listeners.get(s)?.forEach((l) => toNotify.add(l));
    }
    toNotify.forEach((l) => l());                              // changed rows hi; ek task me
  }
}
export const quoteStore = new QuoteStore();
```
```tsx
import { memo, useSyncExternalStore } from 'react';
import { quoteStore } from './quoteStore';

export function useQuote(id: string) {
  return useSyncExternalStore(
    (cb) => quoteStore.subscribe(id, cb),   // id badla to re-subscribe (6.3: stable per id)
    () => quoteStore.get(id),
    () => undefined,
  );
}

export const QuoteRow = memo(function QuoteRow({ id }: { id: string }) {
  const q = useQuote(id);
  return <tr><td>{id}</td><td>{q?.price.toFixed(2) ?? '…'}</td></tr>;
});
```
Order/sorting alag, kam frequency par update karo (price tick par poori list re-sort mat karo).

**(c) Hot cell: React render bypass + compositor-friendly flash**

```tsx
import { useEffect, useRef } from 'react';
import { quoteStore } from './quoteStore';

export function PriceCell({ id }: { id: string }) {
  const ref = useRef<HTMLSpanElement>(null);
  useEffect(() => {
    const el = ref.current!;
    const paint = () => {
      const q = quoteStore.get(id);
      if (!q) return;
      el.textContent = q.price.toFixed(2);                           // React state/render nahi
      el.animate(                                                    // WAAPI: opacity highlight (2.7: compositor-friendly)
        [{ backgroundColor: q.price >= q.prev ? 'rgb(0 160 80 / .35)' : 'rgb(220 40 40 / .35)' }, { backgroundColor: 'transparent' }],
        { duration: 400, easing: 'ease-out' },
      );
    };
    paint();
    return quoteStore.subscribe(id, paint);                          // cleanup return: listener leak nahi (6.8)
  }, [id]);
  return <span ref={ref} aria-live="off" />;                         // har tick ko screen reader announce mat karo
}
```
`background-color` animate paint-triggering hai (2.7): bahut cells ke liye overlay element par opacity/transform animation ya canvas flash prefer karo; visible ~100–200 cells par theek hai.

**(d) Main-thread wiring: lifecycle, visibility, bfcache**

```ts
// realtime.ts
import { quoteStore } from './quoteStore';

const worker = new Worker(new URL('./ticker.worker.ts', import.meta.url), { type: 'module' });
worker.onmessage = (e: MessageEvent) => {
  if (e.data.type !== 'batch') return;
  const t0 = performance.now();
  quoteStore.applyBatch(e.data.batch);
  metrics.observe('apply_ms', performance.now() - t0);
  metrics.observe('e2e_latency_ms', performance.timeOrigin + performance.now() - e.data.queuedAt);   // worker-side queue latency
  metrics.count('conflated', e.data.conflated);
};

export function start(symbols: string[]) { worker.postMessage({ cmd: 'start', url: 'wss://md.example.com/ws', symbols }); }
export function setVisibleSymbols(symbols: string[]) { worker.postMessage({ cmd: 'subscribe', symbols }); }

document.addEventListener('visibilitychange', () => {
  worker.postMessage({ cmd: 'rate', ms: document.visibilityState === 'hidden' ? 2000 : 100 });   // hidden: kam rate
});
addEventListener('pagehide', () => worker.postMessage({ cmd: 'stop' }));          // bfcache eligibility behtar (2.11)
addEventListener('pageshow', (e) => { if (e.persisted) start(currentSymbols()); });  // restore: reconnect + resync

declare const metrics: { observe(n: string, v: number): void; count(n: string, v: number): void };
declare function currentSymbols(): string[];
```
Worker `type: 'module'` support aur bundler syntax (Vite `new Worker(new URL(...), import.meta.url)`) apne toolchain me verify karo.

**(e) Bounded history: ring buffer (typed arrays)**

```ts
export class RingBuffer {
  readonly t: Float64Array; readonly v: Float64Array;
  #head = 0; #size = 0;
  constructor(readonly capacity: number) { this.t = new Float64Array(capacity); this.v = new Float64Array(capacity); }
  push(t: number, v: number) {
    const i = (this.#head + this.#size) % this.capacity;
    this.t[i] = t; this.v[i] = v;
    if (this.#size < this.capacity) this.#size++; else this.#head = (this.#head + 1) % this.capacity;   // oldest overwrite
  }
  get length() { return this.#size; }
  at(i: number) { const j = (this.#head + i) % this.capacity; return [this.t[j], this.v[j]] as const; }
}
// 1 symbol × 10 min × 10Hz = 6,000 points ≈ 96 KB (2 × Float64): predictable memory
```

**(f) Local load generator (ws server, slow-consumer protection)**

```js
// load-server.mjs  →  node load-server.mjs  (npm i ws)
import { WebSocketServer } from 'ws';
const wss = new WebSocketServer({ port: 8080 });
const symbols = Array.from({ length: 5000 }, (_, i) => `SYM${i}`);

wss.on('connection', (ws) => {
  let seq = 0;
  const timer = setInterval(() => {
    const ticks = Array.from({ length: 500 }, () => ({
      s: symbols[(Math.random() * symbols.length) | 0], p: +(100 + Math.random() * 50).toFixed(2), t: Date.now(),
    }));                                                       // 500 ticks / 100ms = 5,000 ticks/s
    if (ws.bufferedAmount < 1_000_000) ws.send(JSON.stringify({ type: 'ticks', seq: seq++, ticks }));   // slow client ko flood mat karo
  }, 100);
  ws.on('close', () => clearInterval(timer));
});
```
Is par naive `setState`-per-message aur worker+conflation pipeline ka Performance trace compare karo (long tasks, INP, heap).

### 6. Real Enterprise Production Scenarios

- **Trading blotters/market watch**: conflation server+client, per-row subscriptions, virtualized grid, flash cells.
- **IoT/ops dashboards**: windowed history, aggregation (min/avg/max), alert thresholds worker me.
- **Log tailing/observability UIs**: drop-oldest bounded queue, virtualization, pause-on-scroll-up.
- **Collaborative apps** (cursors/presence): high-frequency ephemeral data, throttled (30–60 Hz), no persistence.
- **Logistics/live maps**: viewport-based subscription (bounding box), marker clustering (canvas/WebGL, 6.14).
- **Outage recovery**: 50k clients ek saath reconnect: jitter + server rate limits warna thundering herd.

### 7. Common Implementation Mistakes

- `setState` per message; `[...prev, msg]` unbounded history.
- `JSON.parse` + heavy transform main thread par; per-message `console.log`.
- uSES notify per message (sync renders).
- Sab symbols subscribe, jabki 150 visible hain.
- No sequence numbers/resync; reconnect bina jitter; infinite instant retry loop.
- Heartbeat/watchdog na hona (half-open socket "connected" dikhta hai).
- Hidden tab me full-rate rendering.
- Row keys index-based jab sorting live badal rahi ho (6.7).
- Latency/queue depth measure na karna: "feels laggy" ko debug nahi kar paana.
- WebTransport ko fallback ke bina ship karna.

### 8. Performance Implications

- **Throughput math**: `messages/s × per-message main-thread cost` < ~30% of a core, warna offload/conflate.
- **Flush rate** ek UX parameter hai: tables 4–10 Hz, sparkline charts 15–30 Hz, animations 60 Hz (rAF).
- Worker batching: kam, bade messages; transferables; per-batch cost measure.
- **Memory**: bounded buffers, ring buffers; typed arrays GC pressure kam; heap snapshots (1.9) me retained arrays check.
- **Render**: changed rows only (selectors), virtualization, DOM text updates for hot cells.
- Battery: hidden/offscreen throttling, `prefers-reduced-motion` flashes ke liye.

### 9. Security Implications

- **Cross-Site WebSocket Hijacking (CSWSH)**: WebSocket handshake par cookies chali jaati hain aur CORS apply nahi hota. Server par **`Origin` header validate** karo, auth cookies me `SameSite`, ya short-lived ticket/token (URL query me long-lived token mat rakho: logs/Referer leak, 2.2).
- **Authorization per subscription**: client "subscribe: TOPIC" bhejta hai: server har topic par authorize kare (tenant isolation). Client-side filtering security nahi.
- **Untrusted messages**: schema-validate (hot path me lightweight), size limits, `Map` use (object keys se `__proto__` pollution issues), numbers/NaN guard.
- **Flood/DoS**: per-client rate limits, bounded buffers dono taraf; slow-consumer disconnect server par.
- **PII in streams**: broadcast channels me sensitive fields minimize, TLS (`wss://`) only.
- **Reconnect/session expiry**: token refresh race; logout par socket + buffers + store clear (6.8).
- Worker/SAB: SAB-based ring buffers ke liye cross-origin isolation chahiye (2.1), jo third-party embeds tod sakta hai.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| ≤1 update/s | Polling / query refetch | Simple; latency |
| One-way push | SSE | Text, proxy buffering, connection limits |
| Bidirectional, universal | WebSocket (+ Worker) | No receive backpressure, reconnect logic yours |
| Lossy low-latency, many streams | WebTransport (+ WebSocket fallback) | Newly Baseline, UDP blocked networks, cert rules |
| Multi-tab efficiency | SharedWorker / Web Locks leader (2.11) | Support/lifetime complexity |
| Typed contracts | Protobuf/Connect streaming | Tooling, gateways |
| State | Keyed store + selectors / signals (→ 3.8) | Discipline vs model change |

### 11. Best Practices & When NOT to Use Them

- **Data rate ≠ render rate**: conflate, batch, flush on interval/frame.
- Worker for decode/aggregate; keyed store; per-row subscriptions; hot cells bypass React.
- Seq + resync, backoff + jitter, watchdog, bfcache hooks, visibility-aware rate.
- Bounded memory + metrics (latency, queue, conflated, reconnects).
- **Kab NOT**: Worker/conflation pipeline jab 1–5 msgs/sec hain; WebTransport jab fallback/infra ready nahi; SharedWorker jab single-tab app; custom protocol jab SSE/polling kaafi.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "For real-time UIs the key insight is that data rate and render rate are different things: a server might push thousands of messages per second, but people can only read a few hundred visible numbers at human refresh rates. So I design a pipeline: a transport, usually a WebSocket, feeding a decode and conflation stage, then a batched store update, then frame-aligned rendering. Conflation means keeping only the latest value per key in a buffer and flushing once per interval, so a thousand ticks for one symbol become one update. I run the socket, parsing and aggregation in a Worker so JSON parsing doesn't compete with input handling, and send compact batches to the main thread, ideally with transferable buffers. The store notifies once per flush, and rows subscribe to their own key through useSyncExternalStore, which matters because those updates are synchronous; hot cells can bypass React altogether and update the DOM or a canvas. Reliability needs sequence numbers with resync, exponential backoff with jitter, a heartbeat watchdog for half-open connections, and bfcache-aware pagehide and pageshow handling. Memory is bounded with ring buffers. WebTransport is now Baseline but I'd still keep a WebSocket fallback because UDP-blocked networks fail. On the security side I validate the Origin header against cross-site WebSocket hijacking, authorize every subscription on the server, and cap message sizes and rates. And I measure end-to-end latency, queue depth and conflation counts in RUM."

**Likely follow-ups**: *What's conflation and where do you do it? Why batch store notifications with uSES? WebSocket vs SSE vs WebTransport? How do you handle reconnects and gaps? Why use a Worker and what does it cost? How do you stop a reconnect storm? What is CSWSH?*

### 13. Official Documentation & Further Reading

- MDN: WebSocket API, Server-sent events, WebTransport API, Streams API, Web Workers, `Transferable`, `BroadcastChannel`; `WebSocketStream` (status verify)
- RFC 6455 (WebSocket), RFC 9114 (HTTP/3), W3C WebTransport; OWASP WebSocket security cheat sheet (Origin validation, CSWSH)
- Chapter 2.6 (event loop), 2.11 (bfcache, Web Locks), 3.4/3.9 (Workers/Streams), 6.3 (stores), 6.15 (virtualization)

---

<a id="t6-14"></a>
## 6.14 Data-Intensive UI II: Canvas vs SVG vs DOM vs WebGL/WebGPU

📍 *Chapter 6 · Topic 14 of 18*

### 1. Detailed Conceptual Explanation

Sawaal "kaunsi library?" nahi, **"kaunsa rendering model?"** hai. Har model ka cost kisi aur cheez ke saath scale karta hai:

| Model | Type | Cost scales with | Strong | Weak |
|---|---|---|---|---|
| **DOM/HTML** | Retained | Node count (style/layout/paint, 2.4/2.5) | Text, a11y, CSS, forms, events, SEO | Bahut saare nodes |
| **SVG** | Retained vector | Element count (har shape DOM node) | Crisp, per-element CSS/events, accessible text, small/medium charts | ~thousands se zyada elements par slow |
| **Canvas 2D** | Immediate raster | Draw calls × pixels per frame | 10⁴–10⁵ marks, custom rendering, one DOM node | Hit-testing, a11y, text, resize aapko karni |
| **WebGL** | GPU, immediate | Draw calls (instancing se N≈10⁶) | Millions of points, maps, 3D | Complexity, context loss, text/a11y |
| **WebGPU** | GPU modern | Same, + compute | Lower CPU overhead, compute shaders | Platform gaps, newer ecosystem |

**Thumb rules (heuristics, apne device/data par benchmark karo):** DOM/SVG theek jab interactive marks ≲ 1–2k; Canvas 2D jab ~2k–100k marks; WebGL/WebGPU jab 100k+ ya heavy animation/3D/maps.

**WebGPU status (verified):** Chrome/Edge, Firefox aur Safari me supported (Nov 2025); Firefox Windows 141 aur macOS ARM64 145, Safari 26; Linux, Android (Firefox), Intel Macs par rollout progress me hai. Isliye production me **feature-detect + WebGL2 fallback** (libraries ye karti hain).

**Hybrid architecture (production default):**
```
 <div class="chart">
   <canvas/webgl>   ← data layer (millions of marks)
   <svg>            ← axes, gridlines, annotations (few elements, crisp text)
   <div tooltip>    ← HTML overlay: rich text, a11y, focus
   <table sr-only>  ← accessible data alternative
 </div>
```

**Data reduction pehle, rendering baad me.** Screen par ~2,000 px width hai: 1M points ka line chart ko 1M segments draw karne ki zarurat nahi.
- **Min/max per pixel column** decimation (peaks preserve hote hain), **LTTB** (shape-preserving), **binning/aggregation** (heatmaps, histograms), **level of detail** (zoom ke hisaab se), **server-side downsampling/aggregation**, **progressive rendering**.

**Canvas patterns:**
- **React sirf `<canvas>` element + lifecycle own karta hai.** Per-frame data React state me nahi: store/ref se read karke imperative draw (6.9 ka rule).
- **Dirty-flag + rAF**: redraw tabhi jab data/size badla; idle frame par kuch nahi.
- **High-DPI**: `canvas.width = cssWidth × devicePixelRatio`, `ctx.setTransform(dpr,0,0,dpr,0,0)`. DPR zoom/monitor change par badalta hai.
- **Layered canvases**: static background (grid/axes) ek baar, dynamic overlay har frame.
- **Batching**: ek `beginPath` me bahut segments, style changes kam, `Path2D`/sprite cache (`drawImage` pre-rendered `ImageBitmap`), shadows/blur avoid.
- **Hit testing**: spatial index (grid/quadtree) ya color-picking offscreen canvas. O(N) scan har `pointermove` par nahi.
- **OffscreenCanvas + Worker** (`transferControlToOffscreen`): rendering main thread se hata do (support/feature-detect).
- **Context loss** (WebGL): `webglcontextlost`/`restored` handle karo.
- **Memory**: canvas ≈ `w × h × 4 × DPR²` bytes (1920×1080 @2x ≈ 33 MB); canvas count aur max size limits (mobile).

**Accessibility (canvas ki sabse badi kamzori):** canvas ke andar ka content AT ko nahi dikhta. Pattern: `role="img"` + `aria-label` summary, **"view as table"** alternative (real `<table>`), keyboard-navigable focus (data point select via arrows + tooltip HTML overlay), throttled `aria-live` summary, text zoom/high-contrast respect. EU accessibility regulations ke context me ye compliance item hai (scope verify karo).

**Libraries (examples, versions/APIs verify karo):** uPlot (tiny canvas time-series), ECharts (canvas/SVG renderer), Chart.js (canvas), D3/visx (SVG/canvas primitives), Plotly, deck.gl (WebGL/WebGPU geospatial), PixiJS (2D GPU), Konva/Fabric (canvas object model), three.js/Babylon.js (3D).

### 2. Why the Concept Exists

DOM ko documents ke liye design kiya gaya (retained tree, layout engine). Data-dense visualizations me per-element DOM overhead (style, layout, memory) dominate karta hai. Canvas ne "immediate mode" diya (tum pixels draw karo), GPU APIs ne parallel hardware. Trade-off: jo DOM free me deta tha (text, a11y, events, find) wo ab tumhari zimmedari hai.

### 3. Internal Working & Execution Flow

- **SVG/DOM**: har element ka LayoutObject, style computation, paint record; update = style/layout/paint invalidation per element (2.4, 2.5, 2.7). 20k `<circle>` = 20k fibers (agar React se) + 20k layout objects.
- **Canvas 2D**: JS draw commands (main thread, ya worker) Skia me record/raster (GPU-accelerated aksar); canvas ek **single composited layer** (2.7). React/DOM ko is se koi sarokar nahi: sirf ek node.
- **WebGL/WebGPU**: commands command-buffer ke through **GPU process** (2.1) tak jaate hain; shaders GPU par parallel. CPU cost = commands submit karna (isliye instancing/render bundles; WebGPU Render Bundles scene rendering me bada gain de sakte hain, Babylon.js snapshot rendering ~10× tak report karta hai).
- **Scheduling**: draw rAF me (2.6), update-the-rendering ke andar; heavy draw frame budget kha jaata hai (2.8): 16.7 ms me JS + draw + composite.
- **Readbacks** (`getImageData`, `readPixels`) GPU/CPU sync stall paida karte hain: hot loop me mat karo.

### 4. ASCII Diagrams

```
 Kaunsa model?
 marks interactive aur ≤ ~1-2k?                 ─► SVG/DOM (a11y + CSS free)
 ~2k–100k marks, 2D, custom?                    ─► Canvas 2D (+ SVG overlay)
 100k–millions, maps/3D, heavy animation?       ─► WebGL / WebGPU (feature-detect, fallback)
 text-heavy / forms / editing?                  ─► DOM (canvas me text editing mat banao)
```
```
 Canvas draw loop (dirty flag)
 data change / resize ─► dirty=true ─► schedule rAF (ek baar)
 rAF: dirty? ─► decimate to ≤2×pixelWidth ─► draw ─► dirty=false        (idle frame: kuch nahi)
```
```
 Decimation: 1M points → ~2×width
 x-range ko pixel columns me baanto ─► har column ka (min,max) ─► line (x,min)→(x,max)
 peaks preserve, points ≤ 2·W
```

### 5. Production-Grade Code Examples

**(a) Min/max per pixel column decimation (sorted time series)**

```ts
// decimate.ts
function lowerBound(xs: Float64Array, len: number, x: number): number {
  let lo = 0, hi = len;
  while (lo < hi) { const mid = (lo + hi) >>> 1; if (xs[mid] < x) lo = mid + 1; else hi = mid; }
  return lo;
}

/** Returns Float64Array [px0, y0, px1, y1, ...]; points ≤ 2 × pxWidth. xs ascending hona chahiye. */
export function minMaxDecimate(xs: Float64Array, ys: Float64Array, len: number, x0: number, x1: number, pxWidth: number) {
  const start = Math.max(0, lowerBound(xs, len, x0) - 1);
  const end = Math.min(len, lowerBound(xs, len, x1) + 1);
  const out: number[] = [];
  const span = x1 - x0;
  let col = -1, min = Infinity, max = -Infinity, first = 0, last = 0;

  const flushCol = () => {
    if (col < 0) return;
    // order preserve: first → (min/max order by time) → last, taaki line zig-zag sahi dikhe
    out.push(col, first);
    if (min !== first && min !== last) out.push(col, min);
    if (max !== first && max !== last) out.push(col, max);
    out.push(col, last);
  };

  for (let i = start; i < end; i++) {
    const c = Math.floor(((xs[i] - x0) / span) * pxWidth);
    if (c !== col) { flushCol(); col = c; min = max = first = ys[i]; }
    const y = ys[i];
    if (y < min) min = y;
    if (y > max) max = y;
    last = y;
  }
  flushCol();
  return Float64Array.from(out);
}
```
Simplified: first/min/max/last ordering me time order ka perfect preservation nahi (min/max ka relative order). Strict fidelity ke liye LTTB ya well-tested library (uPlot/ECharts) use karo.

**(b) React canvas chart: DPR, ResizeObserver, dirty-flag rAF, cleanup**

```tsx
import { useEffect, useRef } from 'react';
import { minMaxDecimate } from './decimate';

export interface SeriesSource {
  subscribe(cb: () => void): () => void;
  snapshot(): { xs: Float64Array; ys: Float64Array; length: number };
}

export function LineCanvas({ source, label, height = 240 }: { source: SeriesSource; label: string; height?: number }) {
  const ref = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    const canvas = ref.current!;
    const ctx = canvas.getContext('2d')!;
    let dirty = true, raf = 0, cssW = 0, dpr = window.devicePixelRatio || 1;

    const schedule = () => { if (!raf) raf = requestAnimationFrame(draw); };
    const resize = (w: number) => {
      cssW = Math.max(1, Math.floor(w));
      canvas.width = Math.round(cssW * dpr);                 // backing store: DPR × CSS size
      canvas.height = Math.round(height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);                // drawing CSS pixels me
      dirty = true; schedule();
    };

    function draw() {
      raf = 0;
      if (!dirty) return;
      dirty = false;
      const { xs, ys, length } = source.snapshot();
      ctx.clearRect(0, 0, cssW, height);
      if (length < 2) return;
      const x0 = xs[0], x1 = xs[length - 1];
      let yMin = Infinity, yMax = -Infinity;
      for (let i = 0; i < length; i++) { const y = ys[i]; if (y < yMin) yMin = y; if (y > yMax) yMax = y; }   // production: incremental min/max
      const pts = minMaxDecimate(xs, ys, length, x0, x1, cssW);
      const sy = (y: number) => height - 8 - ((y - yMin) / (yMax - yMin || 1)) * (height - 16);
      ctx.beginPath();                                       // ek path: bahut segments, ek stroke
      for (let i = 0; i < pts.length; i += 2) {
        const px = pts[i], py = sy(pts[i + 1]);
        i === 0 ? ctx.moveTo(px, py) : ctx.lineTo(px, py);
      }
      ctx.lineWidth = 1.5;
      ctx.strokeStyle = getComputedStyle(canvas).color;      // CSS theme (dark mode) se color: style read per frame sasta rakho / cache karo
      ctx.stroke();
    }

    const ro = new ResizeObserver(([e]) => resize(e.contentRect.width));
    ro.observe(canvas);
    const unsub = source.subscribe(() => { dirty = true; schedule(); });
    const mql = matchMedia(`(resolution: ${dpr}dppx)`);      // DPR change (zoom/monitor): resize dobara
    const onDpr = () => { dpr = window.devicePixelRatio || 1; resize(cssW); };
    mql.addEventListener('change', onDpr);

    return () => { cancelAnimationFrame(raf); ro.disconnect(); unsub(); mql.removeEventListener('change', onDpr); };
  }, [source, height]);

  return <canvas ref={ref} role="img" aria-label={label} style={{ width: '100%', height, display: 'block' }} />;
}
```
`source` ko stable reference rakho (6.4), warna effect baar-baar re-run hota hai. Source ring buffers (6.13) ke upar bana sakte ho.

**(c) Hit testing: spatial grid (scatter plot)**

```ts
export class PointGrid {
  #cells = new Map<number, number[]>();
  constructor(private cell = 24, private cols = 4096) {}
  #key(x: number, y: number) { return Math.floor(y / this.cell) * this.cols + Math.floor(x / this.cell); }
  build(xs: Float32Array, ys: Float32Array, n: number) {
    this.#cells.clear();
    for (let i = 0; i < n; i++) {
      const k = this.#key(xs[i], ys[i]);
      (this.#cells.get(k) ?? this.#cells.set(k, []).get(k)!).push(i);
    }
  }
  nearest(px: number, py: number, xs: Float32Array, ys: Float32Array, radius = 8): number {
    let best = -1, bestD = radius * radius;
    for (let cy = -1; cy <= 1; cy++) for (let cx = -1; cx <= 1; cx++) {        // 3×3 neighbourhood
      const list = this.#cells.get(this.#key(px + cx * this.cell, py + cy * this.cell));
      if (!list) continue;
      for (const i of list) { const d = (xs[i] - px) ** 2 + (ys[i] - py) ** 2; if (d < bestD) { bestD = d; best = i; } }
    }
    return best;                                                               // pointermove par O(local points), O(N) nahi
  }
}
```
(Negative coordinates/border edge cases handle karo, library use karo agar complex.)

**(d) OffscreenCanvas worker rendering (+ Strict Mode gotcha)**

```tsx
import { useEffect, useRef } from 'react';

export function WorkerCanvas({ height = 300 }: { height?: number }) {
  const host = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!('transferControlToOffscreen' in HTMLCanvasElement.prototype)) return;     // fallback: main-thread canvas
    const canvas = document.createElement('canvas');           // effect ke andar naya element: transferControlToOffscreen ek canvas par sirf ek baar chalta hai (Strict Mode double effect safe)
    canvas.style.cssText = `width:100%;height:${height}px;display:block`;
    host.current!.append(canvas);

    const dpr = devicePixelRatio;
    const rect = host.current!.getBoundingClientRect();
    canvas.width = Math.round(rect.width * dpr); canvas.height = Math.round(height * dpr);
    const off = canvas.transferControlToOffscreen();
    const worker = new Worker(new URL('./chart.worker.ts', import.meta.url), { type: 'module' });
    worker.postMessage({ type: 'init', canvas: off, dpr }, [off]);                  // ownership worker ko transfer

    return () => { worker.postMessage({ type: 'dispose' }); worker.terminate(); canvas.remove(); };
  }, [height]);

  return <div ref={host} aria-hidden />;                       // a11y fallback alag (neeche)
}
```
Worker rAF (OffscreenCanvas ke saath available, support verify) ya timers se draw karta hai. Pointer events main thread par rehte hain: hit-test data worker ko forward karna padta hai (complexity: tabhi lo jab main thread draw cost proven bottleneck ho).

**(e) Accessible alternative: table toggle + live summary**

```tsx
import { useState } from 'react';

function ChartWithTable({ source, label, summary }: { source: SeriesSource; label: string; summary: string }) {
  const [showTable, setShowTable] = useState(false);
  return (
    <figure>
      <LineCanvas source={source} label={`${label}. ${summary}`} />
      <figcaption>
        <button type="button" aria-pressed={showTable} onClick={() => setShowTable((v) => !v)}>
          {showTable ? 'Hide data table' : 'View as data table'}
        </button>
      </figcaption>
      {showTable && <DataTable source={source} maxRows={200} />}   {/* real <table>: AT/keyboard/find-in-page friendly */}
    </figure>
  );
}
declare function DataTable(p: { source: SeriesSource; maxRows: number }): JSX.Element;
```
`summary` ("Price rose 4% over 24h, high 152.3 at 14:05") computed text; `aria-live` updates throttle karo (har tick announce mat karo).

**(f) Renderer selection + context loss**

```ts
// navigator.gpu types ke liye @webgpu/types
export async function pickRenderer(): Promise<'webgpu' | 'webgl2' | 'canvas2d'> {
  if ('gpu' in navigator) {
    try { if (await (navigator as any).gpu.requestAdapter()) return 'webgpu'; } catch { /* adapter unavailable */ }
  }
  const probe = document.createElement('canvas');
  if (probe.getContext('webgl2')) return 'webgl2';
  return 'canvas2d';
}

export function guardContextLoss(canvas: HTMLCanvasElement, rebuild: () => void) {
  canvas.addEventListener('webglcontextlost', (e) => e.preventDefault());        // restore allow karo
  canvas.addEventListener('webglcontextrestored', rebuild);                      // buffers/textures dobara upload
}
```
Production me library (deck.gl, PixiJS, three.js) ye abstract karti hai.

**(g) Benchmark protocol (ADR ke saath):** synthetic N = 1k / 10k / 100k marks, same interactions (pan, zoom, hover); Performance panel me **Scripting vs Rendering vs Painting** aur frame time p95 (throttle 4×); DOM/SVG vs Canvas vs WebGL ka table; thresholds record karo ("100k+ → GPU path"); real device (mid-range Android) par confirm (2.12).

### 6. Real Enterprise Production Scenarios

- **Trading/ops time-series**: uPlot/ECharts-canvas + server-side downsampling; SVG overlay for axes.
- **Network/graph topology (10k+ nodes)**: canvas/WebGL graph libs, force layout in Worker.
- **Geospatial (fleet, telecom coverage)**: deck.gl/MapLibre WebGL; clustering; viewport-based fetch.
- **BI dashboards**: 20 charts/page: lazy-mount offscreen charts (IO), shared tooltip layer, SVG renderer for small charts, canvas for dense.
- **Diagram/whiteboard editors**: canvas object model (Konva) ya custom; text editing HTML overlay.
- **Heatmaps/calendars**: canvas + binning; legend DOM.
- **PDF/doc viewers**: page canvases virtualized (6.15).

### 7. Common Implementation Mistakes

- **SVG/React me 20k–50k elements**.
- Canvas bina DPR handling (blurry) ya DPR change ignore.
- Har frame redraw jab kuch badla nahi; React state se per-frame redraw.
- Raw 1M points draw karna (no decimation).
- O(N) hit-testing `pointermove` par; `getImageData` hot loop me.
- Canvas par text-heavy UI/forms/editing.
- A11y bhula dena; canvas ke andar color-only encoding.
- Bahut saare canvases (har sparkline ek canvas/WebGL context) → GPU memory aur context limits.
- WebGL context loss/fallback na handle karna; WebGPU ko universal maan lena.
- Fonts load hone se pehle canvas text draw (`document.fonts.ready` wait karo).
- GPU/Canvas choose karna "cool" hai isliye, benchmark ke bina.

### 8. Performance Implications

- DOM/SVG: cost ∝ nodes (style/layout/paint + memory); Canvas: cost ∝ draw work per frame (CPU/GPU raster) aur pixels; GPU: CPU submit cost + shader work.
- **Frame budget** (2.6/2.8): draw 16.7 ms me, JS ke saath. Layered canvas + dirty flag + decimation bade lever.
- Decimation point count ko `O(pixels)` banata hai, `O(data)` nahi: data size se rendering decouple.
- Memory: canvas bytes (DPR²), typed arrays vs object arrays (GC).
- OffscreenCanvas main thread free karta hai, par transfer/hit-test complexity badhata hai.
- Readbacks/stalls, shadows/blur/large clip paths expensive.

### 9. Security Implications

- **Tainted canvas**: cross-origin image draw karne ke baad `toDataURL`/`getImageData` `SecurityError` deta hai jab tak CORS (`crossorigin` + `Access-Control-Allow-Origin`) na ho (2.1 CORP/COEP interplay). Ye protection hai, bypass mat khojo.
- **Fingerprinting**: canvas/WebGL/WebGPU rendering differences device fingerprint banate hain; privacy-sensitive apps me readback gate karo (2.7).
- **User-supplied SVG**: scripts/`foreignObject`/external refs XSS; SVG ko `<img>` ke through ya sanitize karke render karo; SVG filters + cross-origin content timing attacks (2.5).
- **GPU resource abuse/DoS**: user-controlled shaders/huge textures/canvas sizes GPU hang ya memory exhaustion; limits + validation, WebGPU compute abuse (cryptomining) CSP/Permissions policy/monitoring.
- **Sensitive data in canvas** DLP/accessibility tools se chhup jata hai: ye security control nahi; screen capture risk same.
- Third-party chart libraries supply chain (6.12): versions pin, bundle audit (6.6).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Small/medium charts, a11y | SVG (D3/visx/ECharts-SVG) | Element count ceiling |
| Dense time series | uPlot / canvas | Custom interactions/a11y |
| Millions of points/maps | WebGL/WebGPU (deck.gl/PixiJS) | Complexity, fallback, text |
| Off-main-thread rendering | OffscreenCanvas + Worker | Event forwarding, support checks |
| Reduce data | Server-side aggregation / LTTB | Backend work, fidelity |
| Declarative authoring | Library w/ renderer switch (ECharts) | Bundle size, abstraction limits |
| Server-rendered images | Pre-rendered tiles/PNG | Interactivity limited |

### 11. Best Practices & When NOT to Use Them

- **Benchmark with real data sizes**; decide by element count, update rate, interactivity, a11y.
- Reduce data first (decimation/aggregation); draw ≤ ~2×pixel width marks per series.
- Hybrid layers; React owns lifecycle, not frames; dirty-flag + rAF; DPR-aware; clean up observers/listeners.
- A11y alternative (table, summary, keyboard); feature-detect GPU with fallbacks.
- **Kab NOT**: canvas/WebGL for <1k interactive marks or text-heavy UIs; OffscreenCanvas before profiling; WebGPU-only apps; per-sparkline GPU contexts.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I choose a rendering model by what its cost scales with. DOM and SVG are retained-mode, so each mark is a node with style, layout and memory cost, which is great for accessibility, CSS and text but hits a ceiling around a couple of thousand interactive elements. Canvas 2D is immediate mode: one DOM node and the cost is the drawing work per frame, which handles tens of thousands of marks but leaves hit testing, text, resizing and accessibility to me. WebGL and now WebGPU, which finally shipped across all major browsers though with platform gaps, push huge counts to the GPU with instancing, at the price of complexity, context loss and fallbacks. In practice I build hybrids: a canvas or GPU layer for the dense data, an SVG layer for axes and annotations, HTML for tooltips and focus, and a real table as the accessible alternative. Before choosing any renderer I reduce data: decimate to roughly two points per pixel column, aggregate or bin, and do server-side downsampling, so rendering cost depends on pixels rather than dataset size. In React the component owns the canvas element and its lifecycle, but never drives frames through state: a dirty flag and requestAnimationFrame read from a store or ring buffer, handle device pixel ratio changes with ResizeObserver, and use a spatial index for hit testing. I benchmark with realistic data on a throttled mid-range device, record thresholds in an ADR, and treat tainted canvases, SVG injection and GPU resource abuse as part of the threat model."

**Likely follow-ups**: *When does SVG stop scaling? How do you make a canvas chart accessible? How do you handle DPR and resize? What is OffscreenCanvas good for and what's the catch? Why decimate and how? WebGL vs WebGPU today?*

### 13. Official Documentation & Further Reading

- MDN: Canvas API tutorial & optimization, `OffscreenCanvas`, WebGL/WebGPU API, SVG; web.dev: "Improving HTML5 Canvas performance", WebGPU articles
- Libraries' docs: uPlot, ECharts, deck.gl, PixiJS, three.js; Sveinn Steinarsson, *"Downsampling Time Series for Visual Representation"* (LTTB)
- WAI-ARIA APG / WCAG guidance for charts; Chapter 2.7 (compositing), 2.8 (frame budget), 6.13 (data pipelines), 6.15 (virtualization)

---

<a id="t6-15"></a>
## 6.15 Virtualization & Windowing Internals

📍 *Chapter 6 · Topic 15 of 18*

### 1. Detailed Conceptual Explanation

**Virtualization (windowing):** scroll container me sirf **visible items + overscan** render karo, baaki ka sirf **space** reserve karo. DOM nodes `O(viewport)` rehte hain, `O(dataset)` nahi. 6.7 ka ladder ka aakhri, sabse powerful step.

**Mechanics:**
```
 <scroller overflow:auto, fixed height>          ← viewport
   <spacer height = totalSize, position:relative>  ← poora scroll range banata hai
      <item style="position:absolute; transform:translateY(offset)">  ← sirf window ke items
```
- **Fixed size**: `start = floor(scrollTop / itemSize)`, `end = ceil((scrollTop + viewportH) / itemSize)`: O(1).
- **Variable size**: offsets ka prefix sum; scrollTop → index = **binary search** (update-heavy ho to Fenwick tree/segment tree). Sizes unknown ho to **estimate + measure** (ResizeObserver per item) aur offsets recompute.
- **Overscan**: window ke aage-peeche extra items taaki fast scroll me blank flash na ho (cost: extra render).
- **Grid/table**: 2D windowing (rows aur columns), sticky headers/columns, pinned rows.
- **Scroll anchoring**: items ke upar size badla (image load) ya items prepend hue to visible content jump na kare: scroll offset adjust karo. Browser native `overflow-anchor` kabhi help karta hai, kabhi virtual lists me band karna padta hai (TanStack ka dynamic example `overflowAnchor: 'none'` aur `contain: 'strict'` use karta hai).

**Libraries (verified):**
- **react-window v2**: `List` (`rowComponent`, `rowCount`, `rowHeight`, `rowProps`) aur `Grid` (cell sizes pehle se known). Dynamic row heights predetermined sizes se kam efficient hain; `useDynamicRowHeight` v2.2 se. Improved ARIA: `ariaAttributes` ko row element par spread karo. `rowProps` object badalne par rows re-render hoti hain: memoize karo.
- **TanStack Virtual**: headless (`useVirtualizer`/`useWindowVirtualizer`), tum markup/styles likhte ho; dynamic measurement, horizontal/grid, custom range extractors.
- **react-virtuoso** (grouped lists, chat-style stick-to-bottom, dynamic heights), AG Grid/TanStack Table (grids) alag-alag integrations ke saath (verify per version).

**Browser-native alternatives:** `content-visibility: auto` (2.5, 6.7): DOM me sab rows rehti hain par offscreen render skip: find-in-page/a11y safe, par DOM memory/size ka cost rehta hai (hundreds–low thousands tak theek).

**Scroll behaviour (2.6/2.7 se):** scrolling compositor par chalti hai, lekin **range update main thread JS** se hota hai. Scroll events rendering step ke shuru me dispatch hote hain (2.6), to fast scroll par content ek-do frame blank dikh sakta hai (checkerboarding). Mitigations: overscan, cheap rows (6.4), `isScrolling` par lightweight placeholder, per-scroll JS ≲ 2–4 ms, `contain: strict` scroller, no layout reads (2.5), passive listeners (2.10).

**Hard parts jo tutorials skip karte hain:**
1. **Browser max element height**: bahut bade totals (1M rows × 40 px = 40M px) browsers ke element-height limits (order of ~10⁷ px, engine-specific, verify) cross karte hain → scroll position scaling/virtual scrollbar chahiye. Server-side pagination/windowed API behtar.
2. **State lives outside rows**: unmount par row state kho jata hai: selection, expanded, input drafts ko data/store me rakho (6.2/6.3).
3. **A11y**: offscreen rows DOM me nahi → screen reader aur find-in-page unhe nahi dekhte. `aria-rowcount/rowindex` (grid) ya `aria-setsize/posinset` (list), focus wale row ko mounted rakho, search/filter UI do.
4. **Dynamic content**: images/fonts load hone par height badalti hai: dimensions reserve karo (`aspect-ratio`, `width/height`), measure + anchor.
5. **Infinite loading**: last virtual item threshold par next page fetch; prepend (history/chat) ke liye scroll compensation.
6. **Testing**: jsdom me layout nahi, isliye real browser (Playwright) se verify.
7. **SSR**: first N rows server render, hydration par window mismatch se bacho.

### 2. Why the Concept Exists

DOM cost nodes se scale karti hai (2.4, 2.5, 6.7). Desktop-era UIs (native) me list recycling OS ka feature tha; web me nahi, to libraries aayi (react-virtualized 2014 → react-window → TanStack Virtual). Isse 100k rows ke liye bhi 30–60 DOM rows kaafi hoti hain.

### 3. Internal Working & Execution Flow

1. Scroll → compositor scroll karta hai → `scroll` event main thread par (rendering step ke shuru me, 2.6).
2. Virtualizer `scrollTop`/`viewportSize` padhta hai → **range** nikalta hai (offsets par binary search) + overscan.
3. Range badli to React re-render: naye indices mount, purane unmount (keys se identity: stable `getItemKey` = item id taaki prepend/reorder par measure cache aur state sahi rahe).
4. Har item ka `ref` (`measureElement`) **ResizeObserver** se size report karta hai → size cache update → offsets/total recompute → agar viewport ke upar ke item ka size badla to **scrollTop adjust** (anchoring).
5. Commit → style/layout/paint (sirf window ke nodes). Total height spacer scrollbar ko stable rakhta hai.
6. **Recycling** (native FlashList-type) me DOM/views reuse hote hain; React DOM libs aam taur par mount/unmount karti hain: isliye row mount cost cheap rakho.

### 4. ASCII Diagrams

```
 Window math (variable size)
 offsets = [0, 52, 120, 160, 300, ...]   (prefix sums)      scrollTop=130, viewport=400
 startIdx = upperBound(offsets, 130)-1 = 2 ;  endIdx = upperBound(offsets, 530)-1
 render [start-overscan, end+overscan]   spacer height = offsets[n]
```
```
 Fast scroll blank flash
 compositor scroll ─► frame N (content old range)  ─► main thread scroll event ─► render new range ─► frame N+1/2
 overscan + cheap rows = blank window chhota
```
```
 Prepend (history load) anchoring
 before: scrollHeight=5000, scrollTop=0 (top par)   load 20 items (+1200px)
 after layout: scrollTop += (newScrollHeight - oldScrollHeight)   ⇒ user ka visible content jagah par
```

### 5. Production-Grade Code Examples

**(a) Fixed-size window from scratch (math samajhne ke liye)**

```tsx
import { useEffect, useRef, useState, type ReactNode } from 'react';

interface Props<T> { items: readonly T[]; itemSize: number; height: number; overscan?: number; render: (item: T, index: number) => ReactNode }

export function FixedVirtualList<T>({ items, itemSize, height, overscan = 6, render }: Props<T>) {
  const ref = useRef<HTMLDivElement>(null);
  const [firstRow, setFirstRow] = useState(0);                 // scrollTop nahi: row index state: re-render sirf row change par

  useEffect(() => {
    const el = ref.current!;
    let raf = 0;
    const onScroll = () => {
      if (raf) return;
      raf = requestAnimationFrame(() => {                      // frame me ek baar (2.10)
        raf = 0;
        setFirstRow(Math.floor(el.scrollTop / itemSize));      // same value par React bailout
      });
    };
    el.addEventListener('scroll', onScroll, { passive: true });
    return () => { el.removeEventListener('scroll', onScroll); cancelAnimationFrame(raf); };
  }, [itemSize]);

  const visibleCount = Math.ceil(height / itemSize);
  const start = Math.max(0, firstRow - overscan);
  const end = Math.min(items.length, firstRow + visibleCount + overscan);

  return (
    <div ref={ref} style={{ height, overflow: 'auto', contain: 'strict' }} role="list" aria-rowcount={items.length}>
      <div style={{ height: items.length * itemSize, position: 'relative' }}>
        {Array.from({ length: end - start }, (_, k) => {
          const i = start + k;
          return (
            <div key={i} role="listitem" aria-posinset={i + 1} aria-setsize={items.length}
                 style={{ position: 'absolute', top: 0, left: 0, right: 0, height: itemSize, transform: `translateY(${i * itemSize}px)` }}>
              {render(items[i], i)}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```
`key={i}` yahan index hai kyunki rows window-position wale slots hain; **item state** (inputs) rows ke andar na rakho (unmount par kho jaati hai). Production: library. `contain: strict` ko scroller par tab hi lagao jab size explicit ho (size containment).

**(b) react-window v2: dynamic heights + per-row selector (6.3)**

```tsx
import { memo, useMemo } from 'react';
import { List, useDynamicRowHeight, type RowComponentProps } from 'react-window';   // v2 API; props apne version docs se verify karo

type RowData = { ids: readonly string[] };

const Row = memo(function Row({ index, style, ariaAttributes, ids }: RowComponentProps<RowData>) {
  const order = useAppSelector((s) => selectOrderById(s, ids[index]));       // row apni entity select karti hai (6.3)
  return (
    <div style={style} {...ariaAttributes} className="order-row">            {/* ariaAttributes spread: AT + dynamic measurement */}
      <strong>{order?.customer}</strong> <span>{order?.total}</span>
    </div>
  );
});

export function OrdersList({ ids }: { ids: readonly string[] }) {
  const rowHeight = useDynamicRowHeight({ defaultRowHeight: 56 });           // dynamic: fixed numbers se kam efficient: jahan ho sake fixed do
  const rowProps = useMemo(() => ({ ids }), [ids]);                          // inline {ids} har render rows re-render karwata
  return <List rowComponent={Row} rowCount={ids.length} rowHeight={rowHeight} rowProps={rowProps} style={{ height: 600 }} />;
}
declare function useAppSelector<T>(fn: (s: any) => T): T;
declare const selectOrderById: (s: any, id: string) => { customer: string; total: string } | undefined;
```

**(c) TanStack Virtual: headless, dynamic measure, stable keys, a11y, focus-safe range**

```tsx
import { defaultRangeExtractor, useVirtualizer, type Range } from '@tanstack/react-virtual';
import { useCallback, useRef, useState } from 'react';

export function Feed({ items }: { items: readonly Post[] }) {
  // "use no memo": agar compiler ke saath stale-render issues dikhen (virtualizer mutable object), is component ko opt-out karo (compiler issue reports: verify)
  const parentRef = useRef<HTMLDivElement>(null);
  const [focused, setFocused] = useState<number | null>(null);

  const rangeExtractor = useCallback((range: Range) => {
    const base = defaultRangeExtractor(range);
    return focused != null && !base.includes(focused) ? [...base, focused].sort((a, b) => a - b) : base;   // focused row unmount na ho (keyboard/AT)
  }, [focused]);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 120,                                  // achha estimate = kam jump
    overscan: 6,
    getItemKey: (i) => items[i].id,                           // stable ids: prepend/reorder par measure cache + state sahi
    rangeExtractor,
  });

  return (
    <div ref={parentRef} role="feed" aria-busy={false} style={{ height: '80vh', overflow: 'auto', contain: 'strict' }}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative', width: '100%' }}>
        {virtualizer.getVirtualItems().map((v) => (
          <article
            key={v.key} data-index={v.index} ref={virtualizer.measureElement}
            aria-posinset={v.index + 1} aria-setsize={items.length} tabIndex={0}
            onFocus={() => setFocused(v.index)} onBlur={() => setFocused(null)}
            style={{ position: 'absolute', top: 0, left: 0, width: '100%', transform: `translateY(${v.start}px)` }}
          >
            <PostCard post={items[v.index]} />
          </article>
        ))}
      </div>
    </div>
  );
}
interface Post { id: string }
declare function PostCard(p: { post: Post }): JSX.Element;
```
Images ke liye `width/height`/`aspect-ratio` do taaki measured size late change na ho. Row margins measurement me problem karte hain (margin collapsing): padding/gap use karo.

**(d) Infinite loading (cursor pages)**

```tsx
const lastItem = virtualizer.getVirtualItems().at(-1);
useEffect(() => {
  if (!lastItem) return;
  const nearEnd = lastItem.index >= items.length - 1 - 10;                       // threshold: aakhri 10 rows
  if (nearEnd && hasNextPage && !isFetchingNextPage) void fetchNextPage();       // useInfiniteQuery (Ch 10)
}, [lastItem?.index, items.length, hasNextPage, isFetchingNextPage, fetchNextPage]);
```
Dedupe items by id (page overlap), error/retry row, aur `aria-busy` loading state.

**(e) Prepend with scroll anchoring (chat/history)**

```tsx
import { useLayoutEffect, useRef } from 'react';

export function usePrependAnchor(scroller: React.RefObject<HTMLElement | null>, firstItemId: string | undefined) {
  const prev = useRef<{ id?: string; height: number; top: number }>({ height: 0, top: 0 });

  useLayoutEffect(() => {                                    // paint se pehle (2.7): flicker nahi
    const el = scroller.current;
    if (!el) return;
    const p = prev.current;
    if (p.id && firstItemId && p.id !== firstItemId) {       // naye items upar aaye
      el.scrollTop = p.top + (el.scrollHeight - p.height);   // jitna height badha utna offset
    }
    prev.current = { id: firstItemId, height: el.scrollHeight, top: el.scrollTop };
  });                                                        // har commit par snapshot: scroll sirf yahan read/write
}
```
Dhyan: virtual lists me total size library se aata hai; library ke apne anchoring/`scrollToIndex` APIs prefer karo. Ye pattern plain overflow lists ke liye hai.

**(f) Real-browser test (Playwright): DOM bounded + end tak scroll**

```ts
import { test, expect } from '@playwright/test';

test('10k rows: DOM bounded, last row reachable', async ({ page }) => {
  await page.goto('/orders?rows=10000');
  const list = page.getByTestId('orders-list');
  await expect.poll(() => list.locator('[data-index]').count()).toBeLessThan(80);   // window chhoti rehti hai
  await list.evaluate((el) => { el.scrollTop = el.scrollHeight; });
  await expect(page.getByText('Order #10000')).toBeVisible();
  expect(await list.locator('[data-index]').count()).toBeLessThan(80);
});
```

**(g) Verification (process)**: Performance panel me scroll recording: scroll event handler + React render duration per scroll (<~4 ms), blank flash (screenshot filmstrip), Layout/Recalc Style small (window ke nodes), long tasks nahi; DOM node count steady; memory flat (scroll ke baad heap snapshot, 1.9).

### 6. Real Enterprise Production Scenarios

- **Data grids** (50k+ rows): row + column virtualization, sticky columns, server-side row model (6.16).
- **Log/observability viewers**: append + tail-follow ("stick to bottom") with pause-on-user-scroll.
- **Combobox/select with 50k options**: virtualized listbox + type-ahead search + `aria-activedescendant`.
- **Chat/history feeds**: bidirectional loading, prepend anchoring, dynamic heights, images.
- **Tree views/permission matrices**: flatten visible nodes, virtualize, expand/collapse state in store.
- **Calendars/timelines (Gantt)**: 2D time-axis virtualization.
- **PDF/doc pages**: per-page canvas virtualization (6.14).

### 7. Common Implementation Mistakes

- Chhoti list (<~100–200 simple rows) ko virtualize karna: complexity > fayda.
- Container ka explicit height na dena (`0 rows` ya sab rows render).
- `position: relative` spacer/absolute items bhoolna; item margins measurement tod dete hain.
- **Unstable keys** (index) with dynamic data; row-local state (inputs) unmount par loss.
- `rowProps`/`itemData` inline object (har parent render par saari rows re-render, 6.4).
- Per-scroll `setState(scrollTop)` (render har scroll event par).
- Heavy rows (per-row effects, observers, context consumers) → mount cost scroll jank.
- Images/fonts size reserve na karna → measure jumps.
- Nested scroll containers; window scroller + inner scroller mismatch (`scrollMargin`).
- A11y/keyboard/focus ignore: focused row unmount, no `aria-*`.
- Bahut bade totals (browser element-height limit) ko ignore karna.
- jsdom tests par virtualization verify karna.

### 8. Performance Implications

- **DOM O(viewport)**: render/commit/layout/paint cost dataset-independent. Memory bhi.
- **Per-scroll budget**: range compute + render ≲ few ms; overscan trade-off (blank vs extra render).
- **Mount churn**: scroll ke saath rows mount/unmount: cheap rows, no heavy effects, memoized (6.4), per-row selectors (6.3).
- **Dynamic measurement**: ResizeObserver per row + recompute offsets: fixed sizes sabse tez; estimates accurate rakho.
- `contain: strict`/`content-visibility` scroller ke andar layout scope chhota rakhte hain (2.5).
- Initial load: first window + skeleton; data fetch pagination/cursor; main-thread parse (6.13 Worker).

### 9. Security Implications

- **Virtualization data protection nahi hai**: poora dataset JS heap/network me hota hai (DevTools/extensions). Sensitive rows ko server-side filter/authorize/paginate; client-side hide ≠ security.
- **Unbounded `count`/page size** = client memory DoS: server caps, client max cache.
- **Infinite-scroll abuse**: scraping/rate limits: cursor tokens signed, server rate-limiting, anti-automation (business context).
- **A11y/compliance risk**: virtualized content screen reader/find me missing: legal/compliance issues (EU accessibility regs scope verify), alternatives (search, export) do.
- Row content XSS wahi rules (6.7, 11.2); infinite pages me untrusted HTML sanitize.
- Sticky/overlay elements aur UI redress (6.9): row actions confirm.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Hundreds of rows | `content-visibility` / plain | DOM stays large; no find loss |
| Thousands–millions | Virtualization (react-window / TanStack Virtual / Virtuoso) | Complexity, a11y, measuring |
| Huge tabular | Server-side row model + virtual rows (6.16) | Backend coupling |
| Very dense custom visuals | Canvas grid (6.14) | A11y/text/editing cost |
| Simpler UX | Pagination / "load more" | More clicks; best a11y |
| Chat/history | Virtuoso-style stick-to-bottom | Library-specific behaviours |
| Native feel | Platform recycling (React Native FlashList) | Not DOM |

### 11. Best Practices & When NOT to Use Them

- Pehle data kam (pagination/filters), phir cheap rows, phir `content-visibility`, phir virtualization (6.7 ladder).
- **Library lo** (react-window v2 / TanStack Virtual / Virtuoso); apni banao sirf seekhne ke liye.
- Fixed sizes jahan possible; stable item keys; state data/store me; memoized rows; media dimensions reserved.
- A11y: `aria-*`, focused-row retention, keyboard nav, search/export alternative.
- Real-browser tests + trace verification.
- **Kab NOT**: chhoti lists; jahan find-in-page/print/SEO critical aur `content-visibility` kaafi; virtualization se pehle server pagination available ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Virtualization keeps the DOM proportional to the viewport instead of the dataset: a scroll container holds a spacer whose height equals the total size, and only the visible window plus a small overscan is rendered, absolutely positioned or translated into place. With fixed row heights the window is simple arithmetic; with variable heights the library keeps prefix-sum offsets and binary-searches the scroll position, and uses ResizeObserver to measure rows and correct the offsets, adjusting scroll position so content doesn't jump when something above the viewport changes size. Scrolling itself runs on the compositor, but the range update happens on the main thread, so a heavy row or a slow render shows up as a blank flash, which is why I keep rows cheap and memoized, use per-row selectors, overscan modestly, and avoid layout reads in scroll handlers. The hard parts are the ones tutorials skip: row state must live in the data or store because rows unmount, keys must be stable item ids, images need reserved dimensions, accessibility needs aria row indexes and a focused row that stays mounted, since offscreen rows are invisible to screen readers and find-in-page, and extremely tall lists hit browser element-height limits. I'd reach for it only after reducing data with server pagination and trying content-visibility for a few hundred rows, and I'd use react-window or TanStack Virtual rather than writing it, and verify with a Playwright test that the DOM stays bounded plus a trace of scroll performance. It's also not a security control: the whole dataset is still in memory, so sensitive filtering stays on the server."

**Likely follow-ups**: *How does a virtualizer find which rows to render? How do you handle dynamic heights without scroll jumps? Why must keys be stable? What breaks accessibility and how do you fix it? Virtualization vs `content-visibility` vs pagination? How do you do prepend in chat? What's the browser max element height problem?*

### 13. Official Documentation & Further Reading

- react-window docs (v2: `List`, `Grid`, `useDynamicRowHeight`); TanStack Virtual docs (dynamic, window, sticky, range extractor); react-virtuoso docs
- web.dev: "Virtualize large lists with react-window" (v1-era concepts), `content-visibility`; MDN: `overflow-anchor`, `ResizeObserver`, ARIA `feed`/`list`/`grid` roles, `aria-posinset`
- Chapter 2.5, 2.6, 2.7, 2.10; Chapter 6.7 (lists), 6.13 (real-time), 6.16 (big grids)

---

<a id="t6-16"></a>
## 6.16 Big Data Grids: Architecture, Server-Side Models, Editing, A11y

📍 *Chapter 6 · Topic 16 of 18*

### 1. Detailed Conceptual Explanation

Enterprise frontend ka sabse complex component: **data grid**. Sorting, filtering, grouping, pivot, inline editing, selection, column resize/reorder/pin, copy-paste, export, virtualization, keyboard navigation, accessibility. **Build vs buy:** lagbhag hamesha **adopt**; apna grid banane ka matlab ek product banana hai.

**Landscape (verified + knowledge):**

| Option | Type | Dhyan |
|---|---|---|
| **AG Grid** (docs ab v36.x) | Feature-rich grid | Community (free) + Enterprise (commercial): SSRM, row grouping, pivoting, integrated charting Enterprise hain. Client projects me licensing cost decision |
| **TanStack Table V9** | Headless table engine | Aug 2026 me stable, signal-based rendering, tree-shakeable features (`tableFeatures`, `createPaginatedRowModel`); markup/virtualization tumhari (6.15). v8 ke `useReactTable` code ko migrate karna padega |
| **MUI X Data Grid** | Styled grid, Community/Pro/Premium tiers | Server-side data/advanced features paid tiers me (verify per version) |
| React Data Grid, Glide Data Grid (canvas), Handsontable (spreadsheet), Perspective (WASM) | Alag niches | Licensing/a11y/feature fit verify |

**Sabse bada architecture decision: Row Model (data kahan rehta hai).**

| Row model | Data kahan | Sort/filter/group | Kab |
|---|---|---|---|
| **Client-side** | Poora dataset browser me | JS me (Worker me better) | ≲ 10k–50k rows (columns/payload par depend) |
| **Infinite / block-based** | Server, blocks me fetch | **Server** (flat) | 100k+ flat lists; AG Grid Community ka Infinite Row Model (`startRow/endRow/sortModel/filterModel`) |
| **Server-side (group/agg/pivot)** | Server, lazy | Server (grouping, aggregation) | Millions, hierarchical; Enterprise SSRM (lazy-loading, infinite scroll blocks) |
| **Viewport** | Server pushes visible window | Server | Real-time (6.13) |

**Query contract (frontend ↔ backend):**
`{ cursor | startRow/endRow, sort[], filters[], groupKeys?, aggregations? }` → `{ rows, nextCursor | lastRow, version }`.
- **Offset pagination** deep pages par slow (DB skip cost) aur inserts/deletes ke saath rows duplicate/skip karti hai. **Keyset (seek/cursor)**: `WHERE (sort_key, id) > (:lastKey, :lastId) ORDER BY sort_key, id LIMIT n` stable aur fast. Sort me hamesha **unique tie-breaker (`id`)**.
- `COUNT(*)` bade tables par mehenga: total unknown rakho (`hasNextPage`) ya approximate count.
- **Stable `getRowId`** (client): delta/transaction updates, selection, focus rows ke saath sahi rehte hain.

**Client architecture:**
- Column definitions typed config (id, accessor, renderer, editor, width, pin, permissions, i18n labels).
- **Cell renderers light rakho**: per-cell heavy React component/hook/context consumer = visible cells (rows × columns, e.g., 40 × 25 = 1,000) × cost. Memoized, minimal DOM.
- **Row + column virtualization** (6.15). Fixed row height. `autoHeight` rows avoid.
- **Debounce filter input + abort previous request** (6.8); loading skeleton rows; adjacent block prefetch.
- Grid state (sort, filters, column order/width) URL ya user preferences me; **PII mat daalo**.
- Real-time updates: row-level transactions by id (6.13).
- Client-side models: sort/filter Worker me, memory budget (100k rows × 40 cols = 4M cells objects ≈ bahut MB: columnar/typed arrays/Arrow par vichar).

**Editing lifecycle:** start (Enter/F2/typing/double-click) → editor (input/select/date) → **validate** (sync + async) → commit (Enter/Tab/blur) ya cancel (Esc) → **optimistic update** → persist → success: server row (new `version`) / failure: rollback / **409 conflict** UI (server row dikhao, user decide kare). Extras: dirty tracking, batch save, Excel paste (multi-cell parse + per-cell validation + size limit), undo/redo, audit trail.

**Accessibility (grid ka sabse tricky hissa):**
- **Sirf interactive/editable data ke liye ARIA `grid`** use karo. Read-only tabular data = semantic `<table>` behtar (native semantics, find-in-page, a11y free).
- ARIA grid pattern: `role="grid"`, `row`, `columnheader`, `gridcell`; `aria-rowcount`, `aria-colcount`, `aria-rowindex`, `aria-colindex` (virtualization ke saath zaroori: sab rows DOM me nahi), `aria-sort`, `aria-selected`, `aria-readonly`.
- Keyboard model: arrows, Home/End, Ctrl+Home/End, PageUp/Down, Enter/F2 edit, Esc cancel; focus **roving tabindex** ya `aria-activedescendant`; focused cell virtualization me unmount na ho.
- Loading/sort announcements: `aria-busy`, throttled `aria-live`; resize/reorder keyboard-operable.
- Enterprise procurement me **VPAT/ACR** aur EU accessibility rules (scope verify): grid library choose karte waqt real screen-reader test (NVDA/JAWS/VoiceOver) karo.

### 2. Why the Concept Exists

Spreadsheets/ERP-style workflows web par aaye to users ne desktop-grade grid maanga (millions of rows, keyboard-first, Excel paste). Browser DOM + naive React ye handle nahi kar sakta, isliye grids ne virtualization, row models aur server-side processing ko apna core banaya. Backend teams ke liye ye contract design problem hai: UI ko jo flexibility chahiye (arbitrary sort/filter/group) wo SQL injection, index design aur cost control ke saath expose karni hoti hai.

### 3. Internal Working & Execution Flow

1. Grid viewport ke hisaab se row range + column range nikalta hai (6.15) aur sirf visible cells render karta hai.
2. Scroll par jo block cache me nahi hai uska **fetch** (datasource `getRows`/query function) trigger hota hai; block cache (max blocks) me LRU-type eviction.
3. Sort/filter change par cache invalidate, nayi query (cancel in-flight), scroll top.
4. Cell render: renderer component/DOM; editing me editor overlay ya in-cell input; focus management grid ka.
5. Edit commit: optimistic cache patch (by `rowId`) → request → server response se reconcile; failure par rollback.
6. Server: validated query → whitelisted SQL → index-backed keyset query → rows + next cursor.

### 4. ASCII Diagrams

```
 Row model decision
 rows ≲ 10-50k aur payload chhota?        ─► client-side model (sort/filter Worker me)
 flat, lakhon rows, sort/filter?          ─► infinite/block model + server sort/filter + keyset
 grouping/aggregation/pivot, millions?    ─► server-side row model (Enterprise) ya custom backend
 live updates?                            ─► viewport/transactions by rowId (6.13)
```
```
 Keyset vs offset
 offset: page 5000 ─► DB skips 500k rows (slow) ; insert hua to rows shift/duplicate
 keyset: WHERE (created_at, id) < (:lastCreated, :lastId) ORDER BY created_at DESC, id DESC LIMIT 100
```
```
 Edit with optimistic concurrency
 edit cell ─► optimistic patch ─► PATCH /orders/:id  If-Match: "v7"
     ├ 200 {row, version:8} ─► reconcile
     ├ 409 conflict          ─► server row dikhao: keep mine / take theirs
     └ 422 validation        ─► rollback + cell error
```
```
 ARIA grid (virtualized)
 <div role="grid" aria-rowcount="100001" aria-colcount="12">
   <div role="row" aria-rowindex="57"><div role="gridcell" aria-colindex="3" tabindex="-1">…</div></div>
```

### 5. Production-Grade Code Examples

**(a) Server (NestJS): validated query contract + whitelisted SQL + keyset cursor**

```ts
// orders-query.ts
import { z } from 'zod';
import { BadRequestException } from '@nestjs/common';
import { createHmac, timingSafeEqual } from 'node:crypto';

const COLUMNS = {                                   // whitelist: client column IDs → safe SQL expressions
  id:        { sql: 'o.id',           type: 'string' },
  customer:  { sql: 'c.name',         type: 'string' },
  total:     { sql: 'o.total_cents',  type: 'number' },
  createdAt: { sql: 'o.created_at',   type: 'date' },
} as const;
type ColId = keyof typeof COLUMNS;

export const GridQuery = z.object({
  limit: z.number().int().min(1).max(200).default(100),           // hard cap: DoS/exfiltration control
  cursor: z.string().max(512).nullish(),
  sort: z.object({ colId: z.string(), dir: z.enum(['asc', 'desc']) }).default({ colId: 'createdAt', dir: 'desc' }),
  filters: z.array(z.object({
    colId: z.string(),
    op: z.enum(['eq', 'contains', 'gte', 'lte']),
    value: z.union([z.string().max(200), z.number()]),
  })).max(10).default([]),
});
export type GridQuery = z.infer<typeof GridQuery>;

const escapeLike = (s: string) => s.replace(/[\\%_]/g, '\\$&');

const SECRET = process.env.CURSOR_SECRET!;                        // env/secret manager
const sign = (payload: string) => createHmac('sha256', SECRET).update(payload).digest('base64url');
export const encodeCursor = (v: { key: string | number; id: string }) => {
  const p = Buffer.from(JSON.stringify(v)).toString('base64url');
  return `${p}.${sign(p)}`;                                       // tamper-proof: signed
};
export function decodeCursor(c: string): { key: string | number; id: string } {
  const [p, sig] = c.split('.');
  const expected = Buffer.from(sign(p ?? ''));
  const given = Buffer.from(sig ?? '');
  if (!p || given.length !== expected.length || !timingSafeEqual(given, expected)) throw new BadRequestException('bad cursor');
  return JSON.parse(Buffer.from(p, 'base64url').toString());
}

export function buildOrdersSql(q: GridQuery, tenantId: string) {
  const params: unknown[] = [tenantId];
  const where = ['o.tenant_id = $1'];                              // tenant filter HAMESHA server se (auth context), client se nahi
  const col = (id: string) => { const c = COLUMNS[id as ColId]; if (!c) throw new BadRequestException(`unknown column ${id}`); return c; };

  for (const f of q.filters) {
    const c = col(f.colId);
    params.push(f.op === 'contains' ? `%${escapeLike(String(f.value))}%` : f.value);   // value hamesha parameter, string concat kabhi nahi
    const p = `$${params.length}`;
    where.push(f.op === 'eq' ? `${c.sql} = ${p}` : f.op === 'contains' ? `${c.sql} ILIKE ${p} ESCAPE '\\'` : f.op === 'gte' ? `${c.sql} >= ${p}` : `${c.sql} <= ${p}`);
  }

  const sortCol = col(q.sort.colId);
  const dir = q.sort.dir === 'asc' ? 'ASC' : 'DESC';             // enum se aaya: interpolate safe
  if (q.cursor) {
    const { key, id } = decodeCursor(q.cursor);
    params.push(key, id);
    where.push(`(${sortCol.sql}, o.id) ${dir === 'ASC' ? '>' : '<'} ($${params.length - 1}, $${params.length})`);   // keyset (seek)
  }
  params.push(q.limit + 1);                                        // +1: hasNext detect, COUNT(*) nahi
  const sql = `SELECT o.id, c.name AS customer, o.total_cents AS total, o.created_at AS "createdAt", o.version
               FROM orders o JOIN customers c ON c.id = o.customer_id
               WHERE ${where.join(' AND ')}
               ORDER BY ${sortCol.sql} ${dir}, o.id ${dir}          -- unique tie-breaker
               LIMIT $${params.length}`;
  return { sql, params };
}
```
Mixed-type cursor key (date/number) ke liye key column ka type cast/serialization carefully handle karo; sort columns par composite indexes (`(tenant_id, created_at, id)`). ORM/query-builder (Prisma/Knex/Drizzle) use karo to bhi whitelist rule same.

**(b) Client: infinite query + keyset (library-agnostic, 6.15 virtualizer ke saath)**

```tsx
import { keepPreviousData, useInfiniteQuery } from '@tanstack/react-query';
import { useMemo } from 'react';

export interface Order { id: string; customer: string; total: number; createdAt: string; version: number }
export interface Page { rows: Order[]; nextCursor: string | null }
export interface GridState { sort: { colId: string; dir: 'asc' | 'desc' }; filters: { colId: string; op: string; value: string | number }[] }

export function useOrdersGrid(state: GridState) {
  const q = useInfiniteQuery({
    queryKey: ['orders', state],                                   // sort/filter change = naya cache key
    queryFn: ({ pageParam, signal }) => api.queryOrders({ ...state, cursor: pageParam, limit: 100 }, signal),   // signal: in-flight cancel (6.8)
    initialPageParam: null as string | null,
    getNextPageParam: (last: Page) => last.nextCursor,
    placeholderData: keepPreviousData,                             // sort/filter badalte waqt purani rows dimmed: flash nahi
    staleTime: 15_000,
    maxPages: 20,                                                  // memory bound (6.17); option version-wise verify
  });
  const rows = useMemo(() => q.data?.pages.flatMap((p) => p.rows) ?? [], [q.data]);
  return { ...q, rows };
}
declare const api: { queryOrders(q: unknown, signal: AbortSignal): Promise<Page> };
```
`maxPages` use karte waqt dono directions ka fetch (`getPreviousPageParam`) chahiye ho sakta hai: docs verify. Rows table rendering: 6.15 ka `useVirtualizer` + `aria-rowcount`; filter text input par 6.2 ka urgent/transition pattern + debounce.

**(c) Editing: optimistic update + optimistic concurrency + conflict**

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

class ConflictError extends Error { constructor(public serverRow: Order) { super('conflict'); } }
class ValidationError extends Error { constructor(public fieldErrors: Record<string, string>) { super('invalid'); } }

async function patchCell(row: Order, field: keyof Order, value: unknown): Promise<Order> {
  const res = await fetch(`/api/orders/${encodeURIComponent(row.id)}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json', 'If-Match': `"${row.version}"` },   // optimistic concurrency
    body: JSON.stringify({ [field]: value }),
    credentials: 'same-origin',
  });
  if (res.status === 409) throw new ConflictError(await res.json());
  if (res.status === 422) throw new ValidationError((await res.json()).errors);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();                                                                   // naya row + bumped version
}

export function useCellEdit() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: ({ row, field, value }: { row: Order; field: keyof Order; value: unknown }) => patchCell(row, field, value),
    onMutate: async ({ row, field, value }) => {
      await qc.cancelQueries({ queryKey: ['orders'] });                                // in-flight fetch optimistic patch ko overwrite na kare
      const snapshots = qc.getQueriesData<{ pages: Page[] }>({ queryKey: ['orders'] });
      qc.setQueriesData<{ pages: Page[]; pageParams: unknown[] }>({ queryKey: ['orders'] }, (old) =>
        old && { ...old, pages: old.pages.map((p) => ({ ...p, rows: p.rows.map((r) => (r.id === row.id ? { ...r, [field]: value } : r)) })) });
      return { snapshots };
    },
    onError: (err, _vars, ctx) => {
      ctx?.snapshots.forEach(([key, data]) => qc.setQueryData(key, data));             // rollback
      if (err instanceof ConflictError) openConflictDialog(err.serverRow);             // keep mine / take theirs
    },
    onSuccess: (saved) => {
      qc.setQueriesData<{ pages: Page[]; pageParams: unknown[] }>({ queryKey: ['orders'] }, (old) =>
        old && { ...old, pages: old.pages.map((p) => ({ ...p, rows: p.rows.map((r) => (r.id === saved.id ? saved : r)) })) });   // server truth + new version
    },
  });
}
declare function openConflictDialog(serverRow: Order): void;
```
Same row par edits serialize karo (queue per rowId) warna version mismatch conflicts khud paida honge. Server: `If-Match` compare, version bump, field-level authorization, audit log.

**(d) Safe CSV export (streaming + formula injection guard)**

```ts
// export.controller.ts
import { Controller, Get, Header, Query, Req, StreamableFile } from '@nestjs/common';
import { Readable } from 'node:stream';
import { GridQuery } from './orders-query';

const FORMULA_START = /^[=+\-@\t\r]/;                               // Excel/Sheets formula injection (CSV injection)
export function csvCell(v: unknown): string {
  let s = v == null ? '' : String(v);
  if (FORMULA_START.test(s)) s = `'${s}`;                            // formula ko text banao
  return /[",\n\r]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

@Controller('orders')
export class OrdersExportController {
  @Get('export.csv')
  @Header('Content-Type', 'text/csv; charset=utf-8')
  @Header('Content-Disposition', 'attachment; filename="orders.csv"')
  export(@Query() raw: unknown, @Req() req: { tenantId: string }) {
    const q = GridQuery.parse({ ...(raw as object), limit: 200 });   // same validation + same filters + same authz as grid
    async function* rows() {
      yield 'id,customer,total,createdAt\n';
      let cursor: string | null = null;
      do {
        const page = await fetchPage({ ...q, cursor }, req.tenantId);          // keyset batches: memory flat
        for (const r of page.rows) yield [r.id, r.customer, r.total, r.createdAt].map(csvCell).join(',') + '\n';
        cursor = page.nextCursor;
      } while (cursor);
    }
    return new StreamableFile(Readable.from(rows()));                // 1M rows client me nahi: server stream/async job
  }
}
declare function fetchPage(q: unknown, tenantId: string): Promise<{ rows: any[]; nextCursor: string | null }>;
```
Bahut bade exports ke liye async job (queue) + signed download URL + audit log; limits aur rate limiting.

**(e) ARIA grid contract test (virtualized grid ke liye)**

```tsx
import { render, screen } from '@testing-library/react';
import { it, expect } from 'vitest';

it('virtualized grid ARIA counts aur indexes expose karta hai', () => {
  render(<OrdersGrid rows={fakeRows(10_000)} />);
  const grid = screen.getByRole('grid');
  expect(grid).toHaveAttribute('aria-rowcount', '10001');          // +1 header row
  const firstBodyRow = screen.getAllByRole('row')[1];
  expect(firstBodyRow).toHaveAttribute('aria-rowindex', '2');
  expect(screen.getAllByRole('columnheader')[0]).toHaveAttribute('aria-sort');   // sort state exposed
});
declare function OrdersGrid(p: { rows: unknown[] }): JSX.Element;
declare function fakeRows(n: number): unknown[];
```
jsdom me layout nahi hota, to virtualization behaviour Playwright (6.15) me; yahan sirf ARIA contract. Manual screen-reader testing replace nahi hota.

**(f) Grid library checklist (AG Grid-style options, names version-wise verify):** stable `getRowId`; `rowModelType` (client/infinite/server-side); `cacheBlockSize` aur `maxBlocksInCache`; row buffer (overscan) kam; animations bade grids par off; column virtualization on rakho; fixed row height; value formatters/renderers memoized, simple DOM; `autoSizeStrategy`/auto-size measuring expensive hai: initial widths config se; licence key client bundle me secret nahi.

**(g) Decision/benchmark protocol (process)**: 3 datasets (10k / 100k / 1M rows) × 10/30 columns; interactions (scroll, sort, filter, edit, export); metrics: INP, frame time, heap, server p95, DB explain plans; accessibility test (keyboard-only + screen reader); license/TCO; ADR me record.

### 6. Real Enterprise Production Scenarios

- **Claims/orders worklists** (insurance/banking): server-side filters + saved views + role-based columns; audit trail on edits.
- **Trading blotters**: viewport/transaction updates (6.13), flashing cells, column pinning.
- **Admin audit logs**: append-only, keyset by time, export async job.
- **ERP/finance grids**: Excel-style paste, undo/redo, validation per cell, optimistic concurrency.
- **Multi-tenant SaaS**: tenant isolation in every query, per-tenant column config.
- **Accessibility-driven procurement**: VPAT, keyboard-only workflow acceptance tests.
- **Licensing decision**: AG Grid Enterprise vs TanStack Table + custom features: build cost vs license cost.

### 7. Common Implementation Mistakes

- Client-side model par lakhon rows load; `COUNT(*)` har request par.
- **Offset pagination** deep pages par; sort me tie-breaker nahi.
- Server me filter/sort strings SQL me **concatenate** karna (injection); client column IDs ko directly ORDER BY me daalna.
- Tenant/ownership filter client se lena.
- Cell renderers me heavy React components/context; auto-height rows; per-cell observers.
- `getRowId` na dena (selection/focus/updates row index se bind).
- Filter par har keystroke request (no debounce/abort).
- Editing me concurrency control nahi (last-write-wins silently).
- Export client-side full dataset se; CSV formula injection ignore.
- `role="grid"` read-only tables par (a11y worse), ya virtualization me aria indexes na dena.
- Grid state me PII URL/localStorage.

### 8. Performance Implications

- Render cost ≈ visible rows × visible columns × cell cost (6.15 + 6.7). Cell cost sabse bada lever.
- Network: block size trade-off (chhota = zyada requests, bada = latency/memory); prefetch next block; cancel stale.
- DB: composite indexes on `(tenant, sort_key, id)`; filter columns par indexes; `ILIKE '%x%'` index-unfriendly → trigram/FTS.
- Memory: client models ka memory; `maxPages`/`maxBlocksInCache`; drop large raw fields.
- Column auto-size/measure text layout-thrash; fixed widths.
- Editing: optimistic updates rows/cache patch cost O(pages × rows): by-id normalized cache (6.3) better.

### 9. Security Implications

- **Server-side authorization per row/column** (row-level security, column masking): client-side hiding security nahi.
- **Injection**: filter/sort/group inputs whitelist + parameterized queries (code (a)); ORM bhi raw fragments se unsafe.
- **CSV/formula injection** exports me (code (d)); content-type/`Content-Disposition`, filename sanitize.
- **Mass assignment/IDOR** on PATCH: field allow-list, ownership check by `rowId`+tenant, `If-Match` versioning.
- **Signed cursors** (tamper), rate limiting, max `limit`, export quotas + audit.
- **XSS in renderers**: `innerHTML`/HTML-string renderers me user data sanitize; paste handling untrusted content.
- **PII in client memory/caches**: full dataset heap me (6.17); client-side filter ≠ security.
- Licence keys client bundle me public hote hain (secret nahi); third-party grid supply chain (6.12).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Millions rows, grouping/pivot, rich UX | AG Grid Enterprise (SSRM) | License cost, lock-in |
| Flat big lists, free | AG Grid Community Infinite model / TanStack Table V9 + Virtual | You build features (editing, a11y glue) |
| Custom UX/design system | TanStack Table V9 (headless) | More code, a11y yours |
| Material UI shop | MUI X Data Grid | Tiered features, bundle |
| Spreadsheet semantics | Handsontable / canvas grids | Licensing, a11y/text cost |
| Read-only data | Semantic `<table>` + pagination | Simplest, best a11y |
| Analytics at scale | Server aggregation + BI tools | Different UX |

### 11. Best Practices & When NOT to Use Them

- Row model pehle decide karo (data size × operations), phir library.
- Keyset pagination + stable `getRowId` + server-validated whitelist contract.
- Cells light; fixed heights; virtualization; debounce+abort; skeletons.
- Editing: optimistic + versioned concurrency + conflict UI + audit.
- A11y: grid role sirf interactive; aria counts/indexes; keyboard model; real AT testing.
- **Kab NOT**: full grid library jab simple paginated `<table>` kaafi; Enterprise licence bina feature need; client-side model bade datasets par; custom grid from scratch.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "With big data grids the first decision isn't the library, it's the row model: where the data lives and who does sorting, filtering and grouping. For up to tens of thousands of simple rows a client-side model is fine, ideally with sorting and filtering in a Worker; beyond that I move to an infinite or server-side model where the browser asks for blocks of rows with a query contract, and the server does the heavy lifting. On the backend I prefer keyset pagination with a unique tie-breaker over offsets, because deep offsets are slow and shift under inserts, I avoid counting millions of rows on every request, and I treat the query contract as an attack surface: column IDs and operators are whitelisted, values are parameterized, the tenant filter comes from the authenticated context, page size is capped and cursors are signed. On the client, the grid is virtualized in both directions, cells are cheap, rows have stable IDs for selection and updates, filter inputs are debounced with cancellation of the previous request, and real-time updates are applied as row transactions. Editing is optimistic but versioned: PATCH with If-Match, handle validation errors and 409 conflicts with a clear resolve UI, and keep an audit trail. For accessibility I use the ARIA grid pattern only when the table is interactive, otherwise a semantic table, expose row and column counts and indexes because of virtualization, keep the focused cell mounted, and test with real screen readers. I'd buy AG Grid or adopt headless TanStack Table rather than build, weighing licence cost against the feature set, and I'd sanitize exports against CSV formula injection."

**Likely follow-ups**: *Client vs server-side row model? Why keyset over offset? How do you make filter/sort safe on the server? How do you handle concurrent edits? How do you make a virtualized grid accessible? Build vs buy a grid? What's CSV injection?*

### 13. Official Documentation & Further Reading

- AG Grid docs (Row Models: client-side, infinite, server-side; licensing); TanStack Table V9 announcement/docs; MUI X Data Grid docs
- WAI-ARIA APG "Grid" pattern and "Data Grid" examples; OWASP: SQL Injection Prevention, CSV Injection; "We need tool support for keyset pagination" (Markus Winand, use-the-index-luke.com)
- Chapter 6.3 (selectors), 6.7/6.15 (lists/virtualization), 6.13 (real-time), 6.18 (governance), Chapter 10 (data fetching), Chapter 11 (security)

---

<a id="t6-17"></a>
## 6.17 Memory Management in React Apps

📍 *Chapter 6 · Topic 17 of 18*

### 1. Detailed Conceptual Explanation

Ch 1.9 me GC internals: **reachability** (roots se reachable = alive). React/SPA me memory problems teen alag cheezen hain:

| Problem | Meaning | Symptom |
|---|---|---|
| **Leak** | Jo free hona chahiye wo reachable reh gaya; time ke saath badhta hai | Heap sawtooth ka floor upar jaata hai, tab slow, OOM/crash |
| **Bloat** | Ek hi waqt me zyada memory (bade arrays, decoded images, hazaron DOM nodes) | High baseline, low-end devices par discard |
| **Churn** | Allocation rate bahut zyada (har frame/tick naye objects) | Frequent minor GC pauses, jank (1.9, 6.13) |

**React/SPA me common leak sources:**
1. **Listeners/timers/subscriptions/observers** jo cleanup nahi hue (6.8, 2.10): `addEventListener`, `setInterval`, WebSocket handlers, `ResizeObserver`/`IntersectionObserver`, `BroadcastChannel`.
2. **Closures** jo bade objects retain karte hain (long-lived callback ne purani props/state/data capture kar liya).
3. **Module-level caches/Maps/arrays** jo kabhi evict nahi hote (unbounded memoize, "seen" sets, event logs).
4. **Detached DOM nodes**: DOM se hat chuke par JS reference ne pakda hua (refs, closures, global arrays, third-party libs). Detached DOM nodes memory leaks ka common reason hain.
5. **State/cache growth**: Redux entities kabhi delete nahi, query caches (infinite queries ke saare pages), Apollo normalized cache, history arrays.
6. **Resources**: `URL.createObjectURL` revoke nahi, canvas/WebGL textures/contexts (6.14), Workers (terminate nahi), `ImageBitmap`, `AbortController`/streams, WebCodecs frames.
7. **`<Activity>` hidden trees** (6.5): state + DOM alive rehte hain.
8. **Singletons per-user data** (store/caches) jo logout ke baad bhi alive (memory + security issue).
9. **Third-party scripts/widgets** (tag managers, chat) jo apne leaks laate hain.

**Memory kaha rehti hai (sirf JS heap nahi):** JS heap, DOM nodes (Blink/Oilpan), decoded images (≈ width × height × 4 bytes), canvas/GPU textures, Workers ke apne heaps, WebAssembly memory. Heap snapshot sirf JS-visible hissa dikhata hai.

**Mobile/long-session reality:** mobile browsers memory pressure me tab discard/kill karte hain (2.11): leak = state loss + "page reload ho gaya" bug reports. NOC/trading/kiosk dashboards din-raat khule rehte hain: 1% growth/hour = din me crash.

**Tools (verified):** Chrome DevTools **Memory panel**, 4 profile types: Heap snapshot (JS objects + related DOM nodes), Allocation instrumentation on timeline (leaks isolate karne ke liye), Allocation sampling (low overhead, long operations), Detached elements (JS reference se retained objects). Plus Chrome Task Manager (tab-level memory), Performance panel me JS heap/DOM nodes/listeners counters, Node: `--heap-prof`/heap snapshots (2.12).

**Leak hunting method (3-snapshot technique):**
1. Page warm-up (caches/JIT settle), **GC force** (trash icon), **snapshot A**.
2. Suspect action N baar repeat (modal open/close, route navigate away/back).
3. GC force, **snapshot B**; compare "Objects allocated between A and B" ya Comparison view.
4. Jo constructors N ke multiples me badhe (e.g., `DetachedHTMLDivElement`, `Closure`, component instance objects) unko **Retainers** (retaining path) se trace karo: kaun reference pakde hai?
5. Fix, repeat; ek aur snapshot se confirm.
- **Shallow size vs retained size**: retained = us object ke hatne par free hone wali memory.
- **Heap snapshot me secrets hote hain** (tokens/PII): share mat karo (2.12 security).

**WeakMap/WeakRef/FinalizationRegistry:** `WeakMap` keys par weak reference (object-keyed metadata caches ke liye ideal, auto-evict). `WeakRef`/`FinalizationRegistry` non-deterministic (GC timing implementation-defined): **correctness ke liye kabhi nahi**, sirf cache/debug hints.

**Bounded caches:** koi bhi cache jo user input/IDs se key hota hai uska **size limit + eviction** (LRU/TTL) hona chahiye.

**Library-level knobs (names version-wise verify):** TanStack Query `gcTime` (unused queries ka removal) aur infinite queries ke liye `maxPages` (6.16); RTK Query `keepUnusedDataFor`, `api.util.resetApiState()`; Apollo `cache.gc()`/`evict`; Redux entity adapters me explicit `removeMany`; React Query `queryClient.clear()` logout par.

### 2. Why the Concept Exists

Managed-memory languages me "leak impossible" ka bhram hai: GC unreachable memory free karta hai, par "unintentionally reachable" ko nahi. SPA ek page-load se din bhar chal sakta hai (MPA me har navigation fresh slate tha), aur frameworks/closures/event handlers reachability graph ko complex banate hain. Isliye memory ek **testable, monitorable engineering concern** hai, sirf "GC sambhal lega" nahi.

### 3. Internal Working & Execution Flow

- V8 generational GC (1.9): young generation (scavenge, frequent), old generation (mark-compact, concurrent/incremental marking). **Major GC cost live heap ke saath badhti hai**: leak = slower GCs = main-thread pauses.
- Reachability roots: global object, stack, active timers/listeners, DOM tree. React fiber tree ke andar fibers alive hain jab tak component mounted; unmount par fiber detach hota hai **par agar koi external reference (closure/listener/cache) fiber ya uske state/props/DOM ko pakde to poora subtree retain hota hai**.
- Event listener → closure → component scope → props/state/DOM: ek chhota listener poora component tree retain kar sakta hai ("retaining path").
- DOM nodes ka memory Oilpan/DOM heap me, JS wrapper ke through linked (cross-heap, 1.9): detached node tab free hota hai jab JS wrapper unreachable ho.
- Tab discard/bfcache (2.11): memory pressure par browser page destroy kar sakta hai.

### 4. ASCII Diagrams

```
 Retaining path (leak ka anatomy)
 window ─► globalCache(Map) ─► closure ─► (props, big data) ─► DetachedHTMLDivElement
 unmounted component ka DOM + data abhi bhi reachable ⇒ GC free nahi karega
```
```
 3-snapshot technique
 warm-up ─► GC ─► [A] ─► action ×N ─► GC ─► [B] ─► compare A→B
        constructors jo N ke multiple me badhe ─► Retainers ─► fix ─► repeat
```
```
 Heap graph (healthy vs leak)
 healthy: ▁▃▅▂▁▃▅▂▁▃▅▂   (sawtooth, floor flat)
 leak   : ▁▃▅▃▂▄▆▄▃▅▇▅▄  (floor badhti jaati hai)
```
```
 Logout par kya release hona chahiye
 store reset ▸ query/RTK caches clear ▸ sockets/workers close ▸ timers/observers ▸ Blob URLs revoke ▸ GPU resources dispose
```

### 5. Production-Grade Code Examples

**(a) Bounded LRU cache with TTL + dispose (module-level caches ke liye)**

```ts
// lru.ts
export class LruCache<K, V> {
  #map = new Map<K, { value: V; expires: number }>();           // Map insertion order = LRU order
  constructor(
    private readonly max: number,
    private readonly ttlMs = Infinity,
    private readonly onEvict?: (key: K, value: V) => void,       // dispose: URL.revokeObjectURL, texture.destroy() etc.
  ) {}

  get(key: K): V | undefined {
    const e = this.#map.get(key);
    if (!e) return undefined;
    if (e.expires < Date.now()) { this.#delete(key); return undefined; }
    this.#map.delete(key); this.#map.set(key, e);                // recent: end me
    return e.value;
  }
  set(key: K, value: V) {
    if (this.#map.has(key)) this.#delete(key);
    this.#map.set(key, { value, expires: Date.now() + this.ttlMs });
    while (this.#map.size > this.max) {                          // oldest evict
      const oldest = this.#map.keys().next().value as K;
      this.#delete(oldest);
    }
  }
  #delete(key: K) { const e = this.#map.get(key); this.#map.delete(key); if (e) this.onEvict?.(key, e.value); }
  clear() { for (const k of [...this.#map.keys()]) this.#delete(k); }
  get size() { return this.#map.size; }
}

// const thumbCache = new LruCache<string, string>(200, 10 * 60_000, (_k, url) => URL.revokeObjectURL(url));
```
Object-keyed metadata ke liye `WeakMap` (auto-evict) prefer, LRU tab jab key string/ID ho.

**(b) `useObjectUrl`: Blob URL leak-free**

```ts
import { useEffect, useState } from 'react';

export function useObjectUrl(blob: Blob | null): string | null {
  const [url, setUrl] = useState<string | null>(null);
  useEffect(() => {
    if (!blob) { setUrl(null); return; }
    const u = URL.createObjectURL(blob);
    setUrl(u);
    return () => URL.revokeObjectURL(u);                         // blob/unmount badle: memory release
  }, [blob]);
  return url;
}
```
`setState` in effect (6.8 cascading) yahan acceptable (resource ownership); alternative: `useMemo` + effect-cleanup combination with careful Strict Mode behaviour.

**(c) Leak vs fix: listener + closure + bounded history**

```tsx
import { useEffect } from 'react';
interface BigPayload { id: string; rows: unknown[] }

// ❌ leak: global history unbounded, listener cleanup nahi, bada payload closure me
const history: unknown[] = [];
function BadTicker({ big }: { big: BigPayload }) {
  useEffect(() => {
    const id = setInterval(() => history.push({ at: Date.now(), big }), 1000);   // har tick bada object retain
    window.addEventListener('resize', () => console.log(big.id));                // anonymous listener: remove nahi ho sakta
  }, []);                                                                       // cleanup missing
  return null;
}

// ✅ fix: cleanup + bounded + sirf zaroori field capture
const MAX = 500;
const history2 = new Array<{ at: number; id: string }>();
function GoodTicker({ big }: { big: BigPayload }) {
  const id = big.id;                                                            // poora `big` capture nahi
  useEffect(() => {
    const ac = new AbortController();
    const t = setInterval(() => { history2.push({ at: Date.now(), id }); if (history2.length > MAX) history2.shift(); }, 1000);
    window.addEventListener('resize', () => console.log(id), { signal: ac.signal });
    return () => { clearInterval(t); ac.abort(); };                              // setup ka exact undo (6.8)
  }, [id]);
  return null;
}
```

**(d) Automated leak test (Playwright + CDP, Chromium-only)**

```ts
import { test, expect } from '@playwright/test';

test('orders drawer 30× open/close: JS heap growth bounded', async ({ page, context }) => {
  const cdp = await context.newCDPSession(page);
  await cdp.send('HeapProfiler.enable');
  await page.goto('/orders');

  const heapMB = async () => {
    await cdp.send('HeapProfiler.collectGarbage');               // GC force: noise kam
    const { usedSize } = await cdp.send('Runtime.getHeapUsage');
    return usedSize / 1e6;
  };
  const cycle = async () => {
    await page.getByRole('button', { name: 'Details' }).first().click();
    await page.getByRole('dialog').waitFor();
    await page.keyboard.press('Escape');
    await page.getByRole('dialog').waitFor({ state: 'detached' });
  };

  for (let i = 0; i < 5; i++) await cycle();                      // warm-up: JIT/caches
  const before = await heapMB();
  for (let i = 0; i < 30; i++) await cycle();
  const after = await heapMB();

  expect(after - before, `heap grew ${(after - before).toFixed(1)} MB`).toBeLessThan(5);   // threshold apne app se calibrate karo
});
```
Failure par DevTools me wahi flow manually (3-snapshot) chalao. MemLab jaise dedicated leak-detection tools bhi hain (verify). CI me nightly run (slow/flaky ho sakta hai).

**(e) Dev-only: component instance collect hua ya nahi (FinalizationRegistry)**

```ts
import { useEffect, useRef } from 'react';

const registry = typeof FinalizationRegistry === 'function' && process.env.NODE_ENV !== 'production'
  ? new FinalizationRegistry<string>((name) => console.debug(`[gc] ${name} instance collected`))
  : null;

export function useLeakWatch(name: string) {
  const token = useRef<object>({});
  useEffect(() => {
    registry?.register(token.current, name);                       // token collect hua to log
    return () => { /* unmount ke baad GC force (DevTools trash) karke dekho: log aaya? nahi aaya = retain ho raha hai */ };
  }, [name]);
}
```
Non-deterministic: sirf debugging hint, production logic/test assertion nahi.

**(f) Logout cleanup: ek jagah, poora graph**

```ts
// session-cleanup.ts
export async function logoutCleanup(deps: {
  store: { dispatch: (a: any) => void };
  queryClient: { clear(): void };
  sockets: Iterable<{ close(): void }>;
  workers: Iterable<{ terminate(): void }>;
  blobUrls: Iterable<string>;
}) {
  deps.store.dispatch({ type: 'auth/loggedOut' });                 // root reducer: appReducer(undefined, action) (state reset)
  deps.store.dispatch(api.util.resetApiState());                   // RTK Query cache (version verify)
  deps.queryClient.clear();                                        // TanStack Query cache
  for (const s of deps.sockets) s.close();
  for (const w of deps.workers) w.terminate();
  for (const u of deps.blobUrls) URL.revokeObjectURL(u);
  await caches.keys().then((ks) => Promise.all(ks.filter((k) => k.startsWith('user-')).map((k) => caches.delete(k))));   // SW/Cache Storage user data (2.9)
  // sessionStorage/localStorage user keys, IndexedDB user stores bhi (2.11); phir hard navigation to /login
}
declare const api: { util: { resetApiState(): any } };
```
Root reducer pattern: `(state, action) => action.type === 'auth/loggedOut' ? appReducer(undefined, action) : appReducer(state, action)`.

**(g) RUM: memory sampling (jahan API available)**

```ts
// Chromium non-standard coarse API: trend dekhne ke liye, absolute truth nahi
function sampleHeap() {
  const m = (performance as any).memory;                           // usedJSHeapSize/totalJSHeapSize (coarse, Chromium)
  if (m) metrics.observe('js_heap_mb', m.usedJSHeapSize / 1e6);
  // Cross-origin isolated pages par: performance.measureUserAgentSpecificMemory() (2.1) more complete, async, version-verify karo
}
setInterval(() => { if (document.visibilityState === 'visible') sampleHeap(); }, 60_000);
declare const metrics: { observe(n: string, v: number): void };
```
Alerts: "session age vs heap" scatter; p95 heap growth/hour per release.

**(h) Long-lived dashboards ka pragmatic safety net:** scheduled soft reload (off-hours, state restore from URL/server) + leak budget CI test: leak fix tak "mitigation", fix ka substitute nahi.

### 6. Real Enterprise Production Scenarios

- **NOC/trading screens** din-raat khule: heap floor monitoring, nightly soft reload, ring buffers (6.13).
- **Image/catalog apps**: decoded image memory (hazaron thumbnails): `srcset`, lazy decode, LRU thumbnails, revoke blob URLs.
- **Micro-frontends**: har MFE unmount par cleanup contract; host leak-test per MFE (Ch 9).
- **PDF/map viewers**: canvas/WebGL dispose, page caches bounded.
- **Admin SPAs with route churn**: router-level leak tests (navigate A→B→A ×30).
- **Electron/webview apps**: memory ka overall budget aur crash reports.
- **Post-logout data exposure**: shared kiosk machines: full cleanup graph.

### 7. Common Implementation Mistakes

- Unbounded module-level `Map`/array/`memoize` caches; "seen" sets.
- Anonymous listeners (remove nahi hote); intervals without cleanup; observers not disconnected.
- Closures capturing entire props/payloads in long-lived callbacks.
- DOM nodes ko state/global me store karna (node ki jagah id rakho).
- `createObjectURL` bina revoke; WebGL textures/contexts dispose nahi; Workers terminate nahi.
- Query/Redux caches ka eviction policy nahi; infinite lists ke saare pages memory me.
- Logout par sirf token hata dena, caches/stores nahi.
- Heap snapshot lena bina GC force ke / bina warm-up; ek snapshot se conclusion.
- `WeakRef`/`FinalizationRegistry` par correctness depend karna.
- "Memory leak" aur "bloat" ko mix karna.

### 8. Performance Implications

- Live heap ↑ ⇒ major GC marking time ↑ ⇒ pauses (main-thread jank, 1.9). Concurrent marking help karti hai par zero-cost nahi.
- **Allocation churn** hot paths me minor GC frequency badhata hai: reuse objects/typed arrays/pools (6.13, 6.14).
- DOM node count memory + style/layout cost (6.7/6.15).
- Image decode memory (`w × h × 4`): responsive images, lazy decode, correct dimensions.
- Memory pressure ⇒ tab discard/restart on mobile: INP/LCP on reload + user data loss (autosave, 2.11).
- Leak tests ka CI cost: nightly + critical flows.

### 9. Security Implications

- **Heap snapshots/CDP traces me secrets** (tokens, PII): share/upload mat karo, CI artifacts access-controlled (2.12).
- **Secrets memory me**: JS strings zeroize nahi ho sakte; short-lived tokens, memory me kam rakho, logout par references drop karo (code (f)). Shared/kiosk devices ke liye bfcache/discard behaviour test (2.11).
- **Leak = DoS vector**: attacker-controlled/server-pushed data jo unbounded accumulate ho (6.13 flood) client crash kara sakta hai: bounded buffers + server limits.
- **Cross-user residue**: caches/stores/IndexedDB/Cache Storage me previous user ka data: keys user-scoped + logout wipe.
- `measureUserAgentSpecificMemory` cross-origin isolation maangta hai (2.1) jo third-party embeds tod sakta hai: security/feature trade-off.
- Third-party scripts ke leaks/oversized memory footprints ko budget + isolation (iframe/worker) se control (6.18).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Auto-evict metadata | `WeakMap` | Object keys only, no iteration |
| Bounded string-key cache | LRU/TTL | Tuning size/TTL |
| Pause leak impact | Scheduled soft reload / tab recycling | Mitigation, state restore needed |
| Isolate risky code | iframe/Worker (terminate on done) | Messaging cost |
| Reduce retained data | Pagination/windowing (6.15), server-side aggregation | UX/back-end work |
| Detect | Playwright+CDP tests, MemLab-type tools, RUM heap | CI flakiness, Chromium-only |
| Release resources | Explicit dispose APIs | Discipline |

### 11. Best Practices & When NOT to Use Them

- **Every subscription has an unsubscribe**; effects cleanup = setup ka exact undo (6.8).
- Every cache bounded (size/TTL/gc); library gc/limits configure karo.
- Store ids, not DOM nodes; capture only needed fields in long-lived closures.
- Logout cleanup single function; leak test for critical flows; RUM heap trend.
- Profile with 3-snapshot technique on production-like build.
- **Kab NOT**: `WeakRef` se business logic; premature micro-optimizing allocations jab memory graph flat hai; soft reload ko permanent fix banana.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "In a garbage-collected runtime a leak means something is unintentionally still reachable, and in React apps that is almost always an external reference to something that should have died on unmount: an event listener or interval that wasn't cleaned up, an observer that wasn't disconnected, a module-level cache or array that only grows, a closure holding a big payload, a DOM node stored in state or a global, a Blob URL or GPU texture that was never released, or per-user data left in stores after logout. I separate leaks from bloat, which is too much memory at once, and churn, which is allocation rate causing frequent GC pauses, because the fixes differ. To find a leak I use Chrome's Memory panel: warm up, force GC, take a snapshot, repeat the suspect action a fixed number of times, force GC and snapshot again, and compare, looking for constructors that grew by multiples of that number, especially detached DOM elements, and then follow the retainer path to the owner. I also use allocation sampling for long-running sessions. Prevention is design: every effect cleans up exactly what it set up, caches are bounded with LRU or TTL or use WeakMap, I store ids rather than nodes, library caches have gc settings, and logout runs one cleanup that resets stores, clears query caches, closes sockets, terminates workers and revokes blob URLs. For regressions I run a Playwright test with the CDP heap APIs that opens and closes a flow many times and asserts bounded growth, and I sample heap size in RUM for long-lived dashboards. Heap snapshots contain secrets, so I treat them as sensitive."

**Likely follow-ups**: *Leak vs bloat vs churn? How do you find a leak with DevTools? What are detached DOM nodes? Why can a tiny listener retain a whole component tree? WeakMap vs WeakRef use cases? How do you test for leaks in CI? What must happen on logout?*

### 13. Official Documentation & Further Reading

- Chrome DevTools docs: Memory panel overview, "Fix memory problems", heap snapshots, allocation timeline, detached elements; web.dev memory guides
- V8 blog: "Trash talk: the Orinoco garbage collector"; MDN: Memory management, `WeakMap`, `WeakRef`, `FinalizationRegistry`, `performance.measureUserAgentSpecificMemory()`
- Chapter 1.9 (GC), 2.11 (page lifecycle), 2.12 (trace hygiene), 6.5 (Activity), 6.8 (cleanup), 6.13/6.14 (buffers, GPU), 6.16 (grid caches)

---

<a id="t6-18"></a>
## 6.18 Performance Governance: Budgets, CI Guards, Regression Playbooks

📍 *Chapter 6 · Topic 18 of 18*

### 1. Detailed Conceptual Explanation

Performance **ek baar ka project nahi, system ki property** hai. Bina guardrails ke har sprint me ek naya dependency, tag, context ya unmemoized list chup-chaap regression laata hai ("death by a thousand cuts"). Governance ka matlab: **measure → budget → guard → release safely → own → learn**.

**1. Measure (field = truth, lab = diagnosis)**
- **Field (RUM)**: real users, device/network mix. CWV official assessment **75th percentile** par. Thresholds 2026 me unchanged: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Practice: `web-vitals` attribution build RUM me; LoAF attribution usme integrated hai. (Secondary sources, web.dev par confirm.)
- **CrUX** = scoreboard (28-day rolling, lag), apna RUM = fast feedback loop.
- **Lab** (Lighthouse, WebPageTest, Playwright traces) = reproducible diagnosis aur CI gates. INP field-only hai, isliye Lighthouse CI me lab proxy ke taur par TBT gate karte hain; scripted Playwright interaction timing bhi sirf proxy hai.
- Metrics taxonomy: **CWV** (LCP, INP, CLS) + diagnostics (TTFB, FCP, TBT, long tasks, LoAF) + **app-specific** (journey timings: search→results, add-to-cart; React commit durations from profiling cohort (6.1); render counts in tests; memory growth/hour (6.17); chunk-load error rate (6.6); API p95).

**2. Budgets / SLOs**
- **SLI** (kya naapte hain) + **SLO** (target) + **error budget**: e.g., "≥ 85% of interactions on checkout have INP ≤ 200 ms (mobile, p75)"; "initial JS ≤ X KB brotli"; "0 long tasks > 200 ms in login journey (lab)"; "heap growth < 5 MB per 100 navigations".
- **Segment**: route/journey × device class (low/mid/high) × network × geography × release/variant. Average ka koi matlab nahi.
- Budgets **user outcomes** se derive karo (conversion vs latency), arbitrary numbers se nahi. Heuristic starting points (150–200 KB JS) apne RUM se calibrate karo.

**3. Guards (CI/CD)** + **ratchet** (naye regressions block, purani debt kam hoti jaaye):

| Guard | Kya pakadta hai | Topic |
|---|---|---|
| Bundle size budgets (`size-limit`/analyzer diff) | JS growth, new heavy deps | 6.6 |
| Lighthouse CI (median of N runs: LCP, CLS, TBT, score) | Load/blocking regressions | 2.12, 6.18 |
| Playwright lab test (CPU-throttled): CLS, interaction durations | Layout shifts, slow handlers (proxy) | 2.8 |
| Render-budget tests (commit counts) | Re-render storms | 6.1, 6.2 |
| Memory leak tests (CDP heap) | Leaks | 6.17 |
| Trace summary (long tasks) | Main-thread regressions | 2.12 |
| Dependency review (size/license/security/supply-chain) | Bloat, risk | 6.6, 6.12 |
| A11y tests (axe + keyboard) | Compliance regressions | 6.10, 6.16 |
| Boundary lint (module rules) | Architecture decay | 6.11, 6.12 |

**4. Release safety:** feature flags, **canary/progressive rollout** (1% → 10% → 50% → 100%), **release markers** in RUM, automatic comparison canary vs control on p75 INP/LCP/errors, **auto-rollback** on SLO burn. React Compiler/Activity/virtualization jaise changes isi tarah roll out (6.4).

**5. Regression detection in field:**
- Alerts on **statistically meaningful** change: minimum sample size (n ≥ ~200 per bucket), rolling windows, compare with baseline/control, burn-rate style (fast + slow windows) to avoid noise.
- Dimensions se triage: kaunsi release/route/device/geography/third-party.

**6. Regression playbook (runbook):**
1. **Detect** (alert/RUM dashboard) → severity decide.
2. **Scope**: route, device class, release, geography, flag variant.
3. **Bisect**: release markers, flags, dependency diff, tag-manager changes.
4. **Reproduce** in lab: production/profiling build, CPU throttle 4×, same data volume (2.12).
5. **Trace → map to cause** (cookbook below).
6. **Mitigate**: flag off / rollback (time-to-mitigate pehle, root cause baad me).
7. **Fix + add a guard** (test/budget) so it can't silently return.
8. **Verify in field** (p75 recovered).
9. **Blameless postmortem**: kya guard missing tha?

**Trace/symptom → fix cookbook (is handbook ke topics):**

| Symptom | Likely cause | Go to |
|---|---|---|
| Input delay/long task in handler | Heavy sync work, no yield | 2.8, 6.5, 6.8 |
| Many commits per interaction | State placement, context, store selectors | 6.2, 6.3 |
| Slow list/table | Large DOM, unstable keys, no virtualization | 6.7, 6.15, 6.16 |
| Big JS / slow load | Bundle growth, no splitting, third-party | 6.6, 2.3 |
| Layout shifts | Unreserved space, late fonts/banners | 2.5 |
| Jank with live data | Per-message renders | 6.13 |
| Memory growth/crashes | Leaks, unbounded caches | 6.17 |
| Slow first byte | Server/edge, redirects, cache | 2.2, 2.9 |
| Slow after deploy only | Chunk errors/skew, cache policy | 2.9, 6.6 |

**7. Third-party governance:** marketing tags/chat/analytics = biggest uncontrolled regression source. Inventory + **owner + budget per tag**, load strategy (`async`/defer/facade/idle), consent gating, LoAF attribution se per-script cost, **GTM/tag changes bhi CI/preview me performance-test** (tag manager changes code deploy bypass karte hain), vendor SLAs, removal policy ("unused tag sunset").

**8. Organization/process (staff-level kaam):**
- **Ownership**: har journey/page ka owner; perf champions/guild; platform team tooling ka owner.
- **Definition of done** me perf (PR template checklist), design reviews me budgets (animations, images, data volume).
- **Exception process**: time-boxed budget exceptions with ticket + owner + expiry.
- Dashboards visible (team/leadership), weekly review, quarterly goals; **business translation** (latency → conversion/revenue) taaki investment justified ho.
- **Goodhart's law**: Lighthouse score gaming (hero lazy-load, hidden content): decisions user outcomes par, score par nahi.
- Education: onboarding docs, "how to read a trace", internal talks, postmortem library.

### 2. Why the Concept Exists

Performance work decay hoti hai: team change, deadlines, dependencies aur marketing tags regressions laate hain jabki kisi ek PR me problem dikhti nahi. Google ke CWV ko ranking/UX signal banane se "performance as SLO" mainstream hua. Enterprise clients (contractual SLAs) aur incidents ne "performance regression ek production incident hai" mindset diya, jisme runbooks, canaries aur postmortems chalte hain.

### 3. Internal Working & Execution Flow

1. **Build**: release id (git SHA) inject → RUM events me `release` tag.
2. **PR CI**: size-limit + lint + unit/render-budget tests + Lighthouse CI + Playwright lab tests; fail/warn per ratchet.
3. **Deploy**: canary (flag/percentage) → RUM compare (canary vs control) → promote/rollback.
4. **RUM pipeline**: `web-vitals` attribution → beacon → collector → warehouse → p75 per (release, route, device, variant) → dashboards + burn-rate alerts.
5. **Incident**: alert → runbook → mitigation → fix + guard → postmortem → budget/guard updates.
6. **Governance loop**: quarterly budget review (kya tighten/loosen) based on user data.

### 4. ASCII Diagrams

```
 Governance loop
 measure (RUM+CrUX) ─► budgets/SLOs ─► CI guards ─► canary rollout ─► alert on burn
        ▲                                                             │
        └─────────── postmortem: add guard/budget ◄── fix ◄── triage ◄┘
```
```
 Ratchet
 baseline: bundle=420KB                    budget(today)=420KB (CI: > fail)
 team trims to 395KB  ──► budget auto-lowers to 395KB   (kabhi wapas nahi badhta bina exception)
```
```
 Canary compare
 control (95%)  p75 INP 180ms ┐
 canary  (5%)   p75 INP 260ms ┘ ⇒ significant (n≥200, 2 windows) ⇒ auto-rollback + page owner
```

### 5. Production-Grade Code Examples

**(a) RUM: web-vitals attribution + release tag + sampling + PII-safe**

```ts
// rum.ts
import { onCLS, onINP, onLCP, onTTFB, type Metric } from 'web-vitals/attribution';   // v5+: FID nahi; property names version-wise verify

const RELEASE = import.meta.env.VITE_RELEASE_SHA;                  // build-time inject
const SAMPLE = Math.random() < Number(import.meta.env.VITE_RUM_SAMPLE ?? 0.2);
const queue: unknown[] = [];

const deviceClass = (): 'low' | 'mid' | 'high' => {
  const mem = (navigator as any).deviceMemory ?? 4, cpu = navigator.hardwareConcurrency ?? 4;   // coarse, Chromium-only memory
  return mem <= 2 || cpu <= 2 ? 'low' : mem <= 4 || cpu <= 4 ? 'mid' : 'high';
};
const cleanPath = () => location.pathname.replace(/\/[0-9a-f-]{8,}|\/\d+/gi, '/:id');   // route pattern: IDs/PII nahi, query nahi

function send(m: Metric) {
  const a: any = (m as any).attribution ?? {};
  queue.push({
    name: m.name, value: Math.round(m.name === 'CLS' ? m.value * 1000 : m.value) , rating: m.rating, id: m.id,
    route: cleanPath(), release: RELEASE, device: deviceClass(), nav: m.navigationType,
    // slow interaction ka "kyun" (INP): sirf selector/phase, user text nahi
    target: a.interactionTarget ?? a.element ?? undefined,
    phases: a.inputDelay != null ? { id: a.inputDelay, proc: a.processingDuration, pres: a.presentationDelay } : undefined,
    loaf: a.longAnimationFrameEntries?.slice(0, 3).map((e: any) => ({ d: Math.round(e.duration), s: e.scripts?.map((x: any) => ({ u: x.sourceURL?.split('?')[0], f: x.sourceFunctionName, d: Math.round(x.duration) })) })),
  });
}
const flush = () => { if (queue.length) navigator.sendBeacon('/rum', JSON.stringify(queue.splice(0))); };

if (SAMPLE) {
  onLCP(send); onINP(send); onCLS(send); onTTFB(send);
  addEventListener('visibilitychange', () => document.visibilityState === 'hidden' && flush());
  addEventListener('pagehide', flush);                              // bfcache-safe (2.11)
}
```
CLS value scaling (×1000) apne warehouse schema ke hisaab se; consent regime (GDPR) ke andar hi RUM chalao; `Reporting`/CSP me beacon endpoint allow.

**(b) SLO query: p75 by release/route/device (minimum sample size)**

```sql
-- Postgres/Timescale-style; ClickHouse/BigQuery me quantile functions alag
SELECT release, route, device,
       COUNT(*)                                             AS n,
       percentile_cont(0.75) WITHIN GROUP (ORDER BY value)  AS p75_inp_ms
FROM rum_events
WHERE name = 'INP' AND ts > now() - interval '7 days'
GROUP BY release, route, device
HAVING COUNT(*) >= 200                                       -- noise filter
ORDER BY p75_inp_ms DESC;
```
Canary vs control: `variant` column ke saath same query, aur burn-rate alerts (fast window 1h + slow window 6h dono breach par page).

**(c) Lighthouse CI config (median of runs)**

```js
// lighthouserc.cjs
module.exports = {
  ci: {
    collect: {
      startServerCommand: 'pnpm start',
      url: ['http://localhost:3000/', 'http://localhost:3000/orders'],
      numberOfRuns: 5,                                        // variance: median lo
    },
    assert: {
      assertions: {
        'largest-contentful-paint': ['error', { maxNumericValue: 2500, aggregationMethod: 'median' }],
        'cumulative-layout-shift':  ['error', { maxNumericValue: 0.1,  aggregationMethod: 'median' }],
        'total-blocking-time':      ['error', { maxNumericValue: 300,  aggregationMethod: 'median' }],   // INP ka lab proxy
        'categories:performance':   ['warn',  { minScore: 0.9 }],
      },
    },
    upload: { target: 'filesystem', outputDir: '.lighthouseci' },   // 'temporary-public-storage' public URL deta hai: internal pages ke liye private server/artifacts
  },
};
```
Thresholds team ke baseline se ratchet karo; Lighthouse lab numbers CI hardware par noisy hote hain.

**(d) Playwright lab guard: CLS + slow interaction (CPU-throttled, Chromium)**

```ts
import { test, expect } from '@playwright/test';

test('orders: CLS ≤ 0.1 aur filter interaction ≤ 200ms (4× CPU throttle, lab proxy)', async ({ page, context }) => {
  const cdp = await context.newCDPSession(page);
  await cdp.send('Emulation.setCPUThrottlingRate', { rate: 4 });

  await page.addInitScript(() => {
    const w = window as any;
    w.__cls = 0; w.__ev = [] as number[];
    new PerformanceObserver((l) => { for (const e of l.getEntries() as any[]) if (!e.hadRecentInput) w.__cls += e.value; })
      .observe({ type: 'layout-shift', buffered: true });
    new PerformanceObserver((l) => { for (const e of l.getEntries()) w.__ev.push(e.duration); })
      .observe({ type: 'event', durationThreshold: 16, buffered: true } as any);
  });

  await page.goto('/orders');
  await page.getByRole('searchbox').fill('acme');                // interaction
  await page.waitForLoadState('networkidle');

  const { cls, worst } = await page.evaluate(() => ({ cls: (window as any).__cls as number, worst: Math.max(0, ...((window as any).__ev as number[])) }));
  expect(cls).toBeLessThanOrEqual(0.1);
  expect(worst).toBeLessThanOrEqual(200);                        // field INP nahi, regression tripwire
});
```

**(e) CI workflow: guards ek jagah (least privilege)**

```yaml
name: perf-guards
on: { pull_request: {} }
permissions: { contents: read }
jobs:
  guards:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - run: pnpm size                         # size-limit: bundle budgets (6.6)
      - run: pnpm test --run                   # render-budget, a11y tests (6.1, 6.10)
      - run: pnpm exec lhci autorun            # Lighthouse CI
      - run: pnpm exec playwright install --with-deps chromium && pnpm exec playwright test perf/
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: perf-reports, path: .lighthouseci/, retention-days: 7 }
```
Actions SHA-pin karo (supply chain, 6.12); fork PRs par secrets nahi.

**(f) PR template + CODEOWNERS for perf-critical config**

```md
<!-- .github/pull_request_template.md -->
## Performance checklist
- [ ] New dependency? Size/license/security reviewed (bundle diff attached)
- [ ] New route/feature: lazy-loaded? Above-the-fold eager?
- [ ] Lists > 200 rows: virtualized/paginated?
- [ ] Interaction handlers: feedback first, heavy work yielded/deferred?
- [ ] Images/media: dimensions reserved, responsive sizes?
- [ ] Added/updated perf tests or budgets (or reason why not)?
- [ ] Budget exception? (ticket + owner + expiry date)
```
```
# .github/CODEOWNERS
/lighthouserc.cjs        @acme/platform-team
/size-limit.json         @acme/platform-team
/perf/                   @acme/platform-team @acme/perf-champions
```

**(g) Regression runbook (copy-paste, wiki me rakho)**

```
SEV decision: p75 INP/LCP > budget for ≥30 min on ≥1 top journey, n ≥ 200  → page owner
1. SCOPE   route? device class? release? geography? variant? (dashboard filters)
2. BISECT  release markers │ feature flags │ dependency diff │ tag-manager changes │ infra/CDN changes
3. MITIGATE flag off / rollback / disable tag (time-to-mitigate first)
4. REPRODUCE prod/profiling build, CPU 4×, same data, clean profile (2.12)
5. TRACE   slow phase? (input delay/processing/presentation) LoAF scripts? commits? layout? network?
6. FIX     + add guard (test/budget) in same PR
7. VERIFY  field p75 recovered over ≥24h; canary clean
8. LEARN   blameless postmortem: which guard was missing? update this runbook
```

### 6. Real Enterprise Production Scenarios

- **Multi-team portal (50+ devs)**: per-journey SLOs, perf guild, platform-owned CI guards, quarterly budget review.
- **Tag-manager incident**: marketing adds a script → INP regression with no code deploy. LoAF attribution se pakda, tag preview-CI + owner policy.
- **Client contractual SLA**: perf SLOs in contract; dashboards shared with client; error-budget reports.
- **React Compiler/Activity/virtualization rollouts**: flag-based canary + RUM compare (6.4, 6.5, 6.15).
- **Black-Friday/peak readiness**: load + perf tests, freeze windows, rollback drills.
- **Post-migration regressions** (bundler/framework upgrade, e.g., Vite 8 move): bundle diff + lab traces before/after, canary.
- **Low-end device cohort** (India/APAC): segment dashboards by device class; budgets per cohort.

### 7. Common Implementation Mistakes

- Sirf Lighthouse score/lab numbers par goals; field data ignore.
- Average/median (mean) metrics; no segmentation by device/route.
- Budgets without owners/enforcement; "temporary" exceptions without expiry.
- CI Lighthouse single run (noisy) ya hard thresholds bina baseline/ratchet.
- Alerts without minimum sample size → alert fatigue.
- No release markers: regression ka source nahi pata.
- Tag-manager/third-party changes outside review pipeline.
- Perf work "hero project" (ek baar) phir regression; no guards after fix.
- Gaming metrics (lazy-load hero, hide content) → user outcome worse.
- RUM me PII (URLs with IDs/emails, interaction text).
- Public Lighthouse report upload of internal pages.

### 8. Performance Implications (of governance itself)

- CI guard time budget: parallelize, cache (6.12), run heavy lab tests on affected routes/nightly.
- RUM overhead: sampling, `sendBeacon`, small payloads, no blocking scripts; `web-vitals` attribution build cost chhota par non-zero.
- Profiling builds in canary cohort only (6.1).
- Dashboards/warehouse cost: aggregation windows, retention.

### 9. Security Implications

- **RUM privacy/compliance**: PII/URL query/selectors me user data redact, consent (GDPR), data retention, vendor DPAs.
- **CI/CD supply chain**: SHA-pinned actions, least-privilege tokens, no secrets in fork PRs, artifact access control (traces/heap snapshots/HAR me tokens, 2.12, 6.17).
- **Lighthouse/Playwright artifacts** internal URLs/content leak: private storage, short retention.
- **Canary/feature-flag systems** privileged: flag changes audited/RBAC; kill switches tested.
- **Third-party tag governance** = security + performance: CSP, SRI, sandboxed iframes, allow-listed hosts (2.3, 11.5).
- Perf budgets security regressions bhi pakad sakte hain (unexpected new third-party domains/bundle growth = supply-chain signal).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Field metrics | Own RUM (web-vitals→warehouse) vs SaaS (Sentry/Datadog/SpeedCurve/etc.) | Control/privacy vs setup cost |
| Ranking-style truth | CrUX / Search Console | Lag, origin/URL sample limits |
| CI lab gates | Lighthouse CI vs Playwright traces vs WebPageTest | Noise vs fidelity vs cost |
| Release safety | Canary + auto-rollback vs manual QA | Infra/flag maturity |
| Enforcement | Hard fail vs warn + ratchet | Dev friction vs drift |
| Org model | Central perf team vs guild/champions vs embedded | Bottleneck vs consistency |

### 11. Best Practices & When NOT to Use Them

- Field-first SLOs; segment; p75 (CWV) + tails (p95) internal.
- Guards + ratchet; exceptions time-boxed; owners everywhere.
- Canary + release markers + auto-rollback; runbook + postmortems with "new guard" action item.
- Third-party inventory/budgets; tag changes tested.
- Business-linked metrics; avoid vanity scores.
- **Kab NOT**: heavy governance for tiny internal tools; hard-fail on noisy lab metrics without baseline; always-on heavy profiling in prod; chasing Lighthouse 100 at the cost of product.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I treat performance as an operating discipline rather than a project: measure, budget, guard, release safely, own, and learn. I measure in the field with the web-vitals attribution build and real-user monitoring tagged by release, route and device class, because the Core Web Vitals are assessed at the 75th percentile of real users, with thresholds of 2.5 seconds for LCP, 200 milliseconds for INP and 0.1 for CLS, and I use CrUX as the scoreboard and Lighthouse and traces as diagnostic tools. On top of that I define SLOs per user journey, for example the share of checkout interactions under 200 milliseconds on mobile, with error budgets. In CI I enforce guards with a ratchet so debt only shrinks: bundle-size budgets, Lighthouse CI using the median of several runs and gating total blocking time as the lab proxy because INP is field-only, throttled Playwright tests for layout shift and interaction duration, render-count tests, leak tests and dependency review. Releases go out behind flags with canaries, and RUM compares canary to control with minimum sample sizes and burn-rate alerts, with automatic rollback. When something regresses, the runbook is: scope by release, route and device, bisect using release markers and flags, mitigate first, reproduce in a throttled production build, trace to a cause, fix with a new guard in the same pull request, verify in the field, and write a blameless postmortem. I also govern third-party tags, which are the biggest source of uncontrolled regressions, with owners and budgets, and I make it organizational with owners per journey, a champions group, performance in the definition of done, time-boxed exceptions, and translating latency into business impact, while avoiding score gaming."

**Likely follow-ups**: *How do you set a performance budget? Lab vs field, and why is INP field-only? How do you prevent regressions from reaching production? How do you detect a regression in the field without alert noise? What's your runbook for an INP regression? How do you govern third-party scripts? How do you get an org to care?*

### 13. Official Documentation & Further Reading

- web.dev: Core Web Vitals, "Set performance budgets", INP/LCP/CLS guides, Long Animation Frames; GitHub: `GoogleChrome/web-vitals`; CrUX docs; Lighthouse CI docs (`assert`, `aggregationMethod`)
- Google SRE Book/Workbook: SLOs, error budgets, burn-rate alerting; Playwright docs (CDP sessions, tracing); `size-limit` docs
- Chapter 2.8/2.12 (INP, traces), 6.1 (profiling), 6.4–6.6 (rollouts, bundles), 6.12 (CI at scale), 6.17 (memory guards), Chapter 12 (performance & CWV in depth), Chapter 13 (releases/rollback)

---

<a id="recap"></a>
# Chapter 6: Recap, Mental Models & Cross-References

**18 mental models jo aage ke chapters me kaam aayenge:**

1. **Update cost = render + commit + browser rendering + effects** (6.1). Re-render ≠ DOM update, aur render count metric nahi, signal hai.
2. **Scope kam karo, phir memoize** (6.2): state colocate, composition, context split, input urgent + transition.
3. **Granular subscriptions via stores** (6.3): uSES contract, stable selectors, IDs-list + per-row entity. Store updates sync hain.
4. **Memoization = reference equality** (6.4): `memo`/`useMemo` hint hain; Compiler build-time auto-memoization, Rules of React ke bharose; existing memo tab tak rakho jab tak A/B na ho.
5. **Concurrent features responsiveness badhate hain, CPU nahi** (6.5): transition/deferred (memoized child), Suspense granularity, `<Activity>` (hidden ≠ unmounted).
6. **JS sabse mehenga byte hai** (6.6): ship less / later / smaller, preload on intent, chunk-error recovery, role-chunks authorization nahi.
7. **Keys correctness contract hain** (6.7): stable ids, no inner components, `key` se reset, DOM size ladder.
8. **Effects = external sync** (6.8): deps + cleanup + idempotent, races (abort), `useEffectEvent` sirf events ke liye.
9. **Per-frame React state kabhi nahi** (6.9): CSS/WAAPI/transform+opacity, ViewTransition, scroll-driven CSS, gestures via refs.
10. **Composition over configuration** (6.10): compound components, headless a11y, stable hook APIs.
11. **Bounded contexts + ACL + one-way deps** (6.11): public API only, domain logic pure, rules as code.
12. **Monorepo = boundaries + caching + ownership** (6.12): tags/exports, affected-only CI, CODEOWNERS, remote-cache trust.
13. **Data rate ≠ render rate** (6.13): conflate, batch, Worker, backpressure, bounded memory, WebSocket fallback.
14. **Render model cost ke hisaab se chuno** (6.14): DOM/SVG/Canvas/GPU, decimate first, hybrid layers, a11y alternative.
15. **Virtualize after reducing data** (6.15): window math, stable keys, state in data, aria indexes, real-browser tests.
16. **Row model pehle, library baad me** (6.16): keyset, whitelisted contracts, versioned edits, ARIA grid sirf interactive ke liye.
17. **Leak = unintended reachability** (6.17): 3-snapshot technique, bounded caches, one logout cleanup, CDP leak tests.
18. **Performance = operating discipline** (6.18): field SLOs, ratcheted guards, canaries, runbooks, third-party owners.

**Forward references (inhe wahan deep karunga, yahan repeat nahi):**

| Concept (Ch 6) | Deep dive |
|---|---|
| Hydration cost, streaming SSR, RSC client-JS reduction, `server-only` | Ch 7 |
| Data fetching, caching, query libraries, optimistic/offline patterns, signals-style reactivity | Ch 10 (incl. 10.5) |
| Micro-frontends, Module Federation shared deps, MFE cleanup contracts | Ch 9 |
| CSP, Trusted Types, XSS/CSRF/CSWSH, supply chain, clickjacking | Ch 11 (11.2, 11.5, 11.6) |
| CWV measurement depth, RUM architecture, budgets | Ch 12 |
| Chunk-load recovery, version skew, rollout/rollback, error monitoring | Ch 13 (13.4, 13.8) |
| Workers, Streams, SharedArrayBuffer pipelines | Ch 3 (3.4, 3.9) |
| Interview question banks for React performance/architecture | Ch 17 (17.9) |

**Chapter 2 me updates (is chapter ke verification se):** (1) 2.7 ka "scroll-driven animations support: verify" ab resolved: Baseline Newly available (Firefox 159, 27 Oct 2026; Chrome/Edge 115, Safari 26), fallbacks purane versions ke liye rakho. (2) 2.2/2.11 ke real-time context me WebTransport ab Baseline Newly available (March 2026, Safari 26.4) par UDP-blocked networks par WebSocket fallback abhi bhi zaroori.

**Note on "no practice yet":** Chapters 1–2 ki tarah is chapter me bhi koi quiz/exercise nahi diya. Interview question banks Chapter 17 (17.9) me consolidated aayenge.

---

<a id="verification"></a>
# Verification notes (Chapter 6, consolidated, December 2026)

Version-sensitive claims ko in sources se check kiya gaya tha. Interview me exact version numbers quote karne se pehle re-verify karo.

**Checked against sources:**
- **6.1–6.3**: React 19.3/19.3.1 release, React Compiler 1.0 (Oct 2025), React 19.2 Performance Tracks/`<Activity>`/`useEffectEvent`, `<Profiler>` docs (production disabled, `react-dom/profiling`), `useSyncExternalStore` docs (immutable snapshot, transition restart-as-blocking, don't suspend on store values), React-Redux 9 + Reselect 5 (`weakMapMemoize`).
- **6.4–6.6**: React Compiler docs (existing memoization guidance, directives, incremental adoption), `<Activity>` docs, Vite 8 (Mar 12, 2026; Rolldown/Oxc; migration notes), React 19.3 changelog items.
- **6.7–6.9**: `useEffectEvent` caveats + linter; stable `<ViewTransition>` (19.3); same-document View Transitions support; scroll-driven animations Baseline (Oct 27, 2026).
- **6.10–6.12**: Base UI 1.0 (Dec 2025) and v1.1 `mergeProps`/`useRender`; FSD v2.1 ("Pages First", `@x`, `processes` deprecated, Steiger); Nx module boundaries/tags/Conformance; monorepo tooling guidance (catalogs, filter syntax).
- **6.13–6.15**: WebTransport Baseline (Mar 2026) + caveats; WebGPU cross-browser support (Nov 2025) + platform gaps; react-window v2 API; TanStack Virtual.
- **6.16–6.18**: AG Grid Community/Enterprise + SSRM + Infinite Row Model; TanStack Table V9 (Aug 2026); Chrome DevTools Memory panel (4 profile types, detached nodes); Core Web Vitals thresholds unchanged in 2026, INP replaced FID (Mar 2024), `web-vitals` v5 (no FID), LoAF in attribution build, TBT as Lighthouse CI lab proxy (**secondary sources**).

**From background knowledge (flagged "verify" in the text):**
- 6.1: Next.js production-profiling flag; `useSelector.withTypes`. 6.2: RHF `watch()`/compiler compatibility, Zod/resolver versions. 6.3: Zustand v5 `useShallow` behaviour.
- 6.4: compiled-output shape, DevTools badge, compiler/library incompatibilities, Next.js compiler flag naming, `reactCompilerPreset` API, `useMemo` ~1 ms rule. 6.5: async-transition "wrap after await", scheduler slice details. 6.6: Rolldown `codeSplitting.groups` exact names, `size-limit` options, `vite:preloadError`, CSP/`strict-dynamic`.
- 6.7: Lighthouse DOM thresholds, `lastPlacedIndex` move cost. 6.8: `AbortSignal.any` support, ref-callback cleanup with inline refs. 6.9: `@starting-style`/`allow-discrete`, View Transition interactivity caveats, Motion exports.
- 6.10: `forwardRef` deprecation direction; 6.11: dependency-cruiser `$1` syntax, `server-only`; 6.12: Turborepo `tasks` keys, remote-cache signing, pnpm script-blocking, Windows/Docker advice.
- 6.13: uSES batching by version, `WebSocketStream`, CSWSH mitigations. 6.14: `OffscreenCanvas` matrix, library capabilities. 6.15: browser max element height, `rangeExtractor`, react-window prop names beyond README, TanStack Virtual + compiler.
- 6.16: MUI X tier details, `maxPages`/AG Grid option names, grid a11y library comparisons. 6.17: `performance.memory`/`measureUserAgentSpecificMemory` details, TanStack Query/RTK Query/Apollo knob names, MemLab. 6.18: `web-vitals` attribution property names, Lighthouse CI option details, GitHub Actions versions.

**Corrections applied while combining:** 6.1 code (a) me Vite 8 ke liye `build.minify` fix (`'esbuild'` → default). Chapter 2 ke 2.7 "verify" note ka resolution upar "Chapter 2 me updates" me hai.

---

**End of Chapter 6 (6.1 – 6.18).**
