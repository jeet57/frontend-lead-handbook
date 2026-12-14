---
title: "5. React Internals: Elements, Fiber, Render/Commit, Reconciliation, Hooks, Effects, Scheduler, Suspense, React 19 & Compiler"
---

# CHAPTER 5: React Internals: Elements, Fiber, Render/Commit, Reconciliation, Hooks, Effects, Scheduler, Suspense, React 19 & Compiler

> **Language rule:** explanations in Hinglish (technical terms in English). **Point 12 ("Senior / Lead / Staff-Level Interview Explanation") of every topic is pure English** so it can be spoken directly in interviews.
>
> **Per-topic structure (13 points):** 1 Conceptual Explanation · 2 Why It Exists · 3 Internal Working · 4 ASCII Diagrams · 5 Production-Grade Code · 6 Enterprise Scenarios · 7 Common Mistakes · 8 Performance · 9 Security · 10 Alternatives & Trade-Offs · 11 Best Practices & When NOT to Use · 12 Interview Explanation · 13 Official Docs & Further Reading

### Terminology locks (Chapter 1 and Chapter 2 locks still apply, with these additions)

- **element** = plain immutable object made by JSX / `jsx()` (a description). **component** = function/class/`memo`/`forwardRef`/`lazy` type that returns elements. **fiber** = React's internal mutable work-node. **host instance** = real DOM node. These four are never interchangeable.
- **render phase / commit phase** = *React's* phases. Browser work is always called "**update the rendering**" / style / layout / paint (→ 2.6, 2.7). "Render" alone means React called a component function. "Commit" alone = React commit. The compositor's commit is always "**compositor commit**" (2.7).
- **React context** is always written "React context". **Context** (capital C) stays V8 closure-variable storage (Ch 1 lock).
- **scheduler** = the `scheduler` package (React's). **main-thread scheduler** = Blink's (→ 2.6). They are different things.
- **lane** = a React priority bit. "**tier**" is reserved for V8 execution modes (Ch 1 lock), never for React priorities.
- **effect** (lowercase) = the `useEffect` family. **side effect** = the general concept. **Effect Event** = a function made by `useEffectEvent`.
- **blocking lane** = a lane that is not time-sliced (Sync/InputContinuous/Default). **transition lane** = time-sliced, interruptible.
- **store** = state container outside React with `subscribe` + `getSnapshot`. Where "snapshot" is ambiguous: "**store snapshot**" vs "**render snapshot**" (closure values of one render, 5.5).
- **Action** = an async function running inside a transition (React 19). **compiled output** = what React Compiler generates.
- **Realm**, **Isolate**, **hidden class**, **task**, **microtask**, **stack frame**, **frame** (rendered visual frame): Chapter 1/2 locks.

### Version baseline (December 2026, verify before quoting in interviews)

React 19.2 (Oct 2025) added Activity, React Performance Tracks and `useEffectEvent`. React Compiler has a stable 1.0 release (Oct 2025). The React Foundation launched under the Linux Foundation (Feb 2026). A secondary source says 19.2.7 (June 1, 2026) is the latest patch and no 19.3/20 had been announced; this is a secondary article, so check react.dev's versions page. In this chapter "React 19.x" means 19.2-era behaviour.

### Chapter 5 contents

| # | Topic |
|---|---|
| 5.1 | React Mental Model: Elements, Components, JSX Transform, Purity |
| 5.2 | Fiber Architecture: Fiber Node, Work Loop, Double Buffering, Lanes (intro) |
| 5.3 | Render Phase vs Commit Phase: Bailouts, Effect Ordering, StrictMode Checks |
| 5.4 | Reconciliation: Diffing Heuristics, Keys, List Algorithm, State Preservation |
| 5.5 | Hooks Internals: Dispatcher, Hook Linked List, `useState`/`useReducer` Queues, Stale Closures |
| 5.6 | State Updates, Batching, Event System, `flushSync` |
| 5.7 | Effects Deep Dive: `useEffect`/`useLayoutEffect`/`useInsertionEffect`/`useEffectEvent`, Sync with External Systems |
| 5.8 | Scheduler, Lanes & Concurrent Rendering: Time Slicing, Transitions, `useDeferredValue` |
| 5.9 | Suspense, Error Boundaries, `use`, `Activity` |
| 5.10 | React Context Propagation, `useSyncExternalStore`, Tearing |
| 5.11 | React 19: Actions, Forms, `useOptimistic`, `ref` as Prop, Resource Hints |
| 5.12 | React Compiler, Rules of React, Profiling React (DevTools, Performance Tracks) |

Hydration and the RSC/Flight deep dive live in 7.x; memoization *patterns* and virtualization in Ch 6. This chapter covers the mechanism only.

---

## 5.1 React's Mental Model: Elements, Components, the JSX Transform, and Purity

### 1. Detailed Conceptual Explanation

React ka core idea: **UI = f(props, state)**. Tum *description* likhte ho ("screen aisi dikhni chahiye"), aur React host (DOM) ko usse match karwata hai.

**Chaar cheezen jo log mix karte hain** (interview ka sabse common confusion):

| Cheez | Kya hai | Lifetime | Mutable? |
|---|---|---|---|
| **Element** | Plain object: `{ $$typeof, type, key, props, ... }` | Ek render ke liye, phir discard | Immutable (dev me frozen) |
| **Component** | Function/class (ya `memo`/`forwardRef`/`lazy` wrapper) jo elements return karta hai | Module lifetime | n/a |
| **Fiber** | React ka internal node, har component *position* ke liye (5.2) | Mount se unmount tak | Haan, React mutate karta hai |
| **Host instance** | Real DOM node | Mount se unmount tak | Haan |

Function component ka koi "instance" nahi hota. Uski state fiber ke andar rehti hai (5.5). Isliye "component instance" ya "virtual DOM node" bolne se pehle soch lo ki kaunsi layer ki baat ho rahi hai.

**JSX sirf syntax sugar hai.** Compile-time transform `<Card title="x" />` ko `jsx(Card, { title: 'x' })` call me badal deta hai:
- **Automatic runtime** (modern): `react/jsx-runtime` (production) ya `react/jsx-dev-runtime` (dev). `jsx` single child ya dynamic children ke liye, `jsxs` static multiple children ke liye. `key` **teesra argument** hota hai.
- **Classic runtime**: `React.createElement`, jisme `React` scope me hona zaroori tha. React 19 ko new transform chahiye, purana pragma ab nahi chalta (upgrade guide verify karo).

**Element ki shape (React 19, simplified)**:
`$$typeof` (Symbol, React 19 me `Symbol.for('react.transitional.element')`), `type` (string → host, function/class → component, ya special symbol/object), `key`, `props` (**`children` props ke andar**, aur React 19 me `ref` bhi function components ke liye `props.ref`), plus dev-only fields (`_owner`, `_store`, debug info). Dev me element aur `props` frozen hote hain. Prod me freeze nahi.

**Elements banana ≠ render karna.** `<Expensive />` likhne se sirf ek chhota object allocate hota hai. `Expensive` function tabhi chalta hai jab React ka work loop us position ke fiber tak pahunchta hai (5.2/5.3). Is gap se do bade patterns nikalte hain (code (c)): bailout aur "children lift-up".

**Purity (Rules of React ka pehla rule)**: component function **render ke dauran pure** ho. Same props/state/context → same JSX. Render me pehle se maujood objects ko mutate nahi karte, aur network/DOM/subscription jaisa side effect nahi karte. Render ke dauran *naye bane local variables* mutate karna theek hai (local mutation). Isiliye React ko free hand milta hai ki component ko kai baar call kare, beech me rok de, ya result discard kar de (5.2, 5.8).

**Element type table**: string (`'div'`) = host component. Function/class = user component. Symbols = built-ins (Fragment, Suspense, StrictMode, Profiler, Activity). Objects with `$$typeof` = `memo`, `forwardRef`, `lazy`, React context. React 19 me React context khud renderable hai: `<ThemeContext value={...}>` (purana `.Provider` abhi bhi chalta hai).

### 2. Why the Concept Exists

- **Pre-React (jQuery/Backbone era)**: DOM aur data ko haath se sync karna padta tha. Har event par "kya badla, DOM me kya update karun" sochna padta tha, jisse state-DOM drift bugs aate the.
- **React (~2013)**: idea ye tha ki UI ko har state par "dobara describe" karo aur library diff nikale. Elements plain objects isliye hain taaki cheap hon, serializable-ish hon (tests, RSC, 7.x) aur alag renderers (DOM, React Native, canvas/3D, terminal) ek hi reconciler reuse kar saken.
- **`$$typeof` Symbol (2015)**: JSON se aaya hua attacker-controlled object element ban kar XSS na kare. Symbols JSON me serialize nahi hote (code (b) me verify karo).
- **Hooks (16.8, 2019)** ne function components me state/effects laye. **New JSX transform (17, 2020)** ne `import React` ki zarurat khatam ki aur runtime path ko streamline kiya.
- **React 19 `ref` as prop** ne `forwardRef` ka wrapper-ritual hataya.

### 3. Internal Working & Execution Flow

1. **Build time**: Babel/SWC/esbuild/TS JSX ko `jsx()` calls me badalte hain (automatic runtime import khud inject hota hai).
2. **Render time**: parent component chalta hai → `jsx(type, props, key)` → `ReactElement(...)` object banta hai. `key` config se alag nikaal li jaati hai, `children` `props.children` me jaata hai.
3. **Elements ka tree** parent ke return value ke roop me React ko milta hai. Wo us fiber ke `reconcileChildren` (5.4) me jaata hai, jo purane child fibers se compare karke naye/updated fibers banata hai.
4. **Element discard**: reconcile ke baad element object ki zarurat nahi rehti, fiber `pendingProps`/`memoizedProps` me `element.props` rakhta hai. Isliye "virtual DOM tree" asal me **elements (ek render ke liye) + fibers (persistent)** ka combination hai.
5. **Dev-only `_owner`**: wo fiber jisne element create kiya. Warnings (missing key) aur component stacks ke kaam aata hai. Prod me nahi.
6. **Props identity**: `props` object har `jsx()` call me naya banta hai. Isiliye *parent re-render = child ko naya props object milta hai*, chahe values equal hon. Ye bailout ka asli mechanism hai (5.3).

### 4. ASCII Diagrams

```
 Source ──► compile ──► runtime ──► reconcile ──► host
 <Card a="1"/>   jsx(Card,{a:'1'})   element (plain object)   fiber (persistent)   DOM node
                                      ▲ har render me naya                ▲ mount se unmount tak
```
```
 Element anatomy (React 19, simplified)
 {
   $$typeof: Symbol.for('react.transitional.element'),   ← JSON se forge nahi hota
   type: 'div' | Card | Symbol(react.fragment) | {memo/lazy/...},
   key: null | 'id-7',
   props: { className: 'x', children: ... , ref? },       ← children + ref props ke andar
   (_owner, _store, debug info ...)                        ← dev only
 }
```
```
 Recursive mount (jo Fiber se pehle tha)           5.2 me iska jawab
 mount(App) ─► mount(Header) ─► mount(Nav) ─► ...   JS call stack (1.2) = pause impossible
```

### 5. Production-Grade Code Examples

**(a) JSX compile output + tooling config**

```jsx
// Input
function Card({ title, items }) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <ul>{items.map((i) => <li key={i.id}>{i.name}</li>)}</ul>
    </section>
  );
}

// Output (automatic runtime, simplified)
import { jsx as _jsx, jsxs as _jsxs } from 'react/jsx-runtime';
function Card({ title, items }) {
  return _jsxs('section', {
    className: 'card',
    children: [                                   // jsxs: static multiple children
      _jsx('h2', { children: title }),
      _jsx('ul', { children: items.map((i) => _jsx('li', { children: i.name }, i.id)) }),  // key = 3rd arg
    ],
  });
}
```
```jsonc
// tsconfig.json
{ "compilerOptions": { "jsx": "react-jsx", "strict": true, "moduleResolution": "bundler" } }
```
```js
// SWC / Babel equivalents
// .swcrc : { "jsc": { "transform": { "react": { "runtime": "automatic" } } } }
// babel  : presets: [['@babel/preset-react', { runtime: 'automatic' }]]
```
Vite ka `@vitejs/plugin-react` default automatic runtime use karta hai. Library publish karte waqt `react/jsx-runtime` ko **external** rakho, warna tumhari library apni JSX runtime copy bundle kar legi.

**(b) Element ko inspect karo (console me)**

```ts
import { createElement, isValidElement } from 'react';

const el = createElement('div', { id: 'x', className: 'y' }, 'hi');
console.log(el);
// dev me approx: { $$typeof: Symbol(react.transitional.element), type: 'div', key: null,
//                  props: { id: 'x', className: 'y', children: 'hi' }, _owner: null, _store: {}, ... }

console.log(isValidElement(el));                               // true
console.log(Object.isFrozen(el), Object.isFrozen(el.props));   // dev: true true | prod: false false (build-dependent)

const forged = JSON.parse(JSON.stringify(el));                 // Symbol-valued $$typeof JSON me drop ho jaata hai
console.log(isValidElement(forged));                           // false → JSON injection se element nahi ban sakta
```

**(c) Element identity: re-render kab rukta hai (sabse useful trick)**

```tsx
import { useRef, useState, type ReactNode } from 'react';

function useRenderLog(name: string) {            // sirf diagnostic: render me ref mutate = impure, ship mat karo
  const n = useRef(0); n.current++;
  console.log(`${name} render #${n.current}`);
}
function Expensive() { useRenderLog('Expensive'); return <div>heavy subtree</div>; }

// ❌ Expensive ka element BadForm ke render me bana → har keystroke par naya props object → Expensive re-render
export function BadForm() {
  const [text, setText] = useState('');
  return (<><input value={text} onChange={(e) => setText(e.target.value)} /><Expensive /></>);
}

// ✅ Option 1: state ko neeche push karo. GoodForm re-render hi nahi hota, Expensive ka fiber visit bhi nahi hota
function TextBox() {
  const [text, setText] = useState('');
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
export function GoodForm() { return (<><TextBox /><Expensive /></>); }

// ✅ Option 2: content lift-up. Expensive element App me bana, Stateful ke re-render me naya nahi banta
function Stateful({ children }: { children: ReactNode }) {
  const [text, setText] = useState('');
  return (<><input value={text} onChange={(e) => setText(e.target.value)} />{children}</>);
}
export const App = () => (<Stateful><Expensive /></Stateful>);
```
Wajah: `Stateful` re-render hua, lekin `children` prop wahi purana element object hai, to beginWork me `oldProps === newProps` aur bailout (5.3). Ye `memo` ke bina kaam karta hai. React Compiler (5.12) aisa memoization automatically kar sakta hai.

**(d) Fiber se pehle ka recursive mount (isse 5.2 solve karega)**

```js
const h = (type, props, ...children) => ({ type, props: { ...props, children } });

function mount(el, container) {
  if (typeof el === 'string' || typeof el === 'number') return container.append(String(el));
  if (typeof el.type === 'function') return mount(el.type(el.props), container);   // function component = sirf function call
  const dom = document.createElement(el.type);
  for (const [k, v] of Object.entries(el.props)) if (k !== 'children') dom[k] = v;
  for (const c of el.props.children.flat()) mount(c, dom);                          // recursion: JS call stack (1.2) par
  container.append(dom);
}
// Problem: 10k nodes = ek lamba synchronous task (2.8 long task). Beech me ruk nahi sakte.
```

**(e) Purity: bugs jo StrictMode/concurrent me dikhte hain**

```tsx
import { useId } from 'react';

// ❌ module-level mutable counter render me
let nextId = 0;
function Badge({ label }: { label: string }) {
  const id = ++nextId;                          // React render ko 2 baar chalaye ya discard kare to ids skip/duplicate; SSR/CSR mismatch (7.x)
  return <span data-id={id}>{label}</span>;
}

// ✅ stable, SSR-safe id
function BadgeOk({ label }: { label: string }) {
  const id = useId();
  return <span id={id}>{label}</span>;
}

// ❌ props ka array mutate (caller ka data corrupt)
function SortedBad({ items }: { items: string[] }) { items.sort(); return <ul>{items.map((x) => <li key={x}>{x}</li>)}</ul>; }
// ✅ copy karke sort (local mutation theek hai)
function SortedOk({ items }: { items: string[] }) { const s = [...items].sort(); return <ul>{s.map((x) => <li key={x}>{x}</li>)}</ul>; }
```

**(f) Lint guardrails**

```js
// eslint.config.js
import reactHooks from 'eslint-plugin-react-hooks';
export default [{
  plugins: { 'react-hooks': reactHooks },
  rules: { 'react-hooks/rules-of-hooks': 'error', 'react-hooks/exhaustive-deps': 'warn' },
}];
// Newer plugin versions ka recommended preset (flat config: reactHooks.configs.flat.recommended)
// React Compiler-based purity/refs rules bhi deta hai (5.12).
```

**(g) Duplicate React copies (monorepo/micro-frontend ka classic bug)**

```bash
npm ls react react-dom        # ya: pnpm why react
```
```js
// vite.config.js
export default { resolve: { dedupe: ['react', 'react-dom'] } };
// Module Federation: shared: { react: { singleton: true, requiredVersion: '^19.0.0' } }   (→ 9.x)
```

### 6. Real Enterprise Production Scenarios

- **React 19 upgrade me design-system break**: library purana classic runtime ya `defaultProps`/`propTypes` use karti hai. 19 me function-component `defaultProps` aur `propTypes` runtime checks hat chuke hain. Strategy: codemods (`react-codemod`, types codemod), peerDependencies range, canary test pipeline.
- **Do React copies** (host app React 18 + micro-frontend React 19): "Invalid hook call" ya elements reject hona (element `$$typeof` alag). Singleton sharing (→ 9.x).
- **Impure render**: `Date.now()`/`Math.random()`/analytics call render me → SSR hydration mismatch (→ 7.x), StrictMode me double events, flaky tests.
- **Inline object/array/function props** large lists me: har render par naya props → memoized children bhi re-render (→ 6.x).
- **Giant JSX in hot path**: lakhon elements ka allocation pressure aur GC (1.9). Data grid ke liye virtualization (→ 6.15).
- **Alternate renderers** (react-three-fiber, Ink, react-pdf, React Native): same elements/reconciler, alag host config (5.2).

### 7. Common Implementation Mistakes

- Element, component, instance, fiber ko mix karna.
- Component ko function ki tarah call karna (`Card(props)` ya `{renderCard()}` jab usme hooks hon): fiber/identity nahi banta, hooks parent ke hooks ban jaate hain.
- **Component ke andar component define karna**: har render naya `type` → React isse naya component maan kar poora subtree remount karta hai (state loss, focus loss). Sabse common React bug.
- Render me side effects/mutation (props, shared arrays, module state).
- Maan lena ki "child tabhi re-render hota hai jab props change ho" (sahi: jab parent naya element/props object deta hai ya khud ka state/React context change ho, jab tak `memo`/bailout na ho).
- `{...untrustedObject}` spread karna (5.1 security).
- Classic JSX pragma/`import React` ke bharose purani libraries rakhna.
- Elements ko state me store karke stale closures banana.
- `React.cloneElement`/`Children.map` par heavy dependency (fragile composition).

### 8. Performance Implications

- Element creation sasta hai (ek chhota object + props object), lekin hazaron elements per render par allocation aur GC cost real hai (1.9). V8 me `ReactElement` ek **consistent hidden class** ke saath banta hai, isliye property access monomorphic rehta hai (1.x). Isliye apne code me bhi props objects ki shape stable rakhna helpful hai.
- **Dev build kaafi slow hota hai** (freeze, owner stacks, warnings). Perf measurement hamesha production build par (2.12 ka rule).
- Render cost = jitne components actually *chale* (bailouts ke baad). Sirf elements banana nahi, component function chalana mehenga hota hai.
- Compile-time wins: automatic runtime, aur React Compiler (5.12) element/prop identity ko auto-stabilize karta hai.
- `key` extract aur `ref` handling per `jsx()` call chhota overhead hai, negligible jab tak list bahut badi na ho.

### 9. Security Implications

- **`$$typeof` Symbol** JSON-injection se fake elements rokta hai (code (b)). Lekin ye **XSS ka replacement nahi hai**: `dangerouslySetInnerHTML`, `href="javascript:..."` URLs, aur untrusted HTML ab bhi tumhari zimmedari hain (→ 11.2).
- **Untrusted props spread** (`<div {...userObj} />`) se attacker `dangerouslySetInnerHTML`, event handler-like props ya `ref`-level cheezen inject kar sakta hai. Allow-list se props pick karo.
- **User-controlled `type`**: `createElement(userString)` attacker ko koi bhi tag (ya tumhara registered custom element, 2.10 ka gadget risk) chunne deta hai. Type ko allow-list map se resolve karo.
- **SSR serialization**: state ko `<script>` me JSON embed karte waqt `<` escape karo (`</script>` breakout).
- **Supply chain**: JSX runtime aur React copies `node_modules` se aate hain. Lockfile, SRI/CSP, aur duplicate-copy audit (→ 11.5).
- RSC ke wire protocol par Dec 2025 me React team ne security advisories publish kiye the. `react-server-dom-*` packages patched rakho (→ 7.x, 11.x). Exact versions apni upgrade policy se verify karo.

### 10. Alternatives & Architectural Trade-Offs

| Model | Example | Trade-off |
|---|---|---|
| Virtual-DOM diff (elements + reconciler) | React, Preact, Vue (vdom) | Simple mental model, allocation per render, bailouts manual/compiler |
| Fine-grained reactivity | Solid, Vue Vapor, Svelte 5 runes | Component function ek baar chalta hai, updates precise; alag mental model (3.8, 10.5) |
| Incremental DOM | Google Incremental DOM | Low memory, no tree objects; limited ecosystem |
| Compile-time templates | Svelte (classic), Angular templates | Chhota runtime, framework-specific syntax |
| Resumability | Qwik | Hydration skip, tooling constraints (→ 7.x) |
| Imperative DOM | vanilla/jQuery | Max control, state sync tumhari zimmedari |

Runtime: classic `createElement` (legacy) vs automatic `jsx` (default, 19 me required).

### 11. Best Practices & When NOT to Use Them

- Automatic runtime, pure render, components module scope par, props ko immutable maano.
- Re-render scope kam karne ke liye pehle **structure** badlo (state neeche, content `children` ke through upar), phir `memo`.
- Ek hi React copy enforce karo (dedupe/singleton).
- Lint + React Compiler rules ko CI me rakho (5.12).
- **Kab NOT**: har cheez par `memo` mat lagao; element allocation ko micro-optimize mat karo; `cloneElement` jahan composition/React context kaam kare; "virtual DOM fast hai" jaisi slogan par design mat karo, trace dekho (2.12).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "In React, a component is a function that describes UI, and calling JSX produces elements, which are small immutable objects holding a type, a key and props. They're cheap, short-lived descriptions, not DOM nodes and not instances. React keeps a separate, persistent internal structure called the fiber tree, one fiber per component position, and that's where state, hooks and scheduling metadata live. The compiler turns JSX into jsx runtime calls, and creating an element doesn't run the component; the component only runs when React's work loop reaches that position. That distinction explains a lot of performance behaviour: a child re-renders because its parent produced a new element with a new props object, not because the prop values differ, which is why moving state down or passing content as children preserves element identity and skips work without memo. It also explains why render has to be pure: React may call a component several times, pause it, or throw the result away, especially with concurrent rendering and StrictMode. In production I keep one React copy, use the automatic JSX runtime, treat the dollar-dollar-typeof symbol as a defence against forged JSON elements but not as XSS protection, and never let user input choose element types or spread untrusted props."

**Likely follow-ups**: *Element vs component vs fiber? Why does a child re-render when its props are equal? What does the JSX transform produce? Why does defining a component inside another component break state? Why is `$$typeof` a Symbol? How would you reduce re-renders without `memo`?*

### 13. Official Documentation & Further Reading

- react.dev: "Describing the UI", "Keeping Components Pure", "Writing Markup with JSX", "Rules of React", React 19 Upgrade Guide
- React source: `packages/react/src/jsx/ReactJSXElement.js`
- Dan Abramov (overreacted): "Why Do React Elements Have a `$$typeof` Property?", "React as a UI Runtime"
- React blog: "Introducing the New JSX Transform"

---

## 5.2 Fiber Architecture: Fiber Node, Work Loop, Double Buffering, and Lanes (Intro)

### 1. Detailed Conceptual Explanation

**Problem (React ≤15, "stack reconciler")**: reconciliation recursive tha. Poora tree ek call stack (1.2) par traverse hota tha, aur recursion ko beech me pause karke baad me resume nahi kar sakte. Bada update = lamba **task** (2.8) = input delay aur jank.

**Fiber (React 16, 2017)** reconciler ka rewrite hai jahan **unit of work = ek fiber**, yaani heap-allocated, mutable "stack frame" (JS stack frame nahi, wo to 1.2 wali cheez hai). Kyunki traversal linked-list pointers se hota hai, React kisi bhi fiber ke baad ruk sakta hai aur wahin se continue kar sakta hai. Isse ye sab possible hua: **pause/resume, abort, priorities, reuse, error boundaries, concurrent rendering**.

**Do alag cheezein, naam ek**:
- **Fiber architecture** = pura reconciler design.
- **Fiber node** = ek data structure (neeche).

**Fiber node ke fields (grouped, conceptual)**:

| Group | Fields | Role |
|---|---|---|
| Identity | `tag`, `key`, `elementType`, `type`, `stateNode` | Kaunsa kind (function/class/host/root...), `stateNode` = DOM node ya class instance ya FiberRoot |
| Tree | `return`, `child`, `sibling`, `index` | Parent, pehla bachcha, agla bhai, position |
| Props/State | `pendingProps`, `memoizedProps`, `memoizedState`, `updateQueue`, `dependencies` | Function component me `memoizedState` = hooks ki linked list (5.5) |
| Effects | `flags`, `subtreeFlags`, `deletions` | Commit ko batate hain ki kya karna hai (Placement/Update/ChildDeletion/Ref/Passive...) |
| Priority | `lanes`, `childLanes` | Is fiber aur uske subtree me pending work (neeche) |
| Double buffering | `alternate` | Dusre tree ka same-position fiber |
| Misc | `mode`, `ref`, profiler timings | Concurrent/Strict/Profile mode flags, actualDuration etc. |

**Roots**: `createRoot(container)` ek **FiberRoot** banata hai (ye fiber nahi, plain object: `containerInfo`, `current`, `pendingLanes`, `callbackNode`...). `FiberRoot.current` **HostRoot fiber** ko point karta hai, jo poore fiber tree ka top hai.

**Traversal**: depth-first, pointers ke through. `beginWork(fiber)` neeche jaate waqt chalta hai (component call/reconcile children), `completeWork(fiber)` upar aate waqt (DOM instance banana, flags bubble karna). Leaf par `beginWork` null return karta hai → `completeUnitOfWork` → sibling ya `return` pointer.

**Double buffering**: do trees hote hain. **current** = jo screen par hai. **workInProgress (wip)** = jo React bana raha hai. Har fiber ka `alternate` dusre tree ka partner hai. `createWorkInProgress` alternate ko reuse karta hai (allocation bachta hai, ek position ke liye max 2 fibers). Commit par `FiberRoot.current = finishedWork` pointer swap hota hai. Isliye render beech me abort ho jaye to screen wala tree corrupt nahi hota.

**Lanes (intro, deep dive 5.8)**: priority ek **bitmask** hai (31-bit). `fiber.lanes` = is fiber par pending work, `fiber.childLanes` = subtree me pending work. `childLanes` ki wajah se React poore subtrees ko O(1) me skip kar sakta hai (5.3 ke bailout).

**Work loop**:
- `workLoopSync`: `while (wip !== null) performUnitOfWork(wip)`.
- `workLoopConcurrent`: `while (wip !== null && !shouldYield()) performUnitOfWork(wip)`.
- `shouldYield()` scheduler se aata hai: default slice ≈ **5 ms**. Slice khatam to control browser event loop (2.6) ko wapas, aur React agla slice ek naya **task** ke roop me schedule karta hai (MessageChannel; Node/jsdom me `setImmediate`). Beech me browser input handle karta hai aur rendering opportunity (2.6) mil sakti hai.

**Kya interruptible hai**: sirf **render phase** (concurrent lane me). **Commit phase hamesha synchronous** aur uninterruptible hai, ek hi task me. Isliye bada commit seedha long task banta hai (2.8). Details 5.3.

**Reconciler vs renderer**: `react-reconciler` platform-agnostic hai. Host-specific kaam ek **host config** (`createInstance`, `appendChild`, `commitUpdate`, ...) se hota hai. `react-dom`, `react-native`, `react-three-fiber`, Ink sab alag host configs hain.

### 2. Why the Concept Exists

- **Fiber ke goals (Andrew Clark ki architecture notes)**: kaam ko chhote chunks me todna, priority dena, pause/abort/reuse, parent-child ke beech yield, aur error boundaries.
- Timeline (hedge, verify): React Conf 2016 me Fiber announce, **React 16 (Sept 2017)** me ship, **React 18 (Mar 2022)** me concurrent rendering default-capable (`createRoot`).
- JS me native coroutine/stack-switching nahi, to React ne **explicit heap-allocated frames** banaye, jo call stack ka kaam software me karte hain.
- Browser side ka constraint wahi hai jo 2.6/2.8 me dekha: main thread ek, aur 50 ms+ task input block karta hai. Fiber isi constraint ke saath kaam karne ka tareeka hai.

### 3. Internal Working & Execution Flow

1. **Trigger** (`setState`, `root.render`) update ko fiber ki `updateQueue`/hook queue me daalta hai aur `markUpdateLaneFromFiberToRoot` se `lanes`/`childLanes` ko root tak bubble karta hai. Phir `ensureRootIsScheduled` root ko lane ke hisaab se schedule karta hai (sync lane: microtask/event end; baaki: scheduler task).
2. **`performConcurrentWorkOnRoot`/`performSyncWorkOnRoot`** → `renderRoot*` → `prepareFreshStack`: root ka wip bana kar (`createWorkInProgress`) shuru.
3. **`performUnitOfWork(unit)`**: `next = beginWork(current, unit, renderLanes)`. `beginWork` tag ke hisaab se kaam karta hai: function component → `renderWithHooks` (component call), host component → children reconcile, HostRoot → update queue process. Agar `next === null` → `completeUnitOfWork(unit)`, warna `wip = next`.
4. **`completeUnitOfWork`**: `completeWork` chalata hai. **Host component** par: mount me `createInstance` (DOM node banta hai), `appendAllChildren` (children ko *detached* parent me jodta hai), `finalizeInitialChildren` (props set). Update me `Update` flag set. Phir `bubbleProperties`: children ke `flags/lanes` ko parent ke `subtreeFlags/childLanes` me OR karna. Phir sibling, warna `return`.
5. **Mount ka fayda**: mount me DOM nodes bottom-up *off-document* ban jaate hain, aur live document me sirf top-most node ek baar insert hota hai. Isliye initial mount me bahut saare intermediate layouts nahi hote (2.5).
6. **Priority interrupt**: render beech me ho aur zyada urgent lane ka update aa jaye, to React purana wip tree **discard** karke `prepareFreshStack` se urgent lane ke saath restart karta hai. Isliye render-phase code *idempotent* hona zaroori hai (5.1 purity).
7. **Commit** (5.3): `finishedWork` ke flags dekh kar DOM mutations, tree swap, effects.
8. **Effect flags (16/17 vs 18+)**: purane React me ek linked "effect list" thi. Naye React me `flags + subtreeFlags`, jisse commit subtree-level skip kar sakta hai (version detail, verify).

### 4. ASCII Diagrams

```
 Stack reconciler (≤15)                     Fiber reconciler (16+)
 render(App) ─► render(Header) ─► ...        while (unit && !shouldYield()) unit = performUnitOfWork(unit)
 ek call stack (1.2), pause impossible       ── yield ──► browser: input / paint (2.6) ──► agla slice (naya task)
```
```
 Fiber tree pointers                          Traversal (A ke bachche B, C; B ka bachcha D)
 HostRoot ─child─► App ─child─► div
                              ├child─► h1 ─sibling─► ul ─child─► li ─sibling─► li      begin A ▸ begin B ▸ begin D
   (har node ka `return` = parent)                                                       ▸ complete D ▸ complete B
                                                                                         ▸ begin C ▸ complete C ▸ complete A
```
```
 Double buffering
 FiberRoot.current ──► [CURRENT tree: screen par]  ◄──alternate──►  [WIP tree: ban raha hai]
 render phase: WIP banta/reuse hota hai (createWorkInProgress)
 commit:       FiberRoot.current = finishedWork   (pointer swap; purana current ab agla WIP-reuse pool)
```
```
 Time slicing aur browser event loop (2.6)
 [React slice 5ms] ▸ [browser: input task / rendering opportunity] ▸ [React slice 5ms] ▸ ... ▸ [commit: ek hi task]
```

### 5. Production-Grade Code Examples

**(a) Mini fiber reconciler: yielding work loop (mount-only, khud chalao)**

Ye 5.1(d) ka interruptible jawab hai. Diffing aur updates 5.4 me aayenge, isliye yahan `alternate`/`current` tree use nahi hota.

```html
<!-- mini-fiber.html : browser me seedha kholo -->
<button id="inc">clicks: 0</button> <label><input type="checkbox" id="sync"> SYNC mode (freeze dekho)</label>
<div id="root"></div>
<script type="module">
  const h = (type, props, ...children) => ({
    type, props: { ...props, children: children.flat().map((c) =>
      typeof c === 'object' ? c : { type: 'TEXT', props: { nodeValue: String(c), children: [] } }) },
  });

  const createDom = (f) => {
    const dom = f.type === 'TEXT' ? document.createTextNode('') : document.createElement(f.type);
    for (const [k, v] of Object.entries(f.props)) if (k !== 'children') dom[k] = v;
    return dom;
  };

  let nextUnitOfWork = null, wipRoot = null;

  function reconcileChildren(wip, elements) {                 // abhi diff nahi: sirf fibers banao (diff: 5.4)
    let prev = null;
    elements.forEach((el, i) => {
      const f = { type: el.type, props: el.props, parent: wip, child: null, sibling: null, dom: null };
      if (i === 0) wip.child = f; else prev.sibling = f;
      prev = f;
    });
  }

  function performUnitOfWork(fiber) {                         // beginWork + "next unit" selection
    if (typeof fiber.type === 'function') {
      reconcileChildren(fiber, [fiber.type(fiber.props)]);    // function component = call
    } else {
      if (!fiber.dom) fiber.dom = createDom(fiber);
      reconcileChildren(fiber, fiber.props.children);
    }
    if (fiber.child) return fiber.child;                      // pehle neeche
    for (let n = fiber; n; n = n.parent) if (n.sibling) return n.sibling;   // phir sibling, phir upar
    return null;
  }

  function commitWork(fiber) {                                // synchronous, uninterruptible (real React jaisa)
    for (let f = fiber; f; f = f.sibling) {
      let p = f.parent; while (!p.dom) p = p.parent;          // function components ka DOM nahi hota
      if (f.dom) p.dom.appendChild(f.dom);
      commitWork(f.child);
    }
  }

  const SLICE_MS = 5;
  const ch = new MessageChannel();                            // 2.6: har slice ek naya task
  let pending = null;
  ch.port1.onmessage = () => pending?.();
  const schedule = (fn) => { pending = fn; ch.port2.postMessage(null); };

  function workLoop() {
    const sync = document.getElementById('sync').checked;
    const deadline = performance.now() + SLICE_MS;
    while (nextUnitOfWork && (sync || performance.now() < deadline)) {   // shouldYield() ka mini version
      nextUnitOfWork = performUnitOfWork(nextUnitOfWork);
    }
    if (nextUnitOfWork) schedule(workLoop);                   // yield: browser ko input/paint ka mauka
    else if (wipRoot) { commitWork(wipRoot.child); wipRoot = null; console.timeEnd('render+commit'); }
  }

  function render(element, container) {
    wipRoot = { dom: container, props: { children: [element] }, parent: null, child: null, sibling: null };
    nextUnitOfWork = wipRoot;
    console.time('render+commit');
    schedule(workLoop);
  }

  const Slow = ({ i }) => {                                   // har component ~1ms CPU
    const end = performance.now() + 1; while (performance.now() < end);
    return h('li', null, `item ${i}`);
  };

  let clicks = 0;
  document.getElementById('inc').onclick = (e) => { e.target.textContent = `clicks: ${++clicks}`; };
  render(h('ul', null, ...Array.from({ length: 3000 }, (_, i) => h(Slow, { i }))), document.getElementById('root'));
</script>
```
Observation (khud chalao): **SYNC off** pe 3000 × 1 ms ≈ 3 s ka kaam chalta rehta hai lekin button click turant respond karta hai, kyunki har ~5 ms baad control event loop ko milta hai. **SYNC on** (checkbox pehle tick karke page reload) par page ~3 s freeze. Same total work, alag responsiveness. Real React me ye `workLoopSync` vs `workLoopConcurrent` ka farak hai. Total time slicing se *kam nahi hota*, balki thoda badh sakta hai.

**(b) Fiber inspector (dev-only diagnostic; internal API, ship mat karo)**

```ts
// Sirf debugging ke liye: __reactFiber$ key React DOM internal hai, versions ke beech badal sakti hai.
function getFiber(dom: Element): any | null {
  const key = Object.keys(dom).find((k) => k.startsWith('__reactFiber$'));
  return key ? (dom as any)[key] : null;
}

export function explainFiberPath(dom: Element) {
  const rows: Record<string, unknown>[] = [];
  for (let f = getFiber(dom); f; f = f.return) {
    const t = f.type;
    rows.push({
      node: typeof t === 'string' ? `<${t}>` : t?.displayName ?? t?.name ?? String(f.tag),
      hasAlternate: f.alternate !== null,           // double buffering ka saboot
      flags: f.flags, subtreeFlags: f.subtreeFlags, // commit kya karega
      lanes: f.lanes, childLanes: f.childLanes,     // pending work (bitmask)
      hookChain: countHooks(f.memoizedState),       // function component ke hooks (5.5)
    });
  }
  console.table(rows);                              // neeche (target) se upar (root) tak
}
const countHooks = (s: any) => { let n = 0; for (; s && typeof s === 'object' && 'next' in s; s = s.next) n++; return n; };
// Use: explainFiberPath(document.querySelector('button')!)
```
Prod tooling ke liye React DevTools ka `__REACT_DEVTOOLS_GLOBAL_HOOK__` aur official APIs use hote hain, in private keys par kabhi dependency mat banao.

**(c) Multiple roots ek page par (enterprise embed)**

```tsx
import { createRoot, type Root } from 'react-dom/client';

const roots = new WeakMap<Element, Root>();
export function mountWidget(container: Element, ui: React.ReactNode) {
  const root = roots.get(container) ?? createRoot(container);   // same container par 2 baar createRoot = warning/bug
  roots.set(container, root);
  root.render(ui);
  return () => { root.unmount(); roots.delete(container); };    // cleanup contract (1.9)
}
```
Har root ka apna FiberRoot hai lekin **ek hi scheduler aur ek hi main thread** (2.1): ek widget ka heavy render dusre ko slow kar sakta hai.

### 6. Real Enterprise Production Scenarios

- **50k-row tree/grid**: ~lakhon fibers = heap pressure aur lamba commit. Virtualization (→ 6.15) ke bina concurrent rendering sirf render ko tod deta hai, commit ko nahi.
- **Legacy `ReactDOM.render` migration**: React 19 me legacy root API hata di gayi. `createRoot` migration ke saath StrictMode/effect behavior badalta hai (5.3).
- **Micro-frontends / embedded widgets**: kai roots, ek main thread, ek scheduler (upar). Contention aur shared React singleton (→ 9.x).
- **Testing**: `act()` React ke queued work (renders/effects) ko flush karta hai. `IS_REACT_ACT_ENVIRONMENT` set na ho to "not wrapped in act" warnings aate hain.
- **Custom renderers** (PDF/terminal/canvas): host config likhne ka cost versions ke saath badalta hai.
- **Memory leaks**: detached DOM + fibers retained by closures/listeners (1.9). Heap snapshot me "Detached" nodes aur fiber objects dekho.

### 7. Common Implementation Mistakes

- "Virtual DOM isliye fast hai kyunki DOM slow hai" jaisa shallow model. Real value: declarative model + scheduling.
- Render = DOM update samajhna. Render me DOM touch nahi hota, commit me hota hai.
- Render-phase code ko "ek baar chalega" maanna (5.3, StrictMode).
- Internal fiber keys par dependency, ya `findDOMNode` (React 19 me hata).
- Same container par kai `createRoot`.
- Concurrent features se "sab fast ho jayega" ki ummeed. Concurrency *responsiveness* deti hai, throughput nahi.
- `UNSAFE_componentWillMount`-style code: ye render phase me chalte the aur async rendering me unsafe hain.
- `act()` ke bina async state updates test karna.

### 8. Performance Implications

- **Cost model**: render ≈ (visit kiye gaye fibers jinhe actual kaam mila) × component cost. Commit ≈ flagged fibers × DOM ops. `childLanes` ki wajah se unaffected subtrees skip hote hain.
- **Fiber objects badi hoti hain** (kai fields), aur `FiberNode` constructor ek consistent shape banata hai, isliye V8 me monomorphic access milta hai (hidden class, 1.x). Shape badalne wale hacks perf girate hain, isiliye React internals fields conditionally add nahi karta.
- **Time slicing = responsiveness, throughput nahi**. Restarts (interrupt) se total kaam badh sakta hai.
- Slice size (~5 ms) trade-off: chhota = zyada responsive par zyada scheduling overhead.
- Commit hamesha single task hai. 10k DOM mutations = lamba task + phir style/layout/paint cost (2.4–2.7).
- Memory: fiber count ∝ rendered component+host nodes. Heap snapshot (1.9) se measure karo, assume mat karo.

### 9. Security Implications

- DOM nodes par `__reactFiber$…`/`__reactProps$…` keys hain. **Same-origin script (XSS ya malicious extension) component props/state padh sakti hai**, isliye secrets ko React state/props me rakhna XSS ke against koi protection nahi deta.
- **React DevTools hook** prod me bhi injectable hai. Third-party extensions ya injected scripts isse tree observe kar sakte hain. Privacy-sensitive apps me sensitive values ko UI state se bahar rakho.
- **Large untrusted data = main-thread DoS**: attacker-controlled JSON se lakhon nodes render hona. Server-side limits, pagination, virtualization.
- **Deep recursion in apni recursive components** user-controlled depth par stack overflow (1.2) de sakti hai. React ka work loop iterative hai, lekin tumhare helper functions nahi.
- Multi-root widgets security boundary nahi hain. Untrusted embeds ke liye cross-site iframe (2.1).

### 10. Alternatives & Architectural Trade-Offs

| Engine | Scheduling | Trade-off |
|---|---|---|
| React Fiber | Interruptible render, lanes, transitions | Complex internals, bigger runtime |
| Preact | Synchronous diff, tiny | Concurrent features limited, `preact/compat` gaps |
| Vue (vdom + compiler hints) | Batched async flush queue, no time slicing | Simpler, fewer concurrency primitives |
| Solid / Svelte 5 / Vue Vapor | Fine-grained updates, no tree diff | Less need for slicing, different rules (3.8, 10.5) |
| Angular (signals + zone-less) | Change detection graph | Framework-wide model |
| Qwik | Resumability | Hydration skip, tooling constraints |

### 11. Best Practices & When NOT to Use Them

- Fiber ko debugging mental model ki tarah use karo, application code ki dependency ki tarah nahi.
- Tree ko **chhota aur shallow-ish** rakho. Bade lists virtualize karo. Commit size ko budget karo.
- Interruptibility chahiye to render ko pure aur idempotent rakho (5.1).
- Ek page par roots kam rakho. Har root ka lifecycle manage karo.
- **Kab NOT**: concurrent features (transitions) har app me zabardasti nahi, tab use karo jab input delay ya heavy render real problem ho; fiber internals par custom tooling mat banao; time slicing ko "performance fix" mat samjho jab asli problem bada commit ya bada DOM hai.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Fiber is React's reconciler design that replaced the old recursive stack reconciler. Recursion on the JavaScript call stack can't be paused, so a big update became one long task. Fiber makes the unit of work a heap-allocated node, with child, sibling and return pointers, so the traversal is an iterative loop that can stop after any node. React keeps two trees, the current one on screen and a work-in-progress one linked through alternate pointers, and only swaps them at commit, which means an aborted render never corrupts what the user sees. Each fiber carries flags describing what the commit must do and lane bitmasks for pending priority, and childLanes lets React skip whole untouched subtrees. In concurrent mode the work loop checks shouldYield about every five milliseconds and hands control back to the browser's event loop, so input and rendering get a turn, and if a more urgent update arrives it can throw away the in-progress tree and restart. Only the render phase is interruptible: the commit phase is synchronous, so slicing improves responsiveness but not total throughput, and a huge DOM change is still a long task. That's why I pair concurrent features with virtualization and small commits, and why render functions must be pure and idempotent."

**Likely follow-ups**: *Why was the stack reconciler a problem? What is double buffering in React? What are lanes and childLanes for? What does `shouldYield` do and how does it relate to the browser event loop? Why can't the commit phase be interrupted? Does time slicing make React faster?*

### 13. Official Documentation & Further Reading

- Andrew Clark, "React Fiber Architecture" (acdlite/react-fiber-architecture)
- React source: `ReactFiber.js`, `ReactFiberWorkLoop.js`, `ReactFiberBeginWork.js`, `ReactFiberCompleteWork.js`
- Rodrigo Pombo, "Build your own React" (didact): jis idea par code (a) based hai
- Lin Clark, "A Cartoon Intro to Fiber" (React Conf 2017)
- react.dev: `createRoot`, "Preserving and Resetting State"

---

## 5.3 Render Phase vs Commit Phase: Bailouts, Effect Ordering, StrictMode Checks

### 1. Detailed Conceptual Explanation

React docs ka model: **Trigger → Render → Commit**, aur uske baad browser **paint** karta hai (2.6/2.7). Teen alag clocks hain, inhe mix mat karna.

**Triggers**: `root.render`, `setState`/`dispatch`, `forceUpdate`, React context value change, `useSyncExternalStore` store change, Suspense retry/ping, `flushSync` (5.6).

**Render phase**: React tumhare components call karta hai (function bodies, class `constructor/getDerivedStateFromProps/shouldComponentUpdate/render`), children reconcile karta hai (5.4), aur flags compute karta hai. Rules: **pure, DOM-free (live DOM nahi), interruptible, kai baar ya zero baar chal sakta hai**. Andar do sub-steps: `beginWork` (neeche) aur `completeWork` (upar), 5.2.

**Commit phase**: **synchronous, uninterruptible**, ek hi task. Sub-phases:

| Sub-phase | Kya hota hai |
|---|---|
| Before mutation | Class `getSnapshotBeforeUpdate`; passive effects ka flush schedule hota hai |
| **Mutation** | DOM insert/update/delete. Deleted/changed ke ref detach. Class `componentWillUnmount`. **`useInsertionEffect` destroy+create**. **`useLayoutEffect` cleanup (destroy)** |
| *Tree swap* | `FiberRoot.current = finishedWork` (mutation ke baad, layout se pehle) |
| **Layout** | Class `componentDidMount/DidUpdate`, **`useLayoutEffect` create**, **refs attach**. Yahan DOM final hai aur layout padh sakte ho (2.5) |
| **Passive** (baad me) | **`useEffect`**: pehle *saare* cleanups (destroy), phir *saare* creates. Child pehle, parent baad me |

Tree swap ka timing important hai: `componentWillUnmount`/layout cleanup purane tree me, `componentDidMount`/layout create naye tree me.

**Browser ke saath timeline (2.6 se link)**:
- Render + commit ek *task* (ya event ke baad microtask checkpoint) me hota hai. Browser paint uske **baad** aata hai. Isliye layout effects paint se **pehle** chalte hain, aur unme layout read karna (`getBoundingClientRect`) forced layout hai (2.5). Layout effect me setState bhi synchronous re-render karwata hai, paint se pehle.
- **Passive effects** normally paint ke baad ek alag scheduler task me chalte hain (`NormalPriority`), lekin **guarantee nahi**: agar render discrete event (click) ka result tha to React unhe commit ke end par hi synchronously flush kar deta hai, aur next render shuru hone se pehle bhi pending passive effects flush hote hain (version-dependent, verify).
- Concurrent render me har slice scheduler ka ek task hai (5.2), aur commit akela ek task.

**Bailouts (render phase ke optimizations)**:
1. **Poora subtree skip**: fiber ka khud ka kaam nahi (`lanes` me render lane nahi) aur `childLanes` me bhi kaam nahi → `bailoutOnAlreadyFinishedWork` null return karta hai. Subtree visit hi nahi hota.
2. **Props identity check**: beginWork me `oldProps !== newProps` ya React context change → component *chalega*. Props object reference compare hota hai, values nahi.
3. **Component chala lekin result same**: agar scheduled update thi par hook state final me same nikli, `didReceiveUpdate` false rehta hai → `bailoutHooks` + children skip. Component function chali (cost), par subtree nahi.
4. **Eager state**: `setState(sameValue)` par, agar fiber par koi pending work nahi, React `Object.is` se compare karke update schedule hi nahi karta. Kabhi-kabhi component ek aur baar render ho kar phir bail out karta hai (React docs bhi ye bolte hain).
5. **`memo`/`PureComponent`/`shouldComponentUpdate`**: props ki shallow compare (ya custom) se (5.1 ka children trick = structural alternative).
6. **React context**: `propagateContextChange` consumers ko mark karta hai, `memo` ke bawajood (5.10).

**Common myth**: *"Child tabhi re-render hota hai jab props change ho."* Sahi: jab parent re-render hoke **naya element/props object** de, ya child ka apna state/React context change ho, aur koi bailout na mile.

**StrictMode (sirf dev)**: components ko **double invoke** karta hai (function bodies, state initializers, updater functions, reducers, `useMemo`/`useCallback` callbacks; React 19 me double render me memoized results first render se reuse hote hain, verify). Effects ko extra **mount → unmount → mount** cycle deta hai, aur ref callbacks ko bhi. Maqsad: impurity aur missing cleanup dev me pakadna, aur future features (Activity, Fast Refresh) ki tarah component ko remount-safe banana.

**Error handling**: render ya commit me error → nearest error boundary (5.9). Concurrent render error par React ek baar synchronously retry karta hai.

**Update limits**: `setState` render me ya effect loop me baar baar chale to "Maximum update depth exceeded" (nested update limit).

### 2. Why the Concept Exists

- **Compute aur apply ka separation hi concurrency ko safe banata hai**: render pure hai, to abort ho sakta hai. Commit atomic hai, to user ko half-updated UI (tearing) nahi dikhta.
- **Layout vs passive effects**: kuch kaam paint se pehle zaroori hain (measure, position, scroll restore), baaki paint ko block nahi karne chahiye (subscriptions, analytics, fetch).
- **Destroy-all-then-create-all** (React 17+): ek component ka cleanup dusre ke fresh effect se interfere na kare.
- **Deprecated lifecycles**: `componentWillMount/WillReceiveProps/WillUpdate` render phase me chalte the. Async rendering me unka multiple call/abort behavior unsafe tha, isliye `UNSAFE_` prefix aur hooks.
- StrictMode double-run isliye dev-only hai: production me double cost nahi chahiye.

### 3. Internal Working & Execution Flow

1. `commitRoot` pehle `finishedWork.flags/subtreeFlags` check karta hai. Agar mutation/layout/passive mask me kuch nahi, to utna phase skip.
2. `commitBeforeMutationEffects` → `commitMutationEffects` (recursive: pehle children, phir fiber khud; deletions parent processes) → `root.current = finishedWork` → `commitLayoutEffects` (children pehle, phir parent).
3. Passive effects: `scheduleCallback(NormalPriority, flushPassiveEffects)`. `flushPassiveEffects`: `commitPassiveUnmountEffects` (sab destroys) phir `commitPassiveMountEffects` (sab creates).
4. Commit ke baad `ensureRootIsScheduled` ye dekhta hai ki koi aur lanes pending to nahi (e.g. layout effect me setState).
5. **Scheduler (package)**: min-heap task queue, `performWorkUntilDeadline` MessageChannel (ya `setImmediate`) se, frame interval ≈ 5 ms. Ye Blink ke main-thread scheduler (2.6) se alag cheez hai: React ka scheduler ek *task* browser ko deta hai, aur browser apni queues me us task ko rakhta hai.

### 4. ASCII Diagrams

```
 Trigger ─► RENDER (interruptible, pure) ─► COMMIT (sync, ek task) ─► browser: style▸layout▸paint ─► PASSIVE effects
                                               │
                  before-mutation ▸ MUTATION ▸ [current = wip] ▸ LAYOUT
                                     │                           │
         DOM ops, ref detach,        │             didMount/Update, useLayoutEffect create,
         layout/insertion cleanup    │             ref attach  (paint se pehle, sync)
```
```
 Effect order (Parent > Child), UPDATE commit
 render: Parent ▸ Child
 mutation:  Child ref detach ▸ Child insertion(destroy,create) ▸ Child layout destroy ▸ Parent layout destroy
 layout:    Child ref attach ▸ Child layout create ▸ Parent layout create
 passive:   Child destroy ▸ Parent destroy  ▸  Child create ▸ Parent create     (sab destroys, phir sab creates)
```
```
 beginWork decision (current != null)
  oldProps !== newProps (ya context badla)? ──haan──► component RUN
        │ nahi
  fiber.lanes me renderLanes? ──haan──► component RUN
        │ nahi
  childLanes me kaam? ──haan──► children clone karo, neeche jao      ──nahi──► poora subtree SKIP
  RUN ke baad: hook state same (didReceiveUpdate=false)? ──► bailoutHooks: component chala, subtree skip
```

### 5. Production-Grade Code Examples

**(a) Lifecycle order lab (khud verify karo)**

```tsx
import { useEffect, useInsertionEffect, useLayoutEffect, useState } from 'react';
const log = (m: string) => console.log(m);

function Child() {
  log('Child render');
  useInsertionEffect(() => { log('Child insertion create'); return () => log('Child insertion destroy'); });
  useLayoutEffect(() => { log('Child layout create'); return () => log('Child layout destroy'); });
  useEffect(() => { log('Child passive create'); return () => log('Child passive destroy'); });
  return <span ref={(el) => { log(el ? 'Child ref attach' : 'Child ref detach'); }}>child</span>;
  // block body: kuch return nahi karta. React 19 me ref callback ka return value cleanup maana jaata hai
}

export function Parent() {
  const [n, setN] = useState(0);
  log('Parent render');
  useLayoutEffect(() => { log('Parent layout create'); return () => log('Parent layout destroy'); });
  useEffect(() => { log('Parent passive create'); return () => log('Parent passive destroy'); });
  return (<><button onClick={() => setN(n + 1)}>{n}</button><Child /></>);
}
```
StrictMode **off** karke chalao. Mount par typical order: `Parent render, Child render, Child insertion create, Child ref attach, Child layout create, Parent layout create, Child passive create, Parent passive create`. Button click (update) par upar wala "Effect order, UPDATE commit" diagram dikhega. Inline callback ref har render naya hai, isliye detach/attach dono dikhte hain. Exact order React version ke saath verify karo, aur DevTools Performance trace me commit ke baad ka passive flush alag task me dikhega (2.12).

**(b) StrictMode double-invocation**

```tsx
import { StrictMode, useEffect, useState } from 'react';

let renders = 0;                                   // diagnostic only
function Probe() {
  renders++;                                       // impure: sirf double-invoke dikhane ke liye
  const [s] = useState(() => { console.log('initializer'); return 0; });   // dev StrictMode: 2 baar
  useEffect(() => {
    console.log('effect mount');
    return () => console.log('effect cleanup');    // dev: mount ▸ cleanup ▸ mount
  }, []);
  console.log('render count', renders, s);
  return null;
}
export const Demo = () => (<StrictMode><Probe /></StrictMode>);
```
Seekh: "effect do baar chala" production bug nahi, **cleanup-missing bug ka dev signal** hai (jaise WebSocket/subscription/timer cleanup). Fix cleanup me hai, StrictMode hatane me nahi (5.7).

**(c) Bailout lab: `memo`, props identity, same-state**

```tsx
import { memo, useCallback, useRef, useState } from 'react';

const Row = memo(function Row({ label, onPick }: { label: string; onPick: () => void }) {
  const n = useRef(0); n.current++;                  // diagnostic
  console.log(`Row ${label} render #${n.current}`);
  return <li onClick={onPick}>{label}</li>;
});

export function List() {
  const [count, setCount] = useState(0);
  const [, setSame] = useState('a');
  const stable = useCallback(() => {}, []);          // identity stable → memo kaam karega
  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>re-render parent ({count})</button>
      <button onClick={() => setSame('a')}>setState(same value)</button>   {/* eager bailout: aksar kuch nahi */}
      <Row label="stable" onPick={stable} />
      <Row label="inline" onPick={() => {}} />          {/* naya function har render: memo bekaar, Row re-render */}
    </>
  );
}
```
Dekhoge: `stable` Row parent re-render par skip, `inline` Row nahi. Same-value `setState` par aksar render hi nahi hota. Ye measure kar ke samjho, assume mat karo.

**(d) Profiler (production-safe tareeka)**

```tsx
import { Profiler, type ProfilerOnRenderCallback } from 'react';

const onRender: ProfilerOnRenderCallback = (id, phase, actualDuration, baseDuration, startTime, commitTime) => {
  if (actualDuration < 16) return;                    // sirf slow commits
  navigator.sendBeacon('/rum/react-commit', JSON.stringify({
    id, phase,                                        // 'mount' | 'update' | 'nested-update'
    actualMs: Math.round(actualDuration),             // is update me render ka asli time (bailouts ke baad)
    baseMs: Math.round(baseDuration),                 // poora re-render ka estimated worst-case
    commitAt: Math.round(commitTime),
  }));
};
export const Tracked = ({ children }: { children: React.ReactNode }) => (
  <Profiler id="OrdersTable" onRender={onRender}>{children}</Profiler>
);
```
Profiler production build me default disabled hota hai. Profiling build (`react-dom/profiling`) alag bundle alias chahta hai, aur overhead hai, isliye sampled/staging me use karo. `actualDuration ≪ baseDuration` matlab memoization/bailouts kaam kar rahe hain.

**(e) `useLayoutEffect` sahi jagah: measure-before-paint (tooltip)**

```tsx
import { useLayoutEffect, useRef, useState } from 'react';

export function Tooltip({ anchor, children }: { anchor: HTMLElement | null; children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);
  const [pos, setPos] = useState<{ top: number; left: number } | null>(null);

  useLayoutEffect(() => {                              // paint se pehle: user ko flicker/pehla galat position nahi dikhta
    if (!anchor || !ref.current) return;
    const a = anchor.getBoundingClientRect();          // forced layout (2.5): ek hi baar, bounded
    const t = ref.current.getBoundingClientRect();
    setPos({ top: a.bottom + 8, left: Math.max(8, a.left + a.width / 2 - t.width / 2) });   // sync re-render, paint se pehle
  }, [anchor]);

  return (
    <div ref={ref} role="tooltip" style={{ position: 'fixed', visibility: pos ? 'visible' : 'hidden', ...pos }}>
      {children}
    </div>
  );
}
```
Modern alternatives: popover API + CSS anchor positioning (browser support verify). Layout effect me heavy kaam ya network kabhi nahi: wo paint rokta hai.

### 6. Real Enterprise Production Scenarios

- **React 18 StrictMode rollout**: websocket connect/disconnect double-fire, analytics double events (sirf dev). Root cause: cleanup missing ya side effect render/effect me idempotent nahi.
- **Controlled input lag (INP)**: har keystroke par bada tree render+commit (2.8). Fix: state neeche push (5.1(c)), transitions (5.8), virtualization.
- **Effect cascades**: effect → setState → render → effect → setState: har hop ek extra render+commit. Derived state ko render me compute karo (5.7).
- **Context provider storm**: provider value inline object → saare consumers har render re-render (5.10).
- **Hydration mismatch**: impure render (`Date.now()`, `window` checks) → server/client output alag (→ 7.x).
- **Long commit**: ek baar me hazaron DOM mutations (table sort) = long task. Chunking possible nahi (commit sync), isliye data/virtualization strategy.
- **Fetch-in-effect races**: unmount ke baad response aa kar stale state set karta hai. `AbortController` cleanup (5.7).

### 7. Common Implementation Mistakes

- Dev me "effect do baar" dekh kar StrictMode hata dena.
- Render me side effect (fetch, analytics, subscription, mutation).
- `useLayoutEffect` ko data fetch/heavy compute ke liye use karna (paint block).
- Maan lena ki `console.log` render count = DOM update count.
- Cleanup na likhna ya asymmetric cleanup (subscribe vs unsubscribe mismatch).
- `useEffect` se derived state sync karna (extra render pass).
- Sibling effects ke relative order par depend karna.
- Bailout ke liye sirf `memo` lagana jab props me inline objects/functions hon.
- Layout effect me state set karke infinite loop (dependency/cond guard bhoolna).

### 8. Performance Implications

- **Do cost centres**: render (component code + reconciliation) aur commit (DOM ops), phir browser ka style/layout/paint (2.4–2.7). `Profiler.actualDuration` render side batata hai, DOM cost ke liye Performance trace chahiye (2.12).
- **Sync-lane interaction ka INP mapping (2.8)**: *processing duration* = tumhara handler + React render + commit (sync lanes me), *presentation delay* = browser pipeline. Transitions render ko chhote tasks me todte hain.
- Extra commits (effect cascades, layout-effect setState) = extra render+commit before/after paint.
- Layout effects paint block karte hain. Passive effects ka bada batch next frame ke baad bhi main thread occupy kar sakta hai (long task).
- Bailout hit-rate = real optimization. React 19.2 Performance Tracks (5.12) ke Components track me dikhta hai kaun se components chale.
- StrictMode ka double render sirf dev cost hai. Dev perf numbers par optimize mat karo.

### 9. Security Implications

- **Render-phase side effects + double invocation**: analytics/PII events duplicate ya dev/staging me leak.
- **Effects ke cleanup me secrets/timers/connections leak** (open sockets with auth tokens). Unmount par close karo.
- **Async effect TOCTOU** (2.6 jaisa): authorization/state check ke baad `await` ke beech state badal sakta hai. Server-side enforcement; client check UX hai.
- **Error boundaries aur logging**: error message/stack/props me PII ya tokens hote hain. Logging me redact karo (→ 13.x).
- `dangerouslySetInnerHTML` commit me DOM me jaata hai: sanitize + CSP + Trusted Types (→ 11.2).
- StrictMode security tool nahi hai.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Subscribe to external store | `useSyncExternalStore` vs `useEffect`+state | Tear-free, sync read vs manual sync (5.10) |
| Derived value | Compute in render / `useMemo` vs effect+state | Render compute = no extra pass |
| User-event logic | Event handler vs effect | Handler = exact cause, effect = sync with external system |
| Measure/position | `useLayoutEffect` / CSS anchor positioning / `ResizeObserver` | Layout effect blocks paint, CSS declarative |
| Skip work | `memo` / structure (5.1) / React Compiler (5.12) | Manual vs automatic |
| Force sync flush | `flushSync` / transitions | Escape hatch vs scheduling (5.6, 5.8) |

### 11. Best Practices & When NOT to Use Them

- Render pure. Effects sirf external systems ke sync ke liye, aur hamesha symmetric cleanup.
- Derived state render me. User-triggered kaam event handler me.
- StrictMode dev me hamesha on. Profiler/Performance Tracks se measure karo (5.12).
- `useLayoutEffect` sirf paint-se-pehle measurement/mutation ke liye, chhota aur bounded.
- **Kab NOT**: `flushSync` routine me; `memo` har component par; layout effect non-visual kaam ke liye; StrictMode band karke bug "fix" karna; micro-optimization bina Profiler/trace ke.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "React separates updating the UI into a render phase and a commit phase. In the render phase React calls my components, reconciles children and computes what needs to change; it has to be pure because it's interruptible and may run several times or be discarded, and in StrictMode development React deliberately double-invokes it to expose impurity. The commit phase is synchronous and atomic: it applies DOM mutations, swaps the current tree, runs layout effects and attaches refs, all before the browser paints, and then passive effects run afterwards, with all cleanups first and then all setups, children before parents, though React may flush them synchronously after discrete events. A component re-renders when its own state or context changes, or when its parent hands it a new props object, and React skips work through bailouts: whole-subtree skipping using childLanes, props identity checks, eager state comparison, and memo. That's why moving state down or passing content as children is often better than memoizing everything. For performance I separate render cost from commit cost and then from the browser's style, layout and paint cost, measure each with the Profiler and traces, avoid effect cascades by deriving state during render, and treat the StrictMode double effect as a signal that my cleanup is missing, never as something to turn off."

**Likely follow-ups**: *Why can render run twice? What exactly happens in each commit sub-phase? `useEffect` vs `useLayoutEffect` timing relative to paint? Why does a child re-render even if props are equal? What's the order of effects between parent and child? What's an effect cascade and how do you avoid it?*

### 13. Official Documentation & Further Reading

- react.dev: "Render and Commit", "Keeping Components Pure", "You Might Not Need an Effect", `StrictMode`, `Profiler`, `useLayoutEffect`
- React source: `ReactFiberCommitWork.js`, `ReactFiberBeginWork.js` (`bailoutOnAlreadyFinishedWork`), `ReactFiberWorkLoop.js`, `scheduler` package (`Scheduler.js`)
- Chrome Developers: React Performance Tracks / DevTools Profiler docs (→ 5.12, 2.12)
- Jake Archibald, "Tasks, microtasks, queues and schedules" (commit/passive timing ke saath 2.6 ka model)

---

## 5.4 Reconciliation: Diffing Heuristics, Keys, the List Algorithm, and State Preservation

### 1. Detailed Conceptual Explanation

**Reconciliation** = React ke paas purane child fibers hain aur parent ne naye child elements return kiye hain. Decide karna hai: kaunsa fiber **reuse + update**, kaunsa **naya create**, kaunsa **delete**, kaunsa **move**. Ye kaam parent fiber ke `beginWork` me `reconcileChildren` karta hai (5.2).

**Generic tree-diff O(n³)** hota hai, UI ke liye bahut mehenga. React do heuristics se **O(n)** me kaam chalata hai:
1. **Alag `type` = alag subtree.** `<div>` → `<span>`, ya `<A/>` → `<B/>`: purana subtree poora tear down (state gone, effects cleanup, DOM removed), naya subtree scratch se mount.
2. **`key` stable identity ka hint hai, siblings ke beech.** Same parent ke children me key match = same item.

Teesri implicit baat: diff **sirf same level par** hota hai. Element ek parent se dusre parent me jaye to React use "move" nahi, **unmount + mount** samajhta hai.

**Identity = (parent, type, key/position).** Fiber par state aur DOM node attached hain, to state tabhi bachti hai jab identity same rahe. Table:

| Next render me | Result |
|---|---|
| Same position, same `type`, same key | **Update**: props badle, state + DOM node reuse |
| Same position, `type` badla | **Remount**: state gone, effects cleanup + re-run |
| Same type, `key` badli | **Remount** (isi se state reset karte hain) |
| Component dusre parent/depth me chala gaya | **Remount** |
| Host element same (`div`) | DOM node reuse, sirf badli hui attributes update |

**Position-based identity**: unkeyed children ki identity unke index se hoti hai. `{cond && <A/>}` jab false hota hai to `false` bhi us index ka slot occupy karta hai. Isliye `[false, <B/>]` aur `[<A/>, <B/>]` me `B` ki position same rehti hai aur B ki state bachti hai. Lekin `cond ? <div><Input/></div> : <Input/>` me depth/type badal gaya, to Input remount hota hai.

**`reconcileChildFibers` ke cases**:
- **Single element**: old siblings me same key dhundo. Key + type match → reuse (baaki siblings delete). Warna sab delete, naya create.
- **Text** (string/number), **portal**, **iterable/array**.
- `null/false/true/undefined`: kuch render nahi hota, lekin arrays me index slot rehta hai.

**Array algorithm (`reconcileChildrenArray`), teen passes**:
1. **Prefix pass**: new aur old list ek saath index se chalo jab tak key match ho (ya dono unkeyed same-position). Jahan mismatch, ruko.
2. **Boundary cases**: new list khatam → baaki old delete. Old khatam → baaki new create.
3. **Map pass**: bachey hue old fibers ko `Map` collection me (key, ya key na ho to index → fiber) daalo. Baaki new children ke liye map se fiber utha kar reuse karo, warna create. Har reused fiber par `placeChild(newFiber, lastPlacedIndex, newIndex)`: agar `oldIndex < lastPlacedIndex` to fiber **move** hota hai (Placement flag), warna `lastPlacedIndex = oldIndex`. Map me jo bacha wo delete.

**Is algorithm ka asymmetry** (interview favorite): `[A,B,C,D] → [B,C,D,A]` = **1 move** (A ko end me). `[A,B,C,D] → [D,A,B,C]` = **3 moves** (D ka oldIndex bada hai, to A, B, C teeno "peeche" maane jaate hain). React longest-increasing-subsequence nahi use karta (Vue 3, Inferno karte hain). Simplicity aur predictability ka trade-off.

**Keys ke rules**: siblings ke beech unique, data ke saath stable (same item = same key har render), render me generate nahi (`Math.random()`/`Date.now()` har render remount karta hai), index sirf tab jab list static ho (reorder/insert/delete nahi). Key `props` me pass nahi hoti. Key **state reset** ka tool bhi hai: `<Profile key={userId} />`.

**Dev warnings**: missing key, duplicate key. React 19 + automatic runtime me `{...props}` ke andar `key` spread hone par warning aati hai (verify).

**DOM-level asar**: React move ke liye existing node par `insertBefore` karta hai. DOM node ko move karne se kuch state reset ho sakti hai: `iframe` reload, CSS animation restart, focus/selection loss, video playback. Isiliye stable key sirf React state nahi, DOM state ke liye bhi zaroori hai (2.5, 2.7).

**Component type identity** = function reference equality. Parent ke andar component define karna, ya render me HOC apply karna (`withX(Comp)`), har render naya type deta hai → har render remount.

### 2. Why the Concept Exists

- Generic tree edit-distance algorithms O(n³) hain (1000 nodes ≈ 10⁹ operations), UI re-render ke liye impossible.
- React ki heuristics ek observation par bani: real UIs me same-type components same subtree hote hain, aur lists me developer ke paas stable IDs hote hain.
- Keys isliye explicit hain kyunki React data ki identity *guess* nahi kar sakta. Index fallback unreliable hai jab list reorder hoti ho.
- Simple algorithm = predictable cost, aur kam code/bundle. Vue 3/Inferno minimal-moves ke liye LIS use karte hain, lekin complexity badhti hai.

### 3. Internal Working & Execution Flow

1. Parent ka `beginWork` apne component/host ka output `nextChildren` leta hai aur `reconcileChildren(current, wip, nextChildren)` call karta hai.
2. **Mount**: `current === null` → `mountChildFibers` (`shouldTrackSideEffects = false`): koi Placement flag nahi lagta. Poora subtree detached build hota hai aur sirf top par ek Placement hota hai (5.2).
3. **Update**: `reconcileChildFibers` (`shouldTrackSideEffects = true`). Reuse = `useFiber` → `createWorkInProgress(existing, newProps)`. Naye fibers par `Placement` flag, deletions parent ki `deletions` array me (`ChildDeletion` flag).
4. **Commit** (5.3): Placement par React `getHostSibling` se agla stable host sibling dhundta hai aur `insertBefore`/`appendChild` karta hai. Deletions parent ke mutation step me processed (unmount effects, ref detach, DOM remove).
5. **Dev**: duplicate/missing key warnings `warnForMissingKey`/`warnOnInvalidKey` se.
6. **Fast Refresh (dev)** component "families" remap karta hai taaki edit par state bache. Production me ye logic nahi hai.

### 4. ASCII Diagrams

```
 Heuristics
 type badla?   <div><Counter/></div>  ──►  <span><Counter/></span>   ⇒ poora subtree remount (Counter ki state gone)
 same type?    <Counter a=1/>          ──►  <Counter a=2/>            ⇒ update, state bachi
 key badli?    <Profile key="u1"/>     ──►  <Profile key="u2"/>       ⇒ remount (intentional reset)
```
```
 Keyed move walk-through   old = [A B C D]    new = [D A B C]
 prefix pass: new[0]=D vs old[0]=A  → key mismatch, ruko
 map = {A:0, B:1, C:2, D:3}, lastPlacedIndex = 0
 D: oldIndex 3 ≥ 0 → no move, lastPlacedIndex = 3
 A: oldIndex 0 < 3 → MOVE         B: 1 < 3 → MOVE         C: 2 < 3 → MOVE      ⇒ 3 moves (optimal: 1)

 old = [A B C D]    new = [B C D A]
 B: 1 ≥ 0 → lastPlaced 1 · C: 2 → 2 · D: 3 → 3 · A: 0 < 3 → MOVE               ⇒ 1 move
```
```
 Position identity
 [ false , <B/> ]  ⇄  [ <A/> , <B/> ]     B dono me index 1 par: state preserved
 cond ? <div><Input/></div> : <Input/>    depth badli ⇒ Input remount
```

### 5. Production-Grade Code Examples

**(a) List-diff planner (React ke algorithm ka mirror, khud test karo)**

```ts
type Op =
  | { type: 'keep' | 'move' | 'insert' | 'delete'; key: string };

export function planListUpdate(oldKeys: string[], newKeys: string[]) {
  const ops: Op[] = [];
  let i = 0;
  while (i < oldKeys.length && i < newKeys.length && oldKeys[i] === newKeys[i]) {   // pass 1: prefix
    ops.push({ type: 'keep', key: newKeys[i] }); i++;
  }
  if (i === newKeys.length) {                                    // new khatam: baaki old delete
    for (let j = i; j < oldKeys.length; j++) ops.push({ type: 'delete', key: oldKeys[j] });
    return summarize(ops);
  }
  if (i === oldKeys.length) {                                    // old khatam: baaki new insert
    for (let j = i; j < newKeys.length; j++) ops.push({ type: 'insert', key: newKeys[j] });
    return summarize(ops);
  }
  const remaining = new Map<string, number>();                   // pass 3: key → old index
  for (let j = i; j < oldKeys.length; j++) remaining.set(oldKeys[j], j);
  let lastPlaced = i;
  for (let j = i; j < newKeys.length; j++) {
    const k = newKeys[j];
    const oldIdx = remaining.get(k);
    if (oldIdx === undefined) { ops.push({ type: 'insert', key: k }); continue; }
    remaining.delete(k);
    if (oldIdx < lastPlaced) ops.push({ type: 'move', key: k });  // peeche reh gaya: move
    else { lastPlaced = oldIdx; ops.push({ type: 'keep', key: k }); }
  }
  for (const k of remaining.keys()) ops.push({ type: 'delete', key: k });
  return summarize(ops);
}

const summarize = (ops: Op[]) => ({
  ops,
  moves: ops.filter((o) => o.type === 'move').length,
  inserts: ops.filter((o) => o.type === 'insert').length,
  deletes: ops.filter((o) => o.type === 'delete').length,
});

console.log(planListUpdate(['A','B','C','D'], ['B','C','D','A']).moves);   // 1
console.log(planListUpdate(['A','B','C','D'], ['D','A','B','C']).moves);   // 3
console.log(planListUpdate(['A','B','C'], ['Z','A','B','C']));             // 1 insert, kuch move nahi
```
Ye real React source ka simplified model hai: unit tests ke through apne list-heavy UIs me "kitne DOM moves" predict kar sakte ho.

**(b) State bleed lab: `key=index` vs `key=id`**

```tsx
import { useState } from 'react';

function Row({ label }: { label: string }) {
  const [draft, setDraft] = useState('');                    // row-local state
  return (
    <li>
      <b>{label}</b> <input value={draft} onChange={(e) => setDraft(e.target.value)} />
    </li>
  );
}

export function KeyLab() {
  const [items, setItems] = useState(['A', 'B', 'C']);
  const [mode, setMode] = useState<'id' | 'index'>('id');
  return (
    <>
      <button onClick={() => setItems(['Z', ...items])}>prepend Z</button>
      <button onClick={() => setItems([...items.slice(-1), ...items.slice(0, -1)])}>move last → first</button>
      <button onClick={() => setMode((m) => (m === 'id' ? 'index' : 'id'))}>key = {mode}</button>
      <ul>
        {items.map((it, i) => <Row key={mode === 'id' ? it : i} label={it} />)}
      </ul>
    </>
  );
}
```
Experiment: Row "A" ke input me "hello" likho → **prepend Z**. `key=id` me "hello" A ke saath rehta hai. `key=index` me "hello" position 0 par rehta hai, jo ab **Z** ki row hai (state bleed). Console me `new MutationObserver(r => console.log(r.length)).observe(ul, { childList: true })` lagao aur "move last → first" par moves count compare karo (exact record counts browser-dependent, relatively compare karo).

**(c) Key se intentional state reset (effect se nahi)**

```tsx
// ❌ effect se reset: ek render stale state ke saath commit hota hai, phir effect, phir re-render
function EditorBad({ docId }: { docId: string }) {
  const [text, setText] = useState('');
  useEffect(() => { setText(''); }, [docId]);
  return <textarea value={text} onChange={(e) => setText(e.target.value)} />;
}

// ✅ key: naya docId = naya instance, state automatically fresh
function Editor() { const [text, setText] = useState(''); return <textarea value={text} onChange={(e) => setText(e.target.value)} />; }
export const Page = ({ docId }: { docId: string }) => <Editor key={docId} />;
```
Remount cost (effects + DOM) hota hai, isliye bada expensive subtree par soch kar use karo, ya state ko lift/derive karo.

**(d) Remount traps: component inside component, HOC in render**

```tsx
import { useEffect, useState } from 'react';

function useMountLog(name: string) {
  useEffect(() => { console.log(name, 'MOUNT'); return () => console.log(name, 'UNMOUNT'); }, [name]);
}

// ❌ Inner har render naya function = naya type = har keystroke par remount (focus loss!)
export function Parent() {
  const [text, setText] = useState('');
  const Inner = () => { useMountLog('Inner'); return <input defaultValue="x" />; };
  return (<><input value={text} onChange={(e) => setText(e.target.value)} /><Inner /></>);
}

// ✅ module scope par define karo
function InnerOk() { useMountLog('InnerOk'); return <input defaultValue="x" />; }
export function ParentOk() {
  const [text, setText] = useState('');
  return (<><input value={text} onChange={(e) => setText(e.target.value)} /><InnerOk /></>);
}
// HOC: const Enhanced = withTheme(Comp) module scope par, render ke andar kabhi nahi
```

**(e) Stable keys + duplicate guard (dev/CI)**

```ts
// Client-created items: ID creation time par, render me nahi
export const newTodo = (title: string) => ({ id: crypto.randomUUID(), title });

// Dev/test guard: duplicate keys React ko undefined behaviour me dalte hain
export function assertUniqueKeys<T>(items: T[], getKey: (x: T) => string, where: string) {
  if (process.env.NODE_ENV === 'production') return;
  const seen = new Set<string>();
  for (const it of items) {
    const k = getKey(it);
    if (seen.has(k)) throw new Error(`[${where}] duplicate key "${k}"`);
    seen.add(k);
  }
}
```
```tsx
import { Fragment } from 'react';
// Table row-groups: keyed Fragment (short <> syntax key nahi leta)
rows.map((g) => (
  <Fragment key={g.id}>
    <tr><th>{g.title}</th></tr>
    {g.items.map((i) => <tr key={i.id}><td>{i.name}</td></tr>)}
  </Fragment>
));
```
Lint: `react/jsx-key`, `react/no-array-index-key`, `react/no-unstable-nested-components`.

### 6. Real Enterprise Production Scenarios

- **Editable data grids**: index keys + sort/filter = ek user ki typed value dusre row me. Business impact: galat entity update.
- **Chat/feeds me prepend**: index keys se har row update hoti hai (scroll/animation/state bleed). Stable message IDs.
- **Drag-and-drop reorder (dnd-kit)**: moves se iframe/video/input focus reset. Large moves ko "move to front" asymmetry se bachao ya DOM-state-heavy items ko reorder me stable rakho.
- **Tabs/wizards**: `key={step}` se reset, ya state lift karke preserve. Product decision hai.
- **Remount storms**: inline components, `connect()`/HOC render me, `React.lazy` render me → har render effects re-run + network calls.
- **Animation libraries** (framer-motion `AnimatePresence`) stable keys par depend karte hain.
- **Route-level `key={location.pathname}`** state reset ke liye. Next.js layouts navigation me state preserve karte hain (→ 7.x).
- **Server-driven UI/CMS lists**: duplicate IDs from backend data → missing/duplicate rows.

### 7. Common Implementation Mistakes

- `key={index}` on reorderable/filterable/editable lists.
- `key={Math.random()}`/`Date.now()`/`crypto.randomUUID()` render me.
- Duplicate keys, key galat element par (`map` ke andar child par, wrapper par nahi).
- Key ko object banana (stringify hokar `"[object Object]"` sab ka same).
- Short fragment `<>` me key dene ki koshish.
- Components render ke andar define karna, HOC in render.
- Conditional wrappers se tree depth badalna aur state loss ka surprise.
- Maan lena ki cross-parent move state preserve karega.
- Key ko prop ki tarah child me padhna (`props.key` undefined).
- Efficient moves ki ummeed (front-insert/move-to-front ki asymmetry ignore).

### 8. Performance Implications

- Reconcile cost O(n) per list (prefix + map). Map pass me allocation hota hai, bahut badi lists (10k+) me virtualization (→ 6.15).
- **Remount cost** = fibers allocate + effects cleanup/setup + DOM create + style/layout/paint (2.4–2.7). Update se kai guna mehenga.
- DOM moves = `insertBefore`: layout invalidation (2.5), aur iframe/video/animation resets. Sorting UIs me moves ko minimize karne ke liye server-side sort ya pagination.
- Index key lists me prepend par n updates (har row ke props badlte) vs id key me 1 insert.
- `React.memo` rows + stable keys saath me best: sirf badli hui rows render hoti hain.
- Key reset ka use bade subtree par expensive. Chhote form par theek.

### 9. Security Implications

- **State bleed = business/security bug**: index keys par wrong-row form state ya wrong-entity submit (galat user ko approve/delete). Integrity issue hai, sirf UX nahi.
- **Duplicate keys** par React items drop ya duplicate kar sakta hai. Attacker-controlled IDs se rows chhupana (UI integrity). IDs server-generated/validated rakho.
- **Remount = effects re-run**: har remount par fetch/auth-refresh/analytics dobara, request amplification ya token refresh storms. Rate limits.
- Remount par unsaved sensitive input (OTP, draft) gayab hona, ya lingering data jahan reset chahiye tha (logout par `key` se saari user state reset karna ek useful pattern hai).
- Keys ko authorization boundary mat banao; ye sirf rendering identity hai.

### 10. Alternatives & Architectural Trade-Offs

| Approach | How | Trade-off |
|---|---|---|
| React (prefix + `Map` + lastPlacedIndex) | Simple, O(n) | Move-to-front worst case |
| Vue 3 / Inferno / ivi | Longest increasing subsequence | Minimal moves, zyada code |
| Solid `<For>` | Reference-keyed, fine-grained | Items identity by reference, no vdom diff |
| Svelte keyed `each` | Compiled keyed diff | Compiler-specific |
| Angular `@for` with `track` | `track` mandatory | Explicit identity, template syntax |
| Lit `repeat` | Directive, keyed | Opt-in |
| Virtualization | Render only visible window | Complexity (a11y, find-in-page) |

Animation of moves: FLIP (2.7) ya View Transitions keyed lists ke saath achhe chalte hain.

### 11. Best Practices & When NOT to Use Them

- Keys **data se**: database/server IDs ya create-time UUID. Composite key jab zarurat ho.
- Reset chahiye to `key`, preserve chahiye to tree shape stable rakho (conditional wrappers avoid).
- Components module scope par. Lint rules CI me.
- Heavy reorder UIs me move cost measure karo (2.12), aur virtualization consider karo.
- **Kab NOT**: index key sirf static, never-reordered list me; `key` reset trick bade subtree par bina soche; keys ko "performance trick" samajh kar har jagah mat lagao (single static child par zarurat nahi).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Reconciliation decides, for each parent, which of the old child fibers to reuse, create, move or delete, and React makes it linear-time with two heuristics instead of a general tree diff: elements of different types produce different subtrees, so a type change tears down and rebuilds everything below it, and keys give stable identity among siblings. A fiber's identity is its parent, its type and its key or position, and state lives on the fiber, so state survives exactly when identity survives. For arrays React walks the old and new lists together while keys match, then puts the remaining old fibers in a map keyed by key, reuses what it finds, and marks a fiber as moved only if its old index is lower than the last placed index, which makes moving an item to the end cheap and moving one to the front cost several moves. That's why keys must be unique among siblings and stable per data item, not indexes or random values: index keys on reorderable lists cause state bleed between rows, and random keys remount everything on every render. The same model explains the classic remount bug of defining a component inside another component, since every render creates a new type. I use keys deliberately to reset state, I keep tree shape stable when I want state preserved, and I treat identity bugs as correctness and sometimes security problems, because a form's state landing on the wrong row can submit the wrong entity."

**Likely follow-ups**: *Why does React need keys? What happens if you use the index as a key? Why does moving an item to the front cost more than to the end? How can you reset a component's state without an effect? Why does a component defined inside another component lose state? Does React preserve state across parents?*

### 13. Official Documentation & Further Reading

- react.dev: "Preserving and Resetting State", "Rendering Lists", "Rules of React" (keys, purity)
- React legacy docs: "Reconciliation" (heuristics)
- React source: `ReactChildFiber.js` (`reconcileChildrenArray`, `placeChild`)
- Vue 3 renderer docs/source for LIS comparison; Inferno diff notes

---

## 5.5 Hooks Internals: Dispatcher, Hook Linked List, `useState`/`useReducer` Queues, Rebasing, and Stale Closures

### 1. Detailed Conceptual Explanation

**Hooks positional hain.** React kisi hook ko naam se nahi, **call order (index)** se pehchanta hai. Function component ke har render me hooks ek fixed sequence me call hone chahiye, kyunki React unhe **linked list** me store karta hai.

**Data structure**: `fiber.memoizedState` = hooks ki singly linked list ka head. Har hook object:

```
{ memoizedState, baseState, baseQueue, queue, next }
```
- `memoizedState`: hook ki current value (useState: state; useMemo: `[value, deps]`; useRef: `{ current }`; effects: effect object).
- `queue`: `useState`/`useReducer` ka update queue (`pending` circular list, `dispatch`, `lastRenderedReducer`, `lastRenderedState`).
- `baseState`/`baseQueue`: rebasing ke liye (neeche).

**Dispatcher**: `useState` asal me ek forwarder hai: `dispatcher.useState(...)`. React render shuru karne se pehle shared internals me dispatcher set karta hai (`HooksDispatcherOnMount`, `OnUpdate`, `OnRerender`) aur render ke baad `ContextOnlyDispatcher` set karta hai jo har hook par "**Invalid hook call**" throw karta hai. React 19 me shared internals ka slot `H` hai (pehle `ReactCurrentDispatcher.current`; naming verify karo).

Isse "Invalid hook call" ke teen asli reasons samajh aate hain: (1) hook render ke **bahar** call hua, (2) rules ka violation, (3) **do React copies**: `react-dom` ne dispatcher *apni* React copy par set kiya, component ne *dusri* copy ke `useState` ko call kiya jahan dispatcher `null` hai (5.1 ka dedupe/singleton).

**Rules of Hooks ka implementation reason**: update render me React `updateWorkInProgressHook` se purane hook list me `currentHook = currentHook.next` karke **position se** pair karta hai. Conditional/loop me hook ka count ya order badla to hook ki state doosre hook ko mil jati hai ("Rendered more/fewer hooks than during the previous render"; dev me "change in the order of Hooks" warning).

**Har hook ka mechanism**:

| Hook | Kya store hota hai | Note |
|---|---|---|
| `useState` | `useReducer` + `basicStateReducer` (action function ho to `action(state)`, warna `action`) | Setter identity stable (fiber+queue par bound) |
| `useReducer` | `queue` + reducer | Dispatch stable, reducer har render me latest |
| `useMemo` | `[value, deps]` | Deps `Object.is` se compare. **Perf hint hai, semantic guarantee nahi** (React cache discard kar sakta hai) |
| `useCallback` | `[callback, deps]` | `useMemo(() => fn)` ka sugar |
| `useRef` | `{ current }` same object har render | Mutation render trigger nahi karta |
| `useContext` | Hook-list entry nahi (reads `fiber.dependencies`) | 5.10 |
| `useEffect/LayoutEffect/InsertionEffect` | Effect object (`create`, `destroy`, `deps`, tag) circular list `fiber.updateQueue.lastEffect` me | 5.7 |
| `useId`, `useSyncExternalStore`, `useTransition`, `useDeferredValue` | Apni internal state + subscriptions | 5.8, 5.10 |

**Update queue aur lanes (rebasing)**: `setState` ek **update object** banata hai: `{ lane, action, hasEagerState, eagerState, next }` aur hook queue ke circular `pending` list me daalta hai. Agle render me `updateReducer` pending ko `baseQueue` me merge karke process karta hai. Jis update ki lane **is render ki lanes me nahi** hai (kam priority), wo **skip** hota hai, aur React us point se `baseState` freeze kar deta hai aur skipped update + uske baad ke sab updates ko `baseQueue` me **clone** karta hai taaki jab kam priority render ho, to updates **dispatch order** me replay hon. Isse final state hamesha consistent rehti hai.

Example: state `'A'`. Pehle `startTransition(() => setS(x => x + '1'))` (transition lane, kam priority), phir `setS(x => x + '2')` (urgent). Urgent render sirf `'2'` apply karta hai → UI `'A2'`. Baad me transition render `baseState='A'` se `'1'` phir `'2'` replay karta hai → `'A12'`. Order dispatch wala hi.

**Closures aur "render is a snapshot"**: har render me props, state aur har function (handlers, effect callbacks) **us render ki values** capture karte hain. Isliye:
- `setCount(count + 1)` teen baar = sirf +1 (teeno same snapshot se).
- Effect `[]` deps ke saath ek baar closure capture karta hai, to `setInterval` me `count` hamesha purani value (stale closure).

Fixes: functional updater (`c => c + 1`), sahi deps, `useRef` "latest" pattern, `useEffectEvent` (5.7), `useReducer` (dispatch stable), external store.

**V8 link (Ch 1)**: closure V8 **Context** me variables capture karta hai. Ek memoized `useCallback` ka closure us render ki saari captured values (agar badi array/object ho) alive rakh sakta hai jab tak callback zinda hai (1.9 retention). Isliye long-lived callbacks/effects me bade objects capture mat karo.

**Render-phase updates**: component apne hi render ke dauran `setState` call kare (documented pattern "adjust state while rendering", `prevProps` compare ke saath) to React turant us component ko dobara render karta hai (commit se pehle), limit ~25 re-renders ("Too many re-renders"). Aksar `key` ya derive-in-render behtar hai.

**Custom hooks**: sirf functions jo hooks call karte hain. Har call site apni independent state/effects rakhta hai. Shared state chahiye to React context/store chahiye, custom hook share nahi karta.

`use(promise)`/`use(context)` (React 19) technically "hook" rules se alag hain: conditional/loop me call ho sakte hain (5.9, 5.11).

### 2. Why the Concept Exists

- **Classes ki problems**: `this` binding, logic lifecycle methods me bikhra hua (subscribe `componentDidMount` me, unsubscribe `componentWillUnmount` me), reuse ke liye HOC/render-props ka "wrapper hell".
- **Hooks (React Conf 2018, 16.8 Feb 2019)**: related logic ek jagah, composable custom hooks, plain functions.
- **Positional design ki wajah** (Sebastian Markbåge ki design notes): named hooks me name collisions aur "diamond problem", position-based me composition free aur minification safe. Cost: Rules of Hooks. Isliye lint zaroori.
- Rebasing isliye kyunki concurrent rendering me alag priority ke updates interleave hote hain aur final state deterministic honi chahiye.

### 3. Internal Working & Execution Flow

1. `renderWithHooks(current, wip, Component, props, ...)`: `wip.memoizedState = null`, `wip.updateQueue = null`, dispatcher set (`current === null || current.memoizedState === null` → mount dispatcher, warna update), `Component(props)` call.
2. **Mount**: `mountWorkInProgressHook()` naya hook object banata hai aur list ke tail me jodta hai. `mountState`: initial state (lazy initializer ek baar), `queue`, `dispatch = dispatchSetState.bind(null, fiber, queue)`.
3. **Update**: `updateWorkInProgressHook()` current fiber ki list se **agla hook clone** karta hai (position pairing). Count mismatch → error.
4. **`dispatchSetState(fiber, queue, action)`**: `lane = requestUpdateLane(fiber)` (5.6) → update object → **eager state**: agar fiber par koi pending work nahi, `lastRenderedReducer(lastRenderedState, action)` abhi compute karo; `Object.is` equal → update schedule hi nahi (bailout). Warna queue me enqueue + `scheduleUpdateOnFiber`.
5. **Render**: `updateReducer` queue process, rebasing, new state; agar `!Object.is(new, old)` → `markWorkInProgressReceivedUpdate()` (didReceiveUpdate = true).
6. Render ke baad dispatcher `ContextOnlyDispatcher`, hook count sanity check, aur agar render-phase update hua tha to dobara loop.
7. Dev me hook types ke index-wise names track hote hain taaki order violations par readable warning mile.

### 4. ASCII Diagrams

```
 fiber.memoizedState ─► [hook#1 useState] ─► [hook#2 useMemo] ─► [hook#3 useEffect] ─► null
                         memoizedState=0      [value,deps]         effect obj
                         queue.pending ◄── update { lane, action, next } (circular)
```
```
 Dispatcher switch
 before render      : ContextOnlyDispatcher  → hook call = "Invalid hook call"
 renderWithHooks()  : mount → HooksDispatcherOnMount | update → HooksDispatcherOnUpdate
 after render       : ContextOnlyDispatcher
 (do React copies  : react-dom ne copy-A par dispatcher set kiya, component ne copy-B ka useState call kiya → null)
```
```
 Stale closure timeline (effect deps [])
 render#1 count=0 : effect closure ── captures count=0 ──┐
 render#2 count=1 : (effect re-run nahi hua)             │ setInterval hamesha 0 dekhta hai
 render#3 count=2 :                                      ┘
```
```
 Rebasing   base 'A'
 updates (dispatch order):  [ +'1' (transition) ,  +'2' (urgent) ]
 urgent render  : skip '1', apply '2'         → UI 'A2'      baseState='A', baseQueue=[+'1', +'2'(clone)]
 transition render: replay '1','2' from 'A'   → UI 'A12'
```

### 5. Production-Grade Code Examples

**(a) Mini hooks implementation (khud chalao: `node mini-hooks.mjs`)**

```js
// mini-hooks.mjs: positional linked list + batching. Real React ka concept-model, simplified.
let fiber = null;                                   // abhi render hone wala component

function nextHook() {
  if (fiber.isMount) {                              // mount: naya hook list ke tail me
    const hook = { memoizedState: undefined, queue: [], dispatch: null, next: null };
    if (fiber.tail) fiber.tail.next = hook; else fiber.head = hook;
    fiber.tail = hook;
    return hook;
  }
  const hook = fiber.cursor;                        // update: PURANE render ke hook se position se match
  if (!hook) throw new Error('Rendered more hooks than during the previous render');
  fiber.cursor = hook.next;
  return hook;
}

export function useState(initial) {
  const hook = nextHook();
  if (fiber.isMount) hook.memoizedState = typeof initial === 'function' ? initial() : initial;
  for (const action of hook.queue.splice(0)) {      // queued updates process
    hook.memoizedState = typeof action === 'function' ? action(hook.memoizedState) : action;
  }
  const f = fiber;
  hook.dispatch ??= (action) => { hook.queue.push(action); scheduleRender(f); };   // setter identity stable
  return [hook.memoizedState, hook.dispatch];
}

export function useMemo(factory, deps) {
  const hook = nextHook();
  const prev = hook.memoizedState;                  // [value, deps]
  if (!fiber.isMount && Array.isArray(prev) && deps.every((d, i) => Object.is(d, prev[1][i]))) return prev[0];
  const value = factory();
  hook.memoizedState = [value, deps];
  return value;
}

const scheduled = new Set();
function scheduleRender(f) {                        // batching: ek tick me ek render (microtask)
  if (scheduled.has(f)) return;
  scheduled.add(f);
  queueMicrotask(() => { scheduled.delete(f); performRender(f); });
}
function performRender(f) {
  fiber = f; f.cursor = f.head;
  try { console.log('→', f.Component(f.props)); }
  catch (e) { console.error('✖', e.message); }
  f.isMount = false; fiber = null;
}
export function mount(Component, props = {}) {
  const f = { Component, props, head: null, tail: null, cursor: null, isMount: true };
  performRender(f);
}

// ---- demo ----
let api;
function Counter() {
  const [n, setN] = useState(0);
  const double = useMemo(() => { console.log('  (compute double)'); return n * 2; }, [n]);
  api = { setN };
  return `n=${n} double=${double}`;
}
mount(Counter);                                      // → n=0 double=0
api.setN((x) => x + 1); api.setN((x) => x + 1);      // batched: ek render → n=2 double=4

let api2;
function Broken() {
  const [a, setA] = useState(0);
  if (a > 0) { useState('extra'); }                  // ❌ conditional hook
  const [b] = useState('b');
  api2 = { setA };
  return `a=${a} b=${b}`;
}
mount(Broken);                                       // → a=0 b=b
setTimeout(() => api2.setA(1), 0);                   // ✖ Rendered more hooks than during the previous render
```
Isse Rules of Hooks ka asli reason dikhta hai: conditional hook ke baad ke sab hooks ek position khisak jaate hain.

**(b) Stale closure lab + sab fixes**

```tsx
import { useEffect, useLayoutEffect, useRef, useState } from 'react';

export function StaleLab() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => console.log('❌ stale count:', count), 1000);   // deps [] → hamesha 0
    return () => clearInterval(id);
  }, []);                                       // lint exhaustive-deps yahan warn karega: sunna

  return <button onClick={() => setCount((c) => c + 1)}>count {count}</button>;   // ✅ functional update: stale nahi
}

// ✅ Fix A: latest-ref pattern
export function useLatest<T>(value: T) {
  const ref = useRef(value);
  useLayoutEffect(() => { ref.current = value; });     // commit me update (render me ref mutate nahi: purity)
  return ref;
}

// ✅ Fix B: callback + delay ke liye canonical useInterval
export function useInterval(callback: () => void, delayMs: number | null) {
  const saved = useLatest(callback);
  useEffect(() => {
    if (delayMs === null) return;
    const id = setInterval(() => saved.current(), delayMs);   // hamesha latest callback, interval reset nahi
    return () => clearInterval(id);
  }, [delayMs, saved]);
}
// ✅ Fix C (19.2+): useEffectEvent: 5.7 me deep dive
```

**(c) Rebasing demo (transition + urgent)**

```tsx
import { startTransition, useState } from 'react';

export function RebaseLab() {
  const [s, setS] = useState('A');
  console.log('render →', s);
  return (
    <button onClick={() => {
      startTransition(() => setS((x) => x + '1'));   // low priority
      setS((x) => x + '2');                          // urgent
    }}>{s}</button>
  );
}
// Console: render → A2 (urgent), phir render → A12 (transition replay). Final state dispatch order ka result hai.
```
Transition lanes ka detail 5.8 me.

**(d) State design: lazy init, derive, memo ka sahi reading**

```tsx
import { useMemo, useState } from 'react';

function Search({ items, query }: { items: string[]; query: string }) {
  const [parsed] = useState(() => expensiveParse(localStorage.getItem('prefs')));   // ✅ lazy: sirf mount par
  // ❌ useState(expensiveParse(...)): har render par chalta hai (result ignore hota hai)

  const visible = items.filter((x) => x.includes(query));     // ✅ derive in render: effect+state ki zarurat nahi
  const sorted = useMemo(() => [...visible].sort(), [visible]);   // perf hint: React cache discard kar sakta hai, correctness is par mat rakho
  return <ul>{sorted.map((x) => <li key={x}>{x}</li>)}</ul>;
}
declare function expensiveParse(s: string | null): unknown;
```
`useMemo` ko tab lagao jab calculation measurable mehengi ho ya child `memo` ya effect deps ke liye identity chahiye. Trivial calculation me memo ka compare+memory cost zyada ho sakta hai.

**(e) Hook behaviour testing (RTL)**

```tsx
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';   // example custom hook

test('functional updates batch', () => {
  const { result } = renderHook(() => useCounter(0));
  act(() => { result.current.inc(); result.current.inc(); });   // functional updater: +2
  expect(result.current.value).toBe(2);
});
```
`act()` React ki queued renders/effects ko flush karta hai (5.2).

### 6. Real Enterprise Production Scenarios

- **WebSocket/event handlers me stale state**: subscription ek baar bani, handler purani auth/role/filter dekhta hai. Latest-ref ya store-based subscription (5.10).
- **Hook libraries across micro-frontends**: duplicate React → "Invalid hook call" (singleton, → 9.x).
- **God components with 40+ hooks**: debugging aur re-render cost, split by responsibility.
- **Custom hook API stability**: design-system hooks (`useControllableState`) ki return identity/shape breaking change hai.
- **Memory retention**: memoized callbacks bade datasets capture karke leak jaise lagte hain (1.9, heap snapshot).
- **Early return before hooks** (`if (!user) return null;` upar) lint-catch hota hai, lekin legacy code me production crash.
- **Data libs (TanStack Query, Redux, Zustand)** internally `useSyncExternalStore` use karte hain (5.10), isse tearing nahi hoti.

### 7. Common Implementation Mistakes

- Hooks conditional/loop/nested function/event handler/class me call karna, ya early return ke baad.
- `useEffect` deps me jhooth (lint disable) → stale closures.
- Object/array/function deps jo har render naye bante hain (effect har render re-run).
- `setState` ke baad turant state padhna aur naya value expect karna.
- `useMemo`/`useCallback` ko correctness guarantee maanna, ya har jagah laga dena.
- Expensive initial value ko `useState(expensive())` likhna.
- Derived state ko effect se sync karna (extra render).
- State mutate karna (`arr.push`), impure reducers/updaters.
- Render me `ref.current` mutate karke logic chalana.
- Custom hook se naya object/array har render return karna (consumers ke effects trigger).

### 8. Performance Implications

- Hook cost chhota hai (linked list node + closure), asli cost **hooks ke andar ka kaam** aur **re-render scope** hai.
- `useMemo/useCallback`: har render me deps array allocation + compare + stored value memory. Fayda tab jab skip karne wala kaam ya re-render bada ho. React Compiler (5.12) isse automatic aur granular karta hai.
- Closures har render me allocate hote hain. `useCallback` sirf tab fayde me jab receiver `memo` ya effect deps me identity use kare.
- `useReducer`/functional updates dispatch ko stable rakhte hain (child props stable).
- Bahut zyada state variables ek component me: har setState poore component ko re-render karta hai. State ko un components me rakho jo use karte hain (5.1 structure trick).
- Retention (V8 Context, 1.9): bade captured objects wale long-lived callbacks.

### 9. Security Implications

- **Stale closure authorization bugs**: handler purani `role/permissions` se decision leta hai (TOCTOU, 2.6). Authorization server-side enforce karo, client sirf UX.
- **Race conditions → wrong-user data**: effect-fetch me response stale `userId` ka aa kar state set kare, aur shared screen par dusre user ka data dikhe. Cleanup me `AbortController`/ignore flag (5.7).
- **Secrets in hook state/refs** XSS se padhe ja sakte hain (fiber keys, 5.2). Tokens HttpOnly cookie/BFF me.
- **Third-party hook packages** (hundreds of tiny hooks): supply chain risk (→ 11.5). Audit/pin.
- Effects me untrusted URL se fetch (open redirect/SSRF-like client behavior) aur `eval`/`new Function` avoid.
- Logs me state/props dump karne se PII leak.

### 10. Alternatives & Architectural Trade-Offs

| Model | Idea | Trade-off |
|---|---|---|
| React Hooks | Positional, re-run every render | Rules of Hooks, stale closures, deps discipline |
| Class components | `this.state`, lifecycles | Verbose, logic split, no composition (still supported) |
| Signals (Preact signals, Solid) | Component ek baar, fine-grained subscriptions | No hook rules/stale closures, alag mental model (3.8, 10.5) |
| Vue Composition API | `setup()` ek baar, reactive refs | Dependency tracking implicit, `.value` ergonomics |
| Svelte 5 runes | Compile-time reactivity | Compiler-bound |
| External stores (Redux/Zustand/Jotai) | State React ke bahar | Subscription wiring (`useSyncExternalStore`), global-state discipline |
| State machines (XState) | Explicit states/transitions | Boilerplate, great for complex flows |

### 11. Best Practices & When NOT to Use Them

- Hooks hamesha top level par, same order. `eslint-plugin-react-hooks` on, `exhaustive-deps` ko respect karo.
- Previous state par depend karte ho to functional updater. Derive in render.
- Mutable non-render values ke liye `useRef`. Latest-callback pattern ya `useEffectEvent` (5.7).
- Complex state transitions ke liye `useReducer`. Custom hooks me cleanup aur stable return identity.
- Memoize measure ke baad. React Compiler adopt karo to manual memo kam hota hai (5.12).
- **Kab NOT**: har function par `useCallback`; `useRef` se deps bypass karke bugs chhupana; custom hook se global state manager bana lena; effect/state se derived data sync karna.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Hooks are positional: React stores a component's hooks as a linked list on its fiber and, on each render, pairs the Nth hook call with the Nth stored hook, which is the entire reason for the Rules of Hooks; a conditional hook shifts every later hook's state to the wrong slot. Under the hood the `use*` functions forward to a dispatcher that React swaps per phase, mount, update, or a context-only version that throws, which also explains the 'Invalid hook call' error when two copies of React are loaded. useState is useReducer with a built-in reducer, the setter's identity is stable, and each setState creates an update with a lane in a queue; React may compute the next state eagerly to bail out when the value is unchanged, and during render it processes the queue, skipping lower-priority updates but keeping them in a rebased queue so that, once they render, everything replays in dispatch order and the final state is consistent. Every render is a snapshot, so handlers and effects close over that render's values; that's the source of stale closures, which I fix with functional updates, honest dependencies, a latest-value ref, or useEffectEvent, rather than silencing the linter. I treat useMemo and useCallback as performance hints, not guarantees, use them where identity or cost matters, and rely on the React Compiler to do most of that automatically."

**Likely follow-ups**: *Why can't hooks be conditional? How does `useState` know which state is its own? What is the dispatcher and what causes 'Invalid hook call'? Why do stale closures happen and what are all the fixes? Is `useMemo` a guarantee? What is rebasing in the update queue?*

### 13. Official Documentation & Further Reading

- react.dev: "State as a Snapshot", "Queueing a Series of State Updates", `useState`, `useReducer`, `useMemo`, "Rules of Hooks", "Removing Effect Dependencies"
- React source: `ReactFiberHooks.js` (`renderWithHooks`, `mountState`, `updateReducer`, `dispatchSetState`)
- Dan Abramov, "A Complete Guide to useEffect" (snapshot mental model), RFC: React Hooks (design FAQ)
- `eslint-plugin-react-hooks` README

---

## 5.6 State Updates, Batching, the Event System, and `flushSync`

### 1. Detailed Conceptual Explanation

**`setState` state ko turant nahi badalta.** Ye ek **update enqueue** karta hai aur render schedule karta hai. Jis closure (snapshot) me tum ho, uska `state` variable wahi purana rehta hai (5.5).

**Update ke do forms**: value (`setX(5)`) aur updater function (`setX(c => c + 1)`). Updater **pure** hona chahiye (StrictMode me double-invoke).

**Batching**:
- React 17: sirf React event handlers ke andar batching.
- **React 18+ (`createRoot`): automatic batching**: timeouts, promises, native event handlers, kahin bhi, ek "tick" ke saare updates ek render me. Batch ki boundary scheduler ka flush hai (sync lane ke liye ek microtask, baaki ke liye scheduler task, 5.3).
- Opt-out: `flushSync`.
- `await` ke pehle aur baad ke updates aksar alag batches hote hain.

**Lane assignment (`requestUpdateLane`)**: update ki priority is par depend karti hai ki wo *kahan se* aaya:
- `startTransition` ke andar → **transition lane** (time-sliced, interruptible, 5.8).
- Native event ke andar → event type ke hisaab se: **discrete** (click, keydown, input, submit...) → **SyncLane**; **continuous** (mousemove, pointermove, scroll, wheel...) → InputContinuousLane; baaki (timers, network, promises) → **DefaultLane**; idle.
- Dhyan: Default/Sync/InputContinuous "blocking lanes" hain, in par render **time-sliced nahi** hota (yield nahi karta). Sirf transitions/retries/idle slice hote hain (version-dependent, verify). Isliye `setTimeout` ke andar ka bada setState bhi main thread block karta hai.

**Event system (React DOM)**:
- Root create hote hi React `listenToAllSupportedEvents(container)` se **root container par har supported event ke liye capture + bubble listeners** register karta hai (React 17+; pehle `document` par).
- Native event aane par: target DOM node se **fiber** nikaalta hai (`__reactFiber$` key), fiber path par `onX`/`onXCapture` props collect karta hai, **SyntheticEvent** (cross-browser wrapper, `e.nativeEvent` original) banata hai, handlers capture (upar→neeche) phir bubble (neeche→upar) order me chalata hai, sab ek batch ke andar, aur us event ki priority set karke.
- Event pooling 17 me hata di gayi (`e.persist()` no-op).
- Per-element native listeners nahi lagte. `onClick` props sirf fibers par rehte hain.

**Is design ke consequences** (interview gold):
1. **Order**: React handlers tab chalte hain jab native event **root container** tak pahunche. Matlab inner elements ke **native** listeners React handlers se *pehle* chalte hain, aur `document`/`window` ke bubble listeners *baad me*. `onClickCapture` React ke root capture listener par chalta hai, yaani native element listeners se bhi pehle.
2. **`e.stopPropagation()`** (React handler me) native propagation ko root par rok deta hai: `document`/`window` listeners nahi chalte, lekin inner native listeners pehle hi chal chuke hote hain. Inner native listener `stopPropagation()` kare to React handler **chalta hi nahi** (event root tak pahunchta nahi).
3. **Portals**: events **React tree** ke through bubble hote hain, DOM tree ke nahi. Modal (portal) ke andar ka click parent component ke `onClick` ko bhi trigger kar sakta hai.
4. Kuch events normalize hote hain: `onChange` (input fields par native `input` event), `onFocus/onBlur` (focusin/focusout, bubble karte hain), `onMouseEnter/Leave` (mouseover/out se synthesize), `onScroll` bubble **nahi** karta (17+).
5. **Passive listeners**: React root par `touchstart`, `touchmove`, `wheel` **passive** register karta hai, to React `onWheel`/`onTouchMove` me `preventDefault()` kaam nahi karta (2.10 ka passive model). Gesture/zoom control ke liye native non-passive listener ref + effect se lagao (code (c)).
6. `e.currentTarget` handler ke baad `null` ho jata hai (native behaviour). `await` ke baad use karna ho to pehle local variable me rakh lo.

**Controlled inputs**: React DOM `.value` set karta hai. Typing par `input` event, React handler chalta hai, aur event ke baad React DOM ki value ko state se match karwata hai (agar tumne state update nahi ki to value wapas reset). Discrete event hone se update **SyncLane** me hota hai aur caret jump nahi karta. Value ko async/debounced state se drive karoge to caret jump/lag aata hai.

**`flushSync(fn)`** (`react-dom`): `fn` ke andar ke updates ko **synchronously render + commit** kar deta hai, return se pehle DOM updated. Use cases: update ke turant baad DOM padhna/scroll karna, third-party imperative libs ke sath sync, print/test. Costs: batching todta hai, pending passive effects bhi flush hote hain, bada update ho to long task/INP (2.8). Lifecycle/render ke andar call karna unsupported (warning). Aksar `useLayoutEffect`/ref callback better hai.

### 2. Why the Concept Exists

- **Batching**: N setStates = N renders wasteful aur beech ki inconsistent state UI me aa jati. Ek render me final consistent state.
- **Automatic batching (18)**: React 17 me handler ke bahar (timeout/promise) har setState alag render tha, jisse inconsistent behavior aur wasted work.
- **Synthetic events + delegation**: cross-browser (IE-era) normalization, aur kam listeners. **Root delegation (17)**: multiple React versions/apps ek page par safely (`document` shared tha), embedding/gradual upgrades.
- **Event priority → lanes**: user input (typing/click) turant feel ho, background updates baad me. Ye concurrency ki foundation hai.

### 3. Internal Working & Execution Flow

1. Native `click` → root listener `dispatchDiscreteEvent`: current update priority = **Discrete**.
2. `dispatchEventForPluginEventSystem` target fiber dhundta hai aur plugins (SimpleEventPlugin, ChangeEventPlugin, EnterLeaveEventPlugin...) se synthetic events + listener list banata hai; `batchedUpdates` ke andar handlers run.
3. Handler me `setState` → `dispatchSetState` → `requestUpdateLane` priority se **SyncLane** → `scheduleUpdateOnFiber` → `markRootUpdated` + `ensureRootIsScheduled`.
4. Sync-lane work **microtask** me flush hota hai jo React ne schedule kiya (React 18.3/19 ka root-schedule microtask), aur kuch versions me event ke end par bhi (version detail, verify). Matlab handler return, JS stack khaali → **microtask checkpoint (2.6)** → React render + commit, **usi task ke andar** → phir browser ko rendering opportunity.
5. `setTimeout` ke andar `setState`: priority = Default (event nahi) → scheduler task, timer task se alag.
6. Controlled input: event ke baad `finishEventHandler` → `restoreStateIfNeeded` DOM value ko state se align.
7. **Programmatic `el.click()`** (2.6): stack khaali nahi, to microtask flush saare listeners ke baad. Native user click me React ke root listener ke baad stack khaali hota hai aur microtasks us root ke dusre listeners se pehle chal sakte hain. Ye ordering edge cases third-party code ke saath dikhte hain.

### 4. ASCII Diagrams

```
 Native event path vs React handlers (typical: createRoot(#root))
 capture:  window ▸ document ▸ body ▸ #root[React capture listener → onXCapture] ▸ ... ▸ button
 target :  button native listeners
 bubble :  button ▸ ... ▸ #root[React bubble listener → onX handlers] ▸ body ▸ document ▸ window
           └ inner native listeners PEHLE            └ document/window listeners BAAD me
```
```
 Lane by source
 click/keydown/input/submit      ─► SyncLane            (blocking, microtask flush)
 mousemove/scroll/pointermove    ─► InputContinuousLane (blocking)
 setTimeout / fetch.then / ...   ─► DefaultLane         (blocking, scheduler task)
 startTransition(...)            ─► TransitionLane      (time-sliced, interruptible)
 offscreen/idle                  ─► Idle lanes
```
```
 Batching timeline (React 18+)
 handler: setA(1); setB(2); setC(3);  ──► ek render (A,B,C saath)
 setTimeout(() => { setA(4); setB(5) }) ─► ek render (17 me do)
 async: setSaving(true); await api(); setSaving(false); setSaved(true)   ──► render #1 (before await), render #2 (after await, batched)
```

### 5. Production-Grade Code Examples

**(a) Batching + snapshot lab**

```tsx
import { useRef, useState } from 'react';

export function BatchLab() {
  const [count, setCount] = useState(0);
  const renders = useRef(0); renders.current++;                     // diagnostic only
  console.log(`render #${renders.current}, count=${count}`);

  const bad = () => { setCount(count + 1); setCount(count + 1); setCount(count + 1); };               // +1 (same snapshot)
  const good = () => { setCount((c) => c + 1); setCount((c) => c + 1); setCount((c) => c + 1); };     // +3
  const timer = () => setTimeout(() => { setCount((c) => c + 1); setCount((c) => c + 1); }, 0);        // 18: ek render, 17: do
  const snapshot = () => { setCount(count + 1); console.log('abhi bhi purani value:', count); };

  return (
    <div>
      <button onClick={bad}>+1 (bad)</button> <button onClick={good}>+3 (good)</button>
      <button onClick={timer}>timer +2</button> <button onClick={snapshot}>snapshot</button> <b>{count}</b>
    </div>
  );
}
```

**(b) Event order lab (khud verify karo)**

```tsx
import { useEffect, useRef } from 'react';

export function OrderLab() {
  const btn = useRef<HTMLButtonElement>(null);
  useEffect(() => {
    const ac = new AbortController(); const { signal } = ac;
    const log = (n: string) => () => console.log(n);
    btn.current!.addEventListener('click', log('native: button'), { signal });
    document.getElementById('root')!.addEventListener('click', log('native: #root (React ke baad register hua)'), { signal });
    document.body.addEventListener('click', log('native: body'), { signal });
    document.addEventListener('click', log('native: document'), { signal });
    return () => ac.abort();                                         // cleanup contract (2.10)
  }, []);
  return (
    <div onClickCapture={() => console.log('React: div capture')}>
      <button ref={btn} onClick={() => console.log('React: button bubble')}>go</button>
    </div>
  );
}
```
Typical order: `React: div capture` → `native: button` → `React: button bubble` → `native: #root` → `native: body` → `native: document`. Agar React handler me `e.stopPropagation()` lagao to `body`/`document` wale logs gayab, lekin `native: button` pehle hi ho chuka. Container par React se *pehle* register hue listeners ka order alag hoga, apne app me verify karo.

**(c) React `onWheel` passive problem: native non-passive listener**

```tsx
import { useEffect, useLayoutEffect, useRef, type RefObject } from 'react';

export function useNonPassiveWheel(ref: RefObject<HTMLElement | null>, handler: (e: WheelEvent) => void) {
  const latest = useRef(handler);
  useLayoutEffect(() => { latest.current = handler; });              // latest handler, listener re-attach nahi
  useEffect(() => {
    const el = ref.current; if (!el) return;
    const ac = new AbortController();
    el.addEventListener('wheel', (e) => { e.preventDefault(); latest.current(e); },   // passive:false: yahan preventDefault chalega
      { passive: false, signal: ac.signal });
    return () => ac.abort();
  }, [ref]);
}
// Use: map/canvas zoom par, chhote target element par. window/document par kabhi nahi (2.10, scroll jank).
```

**(d) `flushSync`: kab, aur behtar alternative**

```tsx
import { flushSync } from 'react-dom';
import { useLayoutEffect, useRef, useState } from 'react';

function Chat() {
  const [messages, setMessages] = useState<string[]>([]);
  const listRef = useRef<HTMLUListElement>(null);

  // flushSync version: DOM abhi update karwa ke turant scroll
  const sendSync = (m: string) => {
    flushSync(() => setMessages((x) => [...x, m]));
    listRef.current?.lastElementChild?.scrollIntoView({ block: 'end' });
  };

  // ✅ aksar behtar: commit ke baad, paint se pehle (batching intact)
  useLayoutEffect(() => { listRef.current?.lastElementChild?.scrollIntoView({ block: 'end' }); }, [messages.length]);

  return <ul ref={listRef}>{messages.map((m, i) => <li key={i}>{m}</li>)}</ul>;   // demo only: real IDs use karo (5.4)
}
```

**(e) Controlled input + debounced query: do state**

```tsx
import { useEffect, useState } from 'react';

export function Search({ onQuery }: { onQuery: (q: string) => void }) {
  const [text, setText] = useState('');                 // urgent: har keystroke, input isse bound
  useEffect(() => {
    const id = setTimeout(() => onQuery(text), 300);    // debounce kaam par, input value par nahi
    return () => clearTimeout(id);
  }, [text, onQuery]);
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
// ❌ value={debouncedState}: caret jump + lag. Heavy results render ke liye useDeferredValue/transition (5.8).
```

**(f) Await ke aar-paar batching + double-submit guard**

```tsx
async function onSave() {
  setSaving(true);                         // render #1 (await se pehle)
  try { await api.save(draft); }
  finally {
    setSaving(false);                      // await ke baad ke dono updates ek batch: render #2
    setSaved(true);
  }
}
// Double-submit: state se button disable UX hai, security/correctness nahi. Server-side idempotency key lagao.
```

**(g) `currentTarget` gotcha**

```tsx
<button onClick={async (e) => {
  const btn = e.currentTarget;             // ✅ pehle local variable
  await doSomething();
  btn.disabled = false;                    // e.currentTarget yahan null hota
}} />
```

### 6. Real Enterprise Production Scenarios

- **Big controlled forms** me typing lag (INP): har keystroke poora form tree render. State neeche push, uncontrolled inputs/`react-hook-form`, transitions (2.8, 5.8).
- **Portal modals**: modal ke andar click parent ke `onClick` (jaise card navigation) ko fire karta hai, kyunki React tree me bubble. `stopPropagation` ya event target check.
- **Analytics/tag-manager** document-level native listeners aur app ke React `stopPropagation()` ka conflict: capture-phase native listener (2.10) ya data-attribute based approach.
- **Third-party widgets** (jQuery plugins, dropdowns) jo document-level click par "outside click close" karte hain: React 17+ root delegation ke baad ordering badli. Upgrade bugs ka common source.
- **iOS Safari click quirk**: delegated listeners non-interactive elements par click receive nahi karte. React clickable elements par noop `onclick` lagakar isko handle karta hai (version detail, verify).
- **WebSocket bursts**: har message ek setState = DefaultLane renders. Frame par coalesce (rAF, 2.6/2.8) ya store + `useSyncExternalStore` (5.10).
- **Gesture/map/canvas apps**: non-passive native listeners, kyunki React ke passive wheel/touch handlers `preventDefault` nahi karte.
- **Tests**: user events `act()` ke andar, `userEvent` library discrete event semantic follow karti hai.

### 7. Common Implementation Mistakes

- `setState` ke baad turant naya state expect karna; sequential updates ke liye `count + 1` ko teen baar likhna.
- State mutate karna (`state.items.push(...)`), impure updaters.
- `flushSync` ko routine tool banana, ya render/lifecycle ke andar call karna.
- Controlled input ki value ko debounced/async state se drive karna.
- Event handler ordering ko native jaisa maan lena (React handlers root par chalte hain).
- `onWheel`/`onTouchMove` me `preventDefault` ki ummeed.
- `stopPropagation()` ka overuse (delegated analytics, outside-click logic tootna).
- Portal bubbling ko ignore karna.
- `e.currentTarget` ko `await` ke baad use karna.
- Hot events (`onMouseMove`, `onScroll`) par seedha heavy `setState`.
- Rendering me `setState` unconditionally (infinite loop).

### 8. Performance Implications

- **Batching** renders ko kam karta hai. Event ke baad sync render+commit **usi task me** hota hai, isliye INP ka *processing duration* handler + React render + commit hai (2.8). Handler halka rakho, visible feedback pehle.
- **Blocking lanes slice nahi hoti**: click/timeout ka bada update long task bana sakta hai. Heavy non-urgent updates ko transition me daalo (5.8).
- Delegation kam listeners (memory/registration), synthetic wrapper ka overhead chhota.
- `flushSync`: batching khatam, extra commits, long tasks. Sirf zarurat par.
- Continuous events par har event = ek render. Coalesce (rAF) ya `useDeferredValue`.
- Controlled inputs: render cost se typing latency. Segment karke (input leaf component) re-render scope chhota rakho (5.1).

### 9. Security Implications

- React `onClick="..."` string handlers allow nahi karta (props functions hote hain), lekin **`dangerouslySetInnerHTML` ke andar inline handlers** (`<img onerror=...>`) React ke bahar execute hote hain. Sanitization + CSP (→ 11.2).
- **`event.isTrusted`** authorization nahi hai (2.10).
- **Keylogging via capture listeners**: window/document par injected script (Magecart) React ke handlers se pehle events dekh sakti hai. Payment fields ko cross-origin iframe me rakho (2.1), CSP/SRI.
- **Portal bubbling surprises**: privileged parent action (confirm/delete) unintended click se fire hona. Explicit target checks aur confirmation steps.
- **Double submit/race**: client disable controls enough nahi, server idempotency.
- `javascript:` URLs aur untrusted `href`/`target="_blank"` (`rel="noopener noreferrer"`), popup/`window.open` flows ke saath COOP (2.1).
- Clickjacking: `frame-ancestors`, sensitive actions par re-auth.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Non-passive gestures | Native listener via ref/effect | Manual lifecycle, cleanup |
| Outside-click detection | Native capture listener on `document` | Ordering vs React handlers (2.10) |
| Complex event streams | RxJS/state machines (XState) | Learning curve, bundle |
| High-frequency state | Store + `useSyncExternalStore` / refs + rAF | Extra architecture |
| Sync DOM need | `useLayoutEffect` / ref callback vs `flushSync` | Layout effect blocks paint; flushSync breaks batching |
| Forms | Controlled vs uncontrolled (`react-hook-form`, native form + Actions, 5.11) | Re-render cost vs imperative access |
| Other frameworks | Vue `nextTick` flush queue, Solid synchronous signal graph + batch | Different batching semantics |

### 11. Best Practices & When NOT to Use Them

- Previous state par depend → updater function. State immutable update (spread/`toSorted`/immer).
- Handler me: visible feedback → yield/transition → heavy kaam (2.8, 5.8).
- Native listeners sirf jahan React model fit na ho (non-passive, outside-click), `AbortController` cleanup ke saath.
- Portals me event bubbling dhyan me rakho. Delegated analytics ke liye capture phase.
- `flushSync` last resort. Controlled input hamesha sync/urgent state se.
- **Kab NOT**: manual batching APIs (legacy `unstable_batchedUpdates`) naye code me; har event par `stopPropagation`; global event bus jab props/context se kaam chale; controlled inputs jahan 200-field form uncontrolled/Actions se better chalta ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "A setState call doesn't change anything immediately; it enqueues an update tagged with a priority lane and schedules a render, and the state variable in the current closure stays the same, which is why I use updater functions whenever the next value depends on the previous one. Since React 18 updates are batched automatically, even in timeouts and promises, so several updates in one tick produce one render. The lane comes from where the update originated: discrete events like clicks and keystrokes get the sync lane and flush in a microtask right after the handler, within the same task, so they delay the next paint and count toward INP processing time; timers and network callbacks get the default lane; and only updates wrapped in a transition are time-sliced and interruptible. React's event system attaches one capture and one bubble listener per event type on the root container and dispatches synthetic events through the fiber tree, so React handlers run after native listeners on inner elements and before document-level ones, stopPropagation only affects what's above the root, portals bubble through the React tree, and wheel and touch handlers are passive, so a handler that needs preventDefault must be a native non-passive listener. I keep controlled inputs on urgent state, put expensive derived rendering in transitions, reserve flushSync for rare cases where I need the DOM committed synchronously, and never rely on client-side disabling for double-submit protection."

**Likely follow-ups**: *What is automatic batching and what changed in React 18? Why doesn't `setCount(count + 1)` three times add 3? How does React's event delegation work and how does it change event ordering? Why doesn't `preventDefault` work in `onWheel`? When would you use `flushSync`? Why do portal events bubble to the parent component? How do updates from a click vs a timeout get scheduled differently?*

### 13. Official Documentation & Further Reading

- react.dev: "State as a Snapshot", "Queueing a Series of State Updates", "Responding to Events", `flushSync`, `useTransition`
- React 17 release blog ("Changes to Event Delegation"), React 18 WG discussion "Automatic batching"
- React source: `DOMPluginEventSystem.js`, `ReactDOMEventListener.js`, `ReactFiberLane.js`, `ReactFiberWorkLoop.js` (`requestUpdateLane`)
- MDN: Event bubbling/capture, `AddEventListenerOptions.passive`; Chrome Developers: passive listeners (2.10 se link)

---

## 5.7 Effects Deep Dive: `useEffect`, `useLayoutEffect`, `useInsertionEffect`, `useEffectEvent`, and Synchronizing with External Systems

### 1. Detailed Conceptual Explanation

**Effect lifecycle hook nahi hai, synchronization hai.** Mental model: *"Ye component jis external system se juda hai (server connection, DOM API, timer, third-party widget), usse current props/state ke saath kaise sync rakhun?"* Effect ek **start-sync** (setup) aur ek **stop-sync** (cleanup) describe karta hai. React chahe to setup/cleanup ko kai baar chala sakta hai (StrictMode, Activity, Fast Refresh), aur correct effect me isse koi farak nahi padna chahiye.

**Chaar effect-type APIs**:

| API | Kab chalta hai | Use |
|---|---|---|
| `useInsertionEffect` | Mutation phase, DOM mutations se pehle (layout reads se pehle) | **Sirf library authors**: CSS-in-JS ke `<style>` inject karne ke liye. Refs attach nahi hue, `setState` nahi kar sakte |
| `useLayoutEffect` | Commit ke layout phase me, paint se **pehle**, synchronous | DOM measure/mutate before paint (5.3) |
| `useEffect` | Commit ke baad (passive), aam taur par paint ke baad | Subscriptions, network, analytics, external-system sync |
| `useEffectEvent` (19.2) | Effect ke andar se call hone wala "event-like" function | Effect ke andar latest props/state padhna bina effect ko re-run kiye |

**Dependency array ka asli matlab**: deps tum *choose* nahi karte, wo **code se derive hote hain**: effect ke andar jo reactive values (props, state, component me declared variables/functions) use hui hain, wahi deps hain. Compare `Object.is` se, har dep alag. `[]` ka matlab "kuch reactive use nahi karta", "sirf mount par chalao" nahi. Array na do to har commit ke baad chalega. Lint rule `exhaustive-deps` ye consistency enforce karta hai, suppress karna bug ka invitation hai.

**Effect ka timeline (ek component ke liye)**: setup(render#1 ke closure) → deps badli → cleanup(**render#1 ka closure**) → setup(render#2 ka closure). Cleanup hamesha *usi render ki values* dekhta hai jisne setup banaya tha (5.5 ka snapshot model), isliye "purane roomId ko disconnect" sahi kaam karta hai.

**Effects sirf client par chalte hain.** Server render (SSR) me kabhi nahi, isliye effect me window/localStorage use karna SSR-safe hai, lekin initial HTML me effect ka result nahi hota (hydration, → 7.x).

**StrictMode (dev)**: mount par extra **setup → cleanup → setup**. Ye bug nahi, check hai ki cleanup symmetrical hai. Production me nahi hota. Is par Activity (5.9) ka bhi ek jaisa model hai: hidden hone par effects cleanup, visible par dobara setup.

**"You Might Not Need an Effect"** (React docs ka sabse important article). Effect mat likho jab:
1. **Derived data** ho: render me compute karo (5.5).
2. **Prop badalne par state reset** chahiye: `key` use karo (5.4).
3. **User action ka response** ho (form submit, click): event handler me, kyunki wahan *exact cause* pata hota hai.
4. **Parent ko notify** karna ho: handler me callback bulao, effect se nahi (extra render + race).
5. **Effects ki chain** (A badla → effect B state set → effect C...): har hop = extra render+commit (5.3). Ek handler me sab compute karo.
6. **External store subscribe** karna ho: `useSyncExternalStore` (5.10).
7. **App-level one-time init**: module-level ya `if (!didInit)` guard, component effect me nahi.
8. **Data fetching**: framework/loader/Suspense/query library. Raw effect fetch me races, waterfalls, no cache.

**Data-fetch race**: `userId` A → B jaldi badla, A ka response B ke baad aaya to galat data dikh jata hai. Fix: cleanup me `AbortController.abort()` (ya ignore flag). StrictMode ye race dev me jaldi dikhata hai.

**`useEffectEvent` (React 19.2)**: Ye hook effect ke andar ki non-reactive, event-jaisi logic ko alag function me nikalta hai, jo hamesha latest props/state dekhta hai aur effect ko re-run nahi karwata. Rules: sirf Effects (ya doosre Effect Events) ke andar se call karo, dusre components/hooks ko pass mat karo, deps me mat daalo. Ye restrictions linter verify karta hai, aur docs khud kehte hain ki sirf lint error chup karane ke liye har cheez ko useEffectEvent me wrap mat karo, warna bugs aate hain. Kab use karo: effect *kisi value ke badalne par* re-sync hona chahiye (reactive), lekin uske andar ek **event-like** kaam hai (log karna, notification dikhana) jise latest values chahiye par jiske badalne se re-sync nahi hona chahiye. Ye 5.5 ke "latest-ref" pattern ka official, lint-checked version hai.

**Effect internals**: har `useEffect` call hook list me ek **effect object** (`{ tag, create, destroy, deps, next }`, version ke saath fields badalte hain) banata hai, jo `fiber.updateQueue.lastEffect` ki circular list me bhi jaata hai. Update par `areHookInputsEqual(nextDeps, prevDeps)`: equal ho to effect `HookHasEffect` flag ke bina push hota hai (skip), warna flag ke saath, aur fiber par `Passive`/`Update` flag lagta hai (commit me kaam hoga, 5.3). Passive flush: pehle saare destroys, phir saare creates.

### 2. Why the Concept Exists

- **Class lifecycles** (`componentDidMount/Update/WillUnmount`) ek hi concern (subscribe/unsubscribe) ko teen methods me baant dete the, aur "props badle par re-subscribe karna bhool gaye" jaise bugs aate the.
- **Effect model**: ek effect = ek sync concern. Cleanup setup ke bilkul paas. Dependency-driven re-sync correctness by construction.
- **Passive by default**: paint ko block na karo. **Layout effect** sirf measure-before-paint ke liye. **Insertion effect** isliye ki CSS-in-JS ko styles layout read se pehle chahiye (aur layout effect ke andar `<style>` inject karna forced recalculation deta, 2.4).
- **Effect Event**: purane "deps me function add karo to effect baar baar chalta hai, na add karo to stale closure" dilemma ka resolution, bina `useRef` boilerplate ke.

### 3. Internal Working & Execution Flow

1. Render me `useEffect(create, deps)`: `mountEffect`/`updateEffect` effect object banata hai; deps compare; flags set (`fiber.flags |= PassiveEffect`, hook effect tag `HasEffect`).
2. Commit ke layout phase ke baad `flushPassiveEffects` scheduler task me (`NormalPriority`), ya discrete-event render me synchronously commit ke end par (5.3, verify).
3. **Pending passive effects next render se pehle flush** hote hain (`flushPassiveEffects()` render shuru hone se pehle), isliye state kabhi "purane effects ke saath" nahi chalti.
4. `commitPassiveUnmountEffects` (sab `destroy`), `commitPassiveMountEffects` (sab `create`), child before parent.
5. Effect ke andar `setState` → naya update (lane: effect ke andar ka update normally DefaultLane; agar discrete event ka passive flush sync tha to SyncLane, verify). Naya render+commit.
6. Unmount par saare effects (layout/passive) cleanup chalte hain. Deleted subtree ke passive destroys bhi passive phase me.
7. **Effect Event**: conceptually har render me naya closure bandh hota hai, lekin React effect callback ko call hone ke time par *latest committed* closure route karta hai (implementation detail, `useRef`-latest pattern ke jaisa; exact mechanism version-dependent).
8. **Dev only**: StrictMode double effect `commitDoubleInvokeEffectsInDEV` se.

### 4. ASCII Diagrams

```
 Effect = synchronization (roomId = a → b)
 render a ─ commit ─ setup(a)  [connect a]
 render b ─ commit ─ cleanup(a) [disconnect a] ▸ setup(b) [connect b]       ← cleanup purani closure ke saath
 unmount  ─────────── cleanup(b) [disconnect b]
 StrictMode (dev mount):  setup(a) ▸ cleanup(a) ▸ setup(a)     ← symmetric cleanup ho to koi farak nahi
```
```
 Kaunsa effect kab (commit ke andar)
 mutation:  insertion effect (create/destroy)  ─► DOM mutate
 layout  :  layout effect create  (paint se pehle, sync)
 ──────────── browser paint (2.6/2.7) ────────────
 passive :  [saare destroys] ▸ [saare creates]   (child ▸ parent)
```
```
 Effect vs Effect Event
 reactive (sync karta hai)       : url, roomId  ──► effect deps me
 non-reactive (sirf padhta hai)  : theme, cartCount, logger ──► useEffectEvent(onConnected) ──► deps me NAHI
```
```
 Race (effect fetch)
 userId A ─ fetch A ─────────────────────► response A (late) ──► setState(A)  ✖ (ab B dikhna chahiye)
 userId B ─ fetch B ──► response B ──► setState(B)
 fix: cleanup me abort(A)
```

### 5. Production-Grade Code Examples

**(a) Sync model + StrictMode lab**

```tsx
import { useEffect, useState } from 'react';

function createConnection(room: string) {
  return {
    connect: () => console.log(`✅ connect(${room})`),
    disconnect: () => console.log(`❌ disconnect(${room})`),
  };
}

export function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    const conn = createConnection(roomId);
    conn.connect();
    return () => conn.disconnect();                        // symmetric cleanup
  }, [roomId]);
  return <h1>Room {roomId}</h1>;
}

export function App() {
  const [room, setRoom] = useState('general');
  return (<>
    <button onClick={() => setRoom((r) => (r === 'general' ? 'travel' : 'general'))}>switch</button>
    <ChatRoom roomId={room} />
  </>);
}
// StrictMode ON mount: connect(general) ▸ disconnect(general) ▸ connect(general)
// switch click      : disconnect(general) ▸ connect(travel)
```

**(b) Fetch with abort, status, aur "iske upar library lagao" ka disclaimer**

```tsx
import { useEffect, useState } from 'react';

type State<T> = { status: 'idle' | 'loading' | 'ok' | 'error'; data?: T; error?: unknown };

export function useJson<T>(url: string | null): State<T> {
  const [state, setState] = useState<State<T>>({ status: 'idle' });
  useEffect(() => {
    if (!url) return;
    const ac = new AbortController();
    setState({ status: 'loading' });                       // external system (network) se sync ki shuruat; newer lint rules is pattern par warn kar sakte hain
    fetch(url, { signal: ac.signal })
      .then((r) => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json() as Promise<T>; })
      .then((data) => setState({ status: 'ok', data }))
      .catch((error) => { if (ac.signal.aborted) return; setState({ status: 'error', error }); });   // abort error ignore
    return () => ac.abort();                               // URL badla/unmount: purani request cancel, stale response ignore
  }, [url]);
  return state;
}
// Isme cache, dedupe, retry, waterfall-avoidance nahi hai. Production me TanStack Query / SWR / framework loaders (→ 7.x, 8.x).
```

**(c) `useEffectEvent`: reactive vs event-like**

```tsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, theme, cartCount }: { roomId: string; theme: 'light' | 'dark'; cartCount: number }) {
  const onConnected = useEffectEvent(() => {
    showToast(`Connected to ${roomId}`, theme);            // latest theme/roomId dekhta hai
    analytics.track('room_connected', { roomId, cartCount });
  });

  useEffect(() => {
    const conn = createConnection(roomId);
    conn.on('connected', onConnected);                     // Effect Event: sirf effect ke andar call/register
    conn.connect();
    return () => conn.disconnect();
  }, [roomId]);                                            // sirf roomId reactive: theme badalne par reconnect NAHI
}

// Reusable useInterval: callback latest, interval sirf delay badalne par reset
export function useInterval(callback: () => void, delayMs: number | null) {
  const onTick = useEffectEvent(callback);
  useEffect(() => {
    if (delayMs === null) return;
    const id = setInterval(() => onTick(), delayMs);
    return () => clearInterval(id);
  }, [delayMs]);                                           // onTick deps me nahi (lint ise accept karta hai)
}
declare function createConnection(r: string): any; declare function showToast(m: string, t: string): void; declare const analytics: any;
```
Anti-pattern: `onClick={onConnected}` ya child ko pass karna (rules violation). Event Effect ko sirf lint chup karane ke liye use mat karo: pehle sochon ki wo value *reactive* hai ya nahi.

**(d) WebSocket with backoff, cleanup, latest handler**

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useWebSocket(url: string, onMessage: (data: unknown) => void) {
  const handle = useEffectEvent(onMessage);
  useEffect(() => {
    let ws: WebSocket | null = null;
    let retry = 0;
    let timer: number | undefined;
    let closedByCleanup = false;                           // cleanup ke baad reconnect loop nahi

    const connect = () => {
      ws = new WebSocket(url);
      ws.onopen = () => { retry = 0; };
      ws.onmessage = (e) => {
        try { handle(JSON.parse(e.data)); } catch { /* malformed frame: drop + metric */ }
      };
      ws.onclose = () => {
        if (closedByCleanup) return;
        const base = Math.min(30_000, 500 * 2 ** retry++);                // exponential backoff
        timer = window.setTimeout(connect, base * (0.5 + Math.random() / 2));   // jitter: reconnect storm se bachao
      };
    };
    connect();
    return () => { closedByCleanup = true; clearTimeout(timer); ws?.close(); };
  }, [url]);
}
// Multi-tab me ek socket: Web Locks + BroadcastChannel (2.11). Hidden tab me pause: visibilitychange (2.8/2.11).
```

**(e) "Effect mat likho" refactors**

```tsx
// ❌ derived state via effect: extra render, flash of stale UI
const [fullName, setFullName] = useState('');
useEffect(() => { setFullName(`${first} ${last}`); }, [first, last]);
// ✅ render me compute
const fullName = `${first} ${last}`;

// ❌ parent ko effect se notify
useEffect(() => { onChange(value); }, [value]);
// ✅ handler me
function handleInput(next: string) { setValue(next); onChange(next); }

// ❌ app init har mount par
useEffect(() => { initAnalytics(); }, []);
// ✅ module level guard (StrictMode/remount safe)
let didInit = false;
export function initOnce() { if (didInit) return; didInit = true; initAnalytics(); }
```

**(f) External store via `useSyncExternalStore` (5.10 ka preview)**

```tsx
import { useSyncExternalStore } from 'react';

const subscribe = (cb: () => void) => {
  addEventListener('online', cb); addEventListener('offline', cb);
  return () => { removeEventListener('online', cb); removeEventListener('offline', cb); };
};
export const useOnline = () => useSyncExternalStore(subscribe, () => navigator.onLine, () => true);   // 3rd arg: server snapshot
// effect+useState version me initial value mismatch aur tearing risk hota hai
```

**(g) Dev debug hook: effect kyun chala?**

```ts
import { useEffect, useRef } from 'react';
export function useEffectDebug(name: string, deps: Record<string, unknown>) {   // sirf dev
  const prev = useRef(deps);
  useEffect(() => {
    const changed = Object.keys(deps).filter((k) => !Object.is(prev.current[k], deps[k]));
    if (changed.length) console.log(`[${name}] re-ran because:`, changed);
    prev.current = deps;
  });
}
// useEffectDebug('Search', { query, filters, onResult });  → aksar "onResult"/"filters" naya object/function nikalta hai
```

**(h) `useInsertionEffect` (library authors ke liye)**

```ts
import { useInsertionEffect } from 'react';
export function useInjectedCss(css: string) {
  useInsertionEffect(() => {                               // layout reads se pehle style insert: extra forced recalc nahi (2.4)
    const el = document.createElement('style');
    el.textContent = css;
    document.head.append(el);
    return () => el.remove();
  }, [css]);
}
```
App code me iski zarurat nahi. Runtime CSS-in-JS ki cost aur CSP nonce discussion 2.4 me.

### 6. Real Enterprise Production Scenarios

- **Fetch waterfalls**: parent render → effect fetch → child render → child effect fetch → ... Network latency (2.2) multiply. Fix: route-level loaders/RSC/Suspense + preloading (→ 7.x, 8.x).
- **Double analytics in dev, real double events in prod**: render/effect me side effects idempotent nahi. Event handlers me tracking ya dedupe key.
- **WebSocket reconnect storms** deploy ke baad (thousands clients ek saath): jitter + backoff, server-side admission control.
- **Polling dashboards** hidden tabs me bhi chalti rahti: `visibilitychange`, ya `<Activity>` (5.9) se effects pause.
- **Third-party SDK init** (chat, maps, consent): effect me inject, cleanup me destroy. SPA route changes par duplicate init. Consent gating (→ 11.x).
- **Infinite effect loops**: objects/arrays/functions deps me, effect me `setState(newObject)`. DevTools me "Maximum update depth" ya CPU spike.
- **Auth token refresh effect**: stale closure se purana token. Effect Event ya store.
- **INP**: effect chains (5.3) aur heavy passive effects commit ke baad long task bana dete hain (2.8).
- **Embedded imperative widgets** (charts, maps, editors): effect me create/destroy, ref se container, `ResizeObserver` cleanup (2.10).

### 7. Common Implementation Mistakes

- Lint suppress (`// eslint-disable-next-line react-hooks/exhaustive-deps`).
- Effect se derived state/parent notify/event-driven logic.
- Cleanup bhoolna ya asymmetric cleanup (listener add with anonymous fn, remove with another).
- Async function ko effect callback banana (`useEffect(async () => ...)`): Promise return hota hai, cleanup nahi. Andar async IIFE.
- Race: abort/ignore flag nahi.
- Object/array/inline-function deps.
- `useLayoutEffect` data fetch ya heavy kaam ke liye.
- `useEffectEvent` ko deps me dalna, ya child/hook ko pass karna, ya "lint chup" ke liye use karna.
- `setState` effect me bina condition (loop).
- StrictMode band karna.
- Effect me `window` listeners par `{ passive }`/`signal` na lagana (2.10).

### 8. Performance Implications

- Har effect = ek hook entry + deps compare + (change par) cleanup+setup. Sasta, lekin **effect cascades** (setState chains) har hop render+commit hain.
- Passive effects ek batch me chalte hain: bada batch long task (2.8). Heavy kaam yield/worker (2.6).
- Layout effects paint block karte hain, forced layout (2.5). Bounded rakho.
- `useEffectEvent` extra re-sync bachata hai (e.g. listener re-attach, socket reconnect).
- Mount-time effects ka sum = hydration/route transition ke baad ka "interactivity tax" (→ 7.x). Effects ko lazy/idle me daalna (2.8 `postTask` background).
- React 19.2 Performance Tracks me Components track dikhata hai kaun se components render ya effects run kar rahe hain, aur "Blocked" label tab aata hai jab React ko apne bahar ke kaam ke liye yield karna pada. Is se effect-heavy components pakadna aasan hai (→ 5.12).

### 9. Security Implications

- **Effect-based DOM injection** (`el.innerHTML = userString`, `document.write`, script tag append): XSS. Sanitize + CSP/Trusted Types (→ 11.2). Third-party script injection effect se: SRI + CSP + allow-list.
- **`message` listeners** effect me lagate ho to `event.origin` aur schema hamesha validate (2.1/2.10). Cleanup me remove.
- **Race = wrong-user data**: A user ka response B ke session UI me (shared device/logout-login). Abort + user-scoped keys.
- **Token/secrets in effect closures aur logs**: console/Sentry breadcrumbs me leak. Redact.
- **Client-side authorization in effects** (redirect if not admin) UX hai, enforcement nahi. Server check.
- **Fetching user-controlled URLs** from effect: open redirect/SSRF-like behavior (CORS-limited, lekin credentials ke saath cookie-bearing requests). URL allow-list.
- **Unbounded reconnect/poll loops** client-side DoS on own backend. Backoff + jitter.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Server data | Framework loaders / RSC / TanStack Query / SWR / Relay (Suspense) | Cache + dedupe + waterfall control vs library/architecture buy-in |
| External subscriptions | `useSyncExternalStore` | Tear-free, SSR snapshot, store ko API chahiye |
| Event-driven logic | Event handlers | Exact cause, no re-sync semantics |
| Latest value in effect | `useEffectEvent` / latest-ref | Lint-checked vs manual |
| Derived data | Render compute / `useMemo` / Compiler (5.12) | Memo cost vs recompute |
| Reset | `key` | Remount cost |
| Cross-tab/WS | Shared worker / Web Locks (2.11) | Complexity |
| Other frameworks | Vue `watchEffect` (auto-tracked deps), Solid `createEffect`, Svelte `$effect` | Auto dependency tracking, no deps array; different stale-closure story |

### 11. Best Practices & When NOT to Use Them

- Effect = external system sync, aur har effect ek hi concern. Cleanup hamesha.
- Deps honest, `exhaustive-deps` on. Reactive vs event-like alag karo (`useEffectEvent`).
- Fetch ke liye effect ke upar abstraction. Races ke liye abort.
- StrictMode dev me on, double-effect ko feature maano.
- Hidden/offscreen UI ke liye effects pause (Activity, visibility).
- **Kab NOT**: derived state, parent notify, user-action logic, effect chains, app-level init, raw fetch for production data layer, `useLayoutEffect` non-visual kaam ke liye.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I think of an effect as synchronizing a component with an external system, not as a lifecycle method: it has a setup that starts the sync, a cleanup that stops it, and React is free to run that pair more than once, which StrictMode deliberately does in development to expose missing cleanup. The dependency array isn't a tuning knob, it's the list of reactive values the effect reads, compared with Object.is, and the cleanup always closes over the render that created the setup, which is why switching a room or a user disconnects the right one. Effects run after commit and, usually, after paint, with all cleanups before all setups; layout effects run before paint and block it, and insertion effects exist for CSS-in-JS injection. Most effects I see in review shouldn't exist: derived state belongs in render, reset belongs to a key, user-driven logic belongs in event handlers, subscriptions belong in useSyncExternalStore, and data fetching belongs in a framework loader, Suspense or a query library, because raw effect fetching gives you races and waterfalls. When an effect legitimately needs the latest value for an event-like callback without re-subscribing, I use useEffectEvent instead of suppressing the lint rule. In production I also guard reconnect loops with backoff and jitter, abort stale requests, and validate origins on message listeners."

**Likely follow-ups**: *Why does my effect run twice in development? What do dependencies actually mean? useEffect vs useLayoutEffect timing relative to paint? How do you prevent a fetch race? When would you use useEffectEvent? Why is `useEffect(async () => {})` wrong? What's wrong with deriving state in an effect?*

### 13. Official Documentation & Further Reading

- react.dev: "Synchronizing with Effects", "You Might Not Need an Effect", "Lifecycle of Reactive Effects", "Separating Events from Effects", "Removing Effect Dependencies", `useEffectEvent`, `useSyncExternalStore`
- React 19.2 blog post (Activity, `useEffectEvent`, Performance Tracks)
- React source: `ReactFiberHooks.js` (`mountEffectImpl`, `updateEffectImpl`), `ReactFiberCommitWork.js` (passive flush)
- Dan Abramov, "A Complete Guide to useEffect"; `eslint-plugin-react-hooks` README

---

## 5.8 Scheduler, Lanes & Concurrent Rendering: Time Slicing, Transitions, `useDeferredValue`

### 1. Detailed Conceptual Explanation

**Concurrent rendering = React ek hi UI ke multiple versions prepare kar sakta hai, aur kaam beech me rok/chhod/restart kar sakta hai.** Ye **multithreading nahi** hai. Sab kuch main thread par (2.6), cooperative scheduling se. Ye ek *capability* hai jo `createRoot` + concurrent features (transitions, deferred values, Suspense) use karne par kaam aati hai. Sirf `createRoot` pe switch karne se saari rendering magically time-sliced nahi ho jaati.

**Teen layers** (inhe alag rakho):
1. **Lanes** (React ke andar): har update ki priority, ek bitmask.
2. **Event priority**: event/context se derive hone wali priority (discrete/continuous/default/idle).
3. **`scheduler` package**: host task scheduler (MessageChannel based), jo React ke kaam ko browser event loop ke tasks me chalata hai (5.2/5.3).

**Lanes (31-bit bitmask)**: lower bit = higher priority. Families: `SyncLane`, `InputContinuousLane`, `DefaultLane`, **TransitionLanes** (kai alag lanes, taaki independent transitions alag track hon), **RetryLanes** (Suspense retries), `IdleLane`, `OffscreenLane` (Activity/hidden content), aur React 19 me `DeferredLane` (`useDeferredValue` ke liye) aur hydration lanes. Exact bit layout version-dependent hai, concept stable hai (code (a)).

Bit tricks: `mergeLanes = a | b`, `includesSomeLane = (a & b) !== 0`, `removeLanes = set & ~sub`, **`getHighestPriorityLane(lanes) = lanes & -lanes`** (sabse chhota set bit).

**Root-level bookkeeping**: `pendingLanes`, `suspendedLanes`, `pingedLanes`, `expiredLanes`, `entangledLanes`. `getNextLanes(root, wipLanes)` decide karta hai agla render kaun si lanes ke liye hoga: highest priority pending lanes (suspended ko chhodkar jab tak ping na ho). Kabhi kabhi related lanes ko **entangle** karke saath render karte hain (e.g. same transition queue ke updates, taaki UI inconsistent na ho).

**Time slicing**: sirf non-blocking lanes me. **Blocking lanes** (Sync, InputContinuous, Default) `renderRootSync` se ek baar me poora render hoti hain, yield nahi karti. **Transition/Retry/Idle/Deferred** `renderRootConcurrent` me `workLoopConcurrent` (5.2) se ~5 ms slices me chalti hain. Version/flag-dependent, verify.

**Interruption & restart**: transition render beech me ho aur urgent update (click/typing) aaye to React wip tree discard karke urgent lane pehle render karta hai (`prepareFreshStack`), commit karta hai, phir transition ko dobara shuru karta hai. Transition ka kaam waste hota hai lekin UI responsive rehta hai. Isiliye render pure/idempotent hona zaroori hai.

**Starvation prevention**: lane agar bahut der se pending hai to `markStarvedLanesAsExpired` use **expired** maan leta hai aur uska render synchronous (non-sliced) kar deta hai. Typical expiry ≈ 250 ms (Sync/InputContinuous) aur ≈ 5 s (Default/Transition/Retry), approx, verify. Matlab "transition kabhi nahi chalega" nahi hota, lekin lagatar urgent updates ke beech kaafi late ho sakta hai.

**Scheduler package**: min-heap task queue (expiration time se sorted), priorities (Immediate / UserBlocking / Normal / Low / Idle) jinke timeouts alag hain. Host callback `performWorkUntilDeadline`: MessageChannel (ya Node/jsdom me `setImmediate`) se naya task, aur `shouldYieldToHost` frame interval (~5 ms) check. Naye versions me paint hint (`requestPaint`) bhi hai, verify. React lanes ko `lanesToEventPriority` → scheduler priority me map karta hai. **Sync lane scheduler se nahi, microtask se flush hoti hai** (5.6).

**`startTransition` / `useTransition`**:
- `startTransition(fn)`: `fn` me chalne wale *synchronous* `setState` calls transition lane me jaate hain. `useTransition` ke saath `isPending` bhi milta hai.
- Transition = "ye update urgent nahi hai": interruptible, aur agar Suspense me suspend ho to **purani UI dikhte rehti hai** (fallback nahi dikhta) jab tak naya content ready na ho (5.9).
- **React 19: async transitions (Actions)**: `startTransition(async () => { await ...; })`. `await` ke **baad** ke `setState` transition me *automatically* nahi aate. Unhe dobara `startTransition` me wrap karo.
- Transition se **controlled text input** control mat karo (typing urgent state hai, sync lane chahiye). Input value urgent state, results transition.
- Transitions **time ke hisaab se delay nahi** karte (debounce nahi). Fast device par lagbhag turant complete.

**`useDeferredValue(value, initialValue?)`**: urgent render me **purani value** return karta hai, aur background me naye value ke saath dusra render schedule karta hai (DeferredLane). Result tab commit hota hai jab ready ho, interrupt ho sakta hai. **Heavy child ko `memo` karna zaroori**: warna parent ke urgent re-render me child ko naya props object mil jaata aur wo bina fayde ke re-render hota (5.1/5.3). `initialValue` (React 19) pehle render ke liye value deta hai.

**Tearing**: concurrent render me beech me yield hota hai. Agar component mutable external store (React ke bahar) se padhe aur beech me store badal jaye, to ek hi frame me kuch components ko purani, kuch ko nayi value dikh sakti hai. `useSyncExternalStore` iska solution hai (5.10).

**Browser ke saath**: har slice ek task (2.6), slice ke beech input/rendering opportunity. Isliye INP (2.8) behtar hota hai, kyunki *input delay* aur *presentation delay* chhote ho jaate hain, lekin handler ke andar ka sync render (blocking lane) phir bhi *processing duration* me aata hai.

### 2. Why the Concept Exists

- Fiber (5.2) ne **mechanism** (pause/resume) diya. Concurrent rendering ne **policy** diya: kaun sa kaam pehle, kaun sa baad me.
- Real apps me do tarah ka kaam hota hai: **urgent** (typing, hover, press feedback) aur **non-urgent** (filter results, tab content, route change). Same priority par sab render karna = typing lag.
- **Lanes** (React 17 me `expirationTime` ki jagah): bitmask se multiple priority sets ko compose karna sasta aur expressive hai (subset checks O(1)), expiration times ke saath complicated tha.
- **Transitions API** developer ko "ye update urgent nahi" bolne ka declarative tareeka deta hai, bina manual debounce/throttle/worker ke.
- **Suspense integration**: transition me loading UI ko dobara fallback me na todna.

### 3. Internal Working & Execution Flow

1. `setState` → `requestUpdateLane`: `transition` context me ho to `requestTransitionLane` (current transition ke lane ko reuse, taaki same transition ke updates ek saath), event ho to event priority, warna Default.
2. `markRootUpdated(root, lane)`; `ensureRootIsScheduled`: `getNextLanes` → agar Sync lane ho to microtask me `performSyncWorkOnRoot`, warna `scheduleCallback(schedulerPriority, performConcurrentWorkOnRoot)`.
3. `performConcurrentWorkOnRoot`: `shouldTimeSlice = !includesBlockingLane && !includesExpiredLane` → `renderRootConcurrent` (sliced) ya `renderRootSync`.
4. Render ke dauran naya update aata hai: `ensureRootIsScheduled` dekhta hai ki naya update zyada priority ka hai → `root.callbackNode` cancel, urgent callback schedule. Current wip ko interrupt flag; next `performConcurrentWorkOnRoot` fresh stack banata hai.
5. Render complete: `finishConcurrentRender` exit status (`RootCompleted`, `RootSuspended`, `RootErrored`, ...) ke hisaab se commit, ya Suspense me ruk jaana (5.9).
6. Commit ke baad remaining lanes `ensureRootIsScheduled` se dobara.
7. **`useDeferredValue`** internal: urgent render me `prevValue` return, aur background me `DeferredLane` update schedule (value ko state ki tarah).
8. **Entanglement**: transition ke related lanes ek saath render hote hain (`entangleTransitions`), taaki UI ke half-updated combos na dikhein.

### 4. ASCII Diagrams

```
 Lanes (illustrative: lower bit = higher priority)
 bit:  1        3             5          7..          28
       Sync ▸ InputContinuous ▸ Default ▸ Transition(s) ▸ ... ▸ Idle
 pending = Default | Transition | Idle     highest = pending & -pending = Default
```
```
 Interrupt & restart
 time ─────────────────────────────────────────────────────────────────────►
 transition render: [slice][slice][slice]──────┐ (urgent keystroke aaya)
                                               ▼
 urgent (Sync lane)                      [render+commit] ──► paint
 transition render:                                            [fresh restart][slice][slice] ▸ commit
```
```
 Kya time-slice hota hai
 SyncLane / InputContinuous / DefaultLane   ─► blocking: ek baar me poora render
 Transition / Retry / Idle / Deferred       ─► sliced (~5ms) + interruptible
 expired lane (starvation)                  ─► blocking mana jaata hai
```
```
 Input + results pattern
 keystroke ─► setText(v)                  [urgent, SyncLane]   → input turant update, commit, paint
          └─► startTransition(setQuery(v)) [TransitionLane]    → results background me; naya keystroke purana render discard karta hai
```

### 5. Production-Grade Code Examples

**(a) Lane math lab (bit tricks, khud chalao)**

```ts
// Illustrative values: React ke asli bit positions version ke saath badalte hain, math wahi rehta hai
const Lane = {
  None: 0,
  Sync: 1 << 1,
  InputContinuous: 1 << 3,
  Default: 1 << 5,
  Transition1: 1 << 7,
  Transition2: 1 << 8,
  Idle: 1 << 28,
} as const;

type Lanes = number;
const mergeLanes = (a: Lanes, b: Lanes): Lanes => a | b;
const includesSomeLane = (a: Lanes, b: Lanes) => (a & b) !== 0;
const removeLanes = (set: Lanes, subset: Lanes): Lanes => set & ~subset;
const getHighestPriorityLane = (lanes: Lanes): Lanes => lanes & -lanes;      // sabse chhota set bit

const bin = (n: number) => n.toString(2).padStart(29, '0');

let pending = mergeLanes(mergeLanes(Lane.Default, Lane.Transition1), Lane.Idle);
console.log('pending           ', bin(pending));
const next = getHighestPriorityLane(pending);
console.log('next lane         ', bin(next), next === Lane.Default);          // true: Default pehle
pending = removeLanes(pending, next);                                         // Default commit ho gayi
console.log('after Default     ', bin(pending), getHighestPriorityLane(pending) === Lane.Transition1);   // true
console.log('urgent arrives    ', getHighestPriorityLane(mergeLanes(pending, Lane.Sync)) === Lane.Sync);  // true: transition interrupt
console.log('has transition?   ', includesSomeLane(pending, Lane.Transition1 | Lane.Transition2));       // true
```
Ye 5.2 ke `lanes/childLanes` aur 5.6 ke lane assignment ko jodta hai: subtree skip = `(childLanes & renderLanes) === 0` ek AND.

**(b) Transition lab: typing vs results (khud A/B karo)**

```tsx
import { memo, useDeferredValue, useState, useTransition } from 'react';

const ITEMS = Array.from({ length: 20_000 }, (_, i) => `item ${i}`);

function SlowRow({ text }: { text: string }) {           // ~0.05 ms CPU × 2000 rows ≈ 100 ms render
  const end = performance.now() + 0.05; while (performance.now() < end);
  return <li>{text}</li>;
}
const Results = memo(function Results({ query }: { query: string }) {
  const rows = ITEMS.filter((x) => x.includes(query)).slice(0, 2000);
  return <ul>{rows.map((x) => <SlowRow key={x} text={x} />)}</ul>;
});

// A) ❌ baseline: dono urgent, typing lag
export function SearchBlocking() {
  const [text, setText] = useState('');
  return (<><input value={text} onChange={(e) => setText(e.target.value)} /><Results query={text} /></>);
}

// B) ✅ transition: input urgent, results interruptible
export function SearchTransition() {
  const [text, setText] = useState('');
  const [query, setQuery] = useState('');
  const [isPending, startTransition] = useTransition();
  return (<>
    <input value={text} onChange={(e) => {
      setText(e.target.value);                                     // urgent
      startTransition(() => setQuery(e.target.value));             // non-urgent
    }} />
    {isPending && <span aria-live="polite">updating…</span>}
    <Results query={query} />
  </>);
}

// C) ✅ deferred value: jab value prop se aati ho aur setter control me nahi
export function SearchDeferred() {
  const [text, setText] = useState('');
  const deferred = useDeferredValue(text);
  return (<>
    <input value={text} onChange={(e) => setText(e.target.value)} />
    <div style={{ opacity: deferred !== text ? 0.6 : 1 }}><Results query={deferred} /></div>   {/* Results memo: zaroori */}
  </>);
}
```
Observe: A me har keystroke ~100+ ms block (INP kharab, 2.8), B/C me typing smooth, results peeche aate hain. DevTools Performance me render slices ~5 ms ke tasks me dikhte hain (2.12). Ye lab dev build par nahi, production build par measure karo.

**(c) Async transition (React 19) + `await` ke baad ka update**

```tsx
import { startTransition, useState, useTransition } from 'react';

export function SaveButton() {
  const [isPending, start] = useTransition();
  const [saved, setSaved] = useState(false);

  return (
    <button
      disabled={isPending}
      onClick={() => start(async () => {
        await api.save();                                  // pending state is dauran true rehti hai
        startTransition(() => setSaved(true));             // await ke BAAD wala update dobara transition me wrap
      })}
    >{isPending ? 'Saving…' : saved ? 'Saved' : 'Save'}</button>
  );
}
declare const api: { save(): Promise<void> };
// Form/server-function integration (useActionState, useOptimistic): 5.11
```

**(d) Router-style navigation transition (library-safe)**

```tsx
import { startTransition } from 'react';          // hook ke bina: library/router code me bhi use hota hai
export function navigate(to: string, setRoute: (r: string) => void) {
  startTransition(() => setRoute(to));            // purana page tab tak dikhta hai jab tak naya (Suspense ke saath) ready na ho
}
// Pending indicator ke liye component me useTransition; ya router ka apna pending state.
```

**(e) Priority classification (team guideline, comment table)**

```ts
/*
 URGENT (blocking lane, event handler me seedha)   : controlled input value, hover/press feedback, open/close toggles, optimistic UI echo
 TRANSITION                                         : filtered/sorted lists, tab/route content, chart re-compute, big derived trees
 DEFERRED VALUE (prop-driven)                       : expensive child jo parent ki prop value se render hoti hai
 NOT A TRANSITION                                   : text input value, anything user expects to see on this frame, network debounce
 AVOID                                              : transitions ko debounce ki jagah samajhna; flushSync ke andar transition
*/
```

### 6. Real Enterprise Production Scenarios

- **Large data grids/search UIs**: filter par 20k rows. Transition + virtualization (6.15) + server-side filtering. Concurrent rendering sirf render ko todta hai, bade commit ko nahi.
- **Tab/route navigation**: Next.js App Router navigations transitions me chalte hain (→ 7.x), isliye purani page dikhte rehti hai jab tak naya ready.
- **Dashboards with expensive charts**: typing/hover urgent, chart redraw deferred.
- **Legacy global stores (mutable)** concurrent rendering me tearing: Redux (react-redux ka `useSyncExternalStore`), Zustand, custom stores migrate (5.10).
- **Third-party widgets** jo render ke dauran DOM/global read karte hain: concurrent restart me inconsistent. Render pure rakho (5.1).
- **Perf regressions**: transitions "fast hi nahi karte", sirf interruptible banate hain. Total CPU badh sakta hai (restarts), low-end Android par battery/thermal.
- **Measure**: INP p75 (2.8) + React Performance Tracks. React 19.2 DevTools ke liye custom tracks deta hai, jisme Components track dikhata hai React kya render ya effect-run kar raha hai. Scheduler/lanes ka view bhi inhi tracks me milta hai (naming verify karo, 5.12).
- **Rollout**: `createRoot` migration ke baad pehle StrictMode issues, phir selectively transitions.

### 7. Common Implementation Mistakes

- "Concurrent mode = sab kuch fast" assume karna. Sirf priority aur interruptibility deta hai.
- Input ki value ko transition state se drive karna (caret/lag, ye urgent hai).
- `startTransition` me async `await` ke baad update ko transition samajhna (19 me explicit wrap).
- `useDeferredValue` use karke heavy child ko `memo` na karna (child phir bhi har parent render par chal jata hai).
- Transition ko debounce/throttle ki jagah use karna (network requests nahi rokta).
- Side effects/fetch ko `startTransition` ke andar daalna (sirf state updates schedule hote hain).
- Mutable external store ko render me padhna (tearing).
- Blocking lane ke bade update ko `setTimeout` me daal kar "async ho gaya" maan lena (Default lane, phir bhi blocking).
- Transition me `flushSync`, ya state ko transition me bhi urgent me bhi set karke inconsistent UI.
- Starvation/expiry ko ignore karna: lagatar updates ke saath transition late.

### 8. Performance Implications

- **Responsiveness vs total work**: slicing + restarts se total render CPU badh sakta hai. Do trees (current + wip) memory me.
- **Slice size ~5 ms**: browser ko input/rendering opportunity har slice ke beech milti hai (2.6), lekin commit ek hi task rehta hai.
- **Blocking lane renders** long task bana sakte hain (2.8). Heavy update ko transition me daalo.
- **Memoization ki zarurat**: deferred/transition renders me `memo`/stable props se skip karna asli win hai (5.3). React Compiler (5.12) isse automatic karta hai.
- **Suspense + transition**: fallback flash kam, perceived performance behtar (5.9).
- **Measure**: before/after INP (RUM, 2.8), LoAF scripts, DevTools slices. Lab me CPU throttle 4× (2.12).
- Offscreen/hidden content (Activity) idle-ish priority par pre-render hota hai (5.9): CPU spend, lekin visible work block nahi karta.

### 9. Security Implications

- **Stale UI under transition**: purani UI tab tak dikhti hai jab tak naya ready na ho. User us stale UI par action le sakta hai (approve/delete). Server-side validation, version/ETag checks, destructive actions par fresh state confirm.
- **Auth state change during pending transition**: logout/user-switch ke dauran pending transition purane user ka data dikha sakta hai. Logout par root-level `key` reset ya state clear, aur request cancellations.
- **Render restarts → duplicate side effects** agar render me side effect ho (5.1). Idempotent, pure render.
- **Race/ordering**: transition aur urgent updates ka interleaving authorization-sensitive derived state me inconsistent combinations dikha sakta hai. Security decisions UI state par mat rakho.
- **Timing/DoS**: attacker-controlled data se bade renders (lakhon rows) main thread starve kar sakte hain, transitions sirf responsiveness bachate hain. Server limits aur pagination.
- Third-party scripts scheduler ke saath main thread share karte hain (2.1/2.8).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Keep input responsive | Transitions / `useDeferredValue` | Restarts, memo needed |
| Time-based rate limit | Debounce/throttle | Delays feedback, doesn't interrupt rendering |
| Heavy compute | Web Worker / WASM (2.8, 3.x) | Transfer cost, no DOM |
| Manual slicing | `scheduler.yield`/`postTask` chunking (2.8) | Manual discipline, outside React's render |
| Reduce render work | Virtualization / `content-visibility` (2.5) | Complexity |
| Reduce render *frequency* | Structure (5.1), memo, Compiler | Design effort |
| Server filtering | Query + pagination | Latency, server cost |
| Non-React engines | Solid/Vue: fine-grained updates, no slicing | Different model (3.8, 10.5) |

### 11. Best Practices & When NOT to Use Them

- Urgent state (input, press feedback) sync rakho, derived heavy UI ko transition/deferred me.
- Heavy children `memo` ya Compiler-optimized. Render pure.
- Suspense boundaries ke saath transitions (5.9) taaki purani UI na tute.
- Mutable stores `useSyncExternalStore` se (5.10).
- Measure INP/LoAF before/after, sirf "feels faster" par nahi.
- **Kab NOT**: har setState ko transition me wrap karna; typing state par transition; chhote/fast updates par (overhead + complexity); transition se network ya side effects control karna; "concurrent" ko virtualization/data-size problem ka replacement samajhna.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Concurrent rendering in React isn't multithreading; it's cooperative scheduling on the main thread. Every update gets a lane, a bit in a 31-bit mask where lower bits mean higher priority, derived from where it came from: discrete events like clicks get the sync lane, continuous events and plain timers get input-continuous or default lanes, and anything inside startTransition gets a transition lane. Blocking lanes render in one go, but transition, retry and deferred lanes render in roughly five-millisecond slices through a scheduler that posts tasks to the browser's event loop, so input and painting can interleave, and if an urgent update arrives React throws away the half-built work-in-progress tree, renders the urgent update, and restarts the transition afterwards, with starvation protection so low-priority work eventually runs. That's why render must be pure. In practice I keep anything the user expects to see on this frame, like the text input value, in urgent state, and put expensive derived UI, such as a filtered list or tab content, behind useTransition or useDeferredValue, with the heavy child memoized so the deferred render can actually skip work. Transitions also integrate with Suspense by keeping the old UI instead of flashing a fallback. I'm careful to say what it doesn't do: it doesn't reduce total work, it doesn't make a huge commit cheaper, and it isn't a debounce, so I pair it with virtualization and measure INP and traces rather than assuming a win."

**Likely follow-ups**: *What's a lane and how are they prioritized? What gets time-sliced and what doesn't? How does an urgent update interrupt a transition? `useTransition` vs `useDeferredValue`? Why wrap the child in `memo` with `useDeferredValue`? What happens to updates after an `await` in an async transition? How does concurrent rendering relate to tearing?*

### 13. Official Documentation & Further Reading

- react.dev: `useTransition`, `startTransition`, `useDeferredValue`, "Keeping UI responsive" guides
- React 18 WG: "New in 18" / "Introducing Concurrent features" discussions; React 19 blog (async transitions)
- React source: `ReactFiberLane.js`, `ReactFiberWorkLoop.js`, `Scheduler.js` / `SchedulerHostConfig`
- web.dev/INP guides; Chrome Developers: React Performance Tracks (5.12)

---

## 5.9 Suspense, Error Boundaries, `use`, and `Activity`

### 1. Detailed Conceptual Explanation

Teen alag boundaries/state problems ek hi family me:
- **Loading** (data/code abhi nahi aaya) → **`<Suspense>`**
- **Failure** (render ke dauran error) → **error boundary**
- **Visibility/lifecycle** (UI hidden hai par state rakhni hai) → **`<Activity>`** (19.2)

**Suspense**: component render ke dauran bata sakta hai "mere paas abhi data/code nahi hai". React us render ko rok kar nearest `<Suspense fallback>` tak unwind karta hai aur fallback dikhata hai. Promise resolve hone par React render **retry** karta hai (Retry lanes, 5.8).
- Suspense-enabled sources: `React.lazy` (code), `use(promise)` (data, React 19), frameworks/libs (Relay, TanStack Query suspense APIs, Next.js, RSC). **`useEffect`/event handler me fetch Suspense ko trigger nahi karta.**
- **Initial mount** me suspend: fallback. **Already-revealed boundary** me update par suspend: React fallback dobara dikha deta hai (UI flash) **jab tak update transition ya deferred value me na ho**, tab purani UI + `isPending`.
- Re-suspend par purana content *unmount nahi hota*: React use hide karta hai (DOM me `display: none` jaisa), state bachti hai, **layout effects cleanup** hote hain aur reveal par dobara chalte hain (version-dependent, verify). Passive effects aksar chalte rehte hain.
- **React 19 improvement**: component suspend kare to React nearest boundary ka fallback *jaldi commit* karta hai aur sibling subtrees ko pehle poora render nahi karta, fir fallback commit ke baad un siblings ko "pre-warm" karta hai (lazy/promise fetches start ho jaate hain, waterfall kam). SSR streaming me boundary reveals ko choti window me batch karne ki baat 19.2 me hai (flicker kam, verify) (→ 7.x).
- **Fallback throttling**: React flicker rokne ke liye fallback→content reveal ko kuch ms (~300 ms ke aas-paas) throttle kar sakta hai (verify).

**`use` (React 19)**:
- `use(promise)`: promise resolve hone tak suspend, reject par nearest **error boundary** me throw. `use(context)`: React context padhta hai, aur hooks se alag **conditionally/loops me bhi call ho sakta hai** (lekin sirf components/hooks ke andar).
- **Promise stable hona chahiye**: render me `use(fetch(...))` likhne se har render naya promise → infinite suspend loop. Promise cache se, loader se, ya server component se aana chahiye (client component me server se promise prop pass karna supported pattern hai, → 7.x).
- React suspended thenables par status track karta hai (`pending/fulfilled/rejected` + value) taaki resolve ke baad synchronously read kare.

**Error boundaries**:
- **Class components** jo `static getDerivedStateFromError(error)` (fallback UI ke liye state) aur/ya `componentDidCatch(error, info)` (side effect: logging) implement karte hain. Function-component API React me nahi hai; `react-error-boundary` library standard hai.
- **Catch karte hain**: descendants ke render, lifecycle methods/hooks, constructors me errors (render aur commit phase).
- **Catch nahi karte**: event handlers, async code (setTimeout, promise callbacks), SSR, boundary khud ka error (parent boundary handle karta hai).
- Error boundary na ho to uncaught render error poore root ko unmount kar deta hai (React 16+ design: corrupt UI se behtar blank).
- **React 19**: errors ek hi baar report hote hain, aur `createRoot(container, { onCaughtError, onUncaughtError, onRecoverableError })` se reporting centralize hoti hai.
- **Recoverable errors**: concurrent render me error aaye to React ek baar synchronously retry karta hai. Hydration mismatch client rendering se recover karta hai (`onRecoverableError`, → 7.x).
- **Reset**: boundary ko `key` change, ya `resetKeys`/`resetErrorBoundary` (react-error-boundary) se reset karo.

**`Activity` (19.2)**: Do modes hain: `hidden` children ko chhupata hai, effects unmount karta hai aur updates tab tak defer karta hai jab tak React ke paas aur kaam na bache; `visible` children dikhata hai, effects mount karta hai aur updates normal process hote hain. Use: agle navigation ki possible UI ko pehle se render rakhna, ya jis UI se user nikal gaya uski state save rakhna.

| Approach | State | Effects | DOM | Updates |
|---|---|---|---|---|
| Conditional render (`cond && <X/>`) | **Lost** | cleanup + dobara setup | removed | n/a |
| CSS `display:none` | Preserved | **Chalte rehte hain** (polling/subscriptions) | kept | Normal priority |
| **`<Activity mode="hidden">`** | Preserved | **Cleanup (paused)** | kept, hidden | Low priority (deferred) |

Gotcha: hidden Activity me DOM rehta hai, to `<video>/<audio>` jaise DOM side effects khud chalte reh sakte hain jab tak effect cleanup me pause na karo (docs/pattern, verify). Sensitive hidden UI memory/DOM me rehti hai (security section).

**Boundary placement**: boundary jitni choti, utna chota loading scope, lekin zyada boundaries = spinner storm. Pattern: route/page-level boundary + widget-level boundaries independent sections ke liye. Error boundary aur Suspense saath me: `<ErrorBoundary><Suspense>…</Suspense></ErrorBoundary>`.

### 2. Why the Concept Exists

- **Imperative loading flags** (`isLoading`, `error` har component me) boilerplate, races, aur loading states ke beech coordination ki problem (waterfalls, "popcorn" UI).
- **Suspense (16.6 lazy, 18 concurrent)**: loading ko tree me declarative bana diya. Transition ke saath "purani UI rakho" semantic.
- **Error boundaries (16)**: React 15 me render error ke baad UI half-corrupt reh jaata tha. 16 ne decision liya ki uncaught errors root unmount karein, aur boundaries ne granular recovery diya.
- **`use`** promises ko render me read karne ka ergonomic tareeka aur async/await ke saath RSC compatibility.
- **Activity**: `display:none` + effects chalte rehna (waste) ya unmount + state loss ke beech teesra option.

### 3. Internal Working & Execution Flow

1. Component `use(promise)`/lazy thenable ko padhta hai: pending → React internal `SuspenseException` throw karta hai (purane `throw promise` API ka deprecated path bhi hai). `use` ke liye React thenable par `status` track karta hai.
2. Work loop `handleThrow` se exit status set karta hai (suspended-on-data/immediate). React nearest Suspense boundary (`throwException`) dhundta hai, usko `ShouldCapture` flag, aur promise par **ping/retry listener** (`attachPingListener`/`attachRetryListener`) lagata hai. Resolve par `pingSuspendedRoot`/retry lane schedule.
3. Boundary fiber fallback me re-render hota hai. Fiber structure: Suspense → **Offscreen/primary child** wrapper aur **fallback fragment**. Fallback commit ke baad React sibling pre-warm render karta hai (19).
4. Agar transition render me suspend hua aur boundary already revealed tha, React commit hi rok deta hai (`RootSuspendedWithDelay`), purani UI rakhta hai.
5. **Error**: `throwException` non-thenable error ko nearest class boundary ke `captureUpdate` (getDerivedStateFromError) me convert karta hai; boundary fallback state ke saath re-render. `componentDidCatch` commit (layout) phase me. Boundary na mile to root par `onUncaughtError`, root unmount.
6. **Commit-phase errors** (`componentDidMount`/layout effect errors) `captureCommitPhaseError` se boundary tak.
7. **Activity**: `hidden` → subtree Offscreen mode: effects ke destroy chalte hain, updates `OffscreenLane` (idle-like) par; visible hone par effects dobara create. Hidden tree ko render pre-render ke liye low priority par process kiya jaata hai.

### 4. ASCII Diagrams

```
 Suspense flow
 render ─► <UserCard> use(promise) ── pending ──► throw SuspenseException
        ▲                                                 │ nearest <Suspense>
        │ ping (promise resolved)                         ▼
   retry render  ◄──────── RetryLane ◄──────────── commit <Skeleton/> fallback
```
```
 Transition + Suspense
 click tab ─ startTransition(setTab) ─► render B suspends ─► purani Tab A UI dikhti rehti hai (isPending=true)
                                        promise ready ─► retry ─► commit Tab B  (fallback kabhi nahi dikha)
 bina transition: Tab A hide + fallback dikhta hai (flash)
```
```
 Error boundary scope
 <ErrorBoundary>                         ✅ catches: render/lifecycle/hooks/constructors of descendants
   <Suspense fallback>                   ❌ does not catch: event handlers, setTimeout/promise callbacks, SSR, itself
     <Widget/>   ──throws in render──► boundary fallback (siblings bahar ke bache rehte hain)
 handler error → try/catch + report; async error → state me set karke render me throw (boundary tak pahunchane ke liye)
```
```
 Activity modes
 visible : DOM dikhta, effects mounted, updates normal
 hidden  : DOM hidden, effects CLEANED UP, state preserved, updates deferred (low priority)
 unmounted: sab gayab (state lost)
```

### 5. Production-Grade Code Examples

**(a) Error boundary + root error reporting**

```tsx
import { Component, type ErrorInfo, type ReactNode } from 'react';
import { createRoot } from 'react-dom/client';

type Props = { fallback: (e: { error: Error; reset: () => void }) => ReactNode; onError?: (e: Error, i: ErrorInfo) => void; resetKey?: unknown; children: ReactNode };
type State = { error: Error | null };

export class ErrorBoundary extends Component<Props, State> {
  state: State = { error: null };
  static getDerivedStateFromError(error: Error): State { return { error }; }        // render phase: fallback state
  componentDidCatch(error: Error, info: ErrorInfo) { this.props.onError?.(error, info); }   // commit phase: side effect (logging)
  componentDidUpdate(prev: Props) {
    if (this.state.error && prev.resetKey !== this.props.resetKey) this.setState({ error: null });   // route badla: auto reset
  }
  reset = () => this.setState({ error: null });
  render() { return this.state.error ? this.props.fallback({ error: this.state.error, reset: this.reset }) : this.props.children; }
}

// Root-level reporting (React 19): ek jagah, PII redaction ke saath
createRoot(document.getElementById('root')!, {
  onCaughtError(error, info) { report('caught', error, info.componentStack); },        // boundary ne pakda
  onUncaughtError(error, info) { report('uncaught', error, info.componentStack); },    // root tak gaya
  onRecoverableError(error) { report('recoverable', error); },                         // hydration mismatch etc.
}).render(<App />);

declare function report(kind: string, e: unknown, stack?: string | null): void; declare const App: () => JSX.Element;
```
Event handler/async errors ke liye:

```tsx
import { useState } from 'react';
function useThrowToBoundary() {
  const [, setState] = useState();
  return (e: unknown) => setState(() => { throw e; });     // async error ko render me throw karwa ke boundary tak
}
```
Production me `react-error-boundary` (`useErrorBoundary`, `resetKeys`) behtar tested hai.

**(b) `use` + stable promise cache + Suspense + boundary**

```tsx
import { Suspense, use } from 'react';

type User = { id: string; name: string };
const cache = new Map<string, Promise<User>>();                    // CLIENT-only, stable identity

function getUser(id: string): Promise<User> {
  let p = cache.get(id);
  if (!p) {
    p = fetch(`/api/users/${id}`)
      .then((r) => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json() as Promise<User>; })
      .catch((e) => { cache.delete(id); throw e; });               // failed promise cache me na rahe (retry possible)
    cache.set(id, p);
  }
  return p;
}

function UserCard({ id }: { id: string }) {
  const user = use(getUser(id));                                    // render me naya promise NAHI: cache se same promise
  return <h2>{user.name}</h2>;
}

export const Profile = ({ id }: { id: string }) => (
  <ErrorBoundary resetKey={id} fallback={({ reset }) => <button onClick={reset}>Retry</button>}>
    <Suspense fallback={<div style={{ minHeight: 48 }} aria-busy="true">Loading…</div>}>   {/* min-height: CLS bachao (2.5) */}
      <UserCard id={id} />
    </Suspense>
  </ErrorBoundary>
);
```
Module-level cache sirf client me. **Server par per-user data ka module-level cache cross-request leak hai** (security section). Production me query library/framework cache, invalidation, memory bound, aur request-scoped cache (RSC `cache()`) use karo (→ 7.x).

**(c) Transition + Suspense: tab switch me purani UI rakho**

```tsx
import { Suspense, useState, useTransition } from 'react';

export function Tabs() {
  const [tab, setTab] = useState<'overview' | 'reports'>('overview');
  const [isPending, startTransition] = useTransition();
  return (<>
    <nav aria-busy={isPending}>
      {(['overview', 'reports'] as const).map((t) => (
        <button key={t} aria-current={tab === t} onClick={() => startTransition(() => setTab(t))}>{t}</button>
      ))}
    </nav>
    <div style={{ opacity: isPending ? 0.6 : 1 }}>
      <Suspense fallback={<Skeleton />}>          {/* initial mount par fallback; tab switch par purana content (transition) */}
        <TabPanel tab={tab} />
      </Suspense>
    </div>
  </>);
}
declare const Skeleton: () => JSX.Element; declare const TabPanel: (p: { tab: string }) => JSX.Element;
```

**(d) `lazy` + chunk failure recovery (2.9 deploy skew se link)**

```tsx
import { lazy, type ComponentType } from 'react';

export function lazyWithRetry<T extends ComponentType<any>>(factory: () => Promise<{ default: T }>) {
  return lazy(async () => {
    try {
      const mod = await factory();
      try { sessionStorage.removeItem('chunk-reloaded'); } catch {}
      return mod;
    } catch (err) {                                         // typical: naye deploy ke baad purana hashed chunk 404
      try {
        if (sessionStorage.getItem('chunk-reloaded') !== '1') {
          sessionStorage.setItem('chunk-reloaded', '1');    // reload loop guard: sirf ek baar
          location.reload();
          return new Promise<never>(() => {});              // reload tak suspend
        }
      } catch {}
      throw err;                                            // dobara fail: error boundary dikhaye
    }
  });
}
const Reports = lazyWithRetry(() => import('./Reports'));
// Preload on intent: onMouseEnter={() => import('./Reports')}. Version-skew strategy poori: 13.4/13.8.
```

**(e) `Activity`: state preserve + effects pause**

```tsx
import { Activity, useEffect, useState } from 'react';

function LivePrices() {
  const [n, setN] = useState(0);
  useEffect(() => {
    console.log('▶ polling start');
    const id = setInterval(() => setN((x) => x + 1), 1000);
    return () => { console.log('⏸ polling stop'); clearInterval(id); };   // hidden hote hi cleanup
  }, []);
  return <div>ticks: {n}</div>;
}
function Notes() { const [t, setT] = useState(''); return <textarea value={t} onChange={(e) => setT(e.target.value)} />; }

export function Dashboard() {
  const [tab, setTab] = useState<'prices' | 'notes'>('prices');
  return (<>
    <button onClick={() => setTab('prices')}>Prices</button> <button onClick={() => setTab('notes')}>Notes</button>
    <Activity mode={tab === 'prices' ? 'visible' : 'hidden'}><LivePrices /></Activity>
    <Activity mode={tab === 'notes' ? 'visible' : 'hidden'}><Notes /></Activity>
  </>);
}
// Notes me type karo → Prices tab → wapas: textarea ka text bacha, ticks ka count bhi bacha, polling hidden me ruka rehta hai.
// Media/DOM side effects (video/audio) ko effect cleanup me pause karo; sensitive hidden UI ko logout par unmount/key-reset karo.
```
Requires React ≥ 19.2. Version check: `react@19.2+`.

**(f) Test: Suspense + boundary (RTL)**

```tsx
import { render, screen } from '@testing-library/react';

test('shows fallback, then data', async () => {
  render(<Profile id="1" />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByRole('heading', { name: 'Ada' })).toBeInTheDocument();   // retry ke baad
});
test('boundary on error', async () => {
  jest.spyOn(console, 'error').mockImplementation(() => {});     // React expected error log ka noise
  server.use(rest.get('/api/users/2', (_, res, ctx) => res(ctx.status(500))));
  render(<Profile id="2" />);
  expect(await screen.findByRole('button', { name: /retry/i })).toBeInTheDocument();
});
```

### 6. Real Enterprise Production Scenarios

- **Dashboards**: har widget apni Suspense+ErrorBoundary me, taaki ek failing/slow widget poora page na tode. Widget-level fallbacks fixed-height (CLS, 2.5).
- **Fetch waterfalls**: nested Suspense me parent data ke baad child fetch. Fix: loaders/preload/parallel promises ek jagah start (→ 8.x).
- **Chunk-load errors after deploy** (2.9): `lazyWithRetry`, error boundary + "reload" UX, old assets retain (13.4).
- **Spinner storms**: bahut nested fallbacks. Skeleton hierarchy, ek boundary per UX region, transitions.
- **Tabs/wizards/side-panels**: Activity se state preserve + background effects pause (e.g. hidden dashboard panels polling band). Memory budget watch karo (hidden trees DOM/memory me rehte hain).
- **Error observability**: Sentry/Datadog `onCaughtError`/`onUncaughtError`, release + component stack, PII redaction, sampling.
- **SSR streaming + Suspense**: shell + streamed sections (→ 7.x).
- **A11y**: fallback `aria-busy`/live regions, focus management after reveal, error fallback me retry button.
- **Feature-flagged lazy modules**: fallback + error isolation, partial failure acceptable.

### 7. Common Implementation Mistakes

- Poore app par ek root Suspense (page-wide spinner), ya har chhote cheez par (spinner storm).
- `use(fetch(...))` render me (naya promise har render).
- Maan lena ki Suspense `useEffect` fetch ko detect karega.
- Error boundary se event handler/async errors ki ummeed.
- Boundary reset na karna (user navigate karne ke baad bhi error screen).
- Fallback me layout shift (height reserve nahi).
- Error swallow karna (`catch {}`), ya boundary fallback me raw `error.message` dikhana.
- `lazy` ko Suspense ke bina render karna.
- Transition ke bina already-revealed UI ko re-suspend hone dena (flash).
- Activity ko har tab/page par laga dena (memory) ya hidden UI me sensitive data chhodna.
- Hidden Activity me DOM media/timers (non-effect) ko pause na karna.
- Server par module-level promise/data cache user-specific data ke liye.

### 8. Performance Implications

- Suspense cost chhoti hai jab tak suspend na ho. Suspend par unwind + retry = extra render work. Granular boundaries aur parallel fetch (preload) se waterfalls bachao.
- Code splitting (6.6): initial JS kam, lekin lazy chunks ka network latency (2.2) navigation par. Preload on intent/idle.
- Fallback commit bhi ek commit hai (render+commit), phir content commit: do commits.
- Error boundary runtime cost zero jab error na ho. Error par subtree unmount + fallback render.
- **Activity**: hidden trees ka pre-render CPU/memory leta hai (low priority par), lekin visible switch instant hota hai. Effects pause hone se background network/CPU bachta hai (display:none se behtar).
- Streaming SSR me Suspense boundaries TTFB/LCP behtar karte hain (→ 7.x).
- INP: fallback ↔ content transitions commit size par depend karte hain (2.8).

### 9. Security Implications

- **Error leakage**: raw `error.message`/stack UI me ya client logs me (internal URLs, tokens, SQL). Generic fallback, detail sirf redacted telemetry me. RSC production errors server-side detail hide karke digest bhejte hain (→ 7.x, verify).
- **Cross-request cache leak (server)**: module-level `Map`/promise cache SSR/RSC server process me *sab users share* karte hain. Per-user data ka leak. Request-scoped cache, ya cache key me user/tenant, ya cache hi nahi.
- **Hidden UI data**: Activity hidden aur `display:none` content DOM/memory me rehta hai (devtools, extensions, XSS padh sakte hain). Logout par root remount/state reset. Highly sensitive screens ko hide nahi, unmount karo.
- **Chunk retry loops**: auto-reload logic galat ho to infinite reload (self-DoS). Guard (code (d)).
- **Error boundaries se security failures chhupana**: auth errors ko swallow karke blank UI; 401/403 ko explicit handle (redirect/login), boundary sirf last resort.
- **Fallback/skeleton me user data** (cached personalized) logout ke baad dikhna. Cache clear on logout.
- Logging me PII/tokens (props, component stacks me prop values nahi hote, lekin error messages me ho sakte hain): redact.
- Third-party error reporters = data egress, DPA/GDPR review (→ 11.x).

### 10. Alternatives & Architectural Trade-Offs

| Concern | Option | Trade-off |
|---|---|---|
| Loading UX | `isLoading` flags / Suspense / skeleton CSS | Boilerplate+races vs declarative, framework support needed |
| Data layer | TanStack Query (`useSuspenseQuery`) / Relay / RSC / loaders | Cache/invalidations vs architecture commitment |
| Errors | Error boundaries / try-catch / Sentry boundary / framework error files (`error.tsx`) | Render errors vs handler errors split |
| Preserve hidden UI | Activity / `display:none` / unmount + store state / routes with keep-alive | Effects, memory, complexity |
| Code splitting | `lazy` / route-level splitting by framework / islands | Latency, preloading |
| Other frameworks | Vue `<Suspense>` (experimental), Solid `Suspense`+`ErrorBoundary`, Angular `@defer`, Vue `KeepAlive` (Activity jaisa) | Different semantics |

### 11. Best Practices & When NOT to Use Them

- Boundary per UX region. Page-level + widget-level, error + Suspense pair, reset on navigation (`key`/`resetKey`).
- Transitions se already-revealed UI ko re-suspend hone se bachao.
- Promises stable aur cached. Prefetch/preload to avoid waterfalls.
- Fallbacks me reserved space, accessible semantics.
- Centralized error reporting (`onCaughtError` etc.), redact.
- Activity targeted use: tabs/wizards/likely-next screens. Memory/hidden-data audit.
- **Kab NOT**: Suspense jab data layer Suspense-compatible nahi ho (promise-in-render hacks); error boundary ko control flow/validation ke liye; Activity jab state preserve zaroori nahi ya data sensitive ho; har component par boundary; `lazy` bahut chhote components par (chunk overhead).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Suspense lets a component declare during render that its data or code isn't ready: React stops that render, unwinds to the nearest Suspense boundary, commits its fallback, and retries when the promise settles. It only works with Suspense-aware sources like lazy, use with a stable promise, or a framework or query library; a fetch in useEffect is invisible to it. The behaviour I rely on is its interaction with transitions: if a boundary is already showing content and the update is in a transition, React keeps the old UI on screen with a pending flag instead of flashing a fallback. Error boundaries are the failure counterpart: class components using getDerivedStateFromError and componentDidCatch that catch errors thrown while rendering or in lifecycles of their descendants, but not in event handlers, async callbacks, or server rendering, so I route those explicitly, and I centralize reporting with React 19's root-level onCaughtError and onUncaughtError, redacting anything sensitive. I place boundaries per UX region, reset them on navigation, and reserve fallback height to avoid layout shift. For preserving UI, Activity gives a third option between unmounting, which loses state, and display none, which keeps effects running: a hidden Activity keeps state and DOM, cleans up effects, and defers updates to low priority. Operationally I watch for waterfalls, spinner storms, chunk-load failures after deploys with a bounded retry, and server-side module-level caches that could leak data across users."

**Likely follow-ups**: *How does Suspense actually work under the hood? Why must the promise passed to `use` be stable? What do error boundaries not catch? How do transitions change Suspense behaviour? Activity vs `display:none` vs conditional rendering? How would you handle chunk-load errors after a deploy? What are the security risks of a module-level cache in SSR?*

### 13. Official Documentation & Further Reading

- react.dev: `<Suspense>`, `use`, `lazy`, `<Activity>`, "Error boundaries" (`Component` docs), `createRoot` options (`onCaughtError`, `onUncaughtError`, `onRecoverableError`)
- React 19 and 19.2 blog posts (Suspense improvements, `use`, Activity)
- `react-error-boundary` (Brian Vaughn) README
- React source: `ReactFiberThrow.js`, `ReactFiberSuspenseComponent.js`, `ReactFiberOffscreenComponent.js`, `ReactFiberUnwindWork.js`
- Relay / TanStack Query docs on Suspense data fetching patterns

---

## 5.10 React Context Propagation, `useSyncExternalStore`, and Tearing

### 1. Detailed Conceptual Explanation

**React context** ek **dependency-injection channel** hai, state manager nahi. Provider tree ke upar value deta hai, descendants (kitni bhi door) bina prop drilling ke padh lete hain.

**API**: `createContext(defaultValue)`, provider (React 19: `<Ctx value={v}>`, purana `<Ctx.Provider value>` abhi chalta hai), consumer hooks `useContext(Ctx)` aur `use(Ctx)`. `use(Ctx)` conditionally / early return ke baad bhi call ho sakta hai (5.9), `useContext` nahi. **Default value sirf tab** milti hai jab upar koi provider na ho (provider ki value `undefined` ho to bhi default nahi aata, wo `undefined` hi hai).

**Internal: context reads hook list me nahi jaate.** `readContext` fiber ki `dependencies` list me (context + last read value) entry add karta hai (5.5). Isliye `useContext` ko conditional likhna React ko "hook order" error nahi deta (lekin rule phir bhi hai, aur `use` ka alag semantic hai).

**Propagation algorithm (sabse zaroori)**:
1. Provider render hota hai. React `Object.is(oldValue, newValue)` check karta hai.
2. **Same** → kuch nahi, aur `children` bailout ho sakta hai (5.3).
3. **Different** → `propagateContextChange`: provider ke **poore subtree me fibers walk** karta hai, jis fiber ki `dependencies` me ye context mile, us par render lane set karta hai, aur `childLanes` ancestors tak bubble karta hai.
4. Consumers **`memo` ke bawajood re-render** hote hain, kyunki unke apne fiber par work scheduled hai (5.3 ka "own lane" rule). Beech ke non-consumer components bailout kar jaate hain.

**Consequences**:
- **Selector nahi hota.** Consumer sirf `theme.color` padhe tab bhi poore value object ke kisi bhi field ke change par re-render hota hai.
- **Inline value** (`value={{ user, setUser }}`) har provider render par naya object → **saare consumers har provider render par re-render**.
- **Cost = subtree walk + consumers ka re-render.** Bade subtree me provider value ka frequent change expensive hai.
- **Provider ko `children` pattern me rakho** (5.1(c)): `function AuthProvider({ children }) { const [user,setUser] = useState(); return <Ctx value={...}>{children}</Ctx> }`. Provider ke state change par `children` elements wahi purane objects hain, isliye sirf actual consumers re-render hote hain, baaki subtree skip.
- Do React copies / duplicate module = **do alag context objects** = consumer ko default value milti hai (micro-frontends ka classic bug, 5.1/5.5).

**Context kab achha**: low-frequency, broad-reach values: theme, locale, auth/session summary, feature flags, router, design-system config, dependency injection (store instance, API client). **Kab nahi**: high-frequency state (mouse position, typing, streaming data), ya jahan fine-grained subscription chahiye.

### `useSyncExternalStore` (uSES)

`const snap = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)`.

**Contract**:
- `subscribe(callback)`: store ko listen karo, **unsubscribe function return karo**. Callback store badalne par call karo.
- `getSnapshot()`: store ka current **immutable** snapshot. Store same hai to **same reference** return karna zaroori hai (cache). Har call par naya object return karoge to React "getSnapshot should be cached" warn karega aur infinite re-render loop me ja sakta hai.
- `getServerSnapshot()`: server render aur hydration ke liye. Client ke *initial* hydration snapshot ke **identical** hona chahiye, warna hydration mismatch (→ 7.x).
- `subscribe` function ko **component ke bahar** ya stable rakho. Har render naya `subscribe` = re-subscribe.

**Kyun chahiye: tearing.** Concurrent render me React beech me yield karta hai (5.8). Agar component *mutable external store* ko render me seedha padhe aur render ke beech store badal jaye, to ek hi commit me kuch components ko purani value, kuch ko nayi dikhegi, yaani UI "phat" gaya (**tearing**). uSES:
1. Render me snapshot padhta hai.
2. **Concurrent render ke end par** (commit se pehle) check karta hai ki snapshot badla to nahi (`pushStoreConsistencyCheck` jaisa mechanism, naam version-dependent). Badla to render **synchronously dobara** (blocking) karta hai.
3. Subscription (passive effect me) lagne se pehle jo changes hui unhe bhi effect me re-check karta hai.
4. Store ke change se aane wale updates **SyncLane** (blocking) hote hain, transition me nahi daale ja sakte. Isliye store updates time-sliced nahi hote.

**Selectors**: `useSyncExternalStore(sub, () => store.getState().count)` primitive return kare to sahi. Object/array derive karna ho to memoized selector (`use-sync-external-store/with-selector` shim, ya library jaise Redux `useSelector`, Zustand) chahiye, warna naya reference → infinite loop/extra renders.

**Libraries**: react-redux (8+), Zustand, Jotai, TanStack Query/Store, Valtio, MobX bindings sab uSES (ya uske jaise) par based hain.

**Browser APIs as stores**: online/offline, `matchMedia`, `visibilityState`, `storage` event (2.11), `navigator.connection`. Ye "effect + setState" se kaafi behtar sync hote hain (initial value ka flash nahi, tearing nahi).

### 2. Why the Concept Exists

- **Context**: prop drilling aur HOC wrapper hell se bachne ke liye. Legacy context (`getChildContext`) `shouldComponentUpdate` ke beech me toot jaata tha, naya context API (16.3) propagation ko bypass-safe banata hai. Legacy context React 19 me hata di gayi.
- **Context me selector nahi** kyunki implementation simple aur predictable rakhne ka design choice tha (selector context RFC discuss hua, lekin ship nahi). Frequent-update state ke liye external stores ka ecosystem bana.
- **uSES (React 18)** concurrent rendering ke saath *external* stores ko correct rakhne ke liye aaya. Library authors ke liye primitive hai, "state manager" nahi. Pehle `useEffect`+`useState` se subscribe karte the jisme initial render aur subscribe ke beech ke updates miss ho sakte the aur tearing hoti thi.

### 3. Internal Working & Execution Flow

**Context**:
1. `createContext` ek object banata hai: `_currentValue` (renderer ke liye "current value" stack), `Provider`/`Consumer`.
2. Provider fiber `pushProvider` (render me neeche jaate waqt value set), `popProvider` (complete me wapas). Isi se nested providers ki shadowing kaam karti hai.
3. `useContext` → `readContext(Context)`: current value padhta hai aur `fiber.dependencies` me `{ context, memoizedValue, next }` jodta hai.
4. `updateContextProvider`: `Object.is(old, new)`, bhi `oldProps.children === newProps.children` ho to **bailout** (5.3). Value badli to `propagateContextChange`.
5. Consumer fiber ko lane milti hai (aur `dependencies.lanes`), `childLanes` ancestors me bubble. Render me `checkIfContextChanged` se component *chalta hai*.

**uSES**:
1. Mount: `getSnapshot()` padhta hai; dev me do baar call karke cache check; `hook.memoizedState = snapshot`; `pushStoreConsistencyCheck` (non-blocking lane render me); passive effect me `subscribeToStore`.
2. Update: naya snapshot padhta hai, purane se `Object.is`; badla to `markWorkInProgressReceivedUpdate`.
3. Store change callback → `forceStoreRerender(fiber)` → **SyncLane** update (snapshot compare karke jab `checkIfSnapshotChanged` true ho).
4. Render complete hone par `isRenderConsistentWithExternalStores` verify; fail → `renderRootSync` se dobara.

### 4. ASCII Diagrams

```
 Context propagation
 <Provider value=v2>   Object.is(v1,v2) = false
   ├─ A (memo, consumer)   ◄── lane set  ──► RE-RENDERS (memo bypass)
   ├─ B (memo, no read)    ◄── skip       (bailout)
   └─ C
       └─ D (consumer)     ◄── lane set  ──► RE-RENDERS
 subtree walk karke consumers dhundhe jaate hain
```
```
 Inline value trap                          children pattern fix
 function P(){ const [s]=useState();        function P({children}){ const [s,set]=useState();
   return <Ctx value={{s}}>                   const v = useMemo(()=>({s,set}),[s]);
     <Big/></Ctx> }   // naya {s} har render   return <Ctx value={v}>{children}</Ctx> }  // children identity stable
```
```
 Tearing (mutable store + sliced render)
 render A (reads store=0) ── yield ── store.value = 1 ── render B (reads store=1) ──► commit: A=0, B=1   ✖
 uSES: end of render me snapshot dobara check → badla → synchronous re-render → A=1, B=1   ✔
```
```
 Kya use karein?
 low-frequency, broad (theme/auth/locale/DI)       ─► React context
 frequent updates + selective subscription          ─► external store + uSES (Redux/Zustand/Jotai)
 server data (cache, refetch, dedupe)               ─► TanStack Query / RSC / loaders   (state manager mat bano)
 shareable/bookmarkable                              ─► URL state
 ek subtree ka local state                           ─► useState/useReducer + state neeche push (5.1)
```

### 5. Production-Grade Code Examples

**(a) Context render-storm: bad vs good**

```tsx
import { createContext, memo, useCallback, useContext, useMemo, useRef, useState, type ReactNode } from 'react';

const useRenderLog = (n: string) => { const c = useRef(0); c.current++; console.log(n, 'render #', c.current); };  // diagnostic

// ❌ ek mega context, inline value: har provider render par SAB consumers
const AppCtx = createContext<{ user: string; count: number; inc: () => void } | null>(null);
export function BadProvider({ children }: { children: ReactNode }) {
  const [user] = useState('ada'); const [count, setCount] = useState(0);
  return <AppCtx value={{ user, count, inc: () => setCount((c) => c + 1) }}>{children}</AppCtx>;   // naya object + naya fn har render
}

// ✅ state aur actions alag contexts, value memoized, provider children-pattern me
const CountStateCtx = createContext<number>(0);
const CountActionsCtx = createContext<{ inc: () => void } | null>(null);   // actions stable: dispatch jaisa

export function CounterProvider({ children }: { children: ReactNode }) {
  const [count, setCount] = useState(0);
  const inc = useCallback(() => setCount((c) => c + 1), []);
  const actions = useMemo(() => ({ inc }), [inc]);
  return (
    <CountActionsCtx value={actions}>
      <CountStateCtx value={count}>{children}</CountStateCtx>
    </CountActionsCtx>
  );
}
export const useCount = () => useContext(CountStateCtx);
export function useCountActions() {
  const v = useContext(CountActionsCtx);
  if (!v) throw new Error('useCountActions must be used within CounterProvider');   // missing provider fail-fast
  return v;
}

const IncButton = memo(function IncButton() {          // sirf actions padhta hai: count badalne par re-render NAHI
  useRenderLog('IncButton'); const { inc } = useCountActions();
  return <button onClick={inc}>+1</button>;
});
function CountView() { useRenderLog('CountView'); return <b>{useCount()}</b>; }
```
React Compiler (5.12) provider value ko automatically memoize kar deta hai, lekin context splitting ek design decision hai jo compiler nahi karega.

**(b) Strict context factory (type-safe, fail-fast)**

```tsx
import { createContext, use } from 'react';

export function createStrictContext<T>(name: string) {
  const Ctx = createContext<T | undefined>(undefined);
  Ctx.displayName = name;                               // DevTools me readable naam
  const useStrict = () => {
    const v = use(Ctx);                                 // React 19: conditional use bhi chalta
    if (v === undefined) throw new Error(`${name} provider missing (duplicate React copy ya galat tree?)`);
    return v;
  };
  return [Ctx, useStrict] as const;
}
// const [ThemeCtx, useTheme] = createStrictContext<Theme>('Theme');
// <ThemeCtx value={theme}>…</ThemeCtx>
```

**(c) Chhota store + uSES + selector (library ke bina)**

```tsx
import { useSyncExternalStore } from 'react';

export function createStore<S>(initial: S) {
  let state = initial;
  const listeners = new Set<() => void>();
  return {
    getState: () => state,                                         // same reference jab tak set na ho
    setState(updater: (s: S) => S) {
      const next = updater(state);
      if (Object.is(next, state)) return;                          // no-op update: notify nahi
      state = next;
      listeners.forEach((l) => l());                               // sab subscribers
    },
    subscribe(cb: () => void) { listeners.add(cb); return () => { listeners.delete(cb); }; },   // unsubscribe
  };
}

type Store<S> = ReturnType<typeof createStore<S>>;

export function useStore<S, T>(store: Store<S>, selector: (s: S) => T, server?: (s: S) => T): T {
  return useSyncExternalStore(
    store.subscribe,                                               // stable: store ka method
    () => selector(store.getState()),                              // selector primitive/stable reference return kare
    () => (server ?? selector)(store.getState()),                  // SSR/hydration snapshot (per-request store!)
  );
}

// Use
const cartStore = createStore({ items: [] as { id: string; qty: number }[], coupon: '' });
export const useCartCount = () => useStore(cartStore, (s) => s.items.reduce((n, i) => n + i.qty, 0));   // primitive: re-render sirf count badalne par
// ❌ useStore(cartStore, (s) => s.items.map(...))  → har call naya array → infinite loop. Memoized selector/shim chahiye.
```

**(d) Tearing lab (timing-dependent, khud chalao)**

```tsx
import { memo, startTransition, useState, useSyncExternalStore } from 'react';

const store = { value: 0, listeners: new Set<() => void>(),
  subscribe(cb: () => void) { store.listeners.add(cb); return () => { store.listeners.delete(cb); }; },
  get: () => store.value };

const slow = (ms: number) => { const end = performance.now() + ms; while (performance.now() < end); };

// ❌ mutable store ko render me seedha padhna
const ReadDirect = memo(function ReadDirect({ id, tick }: { id: string; tick: number }) {
  slow(8);                                                         // >5ms: React yield karega next fiber se pehle
  return <span data-id={id}>{id}={store.value} </span>;
});
// ✅ uSES
const ReadSafe = memo(function ReadSafe({ id, tick }: { id: string; tick: number }) {
  const v = useSyncExternalStore(store.subscribe, store.get);
  slow(8);
  return <span data-id={id}>{id}={v} </span>;
});

export function TearingLab({ safe }: { safe: boolean }) {
  const [tick, setTick] = useState(0);
  const C = safe ? ReadSafe : ReadDirect;
  return (<>
    <button onClick={() => {
      startTransition(() => setTick((t) => t + 1));                // time-sliced render shuru
      setTimeout(() => { store.value++; store.listeners.forEach((l) => l()); }, 0);   // render ke beech store mutate
    }}>go</button>
    <div id="out"><C id="A" tick={tick} /><C id="B" tick={tick} /><C id="C" tick={tick} /></div>
  </>);
}
// ReadDirect: aksar mixed values (A=0 B=1 C=1) dikhte hain = tearing. ReadSafe: hamesha ek jaisi. Timing-dependent, kuch runs me na dikhe.
```

**(e) Browser API as store (SSR-safe)**

```tsx
import { useSyncExternalStore } from 'react';

export function useMediaQuery(query: string): boolean {
  const subscribe = (cb: () => void) => {                          // query ke saath bind: query badle to re-subscribe (useCallback me bhi theek)
    const mql = matchMedia(query);
    mql.addEventListener('change', cb);
    return () => mql.removeEventListener('change', cb);
  };
  return useSyncExternalStore(subscribe, () => matchMedia(query).matches, () => false);   // server: false → hydration safe default
}
// Initial server HTML me false, client par mismatch ho to React client re-render se sync karta hai (hydration, 7.x).
```

**(f) Store ko context me do (per-request SSR safe, selective subscribe)**

```tsx
import { createContext, use, useRef, type ReactNode } from 'react';

const StoreCtx = createContext<ReturnType<typeof createStore<{ n: number }>> | null>(null);

export function StoreProvider({ initial, children }: { initial: { n: number }; children: ReactNode }) {
  const ref = useRef<ReturnType<typeof createStore<{ n: number }>> | null>(null);
  ref.current ??= createStore(initial);                            // har request/tree ka apna store (server par module singleton NAHI)
  return <StoreCtx value={ref.current}>{children}</StoreCtx>;      // context me store identity (rarely changes), value uSES se
}
export function useN() {
  const store = use(StoreCtx)!;
  return useStore(store, (s) => s.n);                              // sirf n badalne par re-render
}
```
(Pattern: Zustand ka "createStore + context" for Next.js/SSR.)

### 6. Real Enterprise Production Scenarios

- **God context** (`AppContext` me user, theme, cart, notifications, filters): koi bhi field badla, poora app re-render. Split + store.
- **Auth/session context** ki value (user object) har `/me` refresh par naya reference (same data, naya object) → app-wide re-render. Structural sharing ya compare-before-set.
- **Micro-frontends**: host aur remote ka alag React/context copy → consumer ko default value. Singleton React + shared context module (→ 9.x).
- **Redux → RTK migration**: react-redux 8+ uSES based hai, concurrent-safe. Purani custom `store.subscribe` + `forceUpdate` wale hooks tearing dete the.
- **SSR + store**: module-level singleton store server par sab users share karte hain (data leak, security section). Per-request store.
- **Real-time dashboards**: har tick par global store update, selectors ke bina sab re-render. Selector + batching (rAF) ya Zustand/Jotai atoms.
- **Design systems**: theme context + CSS custom properties (2.4). Theme change React re-render ki jagah CSS variable switch se (fan-out kam).
- **A/B flags**: context me flags, lekin flag evaluation async arrive hota hai: default value flash (CLS/LCP) aur hydration mismatch (→ 7.x).

### 7. Common Implementation Mistakes

- Inline `value={{ ... }}`/`value={[a, b]}`/inline functions provider me.
- Ek mega-context, ya context ko global store ki tarah use karna (typing, mouse position).
- `memo` se context re-render rokne ki ummeed.
- Selector context me expect karna.
- `getSnapshot` se naya object/array return karna (infinite loop), `subscribe` har render naya banana.
- Mutable store ko render me seedha padhna, ya `useEffect`+`useState` se manually subscribe karna (render aur subscribe ke beech ka update miss).
- `getServerSnapshot` na dena SSR me (error/hydration mismatch).
- Context default value pe depend karna provider-missing detect karne ki jagah.
- Server par module-level store.
- Context value (object) mutate karna (consumers ko pata nahi chalta).
- Provider ko component ke andar naye `createContext` ke saath define karna (har render naya context identity).

### 8. Performance Implications

- Context change cost = subtree walk + consumers ka re-render (+ unke children agar naye elements dein). Splitting aur memoized values se consumers kam.
- **Context vs store**: store selectors per-component subscription dete hain: sirf jis slice par depend, wahi re-render. High-frequency data ke liye zaroori.
- uSES updates **SyncLane**: bade store update par blocking render. Store ke notifications ko batch karo (ek tick me ek notify, rAF), selectors cheap rakho.
- uSES dev me `getSnapshot` do baar call karta hai (cache check). Expensive selector ko memoize karo.
- `use-sync-external-store/with-selector` equality-based re-render rokta hai.
- React Compiler (5.12) provider values aur derived objects ki identity stabilize karta hai, lekin context *architecture* (split/selectors) phir bhi tumhari design problem hai.
- Measure: Profiler "why did this render" (5.12) me "Context changed" dikhta hai.

### 9. Security Implications

- **Context/store me secrets** (access tokens, PII): same-origin script fiber/store inspect kar sakti hai (5.2). Token HttpOnly cookie/BFF me rakho.
- **Redux DevTools/store exposure in prod**: extension aur `window.__REDUX_DEVTOOLS_EXTENSION__` state expose kar sakte hain. Prod me devtools off ya `sanitize`/state-transformers.
- **Persisted stores** (redux-persist, zustand/persist) sensitive data ko localStorage me (2.11) rakhte hain. Allow-list, encryption ka limited fayda (XSS), logout par wipe.
- **SSR cross-request leak**: module-level store/singleton server process me sab users ke beech shared. Per-request store (code (f)).
- **State serialization into HTML**: `JSON.stringify(state)` ko `<script>` me inject karte waqt `<`/U+2028 escape (XSS), aur sensitive fields strip.
- **Authorization via context**: `isAdmin` context flag UI gate hai, enforcement nahi (server-side).
- Cross-tab store sync (`storage` event/BroadcastChannel) me origin/message validation.
- Third-party providers (analytics/consent wrappers) tree ke upar = trust boundary (→ 11.5).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| DI / low-frequency | React context | No selector, propagation cost |
| Selective subscription over context | `use-context-selector`, store-in-context | Extra lib/pattern |
| Global client state | Redux Toolkit, Zustand, Jotai, Valtio | Boilerplate vs minimal vs atomic vs proxy-based; all uSES-based |
| Server cache | TanStack Query, SWR, RSC/loaders | State manager banane se bacho |
| Fine-grained reactivity | Signals (Preact signals, Solid) (3.8, 10.5) | Different model, integration bridges |
| URL/shareable state | Router search params | Serialization limits |
| State machines | XState | Explicitness, verbosity |
| Other frameworks | Vue `provide/inject` + reactive (tracks fine-grained), Angular DI + signals | Built-in fine-grained deps |

### 11. Best Practices & When NOT to Use Them

- Context ko DI/slow-changing values ke liye. Value memoized, provider children-pattern, state/actions split.
- Frequent shared state = external store + selectors, uSES ke through.
- `getSnapshot` cached, `subscribe` stable, SSR snapshot, per-request store.
- Server state ko query lib/framework me, client store me copy mat karo.
- Provider-missing par fail-fast.
- **Kab NOT**: context ko Redux ka replacement samajhna; chhote apps me store library jab prop drilling 2 level ho; custom uSES store jab Zustand/Redux kaafi ho; context me secrets.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "React context is a dependency-injection channel, not a state manager. When a provider's value changes by Object.is, React walks the provider's subtree, finds fibers that read that context, and schedules them to re-render, even if they're wrapped in memo, and there are no selectors, so a consumer re-renders when any part of the value changes. That's why inline provider values, mega-contexts and frequently changing data cause render storms; my fixes are splitting state from stable actions, memoizing values, and structuring providers to take children so the rest of the subtree keeps its element identity. For frequently changing shared state I use an external store through useSyncExternalStore, which Redux, Zustand and friends already do. It exists because concurrent rendering yields mid-render, so a mutable store can change between two components rendering, producing tearing; uSES reads a snapshot, verifies at the end of a concurrent render that the store hasn't changed, and re-renders synchronously if it has, which also means store-driven updates are blocking rather than transitions. The contract is that getSnapshot returns a cached immutable value, subscribe is stable, and a server snapshot matches hydration. On the server I create the store per request, because a module-level singleton leaks data across users, and I keep tokens out of context and stores because anything in React's tree is readable by an XSS payload."

**Likely follow-ups**: *Why does a memoized consumer still re-render on context change? How would you stop one context update from re-rendering the whole app? What is tearing and how does uSES prevent it? Why must `getSnapshot` return a cached value? Context vs Redux/Zustand? Why is a module-level store dangerous in SSR?*

### 13. Official Documentation & Further Reading

- react.dev: `createContext`, `useContext`, `use`, "Passing Data Deeply with Context", "Scaling Up with Reducer and Context", `useSyncExternalStore`
- React 18 WG: "useSyncExternalStore" discussion (tearing explained), `use-sync-external-store` package
- React source: `ReactFiberNewContext.js` (`propagateContextChange`), `ReactFiberHooks.js` (`mountSyncExternalStore`)
- Zustand docs: "Setup with Next.js" (per-request store); react-redux docs on `useSelector` and uSES

---

## 5.11 React 19: Actions, Forms, `useActionState`, `useOptimistic`, `ref` as Prop, Resource APIs & Document Metadata

### 1. Detailed Conceptual Explanation

React 19 ka core idea: **Actions**. `startTransition` ab async functions accept karta hai, aur transitions me pass kiye gaye functions "Actions" kehlate hain. Action sirf state update nahi karta, async requests jaisa side effect bhi kar sakta hai, aur React Transition ko tab tak khatam nahi maanta jab tak wo kaam complete na ho. Ye 5.8 ke transition model ka extension hai: pending state, errors, optimistic updates aur sequencing ab React sambhalta hai.

**Action ki teen jagah**: (1) `startTransition(async () => {...})`, (2) `<form action={fn}>` / `<button formAction={fn}>`, (3) `useActionState` ka dispatch.

**Form actions**: `<form>` ka `action` prop ek function le sakta hai jo `FormData` ke saath call hota hai, aur wo apne aap transition me chalta hai (pending UI, `useFormStatus` ke saath integration). Action successful hone par React uncontrolled form ko automatically reset karta hai, aur manual reset ke liye `requestFormReset` API hai. `action` me string URL bhi chalta hai (progressive enhancement, RSC server functions ke saath, → 7.x).

**`useActionState(action, initialState, permalink?)`** → `[state, formAction, isPending]`. Ye Actions ko ek Transition ke andar order karta hai aur Action ki state aur pending status deta hai. `action(prevState, formData)` ka return value naya `state` banta hai. Actions **sequentially** chalte hain (pichla khatam hone par agla), aur har action ko pichla state milta hai. Pehle iska naam canary me `useFormState` tha (purane tutorials me galat naam milega). Manually dispatch karna ho to transition ke andar karna zaroori hai (form `action` prop ye khud karta hai). Optional `permalink` string progressive enhancement ke liye hai.

**`useFormStatus()`** (`react-dom`): parent `<form>` ke action ka status deta hai, aise jaise form koi Context provider ho, aur `pending`, `data`, `method`, `action` return karta hai. **Gotcha**: ye hook *us component me kaam nahi karta jo khud `<form>` render karta hai*. Use form ke **andar render hone wale child component** me call karo, warna `pending` hamesha `false` rahega.

**`useOptimistic(state, reducer?)`** → `[optimisticState, addOptimistic]`. Transition chalte waqt state update dikhane ke liye. Transition khatam hote hi UI **real state** par wapas aa jata hai: success me real state naya hota hai (parent ne update kiya), failure me optimistic value apne aap revert. `addOptimistic` sirf Action/transition ke andar call karo. Internally ye 5.5 ke update queue/rebasing ka use karta hai (optimistic updates ek alag priority par, transition ke commit par drop hote hain; exact mechanism version-dependent).

**`use`** (5.9) aur **`ref` as prop**:
- Refs ab props ki tarah milte hain, `forwardRef` ki zarurat nahi. `forwardRef` abhi chalta hai lekin future me deprecate hoga. `element.ref` deprecated hai, uski jagah `element.props.ref`; access par warning aati hai.
- Ref callback ab cleanup function return kar sakta hai jo unmount par chalta hai.
- Isiliye **implicit return gotcha**: `ref={el => (inputRef.current = el)}` ek value return karta hai jise React cleanup function maanta hai, isliye TypeScript React 19 me iska reject karta hai, braces me body likho.
- StrictMode ab initial mount par ref callbacks ko double-invoke karta hai, aur `useMemo`/`useCallback` second render me pehle render ka memoized result reuse karte hain.

**Document metadata, stylesheets, scripts**: component tree me kahin bhi `<title>`, `<meta>`, `<link>` render karo, React unhe `<head>` me hoist karta hai. Stylesheets ke liye React ensure karta hai ki wo head me insert ho chuki hain us Suspense boundary ko reveal karne se pehle jo unpar depend karti hai (`precedence` prop ordering/dedupe deta hai). Ye 2.3 ke render-blocking CSS model se milta hai: stylesheet late ho to reveal late hota hai.

**Resource preloading APIs**: React 19 `preinit`, `preload`, `prefetchDNS`, `preconnect` APIs deta hai taaki fonts jaise additional resources ka discovery stylesheet loading se bahar aa jaye. Ye 2.2/2.3 ke resource hints ka programmatic, dedupe-aware version hai, aur render/effect/handler me call ho sakta hai.

**Custom Elements**: React 19 Custom Elements Everywhere ke saare tests pass karta hai. Matlab props properties ki tarah set ho sakti hain (2.10 ke design-system-as-Web-Components scenario me bada fayda).

**Removed/changed (migration)**: string refs, legacy context (`contextTypes`/`getChildContext`), UMD builds, `react-test-renderer` deprecated (RTL par jao); (background knowledge, verify) `ReactDOM.render/hydrate/unmountComponentAtNode/findDOMNode`, function-component `propTypes`/`defaultProps`. Upgrade se pehle 18.3.1 chalao jo deprecation warnings deta hai, aur TS types ke liye `npx types-react-codemod@latest preset-19` use karo.

### 2. Why the Concept Exists

- **Mutation UX boilerplate**: har form me `isSubmitting`, `error`, `optimistic`, rollback, race handling, aur "double submit" haath se likhna padta tha. Actions ye ek mechanism me le aaye.
- **Progressive enhancement/server integration**: forms native web ka primitive hain. `action` prop React ko un par wapas laaya, aur RSC/server functions ke saath JS-load se pehle bhi kaam kar sakta hai (→ 7.x).
- **`ref` as prop**: `forwardRef` wrapper-ritual aur confusing types hata diye. **Ref cleanup** effects jaisi symmetry deta hai.
- **Head/stylesheet/preload APIs**: `react-helmet`-jaise third-party aur manual `<link>` hacks hataye, aur Suspense/streaming ke saath correct ordering ke liye.
- **React 18.3** release ka maqsad tha deprecations pehle dikhana taaki 19 upgrade gradual ho.

### 3. Internal Working & Execution Flow

1. **Transition me async fn**: `startTransition(fn)` fn ko call karta hai, thenable milne par React us transition ko **async action** track karta hai. Is dauran jo updates us transition lane me hain wo **entangled** ho jaate hain (5.8) taaki action khatam hone tak ek hi atomic commit me aayein. `useTransition` ka `isPending` urgent lane me `true` hota hai, aur action poora hone par transition ke saath `false`.
2. **`useActionState`**: hook ek action queue rakhta hai. Dispatch → agar pichla action in-flight hai to queue me, warna transition me run. Action ka result thenable ho to state resolve hone par update; isPending queue ke hisaab se.
3. **Form action**: `<form action={fn}>` submit par React `FormData` banata hai, `fn` ko transition me run karta hai, `useFormStatus` ke liye form ki state `FormStatus` context jaisi propagate karta hai, aur success par form reset (uncontrolled inputs).
4. **Errors**: action throw kare to error nearest error boundary tak jaata hai (transition ke baad), jabki validation errors ko `useActionState` ke state se return karna recommended hai.
5. **`useOptimistic`**: `addOptimistic` ek optimistic update enqueue karta hai jo current transition ke dauran apply hota hai aur transition commit par rebase se drop (5.5). Isliye real state ka update (parent se) same transition me aana zaroori hai.
6. **Head hoisting**: React DOM `<title>/<meta>/<link>` ko "hoistable" resources maanta hai (`HostHoistable`), `document.head` me insert karta hai, stylesheets ko precedence list me dedupe/order karta hai, aur Suspense reveal ko stylesheet load se gate karta hai (`suspensey` resources).
7. **Resource APIs** render ke dauran call ho to React dedupe karke SSR me early hints/`<link>` emit karta hai aur client me appropriate insert/`preload` karta hai (5.7 ka frameworks interplay: Next Metadata API head ownership le sakta hai).

### 4. ASCII Diagrams

```
 Action lifecycle (form)
 submit ─► [urgent] isPending = true ─► transition: await action(prevState, formData)
                                              │ thrown error ─► nearest error boundary
                                              ▼ resolved
                 commit: state = returned value ; optimistic overlay dropped ; (success) form reset ; isPending = false
```
```
 useOptimistic
 real state:        [A]                                 [A, B]  (parent update, same transition)
 optimistic view:   [A] ── addOptimistic(B) ──► [A,B*] ───────► [A,B]   (overlay hata, real match)
 failure:           [A] ── addOptimistic(B) ──► [A,B*] ───────► [A]     (auto revert)
```
```
 useFormStatus scope
 <form action={fn}>              ❌ pending yahan padhoge to false
   <SubmitButton/>               ✅ is child me useFormStatus() → pending
 </form>
```
```
 Metadata / resources
 <ProductPage>                                  <head>
   <title/> <meta/> <link rel=stylesheet precedence>  ──hoist──►   <title> <meta> <link> (dedupe, ordered)
   preload(img) / preconnect(cdn)                                    <link rel=preload> (early)
 Suspense reveal stylesheet load tak ruka rehta hai (render-blocking jaisa, 2.3)
```

### 5. Production-Grade Code Examples

**(a) Form: `useActionState` + `useFormStatus` + validation (client fetch version)**

```tsx
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';

type FormState = {
  status: 'idle' | 'ok' | 'error';
  message?: string;
  fieldErrors?: { name?: string };
  values?: { name: string };                               // submitted values wapas: reset ke baad input na udhe
};

async function saveProfile(_prev: FormState, formData: FormData): Promise<FormState> {
  const name = String(formData.get('name') ?? '').trim();
  if (name.length < 2) {
    return { status: 'error', fieldErrors: { name: 'Kam se kam 2 characters' }, values: { name } };   // validation error = return, throw nahi
  }
  const res = await fetch('/api/profile', {
    method: 'POST', body: formData, credentials: 'same-origin',          // CSRF: SameSite cookie + token/Origin check server par (2.11)
    headers: { 'Idempotency-Key': crypto.randomUUID() },                 // double-submit/retry safe (server enforce kare)
  });
  if (!res.ok) return { status: 'error', message: 'Save nahi ho paya', values: { name } };
  return { status: 'ok', message: 'Saved', values: { name } };
}

function SubmitButton() {                                   // form ke ANDAR ka child: useFormStatus yahin kaam karta hai
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{pending ? 'Saving…' : 'Save'}</button>;
}

export function ProfileForm() {
  const [state, formAction, isPending] = useActionState(saveProfile, { status: 'idle' });
  return (
    <form action={formAction} aria-busy={isPending}>
      <label>Name
        <input name="name" defaultValue={state.values?.name ?? ''} aria-invalid={!!state.fieldErrors?.name}
               aria-describedby="name-err" />
      </label>
      <p id="name-err" role="alert">{state.fieldErrors?.name}</p>
      <SubmitButton />
      <p role="status" aria-live="polite">{state.message}</p>
    </form>
  );
}
```
Gotcha: action "complete" hone par uncontrolled form reset hota hai, validation error return karne par bhi. Isliye `values` state me wapas bhejke `defaultValue` se restore karte hain (reset behavior apne React version par verify karo). Action sequencing: ek action chal raha ho to agla queue hota hai, lamba action UX block karta hai.

**(b) `useOptimistic`: todo add (client-generated stable id)**

```tsx
import { useOptimistic } from 'react';

type Todo = { id: string; title: string; pending?: boolean };

export function Todos({ todos, addTodo }: { todos: Todo[]; addTodo: (t: Todo) => Promise<void> }) {
  const [optimistic, addOptimistic] = useOptimistic<Todo[], Todo>(
    todos,
    (current, next) => [...current, { ...next, pending: true }],
  );

  async function action(formData: FormData) {
    const todo: Todo = { id: crypto.randomUUID(), title: String(formData.get('title') ?? '') };   // client id = server ko bhi bhejo
    addOptimistic(todo);                                   // turant dikhao (Action ke andar)
    await addTodo(todo);                                   // parent isme real todos state update kare (same transition)
  }

  return (
    <>
      <form action={action}><input name="title" required /><button>Add</button></form>
      <ul>
        {optimistic.map((t) => (
          <li key={t.id} style={{ opacity: t.pending ? 0.5 : 1 }}>{t.title}</li>   {/* same id optimistic aur real me: remount nahi (5.4) */}
        ))}
      </ul>
    </>
  );
}
// Failure par optimistic row apne aap gayab; user ko error batane ke liye addTodo throw/return karke toast ya error state.
```

**(c) `ref` as prop + cleanup, aur implicit-return gotcha**

```tsx
import type { ComponentProps } from 'react';

// React 19: forwardRef ki zarurat nahi
export function TextInput({ ref, ...props }: ComponentProps<'input'>) {
  return <input ref={ref} {...props} />;
}

// Ref callback with cleanup: observer lifecycle element ke saath
export function Measured({ onWidth }: { onWidth: (w: number) => void }) {
  return (
    <div ref={(el) => {
      if (!el) return;                                     // React 19 cleanup-style me null call nahi hota (StrictMode dev me double-invoke)
      const ro = new ResizeObserver(([e]) => onWidth(e.contentRect.width));
      ro.observe(el);
      return () => ro.disconnect();                        // unmount par
    }} />
  );
}

// ❌ implicit return: assignment ki value cleanup maani jaati hai (TS error)
// <input ref={(el) => (inputRef.current = el)} />
// ✅ braces
// <input ref={(el) => { inputRef.current = el; }} />
```
Inline ref callback har render naya function hai to React purana cleanup + naya setup chalata hai (5.3 ka detach/attach). Stable callback (`useCallback`/module-level) rakho jab setup mehenga ho.

**(d) Metadata + resource APIs**

```tsx
import { preconnect, preload, preinit } from 'react-dom';

export function ProductPage({ product }: { product: { name: string; summary: string; heroUrl: string } }) {
  preconnect('https://cdn.example.com');                                        // 2.2: handshake pehle
  preload(product.heroUrl, { as: 'image', fetchPriority: 'high' });             // LCP image (2.3): discovery gap bharo
  preinit('/css/product.css', { as: 'style', precedence: 'default' });          // stylesheet fetch + insert

  return (
    <article>
      <title>{product.name}</title>                                              {/* head me hoist */}
      <meta name="description" content={product.summary} />
      <link rel="stylesheet" href="/css/widgets.css" precedence="default" />     {/* dedupe + ordering; Suspense reveal isse gated */}
      <h1>{product.name}</h1>
    </article>
  );
}
// Next.js jaise frameworks head/metadata ke owner hote hain (Metadata API): dono mix karoge to duplicates/precedence issues, framework docs verify karo (→ 7.x).
```

**(e) Migration checklist (PowerShell/Windows me bhi chalega)**

```bash
npm i react@18.3.1 react-dom@18.3.1          # pehle deprecation warnings dekho
npx react-codemod@latest react-19 ./src      # codemod preset (available recipes verify karo)
npx types-react-codemod@latest preset-19 ./src
npm i react@19 react-dom@19 @types/react@19 @types/react-dom@19
# tests: react-test-renderer → @testing-library/react ; UMD <script> tags → ESM CDN/bundler
# libraries: peerDependencies me react@^19 support check (MUI, router, form libs…)
```

### 6. Real Enterprise Production Scenarios

- **Checkout/cart/like buttons**: optimistic UI + server reconcile. Idempotency key, stable client IDs, error toast, accessibility announcements.
- **Large forms (insurance/banking)**: bahut fields, validation rules complex. `react-hook-form` ya schema (Zod) + Actions ka combo. Controlled vs uncontrolled re-render cost (5.6).
- **Double-submit incidents**: pending state UX hai, backend idempotency zaroori.
- **Server Actions at scale** (Next.js): auth/authorization per action, rate limits, payload size, error redaction (→ 7.x, 11.x).
- **Migration waves**: design-system `forwardRef` hata ke ref-prop, third-party libs ka peerDependency lag, tests `react-test-renderer` se RTL.
- **Head management**: `react-helmet` removal, framework metadata API se coordination, canonical/OG tags SSR me.
- **Stylesheet precedence**: micro-frontends/CMS CSS ordering bugs; Suspense reveal ko stylesheet block karta hai (LCP).
- **Design systems with Web Components**: React 19 custom-element prop handling se wrapper libraries (e.g. `@lit/react`) simplify.
- **A/B experiments**: forms ke Action behaviour (reset, sequencing) ko analytics funnel se align karo.

### 7. Common Implementation Mistakes

- `useFormStatus` ko form render karne wale same component me call karna (`pending` hamesha false).
- `useActionState` dispatch ko transition ke bahar manually call karna.
- Optimistic update dikhana lekin real state transition me update na karna (UI revert ya stuck).
- Validation error ko `throw` karna (error boundary), jabki state return hona chahiye.
- Form reset se user input udna (values state me wapas na bhejna).
- Sequential action queue ko ignore karna (lamba action agle submit ko rok deta hai).
- `await` ke baad manual `setState` ko transition me wrap na karna (5.8).
- Ref callback me implicit return; stale `element.ref` use; forwardRef + naye ref prop ko mix.
- `useOptimistic` ko persistence samajhna.
- Server action ko private function maan lena (neeche security).
- Framework head API aur React native `<title>` dono se same tag set karna.
- `preload` ke `as`/`crossOrigin` mismatch (double fetch, 2.3).

### 8. Performance Implications

- Actions transitions hain: UI responsive, lekin **action ke andar ka sync kaam** (state updates ka render) blocking nahi rehta jab transition lane me hon (5.8). Pending UI urgent lane me turant dikhta hai.
- **Optimistic UI** perceived latency ko network RTT (2.2) se decouple karta hai: user ko turant feedback, INP behtar (2.8).
- **Serial action queue** latency add kar sakta hai: rapid taps par har action poora chalega. Debounce/coalesce ya latest-wins semantic apne action me.
- Form reset ek extra update. Bade forms me controlled inputs (har keystroke re-render) vs uncontrolled (Actions ka natural fit) ka fark bada hota hai (5.6).
- **Stylesheet precedence + Suspense gating**: late CSS reveal late kar deta hai (render-blocking jaisa, 2.3). Critical CSS chhota rakho.
- **Preload/preinit** sahi use LCP bachata hai, lekin zyada preloads priority inflation (2.3).
- `useOptimistic` overlay re-renders: optimistic list bahut badi ho to render cost (virtualize).

### 9. Security Implications

- **Server Actions/form actions server par public HTTP endpoints hain.** Har call par: authentication, **per-action authorization** (object-level), input validation (schema), rate limiting, idempotency. UI-level hiding enforcement nahi. CSRF: SameSite cookies + origin checks (frameworks kuch layers dete hain, verify), aur sensitive actions par re-auth.
- **RSC/Flight protocol security**: Dec 2025 me React team ne RSC packages par security advisories publish kiye. `react-server-dom-*`/framework versions patched rakho aur advisories follow karo (→ 7.x, 11.x). Server-function arguments ko untrusted maano.
- **Action state ka data leak**: `useActionState` ka state client tak jaata hai (aur permalink/progressive enhancement me HTML me bhi). Secrets, internal IDs, stack traces return mat karo.
- **Optimistic UI misleading**: unauthorized/fail hone wale action ko success dikhana confusing/exploitable (user ko false confirmation). Failure par clear rollback + error.
- **`action`/`formAction` ko user-controlled string dena**: `javascript:` URL jaisa injection surface. Sirf functions ya validated same-origin URLs.
- **Double-submit/replay**: idempotency keys server par enforce.
- **Head hoisting**: user-controlled `<title>/<meta>/<link>` injection (open graph spoofing, `<link rel=stylesheet href=attacker>` CSS exfiltration, 2.4). Escape/validate, CSP `style-src`.
- **`ref` cleanup/observers** me untrusted data ka use nahi, standard XSS rules (5.1).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Mutations + pending/optimistic | React Actions / TanStack Query `useMutation` / SWR `mutate` | Built-in small scope vs cache-aware invalidation |
| Complex forms | react-hook-form / Formik / TanStack Form + Zod | Validation perf, DX vs native Actions simplicity |
| Router-integrated mutations | React Router/Remix actions, `useFetcher` | Framework coupling, revalidation built-in |
| Server mutations | Next Server Actions / REST/GraphQL/tRPC | RPC convenience vs explicit API contract |
| Head management | Native metadata / framework Metadata API / react-helmet | Ownership conflicts |
| Progressive enhancement | Native `<form>` + server handling / htmx | Less client state control |
| Refs forwarding | `ref` prop / `forwardRef` (legacy) / `useImperativeHandle` | API simplification vs older React support |
| Other frameworks | Vue `v-model`, Angular reactive forms, SvelteKit form actions | Different conventions |

### 11. Best Practices & When NOT to Use Them

- Validation errors state me return karo, unexpected failures throw karo (error boundary).
- Optimistic UI me stable client IDs, aur real state same transition me update. Failure UX alag se.
- `useFormStatus` child components me, accessibility (`aria-live`, error focus).
- Mutation endpoints par authZ + validation + idempotency + rate limits.
- Metadata/preload ke liye ek owner (framework ya React), duplicate mat karo.
- Migration: 18.3.1 → codemods → 19, libs ke peerDeps check.
- **Kab NOT**: Actions har chhote handler ke liye (simple `onClick` + `fetch` kaafi); `useOptimistic` jahan failure common/dangerous (payments final confirm); native form actions jahan complex field-level validation perf libs (RHF) behtar; `forwardRef` hata dena jab React <19 ko bhi support karna ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "React 19's Actions generalize transitions to async work: you pass an async function to startTransition, a form action prop or useActionState, and React manages the pending state, error propagation to the nearest error boundary, sequencing, optimistic overlays and form reset, so we stop hand-writing isSubmitting flags and rollback code. useActionState gives you the latest returned state plus a pending flag and queues actions so they run in order; useFormStatus lets any child inside a form read its pending state, but not the component that renders the form itself; and useOptimistic shows an expected value during the transition and automatically reverts to the real state when it ends, so the real state must update inside the same Action. Updates after an await still need to be wrapped in a transition. In practice I return validation errors as state, throw only for unexpected failures, return the submitted values so the form reset doesn't wipe user input, generate stable client IDs so optimistic and real rows don't remount, and treat every action as a public endpoint with its own authentication, authorization, validation, rate limiting and idempotency. Beyond forms, React 19 lets function components receive ref as a normal prop, supports ref cleanup callbacks, hoists title, meta and link tags into the head, ties stylesheet loading to Suspense reveal, and provides preload and preconnect APIs, and I migrate through 18.3 first, with codemods, and by checking third-party peer dependencies."

**Likely follow-ups**: *What is an Action? `useActionState` vs `useState` + submit handler? Why does `useFormStatus` return `pending: false` in my component? How does `useOptimistic` roll back? Why does my form reset after returning a validation error? How would you secure a server action? What changed with `ref` in React 19?*

### 13. Official Documentation & Further Reading

- react.dev: React 19 release post and Upgrade Guide, `useActionState`, `useFormStatus`, `useOptimistic`, `<form>`, `startTransition`, `requestFormReset`, `preload/preinit/preconnect/prefetchDNS`, `<title>/<meta>/<link>` (hoisting)
- React 18.3 release (deprecation warnings), `react-codemod`, `types-react-codemod`
- Frameworks: Next.js Server Actions & Security docs; React Router actions
- OWASP guidance on CSRF and mass assignment; React Security advisories page (→ 11.x)

---

## 5.12 React Compiler, Rules of React, and Profiling React (DevTools Profiler, Performance Tracks)

### 1. Detailed Conceptual Explanation

**React Compiler** ek **build-time optimizing compiler** hai jo components aur hooks ko analyze karke **automatic memoization** deta hai, yaani `useMemo/useCallback/memo` jo tum haath se likhte the, ab compiler value-by-value generate karta hai. Pehla stable release 7 Oct 2025 ko aaya, Meta ke major apps par battle-tested hai, aur React aur React Native dono par chalta hai. Ye 5.1 me padhe "element identity change = child re-render" problem ka compile-time solution hai.

**Kaise kaam karta hai (conceptual)**: Abhi ye Babel plugin ke roop me implemented hai, lekin Babel ke AST ko apne **HIR** me lower karta hai aur kai compiler passes se code ka data-flow aur mutability samajhta hai. Isse wo rendering me use hone wali values ko granularly memoize kar paata hai, conditional memoization samet, jo manual memoization se possible nahi (jaise early return ke baad ka code bhi memoize ho sakta hai). Output me ek chhota **cache array** (`_c(n)` from `react/compiler-runtime`) hota hai, jisme har memoized expression ke inputs aur result slots me store hote hain (ek secondary source ke mutabiq granularity per-expression hai, per-component nahi).

**Compatibility & rollout**:
- React 17+ ke saath compatible. Purane React (17/18) ke liye `react-compiler-runtime` package install karo aur config me `target: '17'|'18'` do. React 19 me runtime built-in hai.
- Config options: `compilationMode` (kaun se functions compile hon: sab, sirf annotated, ya heuristic-based), `target`, `panicThreshold` (problem wale components par build fail kare ya skip kare, production me `'none'` recommended), `logger`, aur `gating` (runtime feature flag se A/B ya gradual rollout). `'use memo'` annotation-mode me opt-in, `'use no memo'` opt-out escape hatch (background, verify).
- Class components compile nahi hote (secondary source).
- Build tools: Babel, Vite (`vite-plugin-react` me Babel plugin ke through), Rsbuild; Expo, Vite aur Next.js ke saath partnership hai taaki naye apps compiler enabled shuru ho saken. oxc aur swc support par kaam chal raha hai. Ek secondary source (April 2026) ke mutabiq Vite 8 + `@vitejs/plugin-react` v6 me Babel hata, aur compiler ke liye alag preset/plugin lagta hai. Apni versions ke docs verify karo. Plugin Babel chain me **pehla** hona chahiye (secondary).
- **Lint**: compiler-powered rules ab `eslint-plugin-react-hooks` ke recommended preset me hain, flat config me `reactHooks.configs.flat.recommended`, aur compiler install kiye bina bhi lint chalta hai, isliye upgrade me risk nahi. Purana `eslint-plugin-react-compiler` hata sakte ho. (Ye 5.1 ke "preset naam verify karo" note ka resolution hai.)

**Existing `useMemo/useCallback/memo` ka kya**: Existing code me memoization rehne do ya hataane se pehle carefully test karo, kyunki hatane se compiler ka output badal sakta hai. Manual memo ab bhi escape hatch hai, jaise memoized value effect dependency ho aur effect baar baar fire na ho.

**Rules of React (compiler ki assumptions)**: compiler tabhi correct optimize karta hai jab code ye rules follow kare. Short list:
1. **Components aur hooks pure**: same inputs → same output, render me side effects nahi (5.1).
2. **React components/hooks ko call karta hai**: component function ko seedha call mat karo, hooks ko values ki tarah pass mat karo.
3. **Props, state, hook arguments/return values aur JSX me pass ki gayi values immutable** maano (mutate karna = compiler/React dono ke liye galat).
4. **Hooks ke rules**: top-level, sirf components/hooks me.
5. **Refs**: `ref.current` render ke dauran padhna/likhna nahi (lazy init exception), sirf effects/handlers me.
6. Side effects effects/handlers me, render me nahi.

Violation par compiler zyadatar us component ko **skip** kar deta hai (safe bailout) aur lint batata hai. Jo violations compiler detect nahi kar paata (jaise module-level mutable object ko render me mutate karna), wo silently galat output de sakti hain. Isliye lint + StrictMode + tests ek saath chalane chahiye.

**Compiler kya nahi karta**: commit/DOM cost kam nahi karta, state placement ya context architecture nahi fix karta (5.10), huge lists virtualize nahi karta, expensive computation ka algorithmic cost nahi hatata, aur Suspense/waterfalls/hydration issues nahi sudharta.

### Profiling React

**Methodology (2.12 ka React-specific loop)**: RUM me INP/LoAF attribution (2.8) → lab me production-like build + CPU throttle trace → **React-level attribution** → fix → verify field me.

**Tools**:
- **React DevTools Profiler**: commits record karta hai. Flamegraph/Ranked views, har component ka render time, aur settings me "**Record why each component rendered**" (props/state/hooks/context changed ya parent rendered). Ye 5.3 ke bailout reasoning ka direct window hai. Compiled components par DevTools "Memo ✨" jaisa badge dikhata hai (background, verify).
- **`<Profiler>` component** (5.3): programmatic `actualDuration` vs `baseDuration`. Production me disabled jab tak profiling build use na ho.
- **React Performance Tracks (19.2)**: Chrome DevTools performance profiles me custom tracks add hote hain; Components track dikhata hai React kaun se component tree par render ya effects run kar raha hai, aur labels jaise "Mount" aur "Blocked" (jab rendering ko React ke bahar ke kaam ke liye yield karna pada). Do primary tracks hain. Dusra track scheduler/lanes ka view deta hai (naming aur availability: dev aur profiling builds me hi, verify). Ye 2.12 ke custom-tracks idea se seedha judta hai.
- **Chrome Performance panel**: main-thread flame chart, LoAF, Event Timing (2.8/2.12). React tracks ke saath align karke dekho ki React ka kaam browser ke style/layout/paint (2.4–2.7) se kitna alag hai.
- Third-party dev tools (e.g. `why-did-you-render`, `react-scan`) jo re-renders visualize karte hain (dev-only, verify).

**Production profiling build**: React ka profiling bundle (`react-dom/profiling`) production jaisa optimized hai lekin Profiler/trace hooks enabled. Alias se swap karte hain (code (e)), sirf staging/CI me.

### 2. Why the Concept Exists

- **Manual memoization ki dikkat**: bahut zyada (har jagah `useMemo/useCallback/memo`), galat deps, referential-identity bugs, aur code noise. Team ko "kaha memo lagana hai" ka cognitive load.
- **Compiler (React Forget lineage)** ka bet: React ka programming model (pure render, immutable data) itna regular hai ki tool automatically optimal memoization nikal sakta hai. React team ki compiler exploration 2017 ke Prepack se shuru hui thi.
- **Rules of React ko enforceable banana**: compiler ke analysis ko lint me bhi expose kiya, jisse latent bugs milte hain.
- **Profiling tools**: concurrent React me kaam time-sliced aur multi-lane hai (5.8), isliye alag React-aware tracks chahiye jo browser-level traces ko component-level meaning dein.

### 3. Internal Working & Execution Flow

**Compiler pipeline (conceptual)**:
1. Babel plugin function components/hooks identify karta hai (`compilationMode` ke hisaab se).
2. AST → **HIR** (control-flow graph, SSA-jaisa), phir passes: mutability/aliasing analysis (kaun si values mutate hoti hain), "reactive scope" inference (kaun si values saath badalti hain), dependency analysis (scope kin inputs par depend karta hai).
3. Har reactive scope ek cache check me wrap hota hai: `if ($[0] !== dep1 || $[1] !== dep2) { recompute; store } else { reuse }`. `$ = _c(n)` ek per-component-instance array (hook-like storage).
4. Validation passes Rules of React violations dhoondhte hain; fail par component skip (`panicThreshold`).
5. Output normal JS, runtime me `react/compiler-runtime` (React 19) ya `react-compiler-runtime` (17/18).

**Runtime asar**: component function wahi chalta hai (render phase me), lekin expensive expressions aur **returned JSX element/props objects ki identity** cache se aati hai. Identity stable ⇒ child fibers par `oldProps === newProps` ⇒ bailout (5.3). Yaani compiler 5.1(c) wale "element identity" trick ko automatic banata hai.

**Profiling internals**: React ke dev/profiling builds me reconciler `markRender`, `markCommit` jaise timing hooks aur (19.2) `console.timeStamp`/performance-measure based **custom track entries** emit karte hain (2.12 ka extensibility API), jo Chrome Performance panel me alag tracks banate hain. Prod build me ye code strip hota hai.

### 4. ASCII Diagrams

```
 Compiler pipeline
 source (Babel AST) ─► HIR ─► analysis passes ─► reactive scopes ─► codegen (_c cache slots) ─► JS
                              │ mutability, aliasing, deps
                              └ validation: Rules of React violation ─► component SKIP (+ lint)
```
```
 Identity chain: compiler → bailout
 props/state same ─► cached JSX element (same object) ─► child fiber: oldProps === newProps ─► bailout ─► subtree skip (5.3)
```
```
 React perf triage (Profiler / traces)
 Component bohot baar render (unnecessary)    → "why rendered": parent/context/props?  → structure (5.1), split context (5.10), Compiler/memo
 Ek render mehenga (actualDuration bada)       → andar ka compute / bada list           → derive/memoize, virtualize (6.15), transition (5.8)
 Commit mehenga (DOM ops)                      → Performance panel: Layout/Paint         → DOM size, virtualization, content-visibility (2.5)
 Effect chain / extra commits                  → Components track (Mount/effects)        → remove effects (5.7)
 Suspense waterfall / late reveal              → Network + fallback timing               → preload, loaders (5.9, 7.x)
 Blocked / yielding labels                     → scheduler track                         → blocking-lane work chhota karo (5.8)
```
```
 Production profiling workflow
 RUM (INP/LoAF attribution, 2.8) ─► lab repro (prod-like build, CPU 4× throttle, 2.12) ─► React Profiler + Performance Tracks
   ─► hypothesis (one change) ─► fix ─► CI trace/budget ─► release (gating A/B) ─► RUM p75 verify
```

### 5. Production-Grade Code Examples

**(a) Compiler config: Babel, Vite, Next, ESLint**

```js
// babel.config.js: React 18 project, incremental adoption
module.exports = {
  plugins: [
    ['babel-plugin-react-compiler', {
      target: '18',                         // 17/18 ke liye react-compiler-runtime bhi install karo
      compilationMode: 'annotation',        // pehle sirf "use memo" wale functions; confident hone par 'infer'/'all'
      panicThreshold: 'none',               // production: violating component skip, build fail nahi
      logger: { logEvent(file, e) { if (e.kind === 'CompileError') console.warn('[compiler] skipped', file, e.fnLoc?.start?.line); } },
    }],                                     // Babel chain me pehla plugin
  ],
};
```
```ts
// vite.config.ts (plugin-react v4/v5 era: Babel plugin ke through). Vite 8/plugin-react v6 me setup alag, docs verify karo.
import react from '@vitejs/plugin-react';
export default { plugins: [react({ babel: { plugins: [['babel-plugin-react-compiler', {}]] } })] };
```
```js
// next.config.js: Next.js ka built-in option (key ka naam/jagah Next version ke saath badla hai: docs verify karo).
// Agar Next compiler enable kare to Babel plugin dobara mat lagao (double compile).
module.exports = { reactCompiler: true };
```
```js
// eslint.config.js (flat)
import reactHooks from 'eslint-plugin-react-hooks';
export default [reactHooks.configs.flat.recommended];     // rules-of-hooks + exhaustive-deps + compiler-powered rules
```
Install me `--save-exact` use karo (build-time dependency pin, security section).

**(b) Compiled output ka *illustrative* sketch (asli output ke liye Playground)**

```jsx
// Source
function List({ items, filter, onPick }) {
  const visible = items.filter((i) => i.name.includes(filter));
  return <ul>{visible.map((i) => <Row key={i.id} item={i} onPick={() => onPick(i.id)} />)}</ul>;
}
```
```js
// Conceptual compiled shape (simplified, real output differs)
import { c as _c } from 'react/compiler-runtime';
function List(props) {
  const $ = _c(6);
  const { items, filter, onPick } = props;

  let visible;
  if ($[0] !== items || $[1] !== filter) {          // sirf inputs badle to recompute
    visible = items.filter((i) => i.name.includes(filter));
    $[0] = items; $[1] = filter; $[2] = visible;
  } else {
    visible = $[2];
  }

  let jsx;
  if ($[3] !== visible || $[4] !== onPick) {        // JSX element tabhi naya jab inputs badle
    jsx = <ul>{visible.map((i) => <Row key={i.id} item={i} onPick={() => onPick(i.id)} />)}</ul>;
    $[3] = visible; $[4] = onPick; $[5] = jsx;
  } else {
    jsx = $[5];                                      // same element object → React bailout (5.3)
  }
  return jsx;
}
```
Is shape ko React Compiler Playground me apne code ke saath dekho. "Element same object" hi 5.1(c) ka identity trick hai.

**(c) Rules of React violations: kya compiler/lint pakadta hai**

```tsx
import { useRef, useState } from 'react';

// ❌ render me ref padhna/likhna
function RefInRender() { const r = useRef(0); r.current++; return <b>{r.current}</b>; }
// ✅ effect/handler me, ya state

// ❌ props/state mutate
function Mutates({ items }: { items: string[] }) { items.push('x'); return <ul>{items.map((s) => <li key={s}>{s}</li>)}</ul>; }
// ✅ copy
function Pure({ items }: { items: string[] }) { const next = [...items, 'x']; return <ul>{next.map((s) => <li key={s}>{s}</li>)}</ul>; }

// ❌ render me side effect
let renders = 0;
function SideEffect() { renders++; analytics.track('rendered'); return null; }   // compiler/StrictMode/concurrent: galat
// ✅ effect/handler (5.7)

// ❌ conditional hook / component ko function ki tarah call
function Cond({ on }: { on: boolean }) { if (on) { const [x] = useState(0); } return null; }
declare const analytics: { track(e: string): void };
```

**(d) Directives + gating-based A/B rollout**

```tsx
function LegacyChart(props: ChartProps) {
  'use no memo';                 // escape hatch: TODO(owner, issue-link) compiler-unfriendly code; ticket ke saath hi
  /* ... */
}
function HotPath(props: RowProps) {
  'use memo';                    // annotation mode me opt-in
  /* ... */
}
declare type ChartProps = {}; declare type RowProps = {};
```
```js
// babel plugin options (gating): runtime flag se compiled vs original code switch
gating: { source: 'my-app/flags', importSpecifierName: 'isCompilerEnabled' }
```
```ts
// my-app/flags.ts
export function isCompilerEnabled() { return cohort() === 'compiler'; }   // user cohort: 50/50
// RUM me cohort tag ke saath INP/commit-duration compare (2.8): measure, assume nahi
```

**(e) Production-like profiling build (staging/CI)**

```js
// webpack.profiling.config.js (sirf staging): profiling bundle alias; React version ke docs me alias list verify karo
module.exports = {
  resolve: { alias: { 'react-dom$': 'react-dom/profiling', 'react-dom/client$': 'react-dom/profiling' } },
  optimization: { minimize: true },           // prod jaisa minified, lekin Profiler/trace hooks on
};
```
```ts
// vite equivalent
export default { resolve: { alias: { 'react-dom/client': 'react-dom/profiling' } } };
```
Workflow: staging URL + CPU 4× + Slow 4G → Chrome Performance record (React tracks on) + React DevTools Profiler "why rendered" → hotspot ko triage diagram se map karo. Profiling build kabhi public prod par nahi (overhead + extra internals).

**(f) Re-render budget test (RTL) jo regression pakde**

```tsx
import { Profiler } from 'react';
import { render, fireEvent, screen } from '@testing-library/react';

test('typing does not re-render the heavy list', () => {
  const commits: string[] = [];
  render(
    <Profiler id="list" onRender={(id, phase) => commits.push(phase)}>
      <SearchPage />
    </Profiler>,
  );
  const before = commits.length;
  fireEvent.change(screen.getByRole('textbox'), { target: { value: 'a' } });
  expect(commits.length - before).toBeLessThanOrEqual(1);     // ek commit; list ke renders ka sahi proxy neeche
});
// Component-level render counts ke liye jest.fn wrapped child + memo/Compiler on/off dono configs me run karo (CI matrix).
declare const SearchPage: () => JSX.Element;
```
Test ko behavior ke around rakho (render count fragile hota hai). Perf regressions ke liye trace budgets (2.12) bhi.

### 6. Real Enterprise Production Scenarios

- **Large legacy apps**: sabse pehle lint fix (Rules of React violations), phir annotation mode me hot paths, phir `infer`/`all`. Gating se A/B.
- **React 17/18 monorepos**: runtime package + target, kuch packages React 19 pe kuch 18 pe: per-package compiler config.
- **Design-system libraries**: consumers ki React version unknown. Compiled output publish karne ke tradeoffs, ya sirf apps me compile (docs ke library guidance verify karo).
- **Performance regressions after enabling**: kuch components bailout ke bajaye "effects ab kam fire" (identity stable hone se). Effects me galat deps wale bugs surface hote hain. Tests aur staged rollout.
- **Build times**: Babel pass add hota hai; SWC/esbuild-fast stacks ka build slow ho sakta hai (secondary, measure karo).
- **Third-party libs jo render me mutate karte hain**: skip ya `'use no memo'`.
- **Incident triage**: INP regression → RUM attribution → Performance Tracks me "Blocked"/long render → Profiler "why rendered" → context/identity culprit → fix → CI.
- **Mobile (React Native)**: Hermes par compiler support aur Profiler tools alag (RN DevTools), same rules.
- **Team workflow**: PR me before/after trace + Profiler screenshot, perf budget in CI (2.12 culture).

### 7. Common Implementation Mistakes

- Compiler se architecture-level problems (mega-context, huge DOM, waterfalls) fix hone ki ummeed.
- Saare manual `useMemo/useCallback` ek saath hata dena.
- Lint violations ignore karke compiler enable karna, ya `panicThreshold` strict rakhna jisse build tootta rahe, ya `'use no memo'` bina tracking ke sprinkle karna.
- Compiler double apply (framework option + manual Babel plugin).
- Module-level mutable state render me mutate karna (compiler detect nahi karta).
- Dev build profile karke conclusions; React Profiler timings ko user metrics samajhna.
- Sirf re-render counts optimize karna, INP/LCP ignore.
- Profiling build ko public prod par chhod dena.
- `useMemo` ko semantic guarantee samajhna (compiler ke baad bhi nahi).
- Class components se compiler benefit expect karna.

### 8. Performance Implications

- **Compiler ke wins**: unstable identities se hone wale re-renders khatam, expensive derived values cached, conditionally memoized code. Meta ke reports me meaningful improvements (real numbers apne app par measure karo).
- **Costs**: build time, bundle size (runtime + cache-check code), per-instance cache array memory (chhota), aur dev debugging complexity.
- **Limits**: commit/DOM cost, huge trees, algorithmic cost, store/context fan-out (5.10), network/waterfalls (5.9/7.x) compiler ke scope ke bahar.
- **Behavior change**: stable identities ke saath effects kam fire hote hain. Ye aksar sahi hai lekin tests me dikhna chahiye.
- **Profiling overhead**: dev builds, Profiler, aur tracks overhead dete hain. Relative before/after compare karo (2.12).
- React Performance Tracks sirf dev/profiling builds me available (verify), isliye prod behavior ke liye RUM + profiling build staging.

### 9. Security Implications

- **Compiler = build-time supply-chain dependency**: Babel plugin tumhare source ko transform karta hai. Exact version pin (`--save-exact`), lockfile review, provenance/audit (→ 11.5).
- **Miscompile risk**: security-relevant logic jo render ke side effects ya mutation par depend kare (e.g. authorization flag set in render) compiled output me alag behave kar sakti hai. Security checks render purity ke bharose mat rakho, server enforcement.
- **Profiling/dev builds in production**: extra internals, component names/props visible, DevTools hook usable. Sirf staging.
- **Profiler/trace artifacts me PII/tokens** (props, URLs, custom track entries): 2.12 jaisa redact + access control.
- **Third-party perf tools** (re-render visualizers, RUM) page me script inject karte hain: CSP/SRI, dev-only.
- **Source maps** of compiled code: public prod me source maps ka exposure policy.
- Gating flags client-visible hain, security gate nahi.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Re-render control | React Compiler | Build tooling, Rules of React compliance |
| | Manual `memo/useMemo/useCallback` | Fine control, noise/bugs |
| | Structural (state down, children) (5.1) | Best first step, design effort |
| | Signals (Preact signals, Solid, Vue Vapor) | No re-render model, different paradigm (3.8, 10.5) |
| Other frameworks' compile-time opts | Svelte, Vue template static hoisting/patch flags, Solid | Framework-bound |
| Profiling | React DevTools + Performance Tracks / Chrome trace / RUM / `react-scan`-like tools | Dev-only vs field truth |
| Lint | `eslint-plugin-react-hooks` (compiler rules) | Findings vs false positives |

### 11. Best Practices & When NOT to Use Them

- Pehle **lint clean**, phir compiler (annotation/gating), phir broaden. `panicThreshold: 'none'` production me.
- Manual memo ko tab tak rehne do jab tak tests/measurements na kahein.
- Architecture (state placement, context split, virtualization) pehle, compiler baad me.
- Profile **production-like builds** par, throttled, multiple runs (2.12). RUM se verify.
- Exact versions pin, CI me compile-success logging, perf budgets.
- **Kab NOT**: tiny apps jahan re-render cost trivial ho (complexity wasted); code jahan Rules of React violate hone aur refactor possible na ho (annotate out); class-heavy legacy; compiler ko "performance silver bullet" ke roop me sell karna; profiling build public prod par.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "The React Compiler is a build-time optimizing compiler, shipped as a Babel plugin, that analyzes components and hooks, builds a control-flow representation, infers mutability and which values change together, and generates fine-grained caching around those values, including conditionally after early returns, which hand-written useMemo can't do. Its most important effect is stabilizing identity: cached JSX elements and props objects mean child fibers see the same props reference and bail out, the same mechanism I'd otherwise get by restructuring or using memo. It depends on the Rules of React, pure render, immutable props and state, no ref reads in render, and hooks at the top level, so I roll it out by first fixing lint violations with the compiler-powered rules in eslint-plugin-react-hooks, then enabling annotation mode or a gating flag for an A/B cohort, with panicThreshold set to none so non-conforming components are skipped, and I keep existing manual memoization until tests and measurements say otherwise. It doesn't fix architecture: huge DOMs, mega-contexts, waterfalls and expensive commits remain my job. For diagnosing, I start from field INP and Long Animation Frame attribution, reproduce on a production-like profiling build with CPU throttling, then use the React DevTools Profiler with 'why did this render' and React 19.2's Performance Tracks next to the browser's own trace to separate unnecessary renders, expensive renders, expensive commits and effect cascades, change one thing at a time, and verify at p75 in the field. I also pin the compiler version, since it's a build-time dependency that rewrites production code."

**Likely follow-ups**: *What does React Compiler do and what does it not do? How does it relate to `memo` and element identity? What are the Rules of React it relies on? How would you roll it out in a big legacy codebase? How do you debug a slow interaction in a React app end to end? What's the difference between React Profiler's `actualDuration` and `baseDuration`? What are React Performance Tracks?*

### 13. Official Documentation & Further Reading

- react.dev: "React Compiler" docs (installation, configuration, incremental adoption, debugging), React Compiler v1.0 and RC blog posts, "Rules of React", `<Profiler>`, "React Developer Tools"
- React 19.2 blog (Performance Tracks), Chrome DevTools "Extensibility API" docs (2.12)
- `eslint-plugin-react-hooks` README (compiler-powered rules)
- React Compiler Playground (compiled output inspect karne ke liye)
- web.dev INP guides (2.8)

---

# Chapter 5: Recap, Mental Models & Cross-References

**12 mental models jo aage ke chapters me kaam aayenge:**

1. **Element ≠ component ≠ fiber ≠ DOM node** (5.1). Element ek render ka immutable description hai. State fiber me rehti hai. Child re-render ka trigger **naya props object** hai, props ki value nahi.
2. **Fiber = heap-allocated stack frame** (5.2). Iterative work loop, double buffering, `childLanes` se subtree skip. Slicing responsiveness deta hai, throughput nahi.
3. **Render pure aur interruptible, commit sync aur atomic** (5.3). Layout effects paint se pehle, passive effects baad me (all destroys → all creates). StrictMode = bug-finding tool.
4. **Identity = (parent, type, key/position)** (5.4). State tab bachti hai jab identity bachti hai. Keys stable data IDs, `key` reset ka tool, component-in-component = remount bug.
5. **Hooks positional linked list** (5.5). Dispatcher swap, rebasing queue, render = snapshot, stale closures ke fixes.
6. **setState = enqueue + schedule** (5.6). Automatic batching, lane event se, React events root par delegate, `flushSync` last resort.
7. **Effects = external system synchronization** (5.7). Symmetric cleanup, deps derived hain, "you might not need an effect", `useEffectEvent` reactive vs event-like.
8. **Lanes + time slicing** (5.8). Blocking vs transition lanes, interrupt/restart, urgent state vs deferred UI, memo child, no free lunch.
9. **Suspense = declarative loading, error boundary = declarative failure, Activity = hide with state** (5.9). Boundary per UX region, transitions se purani UI, stable promises.
10. **Context = DI, store = frequent state, uSES = tear-free** (5.10). Context propagation memo bypass karta hai, selectors nahi hote, server par per-request store.
11. **Actions unify mutations** (5.11). Pending/error/optimistic/sequencing React ke paas, server actions public endpoints hain.
12. **Compiler automates memoization, you own architecture; trace first** (5.12). Rules of React enforce, rollout gradual, measure at p75, React tracks + browser trace.

**Forward references (deep dives wahan, yahan repeat nahi):**

| Concept (Ch 5) | Deep dive |
|---|---|
| Hydration, streaming SSR, RSC/Flight, server actions internals, Metadata API | 7.x |
| Memoization patterns, virtualization, bundle/code splitting, render optimization | 6.4, 6.6, 6.15 |
| State management at scale (Redux/Zustand/Query), server-state caching | 8.x |
| Micro-frontend singleton React/context sharing, `remoteEntry` | 9.x |
| Signals vs vdom, fine-grained reactivity | 3.8, 10.5 |
| CWV budgets, RUM for INP/LCP/CLS | Ch 12 |
| XSS, Trusted Types, CSP, CSRF, supply chain, server action security | 11.2, 11.3, 11.5, 11.6 |
| Chunk-load recovery, version skew, rollout/rollback | 13.4, 13.8 |
| Error observability, logging redaction | 13.x |

**Note on "no practice yet"**: Pichle chapters ki tarah is chapter me bhi quiz/exercise nahi diya. Interview question banks Chapter 17 (17.9) me consolidated aayenge.

---

# Verification notes (Chapter 5)

Version-sensitive claims in this chapter December 2026 ke context me likhe gaye hain. Exact version numbers interview me quote karne se pehle re-verify karo.

**Checked against sources while writing:**
- **Version baseline**: React blog index (19.2 contents, Compiler 1.0, React Foundation); ek secondary summary (latest patch number, *secondary*).
- **5.7 / 5.9**: React 19.2 release post aur secondary summaries (Activity `visible`/`hidden` behavior, `useEffectEvent` purpose + lint-verified restrictions, Performance Tracks Components track aur "Blocked" label, `cacheSignal`, `eslint-plugin-react-hooks@6` flat config).
- **5.11**: React 19 release notes via release-note mirrors aur secondary summary (Actions via async `startTransition`, `useActionState` (sequencing, `permalink`, old `useFormState` name), `useFormStatus` (returns `pending/data/method/action`, same-component gotcha), `useOptimistic`, `<form action>` + auto reset + `requestFormReset`, `formAction`, `ref` as prop + `element.ref` deprecation, ref cleanup + implicit-return TS gotcha, stylesheet/Suspense gating, `preload/preinit/preconnect/prefetchDNS`, Custom Elements support, StrictMode changes, removed APIs list partial, `types-react-codemod`, 18.3.1 pre-upgrade).
- **5.12**: React Compiler v1.0 and RC posts, configuration reference pages (HIR/Babel plugin, conditional memoization, React 17+ with `target` + `react-compiler-runtime`, `compilationMode`, `panicThreshold`, `gating`, `logger`, recommended lint preset `reactHooks.configs.flat.recommended`, "leave existing memoization", Expo/Vite/Next partnerships, swc/oxc work, `--save-exact`), plus a secondary April 2026 article (`_c` cache slots, class components skipped, plugin order, Vite 8 / plugin-react v6 change, Next.js double-compile warning). **Secondary sources flagged inline.**

**From background knowledge, not re-checked (flagged "verify" in the text):**
- **5.1**: React 19 element `$$typeof` symbol name aur dev-only field list, `defaultProps`/`propTypes` removal details.
- **5.2**: Fiber ship timeline (2016 announce, 16 = Sept 2017), field list aur effect-list → `flags/subtreeFlags` migration version, scheduler 5 ms slice, `setImmediate`/`MessageChannel` selection.
- **5.3**: exact commit sub-phase function names, effect ordering, discrete-event passive-effect sync flush, React 19 StrictMode memo-reuse, nested update limit (50).
- **5.4**: `placeChild`/`lastPlacedIndex` semantics aur 3-pass structure (React source `ReactChildFiber.js`), React 19 "key spread" warning, DOM move side effects (iframe reload, focus) browser-specific.
- **5.5**: React 19 ka dispatcher slot naam (`H`), hook object ke exact field names, eager-state bailout conditions, render-phase update limit (~25), rebasing implementation details (`baseQueue` cloning). Code (a) mini-hooks sirf concept-model hai.
- **5.6**: Lane mapping (click→Sync, continuous→InputContinuous, timers/network→Default), "blocking lanes time-slice nahi hoti" (version/flag-dependent), sync-lane microtask flush vs end-of-event flush, root-level passive registration of `touchstart/touchmove/wheel`, iOS noop-`onclick` detail.
- **5.7**: effect object field names, discrete-event sync passive flush, `useEffect` ke andar `setState` ki lane, newer lint rule ka `setState`-in-effect warning, `useEffectEvent` ka internal mechanism.
- **5.8**: exact lane list/bit layout (`DeferredLane`, TransitionLanes count), expiry times (250 ms / ~5 s), scheduler ka paint hint (`requestPaint`), async-transition "await ke baad dobara wrap" detail, entanglement behavior.
- **5.9**: React 19 Suspense sibling pre-warm aur fallback-first commit, SSR boundary reveal batching (19.2), ~300 ms fallback throttle, re-suspend par hide + layout-effect cleanup behavior, `SuspenseException` internals, hidden-Activity media gotcha, RSC production error digest behavior.
- **5.10**: `propagateContextChange` internals, uSES consistency-check function names, "uSES updates are blocking/SyncLane" details, per-request store pattern specifics.
- **5.11**: exact optimistic-lane mechanism, form-reset behavior after returned validation errors, removed-API list beyond what release-note mirrors showed (`ReactDOM.render/hydrate/unmountComponentAtNode/findDOMNode`, `propTypes`/function `defaultProps`), head-hoisting internals, Next.js Metadata coordination, RSC advisory specifics (Dec 2025).
- **5.12**: `'use no memo'` directive details, DevTools "Memo ✨" badge, Performance Tracks availability in dev/profiling builds only and exact scheduler-track naming, profiling-build alias recipes per bundler, `react-scan`/`why-did-you-render` status, Vite 8 specifics, Next.js `reactCompiler` config key location.
- **Labs ko apni React version par production build me khud verify karo** (effect order 5.3(a), key behavior 5.4(b), tearing 5.10(d), transition lab 5.8(b)).

---

**End of Chapter 5 (5.1 – 5.12).**
