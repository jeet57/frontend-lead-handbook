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

