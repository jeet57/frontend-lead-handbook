---
title: "4. TypeScript: Type System, Compiler & Large-Codebase Engineering"
---

# CHAPTER 4: TypeScript: Type System, Compiler & Large-Codebase Engineering

> **Language rule:** explanations in Hinglish (technical terms in English). **Point 12 ("Senior / Lead / Staff-Level Interview Explanation") of every topic is pure English** so it can be spoken directly in interviews.
>
> **Per-topic structure (13 points):** 1 Conceptual Explanation · 2 Why It Exists · 3 Internal Working · 4 ASCII Diagrams · 5 Production-Grade Code · 6 Enterprise Scenarios · 7 Common Mistakes · 8 Performance · 9 Security · 10 Alternatives & Trade-Offs · 11 Best Practices & When NOT to Use · 12 Interview Explanation · 13 Official Docs & Further Reading

### Terminology locks (Chapters 1–2 locks still apply, with these additions)

- **type-level** = compile-time only, erased before runtime. **runtime** = what V8 actually executes. Ye do worlds kabhi mix nahi hote.
- **type assertion** (`x as T`) hamesha yehi word. "Cast" kabhi nahi, kyunki runtime conversion hota hi nahi.
- **checker** = TypeScript ka type-checking phase. **compiler** = poora toolchain (parse + check + emit). **transpiler** = type-strip karne wale tools (esbuild, SWC, Babel) jo check nahi karte.
- **narrowing** = control-flow se type ko chhota karna. **assertion** aur **narrowing** alag cheezen hain.
- **assignable** = TS ka compatibility relation (`S` ko `T` me assign kar sakte ho). Isse "subtype" se confuse mat karo (→ 4.7).
- **declaration file** = `.d.ts` / `.d.mts` / `.d.cts`.
- **TS 6** = 6.x (last JS-based compiler). **TS 7** = 7.x (native Go port). "tsc" dono me executable ka naam hai, isliye version hamesha likhunga.
- **strict family** = `strict` ke andar aane wale flags. **extra-strict flags** = `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` jaise flags jo `strict` me nahi aate.

### Version reality check (December 2026)

Ye chapter ka sabse fast-changing hissa hai, isliye pehle yehi:

- TypeScript 7.0 stable ho chuka hai (July 2026), aur ye TypeScript ka native port hai jo lagbhag 10x tez bataya gaya hai. `npm install -D typescript` se naya `tsc` executable milta hai, aur full builds par speedup 8x se 12x ke beech report hua.
- 7.0 ke saath programmatic API nahi aati; nayi (aur alag) API ki ummeed 7.1 se hai. Jin tools ko compiler API chahiye, unke liye side-by-side TS 6 chalane ka rasta (`@typescript/typescript6`, jo `tsc6` executable deta hai) diya gaya hai.
- TS 6.0 ek **bridge release** tha: JavaScript codebase par based aakhri release, jiske zyada-tar changes naye defaults aur deprecations hain jo 7.0 ke liye taiyaar karte hain (TS 6.0 Final: 17 March 2026).
- Node.js me type stripping v25.2.0 aur v24.12.0 se stable hai.
- 2026 me type-aware linting ka native option bhi stable hua: Oxlint ka `tsgolint` v7 (TS 7 par based).

Ye sab 4.1, 4.2, 4.8, 4.11 aur 4.12 me detail me aayega. Interview me "TypeScript kaise kaam karta hai" ka jawab ab "tsc = JS program" assume karke nahi diya ja sakta.

### Chapter 4 contents

| # | Topic |
|---|---|
| 4.1 | Compiler Architecture, Erasure, Structural Typing, Checker vs Transpiler, TS 6 → TS 7 |
| 4.2 | `tsconfig` Deep Dive: Strictness, Module Resolution, Build Modes, Project References, Node Type Stripping |
| 4.3 | Core Type System & Control-Flow Analysis: Unions, Narrowing, Discriminated Unions, `satisfies` |
| 4.4 | Generics: Constraints, Inference, Defaults, `const` Type Parameters, Variance Annotations |
| 4.5 | Conditional, Mapped & Template-Literal Types, `infer`, Recursive Types |
| 4.6 | Utility Types, Branded/Opaque Types & Type-Level Design Patterns |
| 4.7 | Assignability, Variance, Excess-Property Checks & Soundness Holes |
| 4.8 | Runtime-Emitting Features: Enums, Namespaces, Decorators, `using`, `erasableSyntaxOnly` |
| 4.9 | Modules, Declaration Files, Augmentation, Library Authoring, `exports` & Dual Packages |
| 4.10 | Type-Safe Boundaries: Runtime Validation, Schema-First Contracts, Codegen |
| 4.11 | TypeScript in Large Codebases: Monorepos, Migration, Checker Performance |
| 4.12 | Testing Types, Linting, Tooling & Type-Level Debugging |

---

## 4.1 Compiler Architecture, Erasure, Structural Typing, Checker vs Transpiler, and the TS 6 → TS 7 Transition

### 1. Detailed Conceptual Explanation

TypeScript ka sabse zaroori sentence: **TypeScript ek compile-time-only layer hai.** Types runtime par exist hi nahi karte. Jo JS V8 ko milti hai (→ 1.1), usme `interface`, `type`, generics, annotations kuch bhi nahi hota. Isi ko **erasure** kehte hain.

Iske teen consequences hain jo har interview me aate hain:

1. **Runtime safety nahi hai.** `JSON.parse(...) as User` sirf compiler ko chup karata hai, data ko validate nahi karta (→ 4.10).
2. **Types se behavior badal nahi sakta** (kuch exceptions ke saath: enums, runtime namespaces, parameter properties, legacy decorators, jo code *emit* karte hain, → 4.8).
3. **Types aur values do alag namespaces me rehte hain.** `class User` dono banata hai (value + type), `interface User` sirf type. `typeof x` type position me value ka type nikalta hai.

**TypeScript ke do alag kaam** (ye distinction senior-level hai):

| Kaam | Kaun karta hai | Kya chahiye |
|---|---|---|
| **Type checking** | `tsc` (checker) | Poora program ka view, slow |
| **Transpilation (type stripping)** | esbuild / SWC / Babel / Node type stripping / `tsc` emit | Sirf ek file, fast, **koi checking nahi** |

Modern stack me ye dono **alag** chalte hain: bundler (Vite/Next/esbuild) types hata kar JS banata hai, aur CI me `tsc --noEmit` alag se check karta hai. Isi liye `vite build` pass ho sakta hai jabki `tsc` 40 errors de.

**Compiler pipeline** (TS 6 ke JS codebase ke terms me, TS 7 me same semantics, Go me):

1. **Scanner**: characters → tokens.
2. **Parser**: tokens → **AST** (`SourceFile` → `Node`s, `SyntaxKind`). Ye error-tolerant hai (editor me half-typed code par bhi tree banta hai).
3. **Binder**: har file me **symbols** banata hai (declarations ko naam se jodta hai), scopes, aur **flow nodes** (control-flow graph, jo narrowing ka base hai, → 4.3).
4. **Checker**: sabse bada hissa. **Lazy** hai: type tabhi compute hota hai jab kisi ne maanga (hover, error check, assignability). Program-wide type relations yahin.
5. **Transformers**: type erasure, downleveling (target ke hisaab se), module transform, JSX transform.
6. **Emitter**: `.js`, `.d.ts`, source maps, `.tsbuildinfo`.

Aur ek parallel consumer hai: **Language Service** (editor: completions, hover, rename). Ye wahi parser/binder/checker incrementally reuse karta hai.

**Structural typing**: TS me compatibility **shape** se decide hoti hai, naam se nahi. `{ x: number; y: number; z: number }` ko `{ x: number; y: number }` expect karne wali jagah de sakte ho. JS ke duck typing se match karta hai, isliye ye design choice hai. Exceptions: **fresh object literal** par excess-property check lagta hai, aur class me `private`/`#private` member aate hi compatibility **nominal jaisi** ho jati hai (same declaration se aana zaroori) (→ 4.7).

**TypeScript intentionally unsound hai.** Goal "100% sound type system" nahi tha, balance tha: JS ke saath compatible rehna aur practical rehna. Isiliye array covariance, bivariant method params, `any`, assertions, aur property narrowing across function calls jaise holes hain (→ 4.7).

**`isolatedDeclarations`** (TS 5.5): exported API par explicit type annotations maangta hai, taaki `.d.ts` **har file akeli** se generate ho sake bina poora checker chalaye. Isse non-`tsc` tools (jaise Rust/Go-based) declaration emit kar sakte hain aur builds parallel hote hain.

**TS 6 → TS 7 ka matlab practical terms me**:

- **Same language, same semantics**, naya engine. Native code + shared-memory parallelism: parsing, type-checking aur emitting me parallelism hoti hai, aur parsing/emit files ke beech lagbhag independent hoti hai.
- Checker parallel kaise banta hai? TS 7 ek fixed number ke type-checker workers banata hai, jinka apna apna view of the world hota hai. Isse ek **non-determinism** aati hai: types ka encounter order badal sakta hai. Isliye union members ka order `.d.ts` me alag aa sakta hai. TS 6 ne iske liye `--stableTypeOrdering` flag diya, jo sirf diagnostic hai aur 7.0 ke content-based ordering se compare karne me kaam aata hai, aur ye 25% tak slowdown bhi laga sakta hai.
- **API gap**: jo tools `import ts from 'typescript'` karte hain (typescript-eslint, custom codemods, ts-morph jaisi libraries, kuch bundler plugins) unhe 7.0 me API nahi milegi. typescript-eslint jaise tools peer dependency se `typescript` import karte hain, isliye recommendation npm aliases ka hai. Is ka code example neeche (5.4).
- **Memory aur editor**: Microsoft ke numbers me memory use 6% se 26% tak kam hua, aur language server stability bhi report hui. Numbers apne repo par measure karo, vendor benchmarks guarantee nahi hain.

### 2. Why the Concept Exists

- **2012 ka JS**: large codebases (Microsoft ke apne) me refactoring aur tooling impossible thi. Dynamic typing me editor kuch nahi jaanta tha.
- **Design decision: JS ka superset, erasure-based.** Alternatives (Dart, CoffeeScript, Flow) ya to runtime badalte the ya adoption kam thi. TS ne "existing JS file valid TS hai" aur "output readable JS hai" ka promise diya.
- **Structural typing** kyunki JS ecosystem ka pattern hai: object literals, callbacks, duck typing.
- **Unsoundness by design**: sound system ke liye JS ke bahut saare idioms ban karne padte.
- **TS 7 ki wajah**: TS 6 tak compiler single-threaded JS tha. Large monorepos me JS-based checker scale ki limit par tha (Microsoft ke case studies me, jaise Canva ka example, editor me first-error time ~58 sec se ~4.8 sec tak aaya). Rewrite ka goal 10x speed tha, semantics same.

### 3. Internal Working & Execution Flow

```
 Source text ─► Scanner ─► Parser ─► AST (SourceFile)
                                       │
                                  Binder: symbols + scopes + FLOW NODES
                                       │
 Program = { all SourceFiles + resolved modules + compilerOptions }
                                       │
                  Checker (lazy): getTypeOfSymbol / isTypeAssignableTo / narrowing via flow graph
                                       │
        ┌───────────────┬──────────────┴───────────┬──────────────────┐
   Diagnostics     Language Service            Transformers       Declaration emit
   (tsc errors)    (hover/rename/complete)     (erase/downlevel)  (.d.ts)
                                                   │
                                               Emitter ─► .js .map .tsbuildinfo
```

- **Program creation** me module resolution (→ 4.2) saari files discover karta hai. Isi stage par `types`, `lib`, `include`, `paths` decide karte hain ki checker ko kitna kaam milega.
- **Checker laziness**: `tsc` poori program ke errors ke liye har file check karta hai, lekin editor sirf open file check karta hai. Isiliye "editor me error nahi, CI me error" ka scenario aata hai (cross-file inference ya different TS version).
- **Incremental build**: `incremental`/`composite` me `.tsbuildinfo` file file-hashes aur dependency graph store karti hai. Agle build me sirf affected files dobara check hoti hain.
- **Transpile-only tools** (esbuild/SWC/Babel) **per-file** kaam karte hain: unhe cross-file type information nahi hoti. Isliye wo `export { SomeType } from './x'` ko type-vs-value ka fark nahi bata sakte. Ye `isolatedModules` / `verbatimModuleSyntax` ki jad hai (→ 4.2).
- **Node type stripping**: Node parser built-in hai (WebAssembly-based) aur types ko **whitespace se replace** karta hai, isliye source maps ki zarurat nahi, lekin type-checking zero. Details 4.2 me.

### 4. ASCII Diagrams

```
 Do kaam, do tool (modern setup)

  src/*.ts ──► [ Bundler / transpiler: esbuild · SWC · Babel · Node strip ] ──► dist/*.js
        │          (per-file, FAST, NO type check)
        │
        └───► [ tsc --noEmit ]  ──► errors  (CI gate, whole-program, SLOW part)
```
```
 Erasure
  TS:   function area(r: number): number { return Math.PI * r ** 2 }
        interface Shape { kind: string }
  JS:   function area(r) { return Math.PI * r ** 2 }          ← "interface Shape" gayab
```
```
 TS 6 / TS 7 toolchain (side-by-side migration)
   app code check ─────────► tsc (TS 7, native, parallel)
   typescript-eslint, codemods ─► `typescript` alias → TS 6 API  (tsc6 also available)
```
```
 Structural vs nominal
   Point2D {x,y}  ◄── Point3D {x,y,z}   ✅ assignable (extra props OK)
   Point2D lit {x,y,z}                   ❌ fresh literal: excess property check
   class A { #id }  vs  class B { #id }  ❌ not assignable (private = nominal-ish)
```

### 5. Production-Grade Code Examples

**(a) Pipeline ko compiler API se dekhna** (TS 6 API chahiye; TS 7.0 me API nahi hai)

```ts
// inspect-pipeline.ts  →  npx tsx inspect-pipeline.ts   (typescript must resolve to a 6.x install)
import ts from 'typescript';

const fileName = 'demo.ts';
const source = `
type User = { id: number; name: string };
const u: User = { id: 1, name: 'A', extra: true };
export function greet(user: User) { return 'hi ' + user.name; }
`;

const options: ts.CompilerOptions = {
  strict: true, noEmit: true, target: ts.ScriptTarget.ES2022, types: [],   // types:[] → global @types load nahi
};

// In-memory file: disk par kuch likhe bina program banao
const host = ts.createCompilerHost(options);
const realGet = host.getSourceFile.bind(host);
const realExists = host.fileExists.bind(host);
const realRead = host.readFile.bind(host);
host.getSourceFile = (name, langOrOpts, ...rest) =>
  name === fileName ? ts.createSourceFile(name, source, langOrOpts, true) : realGet(name, langOrOpts, ...rest);
host.fileExists = (f) => f === fileName || realExists(f);
host.readFile = (f) => (f === fileName ? source : realRead(f));

const program = ts.createProgram([fileName], options, host);
const checker = program.getTypeChecker();
const sf = program.getSourceFile(fileName)!;

// 1) Parser output: top-level AST nodes
ts.forEachChild(sf, (n) => console.log('AST  ', ts.SyntaxKind[n.kind]));

// 2) Checker: har variable ka resolved type
(function visit(n: ts.Node) {
  if (ts.isVariableDeclaration(n)) {
    console.log('TYPE ', n.name.getText(sf), '→', checker.typeToString(checker.getTypeAtLocation(n.name)));
  }
  ts.forEachChild(n, visit);
})(sf);

// 3) Diagnostics: "extra" excess property error yahin aayega
for (const d of ts.getPreEmitDiagnostics(program)) {
  console.log('ERROR', ts.flattenDiagnosticMessageText(d.messageText, '\n'));
}
```
Line-by-line: `createCompilerHost` default file system host deta hai, aur hum teen methods override karke ek virtual file inject karte hain. `createSourceFile(..., true)` ka last arg `setParentNodes` hai (`getText(sf)` ke liye helpful). `getTypeAtLocation` checker ki lazy evaluation trigger karta hai. Is script se pipeline ke teen stages (AST, types, diagnostics) alag alag dikhte hain.

**(b) Erasure ka proof: `as` jhooth bolta hai**

```ts
type User = { id: number; name: string };

// ❌ Compile-time "trust me". JSON.parse ka return type `any` hai, `as User` kuch validate nahi karta.
const u1 = JSON.parse('{"id":"oops"}') as User;
// u1.id.toFixed(2);        // runtime: TypeError: u1.id.toFixed is not a function. TS ko pata nahi tha.

// ✅ Boundary par runtime guard. `unknown` se shuru karo, validate karo, tab narrow karo.
function isUser(x: unknown): x is User {
  if (typeof x !== 'object' || x === null) return false;
  const r = x as Record<string, unknown>;          // yahan assertion jaan-boojh kar, guard ke andar contained
  return typeof r.id === 'number' && typeof r.name === 'string';
}

const parsed: unknown = JSON.parse('{"id":"oops"}');
if (isUser(parsed)) {
  parsed.id.toFixed(2);                            // yahan type-safe aur runtime-safe dono
} else {
  throw new TypeError('Invalid user payload');
}
```
Production me hand-written guards ki jagah schema library (Zod/Valibot, → 4.10) use hoti hai. Yahan point sirf ye hai ki **type guard ek unchecked contract hai**: agar guard galat likha ho, TS ko pata nahi chalega.

**(c) Structural typing experiments (type-tests)**

```ts
interface Point2D { x: number; y: number }
interface Point3D { x: number; y: number; z: number }

const p3: Point3D = { x: 1, y: 2, z: 3 };
const p2: Point2D = p3;                                   // ✅ structural: extra property theek hai

// @ts-expect-error  fresh object literal → excess property check
const p2b: Point2D = { x: 1, y: 2, z: 3 };

// Money mix-up: structurally identical classes
class USD { constructor(public amount: number) {} }
class EUR { constructor(public amount: number) {} }
const price: USD = new EUR(10);                           // ✅ COMPILES. Bug: currencies mix ho gayi

// Fix: ES private field class ko nominal bana deta hai
class USD2 { #brand = 'USD'; constructor(public amount: number) {} }
class EUR2 { #brand = 'EUR'; constructor(public amount: number) {} }
// @ts-expect-error  EUR2 is not assignable to USD2 (alag declaration ka #brand)
const price2: USD2 = new EUR2(10);
```
`@ts-expect-error` yahan ek **type-test** hai: agar kabhi ye line error dena band kar de, to `@ts-expect-error` khud error de dega ("unused directive"). Isi idea par 4.12 ka type-testing khada hai. Branded types (zero-runtime-cost nominal typing) 4.6 me.

**(d) TS 6 / TS 7 side-by-side CI setup**

```jsonc
// package.json  (alias syntax official announcement ke mutabiq; versions apne registry se verify karo)
{
  "scripts": {
    "typecheck": "tsc --noEmit",            // TS 7 native (parallel)
    "typecheck:ts6": "tsc6 --noEmit",       // parity check ya migration debugging ke liye
    "build": "vite build",                  // transpile-only: type errors yahan nahi aate
    "lint": "eslint ."
  },
  "devDependencies": {
    "typescript": "npm:@typescript/typescript6@^6.0.2",   // `import 'typescript'` karne wale tools ko TS 6 API milti hai
    "@typescript/native": "npm:typescript@^7.0.2"          // ye `tsc` binary deta hai (TS 7)
  }
}
```
Logic: tools ko `typescript` naam se TS 6 chahiye (API), aur CLI `tsc` ko TS 7 chahiye (speed). Dono alias ek saath rakh sakte ho. Ye pattern announcement ke guidance par based hai, exact package/version names release notes se verify karo, kyunki ye 7.1 API aane par badlega.

**(e) `isolatedDeclarations`**

```ts
// tsconfig: { "compilerOptions": { "declaration": true, "isolatedDeclarations": true } }

export const DEFAULT_TIMEOUT_MS = 5_000;                 // ✅ literal se inferable, annotation ki zarurat nahi

export function makeId(prefix: string) {                 // ❌ error: exported function ko explicit return type chahiye
  return `${prefix}-${crypto.randomUUID()}`;
}

export function makeIdOk(prefix: string): string {       // ✅ .d.ts bina checker chalaye bana sakte hain
  return `${prefix}-${crypto.randomUUID()}`;
}
```
Fayda: library authors ke liye per-file parallel `.d.ts` emit. Cost: exports par annotations likhni padti hain (API surface ka explicit hona achi practice bhi hai).

### 6. Real Enterprise Production Scenarios

- **"Local me green, CI me red"**: developer ke editor ka TS version aur repo ka pinned version alag. Fix: workspace TS pin, CI aur editor same version.
- **Vite/Next dev me type error nahi dikhta**: kyunki dev server transpile-only hai. Team ko `tsc --noEmit` pre-push/CI gate banana padta hai. (Next ka `next build` apna type-check chalata hai, behavior version ke hisaab se verify karo.)
- **Monorepo CI 12 min type-check**: TS 7 aur project references se ek bada lever (→ 4.11). Pehle measure karo, speedup apne repo par alag hoga.
- **Codegen/ESLint breakage**: typescript-eslint, `ts-morph`-based codemods TS 7.0 par seedha nahi chalte. Alias strategy plan karo.
- **`.d.ts` diff noise** during migration: union order badalta hai. `--stableTypeOrdering` se compare karo, snapshot tests me order-dependent assertions mat rakho.
- **API response type "drift"**: backend ne field rename kiya, frontend ke `as User` ko pata nahi chala. Production incident ka classic cause (→ 4.10).
- **Legacy JS → TS migration**: `allowJs` + `checkJs` incremental, folder-by-folder strict (→ 4.11).

### 7. Common Implementation Mistakes

- TypeScript ko "runtime type checking" samajhna.
- `as` ko "conversion" maan lena, ya `as unknown as T` ko routine bana lena.
- `any` ko boundaries (fetch, `JSON.parse`, `localStorage`, `postMessage`) par chhodna.
- Bundler build pass hone ko "type-safe" samajhna.
- Editor TS aur CI TS ka version alag rakhna.
- Type-only imports ko value import ki tarah likhna (transpilers ke saath runtime error, → 4.2).
- `// @ts-ignore` ko `// @ts-expect-error` ki jagah use karna (ignore chup-chap purana ho jata hai).
- Structural typing ki wajah se "ID types" (UserId vs OrderId) mix hona.
- TS 7 par jaate waqt tooling (ESLint, codegen) ke API dependency ko ignore karna.

### 8. Performance Implications

- **Type-check cost** ≈ program ka size (files + `@types` + libs) × types ki complexity. Program chhota rakho: `types`, `include`, `skipLibCheck` (→ 4.2).
- **Checker laziness** ka matlab: complex generic/conditional types ki cost tabhi lagti hai jab unka use hota hai. Heavy type-level library ko har jagah import karne se bachao (→ 4.11).
- **Parallelism** (TS 7) CPU cores par scale karta hai, lekin sab steps parallelizable nahi hote. CI runners me core count dekho. Memory use per-build kam rehta hai, vendor numbers ke hisaab se.
- **Separate transpile + check** build time ko type-check time se decouple karta hai: dev loop fast, CI me full check.
- `incremental` aur `.tsbuildinfo` ko CI cache me rakho (cache key: lockfile + tsconfig + TS version).
- Editor responsiveness ke liye TS 7 language service (LSP) ka fayda large repos me sabse zyada dikhta hai.

### 9. Security Implications

- **Types security boundary nahi hain.** Erasure ki wajah se attacker-controlled data par TS ka koi control nahi. Har external input (HTTP body, query, `postMessage`, `localStorage`, WebSocket) runtime validation maangta hai (→ 4.10, 11.x).
- **`as` / type guards ka misuse** vulnerabilities chhupata hai: "ye to `Admin` type hai" ka assumption, jabki data kahin validate nahi hua.
- **Supply chain**: `@types/*` aur `.d.ts` third-party code hain. Malicious `.d.ts` runtime me execute nahi hoti, lekin checker ko hang karwa sakti hai (deeply recursive types: compile-time DoS in CI). Lockfile + review.
- **Language service plugins** (`tsconfig` ke `plugins`) editor ke tsserver me **code execute** karte hain. Untrusted repo kholte waqt editor "workspace TypeScript version use karo?" prompt dekar workspace ka TS load kar sakta hai. Untrusted repo me workspace TS/plugins enable mat karo. (`tsc` CLI plugins load nahi karta, tsserver karta hai.)
- **`eval`-style** features TS me nahi hain, lekin build tools (ts-node, tsx, loaders) arbitrary code run karte hain. CI me untrusted PR ka `tsconfig`/config scripts execute karne se pehle sandbox sochna.
- Source maps aur `.d.ts` internal API surface leak kar sakte hain (→ 11.x).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Static typing for JS | **TypeScript** | Biggest ecosystem; erased, unsound by design |
| Types without a build | **JSDoc + `checkJs`** | Zero build step, verbose, weaker ergonomics |
| Types proposal in JS | **TC39 "Type Annotations"** (stage 1, no active momentum) | Idea hai, shipped nahi |
| Stricter/different checker | Flow | Smaller ecosystem |
| Compile-to-JS languages | ReScript, Elm, PureScript | Sound, but interop/hiring cost |
| Run TS directly | Node type stripping / Deno / Bun | No check, erasable syntax only (→ 4.2, 4.8) |
| Speed | TS 7 native vs TS 6 | API gap; tooling migration |

### 11. Best Practices & When NOT to Use Them

- **Check aur emit alag**: `tsc --noEmit` CI gate + transpiler for build.
- TS version pin karo (lockfile) aur editor ko workspace version par rakho.
- Boundaries par `unknown`, interior me precise types. `any` ko **explicit exception** banao (lint rule: `no-explicit-any`, `no-unsafe-*`, → 4.12).
- Exported API par explicit types (readability + `isolatedDeclarations`).
- TS 7 migration: pehle TS 6 par deprecations fix karo, phir `tsc` parity check, phir tooling aliases.
- **Kab NOT**: tiny scripts/prototypes jahan type setup cost > benefit; generated code me strict checks zabardasti; "type gymnastics" jahan runtime validation simple ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "TypeScript is a compile-time layer: the compiler parses source into an AST, a binder creates symbols and a control-flow graph, a lazy checker computes types and assignability on demand, and then transformers erase the types and emit JavaScript and declaration files. Because of that erasure, types provide no runtime guarantees. A type assertion or a hand-written type guard is an unchecked promise, so anything crossing a trust boundary, like an HTTP body, postMessage data or localStorage, has to be validated at runtime. The type system is structural and deliberately unsound, so compatibility is decided by shape, with fresh object literals and private members as the notable exceptions, and I use branded types where identity matters. Architecturally I separate the two jobs TypeScript does: a transpiler like esbuild or SWC strips types per file for fast builds, while the checker runs the whole program as a CI gate with no emit. That split matters even more now that TypeScript 7 has been rewritten as a native, parallel compiler that is about an order of magnitude faster, with the same semantics but no programmatic API until 7.1. So I'd migrate through TypeScript 6, which removes deprecated options, keep a TS 6 alias for tooling like typescript-eslint, and measure the speedup on our own repository instead of trusting vendor benchmarks."

**Likely follow-ups**: *What does the checker do versus the binder? Why can a Vite build pass while `tsc` fails? Why is TypeScript unsound on purpose? What breaks when moving to TypeScript 7? What does `isolatedDeclarations` buy you? Why is `as` dangerous at an API boundary?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Type Compatibility", "Everyday Types"; TSConfig Reference
- Microsoft DevBlogs: "Announcing TypeScript 7.0" (and the 7.0 Beta/RC posts), "Announcing TypeScript 6.0"
- `microsoft/typescript-go` repository; `microsoft/TypeScript-Compiler-Notes` (checker/binder internals)
- TypeScript 5.5 release notes (`isolatedDeclarations`, inferred type predicates)
- Dan Vanderkam, *Effective TypeScript* (book)

---

## 4.2 `tsconfig` Deep Dive: Strictness, Module Resolution, Build Modes, Project References, and Node Type Stripping

### 1. Detailed Conceptual Explanation

`tsconfig.json` sirf "settings file" nahi hai. Ye **build contract** hai jo teen sawaalon ka jawab deta hai:

1. **Program kaun si files ka hai?** (`include`, `exclude`, `files`, `references`, `types`)
2. **Code ko kaise samjha jaye?** (`strict` family, `lib`, `target`, `module`, `moduleResolution`, `jsx`)
3. **Output kaisa ho?** (`outDir`, `declaration`, `noEmit`, `sourceMap`, `incremental`)

**TS 6 ne defaults badal diye** (ye 2026 me sabse bada migration trap hai). TS 6.0 me `strict` ab default `true` hai, `target` default `es2025`, `module` resolve hota hai ES module output par, `moduleResolution` default `bundler`, `rootDir` default tsconfig wali directory, aur `types` default empty array hai. Matlab jo tsconfig 5.x me "kam likha hua" tha, 6.x me alag behave karega. **Best practice: critical options ko hamesha explicitly likho**, defaults par depend mat karo.

**Strictness ladder**:

- **`strict: true`** = `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `useUnknownInCatchVariables`, `alwaysStrict`.
- **Extra-strict flags (strict ke bahar)**, jinhe senior teams on rakhti hain:
  - `noUncheckedIndexedAccess`: `arr[i]` aur `obj[key]` ka type `T | undefined` ho jata hai.
  - `exactOptionalPropertyTypes`: `{ a?: string }` me `a: undefined` explicitly assign nahi ho sakta (absent aur `undefined` alag hain).
  - `noImplicitOverride`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noPropertyAccessFromIndexSignature`.
- Ye flags React props, API DTOs aur arrays par real bugs pakadte hain, lekin legacy code me noise bahut deti hain, isliye adoption incremental (→ 4.11).

**`module` aur `moduleResolution`** (sabse zyada galat samjha jane wala area). Ye do alag sawal hain:
- `module` = **output** me kaun si module syntax emit hogi (aur resolution mode).
- `moduleResolution` = import specifier ko **file se kaise map** karna hai.

Modern choices:

| Situation | `module` | `moduleResolution` | Kyun |
|---|---|---|---|
| App, bundler (Vite/webpack/esbuild/Next) | `preserve` (ya `esnext`) | `bundler` | Bundler extensionless imports, `exports`, `paths` handle karta hai |
| Node app/service, ESM ya CJS | `nodenext` | `nodenext` | Node ke real rules: file extension, `exports`, per-file ESM/CJS |
| Library (npm publish) | `nodenext` | `nodenext` | Sabse strict, consumers ke saath match karta hai |
| Legacy CJS + modern resolution | `commonjs` | `bundler` | TS 6 me allowed |

`nodenext` me har file ka module format **file extension aur `package.json` ke `"type"`** se decide hota hai: `.mts` → ESM, `.cts` → CJS, `.ts` → nearest `package.json` ka `type`. Relative imports me extension (`./foo.js`) likhna padta hai (TS `.ts` file ko `.js` se refer karta hai kyunki wahi runtime pe hoga).

**Deprecations jo hard-removal ban rahe hain.** TS 6.0 ne ye options deprecated kiye: `target` ES3/ES5, `downlevelIteration`, `moduleResolution` `node`/`node10` aur `classic`, `module` amd/umd/system/none, `baseUrl`, `esModuleInterop: false`, `allowSyntheticDefaultImports: false`, `alwaysStrict: false`, `outFile`, legacy `module Foo {}` namespace keyword, imports par `assert {}`, aur `no-default-lib` directive. `"ignoreDeprecations": "6.0"` sirf temporary escape hatch hai aur TS 7.0 me kaam nahi karega.

**Imports ke flags (transpiler compatibility ke liye)**:

- **`isolatedModules`**: har file independently transpile ho sake, iska guarantee. Errors: type re-export bina `export type`, ambient `const enum` use, non-module files.
- **`verbatimModuleSyntax`** (TS 5.0): jo `import`/`export` tum likhte ho wahi emit hota hai, sirf `type` modifier wale hatate hain. Type-only import ko `import type`/`import { type X }` likhna zaroori hai.
- **`erasableSyntaxOnly`** (5.8): wo syntax disallow karta hai jo erase nahi ho sakta (enums, runtime namespaces, parameter properties, `import =`). Node type stripping ke liye bana.
- **`allowImportingTsExtensions`** (sirf `noEmit`/declaration-only ke saath) aur **`rewriteRelativeImportExtensions`** (5.7): `.ts` extension me import likhne ki permission.
- **`noUncheckedSideEffectImports`**: `import './x.css'` jaise side-effect imports bhi resolve check hote hain. TS 6 me ye default `true` hai, isliye CSS/asset imports ke liye `declare module '*.css'` ya wildcard declarations chahiye (→ 4.9).

**`paths`**: sirf type-checker ko batata hai ki alias kahan resolve hota hai. **Runtime me kuch nahi badalta.** Bundler alias ya Node `imports` field alag configure karna padta hai. TS 6 me `baseUrl` ki zarurat khatam (deprecated), `paths` ko seedha relative likho. TS 6.0 ne `#/` se shuru hone wale subpath imports ka support bhi joda (nodenext/bundler resolution me), jo `paths` ka standard-based alternative hai.

**Project references (`composite`, `tsc -b`)**: bade repos ko chhote independent projects me todta hai. Har project apni `.d.ts` outputs aur `.tsbuildinfo` banata hai, aur dependent project un outputs ko type source ki tarah padhta hai (poora source dobara check nahi karta). Rules: referenced project `composite: true` ho, files explicit/`include` se bandhi hon.

**Config composition**:
- `extends`: base config se inherit (array allowed). `paths` **merge nahi hota, overwrite hota hai**.
- `${configDir}` template variable (TS 5.5): shared base config me paths us config ke relative resolve hote hain jo base ko extend kar raha hai, base ke relative nahi.
- **Multiple tsconfigs per package** (Vite template pattern): `tsconfig.app.json` (browser code, DOM lib), `tsconfig.node.json` (config files, Node types), `tsconfig.test.json`. Kyunki ek hi config me DOM aur Node globals mix karne se `setTimeout` return type jaisi conflicts aur galat globals available ho jate hain.

**Node type stripping aur tsconfig**. Node `tsconfig.json` ko **ignore karta hai**. Type stripping Node me v25.2.0 aur v24.12.0 se stable hai, aur ye sirf erasable syntax wali files chalata hai, inline types ko whitespace se badal deta hai bina type checking ke. v26.0.0 se experimental warning bhi nahi aati, aur `--experimental-transform-types` flag v26 me hata diya gaya. Limitations: decorators supported nahi (parser error aata hai), aur `paths` jaise tsconfig-dependent features kaam nahi karte. Type-only imports ke liye `type` keyword zaroori hai, warna wo value import maane jaate hain aur runtime error aata hai, jise `verbatimModuleSyntax` enforce karta hai. Node `node_modules` ke andar ki TS files ko process karne se mana karta hai, taaki packages TS source publish na karein. Node docs ke recommended tsconfig me `noEmit`, `target: esnext`, `module: nodenext`, `rewriteRelativeImportExtensions`, `erasableSyntaxOnly`, `verbatimModuleSyntax` aate hain.

### 2. Why the Concept Exists

- **Ek compiler, kai runtimes**: browser, Node CJS, Node ESM, bundlers, Deno, Bun. Har ek ka module resolution alag. `module`/`moduleResolution` split ye difference model karta hai.
- **Legacy burden**: `node10` resolution (jo Node 10 ke algorithm ko encode karta tha, ESM/`exports` se pehle ka), AMD/UMD/System, ES5 target. TS ne inhe 6.0 me deprecate kiya taaki 7.0 ka native compiler sirf modern paths support kare.
- **Strict by default (6.0)**: ecosystem ab strict-first hai. Naye projects ko default me safe rakhna.
- **`isolatedModules`/`verbatimModuleSyntax`**: esbuild/SWC/Babel ke per-file model ke saath TS ko compatible banana.
- **Project references**: single-program checker 100k+ files par scale nahi karta tha. Incremental, cacheable units chahiye the.

### 3. Internal Working & Execution Flow

1. `tsc` cwd se upar ki taraf `tsconfig.json` dhoondhta hai (`-p` se override).
2. `extends` chain resolve hoti hai, options merge (objects shallow-merge, `paths`/`include` overwrite).
3. **File discovery**: `files` + `include` − `exclude`. Fir har file ke imports **module resolution** se follow hote hain, aur `node_modules` ke andar ki `.d.ts` bhi program me aa jati hai. `exclude` sirf *starting set* ko filter karta hai, import se aayi file ko nahi rokta.
4. **`types` / `typeRoots`**: ambient global declarations (jaise `@types/node`, `@types/jest`) kaunse load hon. TS 5 tak default me **saare** `node_modules/@types/*`. TS 6 me default empty hai, aur purane behavior ke liye `"types": ["*"]` special token hai. Saath hi explicit `types` se kai projects ko 20–50% build time improvement mila, aisa migration guide report karta hai, lekin apne project par measure karo.
5. **Resolution traceable hai**: `--traceResolution` har import ka lookup path dikhata hai; `--explainFiles` batata hai ki koi file program me kyun aayi.
6. `tsc -b` me **build graph** (references ka DAG) topological order me chalta hai, aur har project ki `.tsbuildinfo` stale-check hoti hai. TS 7 me ye project-level parallelism bhi karta hai (RC notes ke mutabiq).
7. **Emit** (`noEmit` na ho to): `target` ke hisaab se downlevel, `module` ke hisaab se import/export transform, `rootDir` se output layout. TS 6 me `rootDir` default tsconfig directory hai, isliye `src/index.ts` ab `dist/src/index.js` me emit ho sakti hai agar tum `rootDir` set nahi karte; TS aisi cases me diagnostic bhi deta hai.

### 4. ASCII Diagrams

```
 Config kis cheez ko control karta hai
 tsconfig ─┬─ PROGRAM   : include/exclude/files/references/types/typeRoots
           ├─ LANGUAGE  : strict*, lib, target, jsx, useDefineForClassFields
           ├─ MODULES   : module, moduleResolution, paths, customConditions, resolveJsonModule
           ├─ IMPORT HYGIENE : isolatedModules, verbatimModuleSyntax, erasableSyntaxOnly
           └─ OUTPUT    : noEmit, outDir/rootDir, declaration, sourceMap, incremental, composite
```
```
 Kaunsa module/moduleResolution?
 Kya bundler (Vite/webpack/Next/esbuild) final module graph banata hai?
   ├ HAAN ─► module: preserve, moduleResolution: bundler, noEmit: true
   └ NAHI (Node/runtime seedha chalata hai)
        ├ Library/Node app ─► module: nodenext (resolution: nodenext)
        └ Sirf `node file.ts` (type stripping) ─► nodenext + erasableSyntaxOnly + verbatimModuleSyntax
```
```
 Project references (solution-style)
 tsconfig.json (files: [], references: [...])      ← "solution" file, khud kuch compile nahi karta
   ├─► packages/core  (composite) ── .d.ts + .tsbuildinfo
   ├─► packages/ui    (composite) ── references core ──► core ki .d.ts padhta hai
   └─► apps/web       (references ui, core)
 `tsc -b` → core → ui → web (changed projects hi rebuild)
```
```
 `paths` ka sach
   TS checker : "@/utils" ──► src/utils.ts        ✅ (type-check pass)
   Runtime    : "@/utils" ──► ???                 ❌ bundler alias / Node `imports` ke bina crash
```

### 5. Production-Grade Code Examples

**(a) Browser app (Vite/React): type-check only, bundler builds**

```jsonc
// tsconfig.app.json
{
  "compilerOptions": {
    // --- language / output ---
    "target": "es2023",                      // browserslist ke hisaab se; downlevel bundler/SWC karega
    "lib": ["es2023", "dom"],                // TS 6 me dom.iterable `dom` me merge ho chuka hai
    "jsx": "react-jsx",
    "noEmit": true,                          // emit bundler ka kaam hai

    // --- modules ---
    "module": "preserve",                    // imports jyun ke tyun, bundler resolve karega
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,            // import type discipline (esbuild/SWC safe)
    "isolatedModules": true,
    "allowImportingTsExtensions": true,      // `noEmit` ke saath hi allowed
    "noUncheckedSideEffectImports": true,    // typo'd `import './sytles.css'` pakdo (TS 6 default)

    // --- strictness ---
    "strict": true,                          // TS 6 default, phir bhi explicit likho
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,

    // --- program size ---
    "types": ["vite/client"],                // sirf wahi globals jo chahiye (TS 6: default [])
    "skipLibCheck": true,                    // third-party .d.ts ko dobara check mat karo

    // --- alias (bundler me mirror zaroori) ---
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src"]
}
```
Line-by-line highlights: `module: preserve` ke saath `moduleResolution: bundler` implied hai, explicit likhna readability ke liye hai. `allowImportingTsExtensions` ki wajah se `import './x.ts'` allowed, jo `noEmit` ke bina error hota. `paths` ko Vite ke `resolve.alias` (ya plugin) me **alag se** mirror karna padta hai, warna runtime fail.

**(b) Node service (ESM, `nodenext`) with emit**

```jsonc
// tsconfig.json (Node 22+/24 target)
{
  "compilerOptions": {
    "target": "es2023",
    "module": "nodenext",                    // moduleResolution: nodenext implied
    "rootDir": "./src",                      // TS 6: explicit likho, warna dist/src/... ban sakta hai
    "outDir": "./dist",
    "types": ["node"],                       // TS 6 me default [] hai: `process`, `Buffer` ke liye zaroori
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "sourceMap": true,
    "skipLibCheck": true,
    "incremental": true,
    "tsBuildInfoFile": "./.cache/tsbuildinfo"
  },
  "include": ["src"]
}
```
Is config me relative imports `./service.js` jaise likhne padte hain (file `service.ts` hai). Ye `nodenext` ka rule hai.

**NestJS note (aapke stack se relevant)**: Nest ka DI abhi bhi aam taur par `experimentalDecorators` + `emitDecoratorMetadata` (legacy decorators + metadata emit) par chalta hai. Ye `erasableSyntaxOnly` aur Node type stripping ke saath **compatible nahi** hain. `isolatedModules` + `emitDecoratorMetadata` combo me decorated signatures me use hone wale types ko value import chahiye (TS1272 type error milta hai). Aur TS 7 me legacy decorator flags ka status apne Nest version ke docs/release notes se verify karo. Nest repo me aksar alag `tsconfig.build.json` rakhte hain jo tests exclude karta hai.

**(c) Monorepo: base config + project references**

```jsonc
// tsconfig.base.json
{
  "compilerOptions": {
    "target": "es2023",
    "module": "preserve",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "composite": true,                       // references ke liye zaroori
    "declaration": true,
    "declarationMap": true,                  // "go to definition" source par jaye, .d.ts par nahi
    "emitDeclarationOnly": true,             // JS bundler banata hai, TS sirf .d.ts
    "rootDir": "${configDir}/src",           // ${configDir}: extend karne wale package ke relative
    "outDir": "${configDir}/dist-types",
    "tsBuildInfoFile": "${configDir}/dist-types/.tsbuildinfo",
    "types": []
  }
}
```
```jsonc
// packages/core/tsconfig.json
{ "extends": "../../tsconfig.base.json", "include": ["src"] }

// packages/ui/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "jsx": "react-jsx", "lib": ["es2023", "dom"] },
  "include": ["src"],
  "references": [{ "path": "../core" }]      // ui, core ki .d.ts padhega
}

// tsconfig.json (solution file at repo root)
{
  "files": [],
  "references": [{ "path": "./packages/core" }, { "path": "./packages/ui" }, { "path": "./apps/web" }]
}
```
Run: `tsc -b` (ya `tsc -b --watch`). Pitfall: `emitDeclarationOnly` + bundler me workspace packages ko source se resolve karna ya `dist` se, ye decision "go to definition" aur dev loop (→ 4.11) ko affect karta hai.

**(d) Diagnostics toolbox**

```bash
npx tsc --showConfig                      # extends/defaults resolve hone ke baad effective config (TS 6 defaults dekhne ke liye pehla kadam)
npx tsc --noEmit --extendedDiagnostics    # files, lines, types, memory, check time
npx tsc --noEmit --explainFiles > explain.txt   # "yeh file program me kyun aayi?"
npx tsc --noEmit --traceResolution > trace.txt  # import resolve kaise hua
npx tsc --listFilesOnly | wc -l           # program size ka quick signal
```
```powershell
# Windows PowerShell equivalents (aapka Windows + Docker Desktop setup)
npx tsc --listFilesOnly | Measure-Object -Line
npx tsc --noEmit --traceResolution | Select-String "lodash"
```
Flags ka behavior TS 7 me parity ke saath verify karo. TS 6 par chalane ke liye `tsc6` use karo agar flag TS 7 me abhi na ho.

**(e) Config guard script (CI)**

```ts
// check-tsconfig.mts  → node check-tsconfig.mts   (Node type stripping: erasable syntax only)
import { execFileSync } from 'node:child_process';

const out = execFileSync('npx', ['tsc', '--showConfig'], { encoding: 'utf8', shell: process.platform === 'win32' });
const cfg = JSON.parse(out).compilerOptions as Record<string, unknown>;

const required: Record<string, unknown> = {
  strict: true,
  noUncheckedIndexedAccess: true,
  verbatimModuleSyntax: true,
  skipLibCheck: true,
};
const problems = Object.entries(required).filter(([k, v]) => cfg[k] !== v);

if (cfg.types === undefined) problems.push(['types', 'must be explicit']);
if (problems.length) {
  console.error('tsconfig policy violations:', problems);
  process.exit(1);
}
```
Idea: effective config par policy gate. Ek repo-wide convention ko "documentation" se "enforced" banata hai.

### 6. Real Enterprise Production Scenarios

- **TS 6 upgrade ke baad "Cannot find name 'process'/'describe'"**: `types` default empty ho gaya. Fix: `types: ["node"]` / test projects me `["node", "vitest/globals"]`.
- **`dist/src/index.js` ban gaya**: `rootDir` default badla. Explicit `rootDir`.
- **Test globals conflict**: jest aur mocha/cypress ke `@types` global `describe`/`expect` ko clash karte the. Separate test tsconfig + explicit `types`.
- **"Works in IDE, fails at runtime": `paths` alias** bina bundler/Node mapping ke.
- **ESM/CJS dual-package bugs**: `nodenext` me library ka `exports` map galat ho to consumers ko "masquerading as CJS/ESM" errors (→ 4.9).
- **Monorepo me ek hi giant tsconfig**: har package ke saath DOM + Node globals mix. Per-package configs + references.
- **`skipLibCheck: true` ka debate**: speed milti hai, lekin library `.d.ts` conflicts chup jate hain. Apps me aam taur par ON, libraries ke apne `.d.ts` ko CI me alag check karo (arethetypeswrong jaise tools, → 4.9).
- **Node scripts (`.ts` chalana)**: dev scripts type stripping se bina build chalti hain; lekin enums/decorators/parameter properties nahi chalenge, aur `paths` bhi nahi.

### 7. Common Implementation Mistakes

- Defaults par depend karna (TS 5 → 6 me silently badal gaye).
- `moduleResolution: node`/`node10` use karna (deprecated; ESM `exports` ko ignore karta hai).
- `module: commonjs` + ESM-only dependencies, ya `nodenext` me extensionless relative imports.
- `paths` ko runtime alias samajhna.
- `include` ko `**/*` rakhna (tests, scripts, build outputs program me aa jate hain).
- Ek tsconfig me browser + Node dono.
- `skipLibCheck` ko "errors chhupane" ke liye use karna aur project ki apni `.d.ts` check na karna.
- `esModuleInterop`/`allowSyntheticDefaultImports` ko `false` karna (ab deprecated).
- `ignoreDeprecations: "6.0"` ko permanent fix banana (TS 7 me kaam nahi karega).
- Type-only imports bina `type` ke (transpiler/Node stripping runtime error).
- `tsc file.ts` chalana jab tsconfig ho (TS 6 me error, `--ignoreConfig` se hi bypass).
- `composite` project me files `include` se bahar hona.

### 8. Performance Implications

- **Program size sabse bada lever**: `types` explicit, `include` tight, `skipLibCheck`, heavy `@types` hatao.
- **Incremental + CI cache**: `.tsbuildinfo` ko cache me rakho (TS version, tsconfig, lockfile cache key).
- **Project references** unchanged packages ko skip karte hain; build graph ka depth aur fan-out parallelism ko limit karta hai.
- `libReplacement` ab default off hai (TS 6 migration guide ke mutabiq failed lookups bachte hain).
- **Type-level libraries** (heavy conditional/recursive types) ka check cost config se nahi, import graph se aata hai (→ 4.11, 4.12).
- **`isolatedDeclarations`** declaration emit ko parallel/fast banata hai.
- Measure: `--extendedDiagnostics` ke "Check time", "Memory used", "Files" aur `--generateTrace` (→ 4.12).

### 9. Security Implications

- **`extends` from `node_modules`** ya remote base configs supply chain surface hain: base config `paths`, `typeRoots`, `plugins` badal sakta hai.
- **`plugins`** (language service plugins) editor me code execute karte hain. Untrusted repo me editor ko workspace TS/plugins load karne se roko.
- **`paths`/`typeRoots` misdirection**: type-level dependency confusion (checker ek galat `.d.ts` utha leta hai aur type-safety ka jhootha bharosa deta hai).
- **`allowJs`** untrusted JS ko program me laata hai; **`resolveJsonModule`** me bade/untrusted JSON se checker/memory pressure.
- **`sourceMap`/`declarationMap`/`inlineSources`** production me internal source paths aur code leak kar sakte hain (→ 11.x).
- **Node type stripping**: Node `node_modules` ke andar TS files ko deliberately process nahi karta, jo supply-chain risk kam karta hai. `--no-strip-types` / flags ko production images me intentionally decide karo.
- `tsc -b` CI me writable build directories use karta hai; shared runners par cache poisoning (→ 13.x) ka dhyan.

### 10. Alternatives & Architectural Trade-Offs

| Concern | Option | Trade-off |
|---|---|---|
| Build | `tsc` emit vs esbuild/SWC/tsup/Rollup | Fidelity + `.d.ts` vs speed; check alag chahiye |
| Declarations | `tsc` vs `isolatedDeclarations` + fast emitters | Annotation discipline vs speed |
| Monorepo | Project references vs Nx/Turborepo task graph vs single tsconfig | Incremental type-level vs task-level caching vs simplicity |
| Aliases | `paths` vs `package.json` `imports` (`#/`) vs workspace packages | Tooling alias vs standard-based vs publishable boundaries |
| Run TS directly | Node strip-types vs `tsx` vs Bun/Deno | Zero deps, erasable-only vs full TS features |
| Strictness | `strict` + extra flags vs gradual | Safety vs migration cost |
| Config sharing | `@tsconfig/*` / internal base package vs copy-paste | Consistency vs flexibility |

### 11. Best Practices & When NOT to Use Them

- **Explicit likho**: `strict`, `target`, `module`, `moduleResolution`, `types`, `rootDir`, `lib`.
- Per-environment configs (app/node/test). `noEmit` + bundler for apps; `nodenext` for Node/libraries.
- `verbatimModuleSyntax` + `isolatedModules` on karo (transpiler safety).
- Extra-strict flags (`noUncheckedIndexedAccess`) greenfield me day-1; legacy me per-folder.
- `tsc --showConfig` ko CI policy gate me use karo.
- TS 6 par pehle deprecations hatao (**ignoreDeprecations ko temporary rakho**), phir TS 7.
- **Kab NOT**: `exactOptionalPropertyTypes` un codebases me jahan third-party typings optional/undefined ko loosely mix karti hain (noise); project references chhote single-package repo me (overhead > fayda); `skipLibCheck: false` big apps me bina reason; `erasableSyntaxOnly` un backends me jahan decorators/DI (Nest) core hain.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I treat tsconfig as a build contract with three parts: which files form the program, how the language and modules are interpreted, and what gets emitted. The two options people mix up are module and moduleResolution: module controls what syntax is emitted, while moduleResolution controls how import specifiers map to files. For apps behind a bundler I use module preserve with bundler resolution and noEmit, because the bundler produces the output and TypeScript is purely the checker. For Node services and libraries I use nodenext, which follows Node's real rules about file extensions, package exports and per-file ESM or CJS. I turn on verbatimModuleSyntax and isolatedModules so that per-file transpilers like esbuild or Node's type stripping behave the same as the checker assumes, and I enable extra-strict flags like noUncheckedIndexedAccess in new code. TypeScript 6 changed several defaults, such as strict being on, types defaulting to an empty list and rootDir defaulting to the config directory, and it deprecated node10 resolution, baseUrl, ES5 targets and a few others, with the deprecation escape hatch disappearing in TypeScript 7. So I write critical options explicitly instead of relying on defaults, and I gate CI on the effective configuration from tsc --showConfig. For scale, I split configs by environment and use project references with incremental builds so unchanged packages aren't re-checked. And I remember that paths only informs the checker, so every alias must also exist in the bundler or in Node's imports field."

**Likely follow-ups**: *`module` vs `moduleResolution`? Why does `nodenext` need `.js` extensions on `.ts` imports? What does `verbatimModuleSyntax` change? What broke in the TS 6 upgrade and how did you fix it? Why can't Node type stripping run enums? When do project references pay off? Why is `paths` not a runtime feature?*

### 13. Official Documentation & Further Reading

- TypeScript: TSConfig Reference; "Modules" handbook section (`module` and `moduleResolution` theory); Project References handbook page
- TS 6.0 and 7.0 announcement posts (deprecations, defaults, `ignoreDeprecations`); `aka.ms/ts6` migration page; `andrewbranch/ts5to6` tool
- Node.js docs: "Modules: TypeScript" (type stripping, supported syntax)
- `@arethetypeswrong/cli` (package type-resolution checks); `tsc --explainFiles` / `--traceResolution` docs

---

## 4.3 Core Type System & Control-Flow Analysis: Unions, Narrowing, Discriminated Unions, `satisfies`

### 1. Detailed Conceptual Explanation

Is topic me TS ka **daily-driver** type system aata hai. Advanced type-level programming (generics, conditionals) 4.4–4.6 me hai. Pehle foundation, kyunki 90% real bugs yahin pakde jate hain.

**Top aur bottom types** (ye ladder interview me puchi jati hai):

| Type | Matlab | Kab |
|---|---|---|
| `unknown` | Top type: kuch bhi assign ho sakta hai, **use karne se pehle narrow karna padta hai** | External/untrusted data, `catch (e)` |
| `any` | Type checking **off** (aur "viral": doosre types me failta hai) | Migration escape hatch, last resort |
| `never` | Bottom type: koi value nahi. Unreachable code, exhaustiveness | `assertNever`, impossible branches |
| `void` | Function koi meaningful value return nahi karti | Callbacks ka return |
| `object` | Non-primitive | Rare |
| `{}` | "Koi bhi non-nullish value" (primitives bhi!) | Misleading, avoid |
| `Object` | JS `Object` wrapper type | **Avoid** |

**Literal types aur widening**: `const x = 'a'` ka type `'a'` (literal), `let x = 'a'` ka type `string` (widened). `as const` object/array ko deeply `readonly` literal bana deta hai. Isi se config objects aur route tables type-safe bante hain.

**Unions aur intersections**:
- `A | B`: value A ya B hai. Kisi member ko use karne ke liye **narrow** karna padta hai (ya common members hi access kar sakte ho).
- `A & B`: dono ek saath. Objects ke liye members merge hote hain. Conflicting primitives (`string & number`) `never` ban jate hain.

**Object type modelling**:
- `interface` vs `type`: dono object shapes describe karte hain. `interface`: declaration merging, `extends`, class `implements`, aur typically behtar error messages. `type`: unions, tuples, mapped/conditional types, primitives alias. **Convention**: object shapes ke liye `interface` (agar merging chahiye ya library API), baaki sab ke liye `type`, aur team me ek consistent rule rakho. Dono me functionality ka overlap bada hai, isliye interview me "kab kya" ka jawab convention + merging + unions par do.
- Optional (`a?: T`) vs `a: T | undefined`: pehla property absent ho sakti hai, doosra present-but-undefined. `exactOptionalPropertyTypes` isi fark ko enforce karta hai.
- `readonly` compile-time only hai (runtime freeze nahi), aur `readonly T[]` mutation methods hata deta hai.
- **Index signatures** (`Record<string, T>`): `noUncheckedIndexedAccess` ke bina `obj[k]` ko `T` maana jata hai, jo jhooth ho sakta hai.
- **Tuples**: fixed-length arrays, labeled (`[x: number, y: number]`), optional/rest elements.

**Narrowing**: TS **control-flow analysis (CFA)** se har reference ka type program ke har point par refine karta hai. Binder ka flow graph (4.1) isi ka base hai. Narrowing ke tools:

- `typeof x === 'string'`, `instanceof`, truthiness, equality (`=== null`), `in` operator.
- **Discriminated unions**: common literal property (`kind`, `type`, `status`) se union ka member pehchana jata hai. Ye TS ka sabse powerful pattern hai.
- **User-defined type guards**: `function isX(v: unknown): v is X`.
- **Assertion functions**: `function assert(c: unknown): asserts c` ya `asserts x is T`. Throw karne ke baad flow me type narrow ho jata hai. Dhyan: assertion functions ko call karne ke liye call target ka **explicit type annotation** hona zaroori hai (plain `function` declarations theek hain, arrow-function consts ko annotation chahiye).
- **Inferred type predicates (TS 5.5)**: `arr.filter(x => x !== undefined)` ab automatically `T[]` (undefined hata kar) deta hai, kyunki compiler arrow function se type predicate infer karta hai. Ye tab hota hai jab function ka body parameter ko refine karta hai, aur "agar sirf agar" semantic hold kare. `x => !!x` number ke case me infer nahi hota (0 falsy hai). `filter(Boolean)` abhi bhi narrow **nahi** karta.
- **Exhaustiveness checking**: `switch` ke `default` me `never` assign karne se naya variant add hote hi compile error aata hai.
- Newer CFA improvements: aliased conditions aur destructured discriminants (4.4–4.6 releases), `switch (true)` narrowing (5.3), aur closures me narrowing preserve hona jab variable last assignment ke baad closure bana ho (5.4).

**Narrowing ki limits** (ye production bugs ka source hain):
- **Property narrowing function boundaries ke paar nahi jati**: callback me `user.profile` dobara `possibly undefined` ho jata hai. Fix: local `const` me nikal lo.
- **Function calls narrowing ko invalidate nahi karti** (TS ek optimistic trade-off leta hai): `if (a.x) { mutate(a); a.x.foo }` compile ho jata hai.
- `Object.keys(o)` `string[]` deta hai, `(keyof T)[]` nahi, kyunki structurally `o` ke extra keys ho sakte hain.
- `in` operator **prototype chain** bhi check karta hai (`'toString' in {}` true).

**`satisfies` (TS 4.9)**: expression ko type ke against **validate** karta hai **bina** uska inferred type widen kiye. `as const satisfies T` ek hi expression me literal precision + shape validation deta hai. Type annotation (`const x: T = ...`) ke mukable: annotation type ko `T` par widen kar deta hai (literal info kho jati hai), `satisfies` nahi.

**Type assertion (`as`)**: compiler ko batata hai "mujhe zyada pata hai". Allowed sirf tab jab types "sufficiently overlap" karein (warna `as unknown as T` double-assertion). **Non-null assertion (`!`)** bhi isi family me hai. Dono jhooth ho sakte hain aur runtime me kuch nahi karte.

### 2. Why the Concept Exists

- **JS ke dynamic idioms** (null checks, typeof branching, tagged objects) ko type system me bandhne ke liye CFA aaya. Developer ko extra annotations nahi likhni padti, jo code pehle se likha hai wahi evidence ban jata hai.
- **Discriminated unions** algebraic data types (ADTs) ka TS version hain: impossible states ko unrepresentable banana (`{ loading: true, data: T }` jaise contradictory combinations ko type level par hata dena).
- **`unknown`** (TS 3.0) isliye aaya ki `any` ka "safe" alternative ho.
- **`satisfies`** isliye ki annotation vs inference ke beech trade-off tha: validate karo ya precision rakho, dono nahi milte the.
- **`never`** exhaustiveness aur dead-code detection ke liye logical bottom type hai.

### 3. Internal Working & Execution Flow

- **Binder** har function body me **flow nodes** ka graph banata hai: assignments, conditions (true/false branches), switch clauses, loops, calls (assertions), return/throw. Har reference ke liye checker flow graph me **peeche** chalta hai ("backwards"), aur har branch par accumulated narrowing apply karta hai.
- **Declared type vs narrowed type**: variable ka declared type fixed hai (`string | number`), lekin har usage point par **narrowed type** compute hota hai. Hover me wahi dikhta hai.
- **Union reduction**: unions normalize hote hain (duplicates hatte hain, literal + base type par `'a' | string` → `string`, subtype reduction kuch cases me). Kabhi-kabhi "subtype reduction" `any`/`unknown` ke saath union ko collapse kar deta hai.
- **Assignment narrowing**: declared union type wale variable ko assign karne par uska narrowed type assigned value ke type par aa jata hai.
- **Limits**: bahut bade unions (lakho members tak, jaise template literal ya cartesian products) par checker error deta hai ("expression produces a union type that is too complex to represent"). Cross-product ya recursive unions ko bounded rakho.
- **Discriminant detection**: property tab discriminant maani jati hai jab union members me us property ka type **literal/unit type** ho. Isiliye `kind: string` (widened) discriminate nahi karta.
- **Type predicates** checker ke liye *trusted* contracts hain: wo function body verify nahi karta ki predicate sach hai (4.1 ka jhooth wala guard).

### 4. ASCII Diagrams

```
 Type ladder (assignability: neeche se upar ki taraf OK)

   unknown  ◄── top: sab kuch is me jata hai (par bahar nikalne ke liye narrow)
     ▲
   (string | number | object | ...)
     ▲
   never    ◄── bottom: kisi bhi type me assign ho sakta hai (koi value hoti hi nahi)

   any = dono taraf se compatible (checker bypass)
```
```
 Control-flow narrowing
 function f(x: string | number | null) {
   │  x: string | number | null
   ├─ if (x === null) return;           → x: string | number
   ├─ if (typeof x === 'string') {      → x: string
   │      ...
   │  } else {                          → x: number
   └─ }
 }
```
```
 Discriminated union
 type S = { status:'idle' } | { status:'loading' } | { status:'ok'; data:T } | { status:'err'; error:E }
              └──────────── discriminant: literal property ───────────┘
 switch (s.status) { case 'ok': s.data ✅ ; case 'err': s.error ✅ ; default: assertNever(s) }
```
```
 Narrowing kahan tootti hai
   if (user.profile) {                  ✅ yahan narrowed
     setTimeout(() => user.profile.name )   ❌ callback: property narrowing reset
     const p = user.profile ─► p.name   ✅ local const: narrowing preserved
   }
```

### 5. Production-Grade Code Examples

**(a) Discriminated union: async state + exhaustive reducer**

```ts
type RemoteData<T, E extends Error = Error> =
  | { status: 'idle' }
  | { status: 'loading'; startedAt: number }
  | { status: 'success'; data: T; fetchedAt: number }
  | { status: 'error'; error: E; retries: number };

export function assertNever(x: never, msg = 'Unexpected value'): never {
  throw new Error(`${msg}: ${JSON.stringify(x)}`);   // runtime safety net: type system ke bahar se data aaya to
}

export function label<T>(s: RemoteData<T>): string {
  switch (s.status) {
    case 'idle':    return 'Not started';
    case 'loading': return `Loading since ${s.startedAt}`;
    case 'success': return `Loaded ${JSON.stringify(s.data)}`;
    case 'error':   return `Failed after ${s.retries} retries: ${s.error.message}`;
    default:        return assertNever(s);               // naya status add karo → yahin compile error
  }
}

type Action<T> =
  | { type: 'fetch' }
  | { type: 'resolve'; data: T }
  | { type: 'reject'; error: Error };

export function reduce<T>(s: RemoteData<T>, a: Action<T>): RemoteData<T> {
  switch (a.type) {                                      // exhaustive: default ki zarurat nahi, TS end ko unreachable maanta hai
    case 'fetch':
      return s.status === 'loading' ? s : { status: 'loading', startedAt: Date.now() };
    case 'resolve':
      return { status: 'success', data: a.data, fetchedAt: Date.now() };
    case 'reject':
      return { status: 'error', error: a.error, retries: s.status === 'error' ? s.retries + 1 : 0 };
  }
}
```
Design point: `{ loading: boolean; data?: T; error?: Error }` jaisa "bag of optionals" 8 states allow karta hai jinme se kai impossible hain (loading aur error dono). Union sirf valid states ko representable banata hai. Ye frontend me state-modelling ka core idea hai (→ 5.x, 6.x).

**(b) Guards, assertion functions, inferred predicates**

```ts
export function isDefined<T>(x: T | null | undefined): x is T {
  return x != null;                                      // null aur undefined dono
}

export function assert(cond: unknown, msg: string): asserts cond {
  if (!cond) throw new Error(msg);                       // throw ke baad flow me `cond` truthy maana jata hai
}

export function assertIsString(x: unknown): asserts x is string {
  if (typeof x !== 'string') throw new TypeError(`Expected string, got ${typeof x}`);
}

const raw: Array<string | undefined> = ['a', undefined, 'b'];

const a = raw.filter(isDefined);                         // string[]   (explicit predicate)
const b = raw.filter((x) => x !== undefined);            // string[]   (TS ≥ 5.5: predicate infer hota hai)
const c = raw.filter(Boolean);                           // (string | undefined)[]   ← abhi bhi narrow nahi karta

function process(input: unknown) {
  assertIsString(input);
  return input.toUpperCase();                            // yahan input: string
}
```
Yaad rakho: `x is T` aur `asserts x is T` dono **trust-me** contracts hain. Agar guard ki body galat ho, TS pakad nahi sakta. High-risk boundaries par schema validator (4.10) use karo.

**(c) `as const satisfies`: type-safe route/config tables**

```ts
type RouteConfig = { path: `/${string}`; auth: boolean };

export const routes = {
  home:   { path: '/',        auth: false },
  orders: { path: '/orders',  auth: true  },
  admin:  { path: '/admin',   auth: true  },
} as const satisfies Record<string, RouteConfig>;   // shape validate hoti hai, literals preserve rehte hain

export type RouteName = keyof typeof routes;                       // 'home' | 'orders' | 'admin'
export type RoutePath = (typeof routes)[RouteName]['path'];        // '/' | '/orders' | '/admin'

// Annotation ke saath compare karo:
const widened: Record<string, RouteConfig> = { home: { path: '/', auth: false } };
type W = (typeof widened)['home']['path'];                         // `/${string}`: literal precision gayab
// @ts-expect-error  typo pakda jata hai, `satisfies` se validate hone par
const bad = { home: { path: 'orders', auth: false } } as const satisfies Record<string, RouteConfig>;
```
`satisfies` = "validate karo, lekin type mat badlo". Isse `RouteName` aur `RoutePath` jaise derived types bina duplicate code ke milte hain.

**(d) `unknown` boundary: errors aur `in` narrowing**

```ts
export function toError(e: unknown): Error {
  if (e instanceof Error) return e;
  if (typeof e === 'string') return new Error(e);
  if (hasMessage(e)) return new Error(e.message);
  try { return new Error(JSON.stringify(e)); } catch { return new Error('Unknown error'); }
}

function hasMessage(x: unknown): x is { message: string } {
  return (
    typeof x === 'object' && x !== null &&
    'message' in x &&                                   // TS ≥ 4.9: x ab `object & Record<'message', unknown>`
    typeof x.message === 'string'                       // bina assertion ke safe access
  );
}

export async function load(url: string) {
  try {
    const res = await fetch(url);
    const body: unknown = await res.json();             // `any` ko turant `unknown` me daalo
    return body;
  } catch (e) {                                         // strict me `e: unknown` (useUnknownInCatchVariables)
    throw toError(e);
  }
}
```
Gotcha: `'message' in x` prototype chain bhi dekhta hai. Agar *own* property chahiye (security-sensitive keys), `Object.hasOwn(x, 'message')` use karo; lekin ye `in` jaisa type narrowing nahi deta, isliye alag guard likhna padta hai.

**(e) Narrowing gotchas: lab**

```ts
// 1) Callback me property narrowing toot-ti hai
function f(user: { profile?: { name: string } }) {
  if (user.profile) {
    // setTimeout(() => console.log(user.profile.name));   // ❌ 'user.profile' is possibly undefined
    const profile = user.profile;                          // ✅ local const
    setTimeout(() => console.log(profile.name));
  }
}

// 2) Object.keys → string[]
const o = { a: 1, b: 2 };
for (const k of Object.keys(o)) {
  // o[k];                                // ❌ string se index nahi ho sakta
}
for (const [k, v] of Object.entries(o)) { /* k: string, v: number */ }   // ✅ values chahiye to
const keys = Object.keys(o) as Array<keyof typeof o>;                    // ✅ sirf jab SURE ho ki extra keys nahi

// 3) noUncheckedIndexedAccess
const arr: string[] = [];
const first = arr[0];                    // flag ON: string | undefined → undefined check karna padega
if (first !== undefined) first.toUpperCase();

// 4) Function call narrowing invalidate nahi karti (unsound hole)
function mutate(x: { v?: number }) { x.v = undefined; }
const box: { v?: number } = { v: 1 };
if (box.v !== undefined) {
  mutate(box);
  box.v.toFixed();                       // ✅ compiles, 💥 runtime TypeError
}
```
Ye lab dikhati hai ki CFA **helpful heuristic** hai, proof system nahi. (4.7 me soundness holes ki poori list.)

**(f) React: discriminated props (TSX)**

```tsx
import type { ReactNode } from 'react';

type ActionProps =
  | { as: 'button'; onClick: () => void; href?: never }       // `never` property: doosre variant ki prop ko forbid karta hai
  | { as: 'a'; href: string; onClick?: never };

export function Action(props: ActionProps & { children: ReactNode }) {
  if (props.as === 'a') {
    return <a href={props.href}>{props.children}</a>;         // props.href: string
  }
  return <button onClick={props.onClick}>{props.children}</button>;   // props.onClick: () => void
}

// <Action as="a" onClick={...} />    ❌ compile error: `a` variant me onClick nahi
// <Action as="button" href="/x" />   ❌
```
Destructuring caveat: `const { as, href } = props` discriminated-union narrowing tabhi preserve karta hai jab destructure ek hi declaration me ho aur property `const`/readonly-style ho. Fir bhi `props.as` check par rely karna simpler hai. Polymorphic components ke generics pattern 5.x/6.x me.

### 6. Real Enterprise Production Scenarios

- **API DTOs me optional soup**: `{ isLoading, data?, error? }` se invalid UI states (spinner + error dono). Fix: discriminated union ya state machine (→ 6.x).
- **Reducers/Redux Toolkit actions**: `Action` union + exhaustive switch se naya action add karne par saare reducers compile-time par flag hote hain (RTK ke `createSlice` actions ko khud generate karta hai, lekin custom unions me ye pattern lagta hai).
- **Feature flags / config tables**: `as const satisfies` se flag names ka union auto-derive hota hai, typo compile-time par pakda jata hai.
- **`catch (e)` handling**: `e` ko `any` maan kar `e.message` padhne se production crash (thrown value string/object ho sakti hai). `unknown` + `toError` pattern.
- **Event/WebSocket message handling**: incoming messages discriminated union (`type` field). **Lekin** wire par aaya data type-checked nahi hota, isliye parse + validate boundary (→ 4.10).
- **Large unions explosion**: 40 events × 30 states cross-product types compile slow karte hain. Cross-product avoid karo (state machine per event family).
- **Legacy code me `any`/`!` density**: incremental tightening (→ 4.11, lint rules 4.12).

### 7. Common Implementation Mistakes

- `any` use karna jahan `unknown` + narrowing karna chahiye.
- `as` ko "type convert" samajhna, ya `!` ko har null error ka "fix" banana.
- "Bag of optionals" state model, aur boolean flags ki combinations.
- Discriminant ko widened `string` rakhna (e.g., object literal ko `kind: string` me infer hone dena).
- `default` branch me `assertNever` na lagana (new variants silently ignore).
- Type guard ki body galat likhna (jaise `isUser` me sirf `typeof x === 'object'` check).
- `Object.keys` ko `keyof T` maan lena, `for...in` par over-trust.
- Callback ke andar property narrowing par rely.
- `interface` aur `type` ko randomly mix karna (team convention ke bina).
- `{}`/`Object` types use karna (primitives bhi match karte hain).
- `filter(Boolean)` se narrowing ki ummeed (0, '' aur false ko bhi hata deta hai, aur type bhi narrow nahi hota).
- `Record<string, T>` ko user-controlled keys ke saath lookup table banana (prototype keys).

### 8. Performance Implications

- **Union size** checker ki cost badhata hai: assignability checks har member par chal sakte hain. Bahut bade ya cartesian unions TS2590 jaise errors tak ja sakte hain. Discriminated unions (literal discriminants) **fast path** hain, kyunki checker discriminant se member pehle hi chun leta hai.
- **Intersections**: kai-level intersection chains (`A & B & C & ...`) interfaces + `extends` se zyada mehenge hote hain (interfaces name se cache hote hain). Bade object types ke liye `interface extends` ya single object type prefer karo.
- **Inference cost**: complex contextual typing (callbacks ke andar generic inference) checker ka main hotspot hai. Explicit annotations kabhi-kabhi time kam karti hain (return types explicit, → 4.11).
- **CFA cost**: bahut lambe `if/else`-chains aur big `switch(true)` blocks me flow graph badi hoti hai, lekin practical code me ye shayad hi bottleneck bane.
- Runtime performance par in sab ka asar **zero** hai (erasure). Poora cost compile/editor time me hota hai.

### 9. Security Implications

- **Type narrowing ≠ validation.** Discriminated union tab tak safe hai jab tak data **trusted source** se aaya hai. Attacker `status: 'admin-approved'` jaisi unexpected value bhej sakta hai, aur `default` branch (`assertNever`) runtime par throw karega, jo DoS ka vector ban sakta hai agar error handling na ho. Wire data ko parse + validate karke hi union me daalo (→ 4.10).
- **`in` operator aur prototype pollution/inheritance**: `'isAdmin' in obj` prototype se bhi true ho sakta hai. Security decisions ke liye `Object.hasOwn`.
- **`Record<string, T>` aur `__proto__`/`constructor` keys**: lookup `obj[userKey]` wo values return kar sakta hai jo T nahi hain. `Map`, `Object.create(null)`, ya `Object.hasOwn` + allow-list use karo (→ 11.x).
- **`as`/`!`/`any`** type-safety ki "trust holes" hain, security reviews me inka density ek useful signal hai.
- **Type guards ka misuse authorization me**: `isAdmin(user): user is AdminUser` sirf tab safe hai jab body server-verified data par based ho. Client-side narrowing authorization nahi hai.
- **Assertion functions throw karte hain**: error messages me user input/PII echo mat karo (`JSON.stringify(x)` jaisa `assertNever` logs me sensitive data daal sakta hai).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Model states | Discriminated unions / class hierarchies / enums | Unions: erased, exhaustive, serializable; classes: runtime identity; enums: runtime + quirks (→ 4.8) |
| Unknown data | `unknown` + guards / schema library / `any` | Guards: manual, brittle; schema: runtime cost, single source of truth (→ 4.10) |
| Object shapes | `interface` vs `type` | Merging + `extends` caching vs unions/mapped flexibility |
| Config tables | `as const satisfies` / enums / annotated types | Precision + validation vs enum runtime object vs literal widening |
| Null handling | `T \| undefined` / `T \| null` / `Option`-style wrapper | Idiomatic JS vs explicit container, extra allocations (→ 4.6, 6.x) |
| Exhaustiveness | `assertNever` / `satisfies never` / lint rule `switch-exhaustiveness-check` | Runtime fallback vs compile-only vs tooling |
| Sound alternatives | State machines (XState) at runtime | Runtime guarantees vs verbosity |

### 11. Best Practices & When NOT to Use Them

- **Make impossible states unrepresentable**: discriminated unions with literal discriminants, har switch par `assertNever`.
- `unknown` at boundaries, narrow immediately, aur schema validation for external data.
- `satisfies` for config/lookup tables; annotation tab jab type ko jaan-boojh kar widen karna ho (public API).
- Type guards ko chhota, pure aur test-covered rakho. Assertion functions ke liye explicit annotation.
- `strict` + `noUncheckedIndexedAccess` + lint (`no-unsafe-*`, `switch-exhaustiveness-check`) (→ 4.12).
- **Kab NOT**: Discriminated unions ka over-modeling jab sirf 2 states hon aur boolean kaafi ho; `assertNever` ko runtime error banana jab graceful degradation chahiye (use logging + safe fallback); `as const` bahut bade generated objects par (huge literal types checker ko slow karte hain); `satisfies` jab tumhe widened public type hi chahiye.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I think of TypeScript's core type system as a way to make code's existing runtime checks into compile-time evidence. The key mechanism is control-flow analysis: the binder builds a flow graph, and at each use of a variable the checker walks back through the conditions to compute a narrowed type, using typeof, instanceof, in, equality, truthiness, and user-defined type guards. The pattern I rely on most is the discriminated union: a union whose members share a literal-typed property, so a switch on that property narrows each branch and, with an assertNever in the default case, turns a missing case into a compile error. It lets me model states like idle, loading, success and error so impossible combinations simply can't be constructed, instead of using a bag of optional fields. At boundaries I use unknown rather than any, and I remember that type guards and assertions are unchecked contracts, so for external data I validate with a schema first. I'm also aware of where narrowing is deliberately unsound or limited: property narrowing doesn't survive callbacks, function calls don't invalidate it, and Object.keys returns string[] for good structural reasons. For configuration and lookup tables I use as const with satisfies, which validates the shape without widening the literals, so I can derive key and path unions from a single source of truth. And I enable noUncheckedIndexedAccess, because index access returning a non-optional type is one of the most common lies in everyday code."

**Likely follow-ups**: *`unknown` vs `any` vs `never`? How does exhaustiveness checking work? What's the difference between `satisfies` and a type annotation? When does narrowing fail and why? Why does `filter(Boolean)` not narrow, and what changed in TS 5.5? `interface` vs `type`? How would you model a form with loading/error/success states?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Narrowing", "Everyday Types", "Object Types", "More on Functions" (assertion functions)
- TypeScript release notes: 4.4 (aliased conditions), 4.9 (`satisfies`, `in` narrowing), 5.3 (`switch (true)`), 5.4 (closure narrowing), 5.5 (inferred type predicates)
- typescript-eslint docs: `switch-exhaustiveness-check`, `no-unsafe-*` rules
- Dan Vanderkam, *Effective TypeScript* (items on `any`, narrowing, state modeling)
- Matt Pocock, *Total TypeScript* (community reference; not official)

---

## 4.4 Generics: Constraints, Inference, Defaults, `const` Type Parameters, `NoInfer`, and Variance Annotations

### 1. Detailed Conceptual Explanation

**Generic** = type ko parameter banana, taaki ek hi function/type kai types par kaam kare **aur relationship preserve rahe**. `any` bhi "kai types par kaam" karta hai, lekin input aur output ka link tod deta hai. `identity<T>(x: T): T` kehta hai "jo type andar gaya wahi bahar aayega". Ye link hi generics ki value hai.

**Vocabulary** (interview me precise bolna zaroori hai):
- **Type parameter**: declaration me `T` (`function f<T>`).
- **Type argument**: call/use site par concrete type (`f<string>`).
- **Constraint**: `T extends Foo`. T ko Foo ka subtype/assignable hona padega. Constraint ke bina `T` ke andar sirf wahi kar sakte ho jo har type par valid ho (`unknown` jaisa).
- **Default**: `<T = string>`.
- **Instantiation**: generic type par concrete arguments laga kar naya type banana. Checker ka bada cost yahi hai.

**Constraints ke patterns**:
- `K extends keyof T`: key ko object ke actual keys tak limit karna, return `T[K]`.
- `T extends readonly unknown[]`: "koi bhi array/tuple".
- `F extends (...args: any[]) => any`: "koi bhi function". Yahan `any` **legit** hai, kyunki function parameters contravariant hain: `(a: string) => void` ko `(...args: unknown[]) => void` me assign nahi kar sakte, lekin `any[]` me kar sakte ho.

**Inference** (sabse important part, kyunki production me type arguments rarely explicitly likhte ho):

1. Checker har **inference site** (jahan T appear hota hai) se **candidates** collect karta hai.
2. Covariant positions (parameters ki value, return) se candidates **union/best common type** banate hain. Contravariant positions (function parameter ke andar) se candidates **intersect** hote hain.
3. Agar candidates unrelated hain (`pick2('a', 1)` jahan dono args `T` hain), TS pehla candidate chunta hai aur doosre par error deta hai. Fix: `pick2<string | number>(...)`.
4. **Literal widening rule**: candidate literal (`'hi'`) ko `string` me widen kiya jata hai, **jab tak** (a) T ka constraint primitive type ho, ya (b) T return type me top-level par appear ho. Isiliye `id('hi')` → `"hi"` lekin `box('hi')` → `{ value: string }`.
5. **Contextual typing + two-pass inference**: callbacks jinke parameters annotated nahi hain ("context-sensitive") baad ki pass me process hote hain, taaki pehle doosre arguments se T mil jaye. TS 6.0 ne ek inference improvement joda: object literal ke method-syntax functions jo body me `this` use nahi karte, ab context-sensitive nahi maane jate, isliye property ke order par depend karne wale inference failures kam hote hain. Rare cases me inferred types badal sakte hain, upgrade ke baad type errors dekhna.
6. **`NoInfer<T>` (TS 5.4)**: kisi position ko inference site banne se rokta hai. Use case: ek argument "source of truth" ho aur doosra sirf validate ho.
7. **`const` type parameters (TS 5.0)**: `<const T>` call-site par argument ko `as const` jaisa infer karta hai (readonly tuples, literal types). Caller ko `as const` likhna nahi padta.

**Variance** (ye "generics ka interview ka boss level" hai):

- **Covariant** (`out`): `Producer<'a'>` ko `Producer<string>` me assign kar sakte ho. T sirf output position me aata hai.
- **Contravariant** (`in`): `Consumer<string>` ko `Consumer<'a'>` me assign kar sakte ho. T sirf input position me aata hai.
- **Invariant** (`in out`): dono directions me mana. T read aur write dono me aata hai (mutable containers).
- **Bivariant**: dono directions allowed (unsound). **Method shorthand** (`handle(x: T): void`) parameters ko bivariant treat karta hai, jabki **function-typed property** (`handle: (x: T) => void`) `strictFunctionTypes` me contravariant hai. DOM/React event handler typings isi bivariance par rely karte hain (isiliye `onClick` handlers flexible lagte hain).
- **Explicit variance annotations** (`in`, `out`, `in out`, TS 4.7): checker ko variance structurally compute karne ki jagah tum batate ho. Fayda: (1) correctness (galat annotation par error), (2) **performance**, kyunki recursive/large generic types me checker structural comparison skip kar deta hai.

**Generics kab use karo, kab nahi** (rule of thumb): type parameter ko **kam se kam do jagah** appear hona chahiye (input aur output, ya do inputs). Agar `T` sirf ek jagah hai to wo aksar disguised assertion hai. Sabse infamous example: `fetchJson<T>(url): Promise<T>`, jisme `T` sirf return me hai, yani `as T` chhupa hua hai.

**Generic classes aur `this`**: `this` types (polymorphic `this`) aur `this` parameter se method chaining aur state-gating possible hai (→ 4.6 type-state).

**React me generics**: generic components (`List<T>`), generic hooks (`useState<T>`), generic reducers. Pre-React-19 `forwardRef` generics erase kar deta tha; React 19 me `ref` normal prop hai, isliye generic components aasan hain (version apne React setup me verify karo, → 5.x).

### 2. Why the Concept Exists

- **Code reuse bina type loss ke**: pre-generics statically typed languages me `Object`/`any` use karna padta tha, aur cast. Generics reuse aur safety dono dete hain.
- **JS ke higher-order patterns** (map/filter/reduce, Promise, callbacks, event emitters) type-safe express karne ke liye.
- **Library authoring**: React Query, Redux Toolkit, GraphQL clients jaise APIs ka poora value generics par khada hai.
- **Variance annotations** isliye aaye kyunki large generic libraries (jaise Zod/Effect-style recursive types) me structural variance computation expensive aur kabhi-kabhi galat tha.

### 3. Internal Working & Execution Flow

1. **Call site par**: checker function ka signature generic se "instantiate" karta hai.
2. **Inference pass 1**: non-context-sensitive arguments se candidates.
3. **Inference pass 2**: context-sensitive callbacks (unannotated params) ab pehli pass ke T se contextual type pate hain, aur unke return types se aur candidates aa sakte hain.
4. **Candidate resolution**: covariant candidates ka union ya "best common supertype", contravariant ka intersection, phir constraint ke against check. Fail hone par constraint par fallback aur error.
5. **Widening** (literal → base type) apply hota hai upar wale rule ke hisaab se.
6. **Assignability me generics**: do instantiations (`Box<A>` vs `Box<B>`) compare karne ke liye checker **variance of each type parameter** nikalta hai (marker types ke through probing), aur A/B ka relation us variance ke hisaab se check karta hai. Annotation ho to probing skip.
7. **Deferred types**: jab T abhi generic hai (function body ke andar), `T[K]`, `Partial<T>` jaise types **resolve nahi hote**, deferred rehte hain. Isiliye generic function ke andar bahut cheezein assign karne se TS rok deta hai ("T could be instantiated with a different subtype").

### 4. ASCII Diagrams

```
 Inference: candidates → result
 function pick<T>(a: T, b: T): T
 pick('a','b')   candidates: 'a','b'      → T = string      (widened literal union → string)
 pick('a', 1)    candidates: 'a', 1       → ❌ unrelated; T = 'a'(first), 1 fails
 pick<string|number>('a', 1)              → ✅ explicit
```
```
 Literal widening rule
   id<T>(x:T):T          id('hi')       → "hi"            (T top-level in return)
   box<T>(x:T):{value:T}  box('hi')      → {value:string}  (widened)
   boxS<T extends string> boxS('hi')     → {value:"hi"}    (primitive constraint)
```
```
 Variance map
   out T (covariant)       Producer<'a'>  ──►  Producer<string>
   in  T (contravariant)   Consumer<string> ──► Consumer<'a'>
   in out T (invariant)    Box<'a'>  ✗  Box<string>   (mutable: get + set)
   method shorthand        handle(x: T)  → bivariant (unsound but flexible)
```
```
 Generic body = deferred world
   function f<T>(x: T) {
     x.foo            ❌ T could be anything
     return x as any  (escape)
   }
   function f<T extends {foo: string}>(x: T) { x.foo ✅ }
```

### 5. Production-Grade Code Examples

**(a) Inference lab**

```ts
declare function id<T>(x: T): T;
declare function box<T>(x: T): { value: T };
declare function boxS<T extends string>(x: T): { value: T };
declare function pick2<T>(a: T, b: T): T;

const a1 = id('hi');            // "hi"                 (T top-level in return → literal preserved)
const a2 = box('hi');           // { value: string }    (widened)
const a3 = boxS('hi');          // { value: "hi" }      (primitive constraint)
const a4 = box(['a', 1]);       // { value: (string | number)[] }

// @ts-expect-error  candidates 'a' aur 1 unrelated: TS pehla candidate chunta hai
const p1 = pick2('a', 1);
const p2 = pick2<string | number>('a', 1);   // ✅ explicit union

function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {   // T aur K ek doosre se linked
  return obj[key];
}
const age = getProp({ name: 'A', age: 3 }, 'age');               // number
// @ts-expect-error  'nme' keyof T me nahi hai
getProp({ name: 'A' }, 'nme');
```

**(b) `NoInfer` aur `const` type parameters**

```ts
// NoInfer: `initial` states ko widen na kar sake
function createMachine<S extends string>(states: readonly S[], initial: NoInfer<S>) {
  return { states, state: initial };
}
createMachine(['idle', 'busy'], 'idle');            // ✅ S = 'idle' | 'busy'
// @ts-expect-error  NoInfer ke bina S = 'idle'|'busy'|'oops' ban jata aur error nahi aata
createMachine(['idle', 'busy'], 'oops');

// const type parameter: caller ko `as const` nahi likhna padta
function defineRoutes<const T extends readonly { path: string }[]>(routes: T): T {
  return routes;
}
const r = defineRoutes([{ path: '/a' }, { path: '/b' }]);
// r: readonly [{ readonly path: "/a" }, { readonly path: "/b" }]
type Paths = (typeof r)[number]['path'];            // "/a" | "/b"
```
Note: `const` type parameter ke saath constraint **readonly** array rakho. Mutable array constraint par `const` inference kaam nahi karta, kyunki readonly tuple mutable array me assign nahi hota.

**(c) Variance: annotations aur method bivariance**

```ts
interface Producer<out T> { get(): T }
interface Consumer<in T> { accept(x: T): void }
interface Box<in out T> { get(): T; set(x: T): void }

declare const pa: Producer<'a'>;
const pb: Producer<string> = pa;                    // ✅ covariant

declare const cs: Consumer<string>;
const ca: Consumer<'a'> = cs;                       // ✅ contravariant

declare const ba: Box<'a'>;
// @ts-expect-error  invariant: read+write dono, isliye narrow→wide allowed nahi
const bs: Box<string> = ba;

// Method shorthand vs function property
interface MethodStyle<T> { handle(x: T): void }
interface PropStyle<T> { handle: (x: T) => void }

declare const m: MethodStyle<'a'>;
const m2: MethodStyle<string> = m;                  // ✅ compiles: bivariant (unsound)

declare const p: PropStyle<'a'>;
// @ts-expect-error  strictFunctionTypes: function-typed property contravariant hai
const p2: PropStyle<string> = p;
```
Library API design: callbacks ko **property syntax** me likho agar strictness chahiye, method syntax tab jab bivariance intentional ho.

**(d) Typed event emitter: contained assertion, typed public API**

```ts
type Events = {
  login: { userId: string };
  logout: undefined;
  error: Error;
};

export class Emitter<E extends object> {
  // (payload: never) => void: kisi bhi handler ko store karne ka safe "top function" type
  #handlers = new Map<keyof E, Set<(payload: never) => void>>();

  on<K extends keyof E>(event: K, handler: (payload: E[K]) => void): () => void {
    const set = this.#handlers.get(event) ?? new Set<(payload: never) => void>();
    set.add(handler);                                  // (E[K]) => void ko (never) => void me daal sakte hain
    this.#handlers.set(event, set);
    return () => { set.delete(handler); };             // unsubscribe: cleanup contract (→ 1.9)
  }

  emit<K extends keyof E>(event: K, payload: E[K]): void {
    for (const h of this.#handlers.get(event) ?? []) {
      (h as (p: E[K]) => void)(payload);               // assertion andar contained: bahar API fully typed
    }
  }
}

const bus = new Emitter<Events>();
const off = bus.on('login', (e) => console.log(e.userId));   // e: { userId: string }
bus.emit('login', { userId: 'u1' });
// @ts-expect-error  payload galat type
bus.emit('login', { id: 1 });
off();
```
Pattern: **andar controlled assertion, bahar clean typed API**. Constraint `E extends object` isliye hai, `Record<string, unknown>` nahi, kyunki `interface Events {...}` (type alias nahi) `Record<string, unknown>` ko satisfy nahi karta (interfaces ko implicit index signature nahi milta, → 4.7). `emit('logout', undefined)` thoda awkward hai. Conditional types se ise `emit('logout')` banana 4.5 me.

**(e) Typed API client (route map se)**

```ts
interface User { id: string; name: string }

type Endpoints = {
  'GET /users':     { query?: { page?: number }; response: User[] };
  'GET /users/:id': { params: { id: string };    response: User };
  'POST /users':    { body: { name: string };    response: User };
};

type Req<K extends keyof Endpoints> = Omit<Endpoints[K], 'response'>;

export async function api<K extends keyof Endpoints>(
  endpoint: K,
  req: Req<K>,
): Promise<Endpoints[K]['response']> {
  const [method, template] = (endpoint as string).split(' ') as [string, string];
  // Implementation signature loose, public signature strict.
  const r = req as { params?: Record<string, string>; query?: Record<string, unknown>; body?: unknown };

  const path = template.replace(/:(\w+)/g, (_m, key: string) => {
    const v = r.params?.[key];
    if (v === undefined) throw new Error(`Missing path param: ${key}`);
    return encodeURIComponent(v);                      // path injection se bachao
  });
  const qs = new URLSearchParams(
    Object.entries(r.query ?? {}).map(([k, v]): [string, string] => [k, String(v)]),
  ).toString();

  const res = await fetch(`/api${path}${qs ? `?${qs}` : ''}`, {
    method,
    headers: r.body ? { 'content-type': 'application/json' } : undefined,
    body: r.body ? JSON.stringify(r.body) : undefined,
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as Endpoints[K]['response'];  // ⚠️ boundary assertion: runtime validation (→ 4.10)
}

const u = await api('GET /users/:id', { params: { id: 'u1' } });   // u: User
// @ts-expect-error  params missing
await api('GET /users/:id', {});
```
Yahan K do jagah use ho raha hai (parameter + return), isliye legit generic hai. Last line me `as` ek honest boundary lie hai: response runtime validate nahi hua. Isko schema se replace karna 4.10 ka topic hai.

**(f) React generic component aur generic hook**

```tsx
import type { ReactNode } from 'react';

interface ListProps<T> {
  items: readonly T[];
  getKey: (item: T) => string;
  renderItem: (item: T) => ReactNode;
}

export function List<T>({ items, getKey, renderItem }: ListProps<T>) {
  return <ul>{items.map((i) => <li key={getKey(i)}>{renderItem(i)}</li>)}</ul>;
}

// <List items={users} getKey={(u) => u.id} renderItem={(u) => u.name} />   // T = User, `items` se infer
// TSX me generic arrow: `<T,>(x: T) => x` ya `<T extends unknown>(x: T) => x` (warna JSX tag samajh leta hai)
```

**(g) Higher-order function: `any` ka legit use**

```ts
// eslint-disable-next-line @typescript-eslint/no-explicit-any -- (...args: unknown[]) typed functions ko reject karta
export function debounce<F extends (...args: any[]) => void>(fn: F, ms: number) {
  let t: ReturnType<typeof setTimeout> | undefined;
  const wrapped = (...args: Parameters<F>): void => {
    clearTimeout(t);
    t = setTimeout(() => fn(...args), ms);
  };
  wrapped.cancel = () => clearTimeout(t);
  return wrapped;
}
const search = debounce((q: string, limit: number) => {/* ... */}, 300);
search('abc', 10);                          // params preserved: (q: string, limit: number)
```

### 6. Real Enterprise Production Scenarios

- **Design-system components**: `DataGrid<TRow>`, `Select<TValue>`, `Autocomplete<TOption>`. Column definitions row type se linked, `accessor: keyof TRow`.
- **Redux Toolkit / React Query**: `createAsyncThunk<Returned, Arg, { state: RootState }>` aur `useQuery<TQueryFnData, TError, TData>`. Teen type params ka order aur defaults samajhna interview + debugging dono me kaam aata hai.
- **NestJS generic base classes**: `BaseRepository<T extends { id: string }>`, generic CRUD services. Dhyan: decorators + generics ke saath DI tokens runtime par generic info nahi rakhte (erasure, → 4.1).
- **Typed API clients / GraphQL codegen**: generated types ko generic `request<TData, TVars>` me use karna.
- **Form libraries**: `Path<T>`-style typed field names (template-literal types, → 4.5).
- **"Type instantiation is excessively deep"** errors jab teams heavy generic libraries ko recursive types ke saath chain karti hain.
- **Over-generic internal utilities**: `<T, U, V, W>` wale helpers jo kisi se maintain nahi hote.

### 7. Common Implementation Mistakes

- Return-only `T` (`parse<T>(s): T`): disguised assertion.
- Explicit type arguments likhna jahan inference kaam kar sakta hai (`useState<User | null>(null)` me theek hai, lekin har jagah noise).
- Unnecessary type parameters; "generic for generic's sake".
- Constraint bhoolna aur phir `T` ke andar `as any` lagana.
- `(...args: unknown[]) => unknown` ko "any function" constraint maan lena (parameters contravariant hain, fail hoga).
- Method shorthand vs property function ka variance farak na samajhna (callbacks ka unsoundness).
- `interface` ko `Record<string, unknown>` constraint me daalna (→ 4.7).
- Literal widening ko ignore karna (`box('hi')` → `string`) aur `<const T>` / constraint ka use na karna.
- Generic function ke andar `T` ke saath `{}`/`[]` assign karne ki koshish.
- Variance annotation galat dena (checker pakdega, lekin "unsound annotation" `as` se bypass ho sakta hai).
- Zyada type parameters (5+), jinka order caller ko yaad nahi rehta.

### 8. Performance Implications

- **Instantiation cost**: har `Foo<Bar>` ek nayi instantiation hai (cached, lekin cache miss costly). Deep generic chains (generic types ke andar generics) checker hotspot hote hain (→ 4.11, 4.12).
- **Explicit return types** generic-heavy functions par checker ko inference ke kaam se bachate hain.
- **Variance annotations** recursive/large generic types me structural comparison skip karwa kar time kam kar sakte hain, lekin ye optimization hai, har type par lagana nahi.
- **Inference with many overloads/candidates** slow ho sakta hai. Overloads ki sankhya control me rakho.
- **Library `.d.ts` size**: massive generic surface (jaise Zod/ORM types) poore program ka check time badha sakti hai. `skipLibCheck` sirf `.d.ts` ke *internal* consistency check ko skip karta hai, tumhare code ke inferences ko nahi.
- Runtime par zero cost (erasure).

### 9. Security Implications

- **`fetchJson<T>()`-style generics type-safety ka bhram** hain. Attacker-controlled response ab "validated `T`" ki tarah circulate hota hai. Fix: schema validation (4.10).
- **`K extends keyof T`** compile-time allow-list hai, runtime allow-list nahi. Runtime key user se aaye to `Object.hasOwn`/explicit allow-list zaroori (prototype pollution jaise issues, → 11.x).
- **Generic sanitizers/serializers**: `sanitize<T>(x: T): T` jo actually kuch nahi karta (sirf type passthrough) false confidence deta hai.
- **Type-level DoS**: deeply recursive generics (ya untrusted generated `.d.ts`) CI/editor hang kara sakte hain. Generated types ko review karo, `types`/`skipLibCheck` aur build timeouts rakho.
- **Event emitter/handler registries** me listeners leak (memory + stale closures) availability issue banta hai. Unsubscribe contract (→ 1.9, 2.10).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Multiple signatures | **Overloads** vs generics + conditional types | Overloads: readable errors, repetitive; generics: compact, harder errors |
| Relationship input→output | Generics | Best when T appears ≥ 2 times |
| Unknown shape | `unknown` + guards / schema | Safe, verbose |
| Heterogeneous collections | Union types / tuples vs generic `T` | Unions explicit, generics uniform |
| Strictness of callbacks | Property function vs method syntax | Contravariant (strict) vs bivariant (flexible) |
| Codegen vs hand-written generics | OpenAPI/GraphQL codegen | Less cleverness, build step |
| Runtime generics | Classes with factories / schemas | TS generics erased, no runtime info |

### 11. Best Practices & When NOT to Use Them

- **Infer, don't specify**: type arguments sirf jab inference fail ho ya intent clarify karna ho.
- **Each type parameter ≥ 2 uses**. Warna overload ya concrete type sochke dekho (lint: `no-unnecessary-type-parameters`).
- Constraints tight rakho; default type parameters sirf jab genuinely common case ho.
- `<const T>` aur `NoInfer` library APIs me, app code me bahut kam.
- Public generic APIs ke liye **type-level tests** (→ 4.12).
- **Kab NOT**: generics jahan concrete union enough ho; 4–5+ type parameters wale utilities; variance annotations bina benchmark ke; generics se "runtime" behavior (registry/DI) simulate karne ki koshish.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Generics let me express a relationship between types, like 'whatever goes in comes out', without losing information the way any does. The checker infers type arguments from call sites by collecting candidates from each place the parameter appears, taking a union for covariant positions and an intersection for contravariant ones, widening literals unless the parameter has a primitive constraint or appears at the top level of the return type, and handling unannotated callbacks in a second pass so they get contextual types from the first. Because I rarely write type arguments by hand, I design APIs around inference: I use constraints like K extends keyof T, const type parameters to get literal tuples without as const, and NoInfer to stop a secondary argument from widening a type that should be fixed by another one. The part I treat most carefully is variance. A type is covariant if it only produces T, contravariant if it only consumes it, and invariant if it does both, and TypeScript deliberately makes method-shorthand parameters bivariant, which is unsound but keeps things like DOM handlers ergonomic, while function-typed properties are contravariant under strictFunctionTypes. In library code I sometimes add explicit in and out annotations, which both document intent and let the checker skip structural comparison on large recursive types. My review rule is that a type parameter should appear at least twice, because a parameter used only in the return type, like fetchJson of T, is just an assertion in disguise. Inside implementations I accept a small, well-commented assertion so the public signature stays precisely typed, and at network boundaries I back generic return types with runtime validation."

**Likely follow-ups**: *How does TypeScript infer T from multiple arguments? Why does `box('hi')` widen but `id('hi')` doesn't? What is `NoInfer` for? What is the difference between method and property function types in variance? Covariant vs contravariant with examples? When would you use explicit `in`/`out`? Why is `fetchJson<T>` dangerous?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Generics", "Creating Types from Types"; release notes for 4.7 (variance annotations), 5.0 (`const` type parameters), 5.4 (`NoInfer`)
- TS 6.0 release notes (inference change for `this`-less methods)
- TypeScript FAQ / wiki: "Type Inference", "Variance" in the Compiler Notes
- typescript-eslint: `no-unnecessary-type-parameters`
- Dan Vanderkam, *Effective TypeScript* (generics and inference items)

---

## 4.5 Conditional, Mapped & Template-Literal Types: `infer`, Distribution, Recursion

### 1. Detailed Conceptual Explanation

4.4 me types ko parameterize kiya. Ab **types ko compute** karna: type-level programming. Ye teen tools ke combination se hota hai: **conditional types** (if/else), **mapped types** (loop over keys), **template-literal types** (string manipulation). Types ka yahi "language within the language" hai.

**Conditional types**: `T extends U ? X : Y`.
- Jab `T` concrete ho to turant resolve hota hai. Jab `T` generic ho to **deferred** rehta hai (function body ke andar resolve nahi hota).
- **Distribution**: agar checked type ek **naked type parameter** hai (`T extends U ? ...` jahan `T` seedha likha ho), to union par **har member alag** evaluate hota hai aur result union bante hain. `ToArray<string | number>` → `string[] | number[]`.
- Distribution rokne ke liye: `[T] extends [U] ? ...` (tuple wrap).
- `never` ek empty union hai, isliye distributive conditional me `never` ka result `never` aata hai. `IsNever<T>` ko `[T] extends [never]` se likhte hain.
- `any` conditional me **dono branches ka union** deta hai (special case). `IsAny<T> = 0 extends 1 & T ? true : false` standard trick hai.
- `boolean` actually `true | false` hai, isliye distribute hota hai.

**`infer`**: conditional type ke `extends` clause me ek naya type variable declare karna, jo pattern match se bhara jata hai. `T extends Promise<infer U> ? U : never`. TS 4.7: `infer U extends string` (constraint ke saath). Built-ins (`ReturnType`, `Parameters`, `Awaited`, `InstanceType`) isi se bane hain.

**Recursive conditional types**: conditional type apne aap ko call kar sakta hai (tuples/strings/objects ko traverse karne ke liye). Limits:
- **Instantiation depth limit** (~100) par `TS2589: Type instantiation is excessively deep and possibly infinite` error.
- **Tail-recursion optimization (TS 4.5)**: agar recursive call conditional ki branch me *tail position* par hai (accumulator pattern), checker loop me convert karta hai aur limit lagbhag 1000 iterations tak badh jati hai. Exact limits version ke saath badal sakte hain, verify karo.

**Mapped types**: `{ [K in keyof T]: ... }`.
- **Modifiers**: `readonly`, `?` add/remove: `+readonly`/`-readonly`, `+?`/`-?`. `Required<T>` = `{ [K in keyof T]-?: T[K] }`.
- **Homomorphic** mapped types (`in keyof T` jahan T type parameter ho) original ke modifiers preserve karte hain, aur jab T array/tuple ho to array/tuple hi return karte hain.
- **Key remapping (`as`, TS 4.1)**: `{ [K in keyof T as NewKey<K>]: ... }`. `as never` se key filter ho jati hai.
- `Pick<T, K>` homomorphic hai. `Omit<T, K>` = `Pick<T, Exclude<keyof T, K>>` jo **homomorphic nahi hai aur unions par distribute nahi karta** (common gotcha, code (f)).

**Template-literal types (TS 4.1)**: string literal types ko compose/decompose karte hain.
- Compose: `` `btn-${Tone}-${Size}` `` unions ka **cartesian product** banata hai.
- Intrinsic helpers: `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`.
- Decompose: `T extends `${infer Head}/${infer Rest}` ? ... `. Isse route params parse, event names (`on${Capitalize<K>}`), typed CSS/ARIA values, typed i18n keys jaise cheezein banti hain.

**Practical boundary**: type-level programming ka payoff library/public API boundaries par (typed routes, form paths, query builders, i18n keys) hai. Business logic ke andar ye over-engineering ban jata hai (error messages unreadable, compile cost, onboarding cost).

### 2. Why the Concept Exists

- **JS APIs "stringly typed" aur dynamic hain**: `on('click')`, `obj[key]`, `router.push('/users/1')`, `i18n.t('a.b.c')`. Type-level string/key manipulation inhe safe banata hai bina runtime change ke.
- **Boilerplate elimination**: ek source of truth (`Person`) se `PersonGetters`, `PersonPartial`, `PersonFormValues` derive karna.
- **Library ergonomics**: React Query, tRPC, Zod, Prisma sab inhi tools par bane hain: runtime schema se types derive (infer), ya types se APIs derive.
- Ye Turing-complete type system banane ka plan nahi tha. Jab features compose hue to ye emergent ho gaya, aur team ne tail-recursion jaisi optimizations baad me daali.

### 3. Internal Working & Execution Flow

- **Conditional types**: checker `T` ko instantiate karta hai. Concrete ho to `isTypeAssignableTo(check, extends)` se branch chunta hai. Generic ho to `ConditionalType` deferred node rehta hai jo baad me re-instantiate hoga jab T known ho.
- **Distribution** type instantiation ke time par hota hai: union ke har constituent par conditional apply karke results union kar diye jate hain.
- **`infer`**: pattern matching ek **inference** problem hai: checker `extends` pattern se inference candidates nikalta hai (4.4 jaisa), phir `infer` variables ko bind karta hai.
- **Mapped types**: `keyof T` (ya union) ke har key ke liye property synthesize hoti hai. Homomorphic mapped type array/tuple par special handling karta hai.
- **Template-literal inference**: string literal ko pattern se match karta hai; `${infer A}${infer B}` jaise adjacent infers me pehla infer sirf **ek character** leta hai, aur `${infer A}.${infer B}` me pehla delimiter tak non-greedy match hota hai.
- **Instantiation caching**: same type arguments ke saath dobara instantiate karne par result cache se aata hai (isliye named type aliases/interfaces anonymous deep types se behtar).
- **Limits**: depth counter (TS2589) aur union-size limit (TS2590: "Expression produces a union type that is too complex"). Cartesian product (`A × B × C` template literal unions) isko tod sakta hai.

### 4. ASCII Diagrams

```
 Distribution
  ToArray<T> = T extends unknown ? T[] : never
  ToArray<string | number>
        ├─ string  → string[]
        └─ number  → number[]
  result: string[] | number[]

  [T] extends [unknown] ? T[] : never   (wrapped: no distribution)
  result: (string | number)[]
```
```
 infer = pattern match
  type Unpromise<T> = T extends PromiseLike<infer U> ? Unpromise<U> : T
  Unpromise<Promise<Promise<number>>>
   → T = Promise<Promise<number>> ─ infer U = Promise<number> ─ recurse
   → T = Promise<number>          ─ infer U = number          ─ recurse
   → T = number (no match)        → number
```
```
 Mapped type + key remapping
  type Person = { name: string; age: number }
  Getters<Person> = { [K in keyof Person as `get${Capitalize<K>}`]: () => Person[K] }
                  = { getName: () => string; getAge: () => number }
```
```
 Template-literal parsing
  '/users/:id/posts/:postId'
   ─ match `${string}:${infer P}/${infer R}` ─► P='id', R='posts/:postId'
   ─ recurse on '/posts/:postId'
   ─ match `${string}:${infer P}` ─► P='postId'
  params = 'id' | 'postId'  ─►  { id: string; postId: string }
```

### 5. Production-Grade Code Examples

**(a) Conditional types: distribution, `never`, `any`**

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type A1 = ToArray<string | number>;          // string[] | number[]       (distributes)

type ToArrayND<T> = [T] extends [unknown] ? T[] : never;
type A2 = ToArrayND<string | number>;        // (string | number)[]       (no distribution)

type A3 = ToArray<never>;                    // never                      (empty union)

type IsNever<T> = [T] extends [never] ? true : false;
type N = IsNever<never>;                     // true  (naked T se `never` hi aata)

type IsAny<T> = 0 extends 1 & T ? true : false;
type Y1 = IsAny<any>;                        // true
type Y2 = IsAny<unknown>;                    // false

// Lightweight type-test helpers (poora treatment 4.12 me)
type Equal<A, B> =
  (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
type Expect<T extends true> = T;

type _t1 = Expect<Equal<ToArray<string | number>, string[] | number[]>>;
type _t2 = Expect<Equal<IsAny<any>, true>>;
```
`Expect<Equal<...>>` ek compile-time assertion hai: agar `Equal` `false` de to `Expect<false>` constraint violate karta hai aur error aata hai. Ye runtime pe kuch nahi karta, sirf `tsc` ke time par.

**(b) `infer` patterns**

```ts
type Head<T extends readonly unknown[]> = T extends readonly [infer H, ...unknown[]] ? H : never;
type Last<T extends readonly unknown[]> = T extends readonly [...unknown[], infer L] ? L : never;

type Unpromise<T> = T extends PromiseLike<infer U> ? Unpromise<U> : T;   // tail-recursive

type ElementOf<T> = T extends readonly (infer E)[] ? E : never;

// infer + constraint (TS ≥ 4.7): sirf string pe match
type FirstString<T> = T extends [infer S extends string, ...unknown[]] ? S : never;

type _h = Expect<Equal<Head<[1, 2, 3]>, 1>>;
type _l = Expect<Equal<Last<[1, 2, 3]>, 3>>;
type _u = Expect<Equal<Unpromise<Promise<Promise<number>>>, number>>;
type _e = Expect<Equal<ElementOf<string[]>, string>>;
```

**(c) Mapped types: getters, DeepReadonly, KeysOfType**

```ts
type Person = { name: string; age: number };

type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
type PG = Getters<Person>;                   // { getName: () => string; getAge: () => number }

// Key filtering with `as never`
type OmitByValue<T, V> = { [K in keyof T as T[K] extends V ? never : K]: T[K] };
type NoStrings = OmitByValue<Person, string>;   // { age: number }

type KeysOfType<T, V> = { [K in keyof T]: T[K] extends V ? K : never }[keyof T];
type StringKeys = KeysOfType<{ a: string; b: number; c: string }, string>;   // 'a' | 'c'

// Functions ko chhod do, baaki ko deeply readonly (homomorphic mapped arrays/tuples preserve karta hai)
type DeepReadonly<T> =
  T extends (...args: never[]) => unknown ? T
  : T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

type Cfg = DeepReadonly<{ db: { host: string; ports: number[] } }>;
// { readonly db: { readonly host: string; readonly ports: readonly number[] } }
```
Caveat: `Date`, `Map`, `Set`, class instances `object` hain, to mapped type unke methods ko bhi map karega. Aise built-ins ko `DeepReadonly` ke saath special-case karna padta hai.

**(d) Template-literal types: route params, typed builder**

```ts
type ExtractParams<P extends string> =
  P extends `${string}:${infer Param}/${infer Rest}` ? Param | ExtractParams<`/${Rest}`>
  : P extends `${string}:${infer Param}` ? Param
  : never;

type RouteParams<P extends string> = { [K in ExtractParams<P>]: string };

type R1 = RouteParams<'/users/:id/posts/:postId'>;   // { id: string; postId: string }
type R2 = RouteParams<'/health'>;                    // {}

export function buildPath<P extends string>(pattern: P, params: RouteParams<P>): string {
  const map = new Map<string, string>(Object.entries(params));          // entries: [string, any][]
  return pattern.replace(/:(\w+)/g, (_m, key: string) => {
    const v = map.get(key);
    if (v === undefined) throw new Error(`Missing param ${key}`);
    return encodeURIComponent(v);                                       // runtime encoding: types path safety nahi dete
  });
}

buildPath('/users/:id/posts/:postId', { id: '1', postId: '9' });         // ✅
// @ts-expect-error  postId missing
buildPath('/users/:id/posts/:postId', { id: '1' });
```

**(e) Cartesian product aur event-name mapping**

```ts
type Tone = 'primary' | 'danger';
type Size = 'sm' | 'md' | 'lg';
type ButtonClass = `btn-${Tone}-${Size}`;          // 6 members: 2 × 3

type Handlers<E extends string> = { [K in E as `on${Capitalize<K>}`]: (payload: unknown) => void };
type H = Handlers<'click' | 'focus'>;              // { onClick: ...; onFocus: ... }

// ⚠️ Blow-up: 3 unions × 50 members = 125,000 string literal types → TS2590 / checker slowdown
```

**(f) Distributive `Omit` fix (real bug)**

```ts
type Shape = { kind: 'circle'; r: number } | { kind: 'square'; side: number };

type Bad = Omit<Shape, 'kind'>;
// {}  ← keyof (A | B) sirf COMMON keys deta hai ('kind'), Exclude karne par kuch bachta nahi

type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never;
type Good = DistributiveOmit<Shape, 'kind'>;       // { r: number } | { side: number }

type _g = Expect<Equal<Good, { r: number } | { side: number }>>;
```

**(g) Recursion limit lab**

```ts
// Tail-recursive (accumulator) → ~1000 iterations tak
type BuildTuple<N extends number, T = unknown, Acc extends T[] = []> =
  Acc['length'] extends N ? Acc : BuildTuple<N, T, [...Acc, T]>;

type Len5 = BuildTuple<5>['length'];               // 5
// type Huge = BuildTuple<2000>;                   // ❌ TS2589: excessively deep (limit version-dependent)
```
Type-level arithmetic jaisi cheezein (Add/Sub via tuples) fun hain lekin production code me avoid karo. Interview me bas **limits aur tail-recursion** ka concept aana chahiye.

### 6. Real Enterprise Production Scenarios

- **Typed router (React Router/Next/TanStack)**: `href('/users/:id', { id })`. Route string se params type derive (template-literal infer). Large route tables par compile cost.
- **Form libraries**: `Path<T>` (`'user.address.street'`) nested key unions (recursive mapped + template literal). Deep/recursive types par `TS2589` ka classic source.
- **i18n keys**: JSON translation file se key union derive; typo compile-time par pakda jata hai. Bade JSON par heavy.
- **Prisma/tRPC/Zod style inference**: schema se `z.infer<typeof schema>`. Isi me ek hi source of truth (→ 4.10).
- **Design-token types**: `color-${Palette}-${Shade}` jaise cartesian product.
- **Redux Toolkit / action types**: `` `${Slice}/${Action}` ``.
- **Library upgrades jo types tod dete hain**: conditional types ki semantics (distribution, `any`) me chhota change downstream type errors laata hai.
- **Editor lag**: ek heavy recursive type poore monorepo ka language service slow kar sakta hai (→ 4.11, 4.12).

### 7. Common Implementation Mistakes

- Distribution ko ignore karna (`never` input par result `never`, boolean par split).
- `T extends U` me `T` ko naked na rakhne par distribution ka gayab hona aur sochna bug hai.
- `Omit`/`Pick` ko unions par use karna (discriminated union ka shape tod deta hai).
- Recursive type ko tail-recursive banaye bina deep input par chalana (TS2589).
- Template-literal cartesian products ko unbounded chhodna.
- `infer` ko galat position par rakhna (contravariant positions me intersection milta hai).
- Type-level logic ko business logic me ghusa dena (unreadable error messages).
- Deep utilities ko `Date`/`Map`/class instances par lagana.
- Type-level tests na likhna (silent regression jab semantics badle).
- Type-level code ko runtime validation samajhna (`RouteParams<P>` runtime par kuch nahi karta).

### 8. Performance Implications

- Conditional/mapped types **instantiation-heavy** hain. Har usage par evaluate hote hain (cache ke saath). Recursive types (deep object paths, big unions) checker time aur memory ke sabse bade hotspots hain.
- **Union size** hi lagbhag sab kuch decide karta hai: cartesian product aur `keyof` of huge interfaces.
- Named type aliases/interfaces cache-friendly hain; anonymous inline deep conditional types har jagah dobara compute hote hain.
- **Fix patterns**: depth limit (counter tuple), tail-recursive accumulators, union ko chhote slices me todna, library boundary par explicit annotation, `skipLibCheck` (sirf lib `.d.ts` ki self-check).
- TS 7 ke parallel checker me bhi worst-case recursive type ka per-type cost kam nahi hota, speedup parallelism se aata hai, algorithmic blow-up se nahi (measure karo, → 4.12).
- Runtime par zero cost.

### 9. Security Implications

- **Type-level "validation" runtime me nahi hoti.** `RouteParams<'/users/:id'>` ka `id: string` ka matlab ye nahi ki value safe hai. `encodeURIComponent`, allow-lists, server validation zaroori.
- **Template-literal types ko allow-list samajhna**: `type Path = `/api/${string}`` compile-time guard hai, attacker ka string runtime par `/api/../admin` ho sakta hai.
- **Type-level DoS**: untrusted/generated types (jaise user-supplied JSON schema se `json-schema-to-ts` types) checker ko hang kara sakte hain. CI par timeouts, schemas ka review.
- **Compile-time-only guarantees** ko security control mat banao. Types erase ho jate hain (→ 4.1).
- Dependency `.d.ts` me recursive types supply-chain ka DoS vector ho sakte hain (lockfile, review, `types` explicit).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Typed routes/keys | Template-literal types / codegen / const-object maps | Types: zero build step, compile cost; codegen: simple types, extra step |
| Derive from schema | `z.infer`/Valibot/Effect Schema (runtime + type) | One source of truth, runtime cost |
| Deep transformations | Recursive mapped types / hand-written types / codegen | DRY vs readable errors |
| Branching on type | Conditional types / overloads / discriminated unions | Conditionals compact; overloads clearer errors |
| Key filtering | Mapped `as` remapping / `Pick`+`Exclude` | `as` is clearer |
| Type tests | `Expect<Equal<>>` / `tsd` / `expect-type` / `vitest` typecheck | Lightweight vs tooling (→ 4.12) |

### 11. Best Practices & When NOT to Use Them

- **Type-level budget rule**: complex types sirf **library/public API boundaries** par; app code me simple types.
- Har non-trivial utility ke saath `Expect<Equal<>>` tests.
- Recursion me accumulator (tail position), depth cap, aur bounded unions.
- Distribution intentionally use karo, aur `[T] extends [U]` se roko jab chahiye.
- Error messages ko readable rakho: `Prettify<T>` (→ 4.6), named aliases.
- **Kab NOT**: type-level arithmetic/parsers production me; deep recursive types large domain models par; cartesian product unions bina size check; jahan runtime schema ya codegen simpler ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Conditional, mapped and template-literal types let me compute types from other types, and I use them mainly at library and API boundaries rather than in business logic. A conditional type is an if-else over assignability, deferred while the input is still generic, and it distributes over unions when the checked type is a naked type parameter, which is why mapping over never gives never and why I wrap in a tuple when I want to prevent that. Infer works as pattern matching, so I can extract promise results, tuple heads, or segments of a template-literal string. Mapped types iterate keys, preserve modifiers when they're homomorphic, and with key remapping I can rename or filter properties, which is how I derive getters or strip function-valued fields from one source type. One production gotcha is that Omit isn't distributive, so on a discriminated union it collapses to the common keys; I use a distributive version instead. Recursive types hit instantiation limits, so I write them tail-recursively with an accumulator and cap depth, and I watch for cartesian blow-ups from template-literal unions, which show up as TS2589 or TS2590 errors and editor lag. I cover utilities with compile-time equality tests so a TypeScript upgrade can't silently change semantics. And I keep in mind that none of this exists at runtime: a route-params type doesn't encode or validate anything, so those checks still belong in code or a schema."

**Likely follow-ups**: *What is a distributive conditional type and how do you prevent distribution? How does `infer` work? Why does `Omit` break unions? What is tail-recursion elimination in conditional types? How would you type a router's `href` function? When is type-level programming a bad idea?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Conditional Types", "Mapped Types", "Template Literal Types", "Creating Types from Types"
- Release notes: 4.1 (template literals, key remapping), 4.5 (tail-recursive conditional types), 4.7 (`infer extends`)
- `type-challenges` repository (practice, not production)
- `type-fest` library source (curated utility types: great reference reading)
- `expect-type` / `tsd` docs (type testing)

---

## 4.6 Utility Types, Branded/Opaque Types, and Type-Level Design Patterns

### 1. Detailed Conceptual Explanation

4.5 ke tools se **standard library** (utility types) bani hai, aur uske upar **design patterns**: branded types, type-state, Result types, exhaustive tables. Ye topic "daily use + design judgement" hai.

**Built-in utility types (jo har senior ko ratta hona chahiye)**:

| Utility | Kya karta hai | Dhyan |
|---|---|---|
| `Partial<T>` / `Required<T>` | Sab props optional / required | Shallow; update DTOs me "kuch bhi empty" allow ho jata hai |
| `Readonly<T>` | Props `readonly` | Shallow, compile-time only |
| `Pick<T, K>` / `Omit<T, K>` | Subset / minus subset | `Omit` non-distributive, `K` unchecked (typo silently allowed) |
| `Record<K, V>` | Key→value map type | Union keys par exhaustive table; `string` keys par index signature |
| `Exclude<T, U>` / `Extract<T, U>` | Union members filter | Distributive conditional |
| `NonNullable<T>` | `null`/`undefined` hatao | — |
| `ReturnType<F>` / `Parameters<F>` | Function se derive | Overloads me last signature |
| `ConstructorParameters` / `InstanceType` | Class se derive | — |
| `Awaited<T>` | Promise unwrap (recursive) | `await` ke type model ka base |
| `NoInfer<T>` | Inference block | 4.4 |
| `ThisParameterType`, `OmitThisParameter`, `ThisType<T>` | `this` typing | Rare, DSL builders |
| `Uppercase`/`Lowercase`/`Capitalize`/`Uncapitalize` | String intrinsics | Template literal ke saath |

**Apni utilities (common set)**: `Prettify<T>`, `Mutable<T>`, `ValueOf<T>`, `DeepPartial<T>`, `RequireAtLeastOne<T>`, `XOR<A, B>`, `Brand<T, B>`. Production me inhe **`type-fest`** jaisi library se lena ya internal `types` package me rakhna better hai, har team apna version na likhe.

**`Prettify<T>`**: `{ [K in keyof T]: T[K] } & {}`. Intersection/mapped chains ko hover aur error messages me flatten karta hai. Pure DX utility hai, semantics same.

**Const-object + union pattern (enum alternative)**:
```ts
export const Status = { Idle: 'idle', Loading: 'loading', Done: 'done' } as const;
export type Status = (typeof Status)[keyof typeof Status];   // 'idle' | 'loading' | 'done'
```
Runtime object bhi milta hai (iterate/validate), type union bhi, bina enum ke quirks ke (→ 4.8).

**Exhaustive tables**: `Record<Status, string>` ya `satisfies Record<Status, ...>`: naya union member add karte hi table incomplete hone par compile error.

**Branded (opaque / nominal) types**: structural typing (4.1) me `UserId` aur `OrderId` dono `string` hain, to mix ho jate hain. **Brand** ek phantom property add karta hai jo sirf type-level par hai:
```ts
declare const __brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [__brand]: B };
type UserId = Brand<string, 'UserId'>;
```
Runtime me kuch nahi (`UserId` sirf string hai). Value banane ka **sirf ek rasta**: validating constructor/parser jo `as UserId` ek hi jagah karta hai. Isi ko **"parse, don't validate"** kehte hain: validation ka result type me encode ho jata hai, to baaki code ko dobara check nahi karna padta.

Use cases: IDs (`UserId`, `OrderId`), units (`Cents`, `Meters`), validated strings (`Email`, `Url`), sanitized values (`SanitizedHtml`), non-empty arrays (`[T, ...T[]]`), positive ints.

**Type-state / phantom types**: state ko type parameter me rakhna, aur methods ko `this` parameter se state-gated karna, taaki galat order me call compile na ho (`closed` connection par `send`).

**Result type (errors as values)**: exceptions type-system me dikhte nahi (kisi function ka signature nahi batata ki wo throw karega). `Result<T, E>` discriminated union (4.3) hai jisme failure explicit hai. Trade-off: har call chain me handling verbose; expected failures ke liye useful, programmer errors ke liye exceptions theek.

**Immutability utilities**: `Readonly`, `ReadonlyArray`, `as const`, `Object.freeze` (runtime shallow freeze, return type `Readonly<T>`). Compile-time `readonly` runtime ko enforce nahi karta.

### 2. Why the Concept Exists

- **Boilerplate**: har variant (create/update/response DTO) ke liye manual types likhna error-prone hai. Utilities derive karte hain.
- **Nominal typing ki kami**: JS/TS structural hai, par domain me "ID of what?" matter karta hai. Brands bina runtime cost ke nominal behavior dete hain.
- **Illegal states**: type-state aur discriminated unions bugs ko runtime se compile-time me le aate hain.
- **Errors invisible**: exceptions typed nahi hote, `Result` pattern functional languages se aaya.

### 3. Internal Working & Execution Flow

- Utilities library files (`lib.es5.d.ts`) me normal mapped/conditional types hain. Koi magic nahi (sirf `Uppercase` jaise intrinsics compiler-implemented hain).
- **Brand mechanics**: `string & { readonly [__brand]: 'UserId' }` ek intersection hai. Plain `string` iske liye assignable nahi (brand property missing), `UserId` `string` ke liye assignable hai (intersection ka ek member). Direction: `UserId → string` OK, `string → UserId` ❌ (sirf `as` ya constructor).
- `unique symbol` key use karne se brand property ko accident se collide hona mushkil hota hai, aur autocompletion me `__brand` noise kam.
- **Type-state**: `this: Connection<'open'>` parameter call-site par receiver ke type ko check karta hai. `Connection<'closed'>` structural level par `Connection<'open'>` se incompatible hai (`state` field literal differ).
- **Omit aur DTOs**: `Omit<User, 'passwordHash'>` sirf **type** hai. Runtime object me `passwordHash` property abhi bhi ho sakti hai (excess property checks sirf fresh literals par).

### 4. ASCII Diagrams

```
 Brand: structurally distinct
   string ──────────────► UserId = string & { [__brand]: 'UserId' }
   UserId  → string   ✅ (upcast)
   string  → UserId   ❌ (sirf validating constructor: `s as UserId` ek jagah)
   UserId  ↔ OrderId  ❌ (different brand literal)

   untrusted string ─► parseUserId() ─► UserId ─► domain functions (dobara validate nahi)
                       (runtime check)  (type = proof)
```
```
 Type-state (phantom parameter)
   Connection<'closed'> ──open()──► Connection<'open'> ──send()──► Connection<'open'>
                                         │
                                         └─close()──► Connection<'closed'>
   Connection<'closed'>.send()  ❌ compile error
```
```
 Result type
   fn() : Result<T, E> = { ok:true; value:T } | { ok:false; error:E }
   caller:  if (!r.ok) { handle(r.error); return }   r.value ✅ narrowed
```
```
 DTO safety gap
   type PublicUser = Omit<User, 'passwordHash'>      (TYPE-level)
   res.json(user as PublicUser)                       runtime: passwordHash STILL IN PAYLOAD ⚠️
   Fix: explicit mapper / serializer that builds the object
```

### 5. Production-Grade Code Examples

**(a) Utility toolbox (internal `types` package)**

```ts
export type Prettify<T> = { [K in keyof T]: T[K] } & {};        // hover/error messages flatten
export type Mutable<T> = { -readonly [K in keyof T]: T[K] };
export type ValueOf<T> = T[keyof T];

// Kam se kam ek key required
export type RequireAtLeastOne<T, Keys extends keyof T = keyof T> =
  Pick<T, Exclude<keyof T, Keys>> &
  { [K in Keys]-?: Required<Pick<T, K>> & Partial<Pick<T, Exclude<Keys, K>>> }[Keys];

// Exactly one of two shapes
type Without<T, U> = { [P in Exclude<keyof T, keyof U>]?: never };
export type XOR<T, U> = (T | U) extends object
  ? (Without<T, U> & U) | (Without<U, T> & T)
  : T | U;

// Usage
type Contact = { email: string; phone: string };
type Notify = RequireAtLeastOne<Contact>;          // email ya phone (ya dono)
declare const n1: Notify;
const ok1: Notify = { email: 'a@b.c' };            // ✅
// @ts-expect-error  dono missing
const bad1: Notify = {};

type Auth = XOR<{ token: string }, { user: string; password: string }>;
const a1: Auth = { token: 't' };                    // ✅
// @ts-expect-error  dono mix nahi ho sakte
const a2: Auth = { token: 't', user: 'u', password: 'p' };
```
Production me ye sab `type-fest` me tested milte hain. Apna likhna tab jab tum unki semantics fully samajhte ho.

**(b) Const-object enum alternative + exhaustive table**

```ts
export const Status = { Idle: 'idle', Loading: 'loading', Done: 'done' } as const;
export type Status = (typeof Status)[keyof typeof Status];       // type aur value dono same naam (dual namespace, → 4.1)

const labels: Record<Status, string> = {                          // naya status add karo → yahan compile error
  idle: 'Idle',
  loading: 'Loading…',
  done: 'Done',
};

export const allStatuses = Object.values(Status);                 // runtime list: dropdown, validation ke liye
export const isStatus = (x: unknown): x is Status =>
  typeof x === 'string' && (allStatuses as readonly string[]).includes(x);
```

**(c) Branded IDs aur units: constructor-only creation**

```ts
declare const __brand: unique symbol;
export type Brand<T, B extends string> = T & { readonly [__brand]: B };

export type UserId = Brand<string, 'UserId'>;
export type OrderId = Brand<string, 'OrderId'>;
export type Cents = Brand<number, 'Cents'>;

// Type aur value same naam: `UserId('x')` constructor, `UserId` type
export const UserId = (s: string): UserId => {
  if (!/^usr_[a-z0-9]{8,}$/.test(s)) throw new RangeError('Invalid UserId');
  return s as UserId;                                             // is poori file me ek hi `as`
};
export const OrderId = (s: string): OrderId => {
  if (!/^ord_[a-z0-9]{8,}$/.test(s)) throw new RangeError('Invalid OrderId');
  return s as OrderId;
};
export const Cents = (n: number): Cents => {
  if (!Number.isSafeInteger(n) || n < 0) throw new RangeError('Cents must be a non-negative safe integer');
  return n as Cents;
};
export const addCents = (a: Cents, b: Cents): Cents => Cents(a + b);   // arithmetic brand kho deta hai: re-brand karo

function getOrder(userId: UserId, orderId: OrderId) { /* ... */ }

const u = UserId('usr_abc12345');
const o = OrderId('ord_abc12345');
getOrder(u, o);                                                    // ✅
// @ts-expect-error  arguments swap: structurally same string, lekin brands alag
getOrder(o, u);
// @ts-expect-error  plain string brand nahi hai
getOrder('usr_abc12345', o);
```
Brands runtime par erase hote hain. JSON se aaya data fir se plain `string` hai, isliye **boundary par re-parse** (schema me `.brand()` jaisa, → 4.10).

**(d) Type-state builder (`this` parameter se)**

```ts
type ConnState = 'closed' | 'open';

class Connection<S extends ConnState> {
  readonly #url: string;                                           // ES private field (erasable-safe: parameter properties nahi)
  readonly state: S;

  private constructor(url: string, state: S) {
    this.#url = url;
    this.state = state;
  }

  static create(url: string): Connection<'closed'> {
    return new Connection(url, 'closed');
  }
  open(this: Connection<'closed'>): Connection<'open'> {
    return new Connection(this.#url, 'open');
  }
  send(this: Connection<'open'>, data: string): void {
    console.log('send', data);
  }
  close(this: Connection<'open'>): Connection<'closed'> {
    return new Connection(this.#url, 'closed');
  }
}

const c = Connection.create('wss://example.com');
// @ts-expect-error  closed connection par send nahi
c.send('x');
c.open().send('hello');                                            // ✅
```
Ye compile-time gate hai. JS callers ya `as any` isko bypass kar sakte hain, isliye security-critical state machines me runtime checks bhi rakho.

**(e) Result type**

```ts
export type Result<T, E = Error> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E };

export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });

export function map<T, U, E>(r: Result<T, E>, f: (t: T) => U): Result<U, E> {
  return r.ok ? ok(f(r.value)) : r;
}

export function tryParse(json: string): Result<unknown, SyntaxError> {
  try {
    return ok(JSON.parse(json));
  } catch (e) {
    return err(e instanceof SyntaxError ? e : new SyntaxError(String(e)));
  }
}

const r = tryParse('{"a":1}');
if (!r.ok) {
  console.error(r.error.message);       // r.error: SyntaxError
} else {
  console.log(r.value);                 // r.value: unknown (ab validate karo, → 4.10)
}
```

**(f) DTO safety: `Omit` type-only hai, mapper runtime hai**

```ts
interface User { id: string; email: string; passwordHash: string }
type PublicUser = Omit<User, 'passwordHash'>;

// ❌ Type compiles, runtime payload me passwordHash ghus jayega
const leak = (u: User): PublicUser => u;               // assignable: extra property non-fresh object par allowed

// ✅ Explicit mapper: runtime par bhi field drop
const toPublic = ({ id, email }: User): PublicUser => ({ id, email });
```
NestJS me yahi problem `ClassSerializerInterceptor` + `@Exclude()`/explicit response DTO classes se solve hoti hai, type-level `Omit` se nahi.

### 6. Real Enterprise Production Scenarios

- **Fintech/billing**: `Cents` vs `Dollars`, `Currency<'USD'>`: unit mix-up bugs production incidents hain. Brands + constructors.
- **Multi-tenant IDs**: `TenantId`, `UserId`, `OrderId` ke mix-ups (wrong-tenant data leak) compile-time par pakde jate hain.
- **Update DTOs**: `Partial<CreateUserDto>` se `{}` allow ho jata hai, `RequireAtLeastOne` ya explicit schema better.
- **Feature-flag/status tables**: `Record<Status, ...>` se new status add karne par sab tables update karne padte hain.
- **Workflow engines/checkout flows**: type-state se "payment bina cart finalize kiye" jaise invalid transitions compile-time par block.
- **API error handling**: `Result<T, ApiError>` se expected failures (validation, 404) explicit; unexpected (bugs) throw.
- **Serialization boundaries**: brand + JSON round trip: server se `userId: string` aaya, ab usko `UserId(...)` se re-parse karo.
- **Shared types package** (monorepo): `@acme/types` me branded IDs aur utilities, versioned aur tested (→ 4.11).

### 7. Common Implementation Mistakes

- Brand ko `as` se jagah-jagah lagana (constructor ke bahar), brand ka point khatam.
- Brand ko validation ka replacement samajhna bina constructor me actual check kiye.
- JSON/DB/URL round trip ke baad brand kho jana aur dobara parse na karna.
- `Partial<T>` ko update DTO ke liye blindly use karna.
- `Omit`/`Pick` me typo (`Omit<User, 'pasword'>` compile ho jata hai, kyunki `K extends keyof any`).
- `Omit` ko discriminated unions par (4.5).
- DeepPartial/DeepReadonly ko `Date`, `Map`, class instances par.
- `Readonly` ko runtime immutability maan lena.
- `Record<string, T>` ko dictionary banana (missing key par `undefined` nahi dikhta, `noUncheckedIndexedAccess` ke bina).
- Result type ko har jagah force karna (including unexpected programmer errors).
- Type-state ko security boundary maan lena.
- Bahut zyada utility chaining jisse error messages unreadable ho jate hain.

### 8. Performance Implications

- Built-in utilities cheap hain. **Cost** deep recursive custom utilities (DeepPartial on huge models), aur mapped types over very large interfaces (generated API schemas with hundreds of properties) se aati hai.
- **Brands**: intersection cost negligible. Lekin brand-heavy generic APIs me inference/assignability checks thode zyada ho sakte hain.
- **`Prettify`** expansions hover/error ke liye eager evaluation force karte hain (chhote overhead, bade types par noticeable).
- **`Record<LargeUnion, ...>`** exhaustive tables compile-time par bade union ko expand karte hain. Reasonable limits me theek.
- Runtime: brands/utilities **zero cost**, constructors (validation) ka cost real hai (regex, parsing), hot paths me dhyan.
- `Result` wrapper objects allocation add karte hain, extremely hot loops me measure karo.

### 9. Security Implications

- **Brands runtime enforcement nahi hain.** Sirf constructor ke andar ka check real hai. Is liye constructor me validation robust rakho (regex anchored, length limits, ReDoS-safe, → 1.2).
- **Branded "sanitized" types** (`SanitizedHtml`, `SafeUrl`) XSS defence-in-depth me type-level gate dete hain: raw string sink (`innerHTML` wrapper) accept hi nahi karta. Real sanitization runtime me hi hoti hai (DOMPurify/Trusted Types, → 11.2). Type-level gate sirf "kisi ne bypass nahi kiya" ensure karta hai.
- **`Omit`/`Pick` DTO leakage** (code (f)): type-level field removal se sensitive fields response me jaa sakte hain. Explicit mappers/serializers.
- **Type-state** (e.g., "authenticated" vs "unauthenticated" requests) client-side enforcement nahi hai. Authorization server-side hi hoti hai.
- **ID brands** wrong-tenant bugs rokte hain, lekin IDOR (insecure direct object reference) jaise authorization bugs nahi. Ownership checks alag se.
- **Exceptions vs Result**: error objects me stack/PII log karne ka dhyan. Result me `error` field client ko bhejna ho to sanitize karo.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Nominal IDs | Brand intersection / class with `#private` / wrapper object / schema `.brand()` | Brand: zero runtime, no enforcement; wrapper: runtime cost, real boundary |
| Enum-like values | const object + union / `enum` / string unions | Object+union: erasable, iterable; enum: runtime quirks (→ 4.8) |
| Error handling | Exceptions / `Result` / `neverthrow` / Effect | Exceptions: concise, invisible; Result: explicit, verbose |
| State gating | Type-state / runtime state machine (XState) | Compile-time only vs runtime enforcement |
| Utility types | Hand-rolled / `type-fest` | Control vs tested coverage |
| DTO shaping | `Omit` types / mapper functions / class-transformer | Types: no runtime effect; mappers: explicit, enforceable |

### 11. Best Practices & When NOT to Use Them

- **Domain primitives** (IDs, money, validated strings) ko brand karo, constructors ek module me, aur boundaries (HTTP/DB/JSON) par re-parse.
- Utilities `type-fest` jaise tested source se, ya internal `types` package me type-tests ke saath.
- Exhaustive `Record<Union, X>`/`satisfies` tables for mapping unions.
- DTOs: explicit mapper/serializer; type-only `Omit` response contract nahi hai.
- Result type expected failures ke liye; exceptions programmer errors ke liye.
- **Kab NOT**: har `string` ko brand karna (ceremony), type-state jahan runtime state machine already hai, `Result` har function me forced, deep utility types on massive models, "clever" utility chains jo team nahi padh sakti.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I use TypeScript's utility types to derive variants from a single source of truth, like Pick, Omit, Partial and Record, and I'm aware of their sharp edges: they're shallow, Omit isn't distributive over unions and doesn't check that the keys exist, and none of them change runtime data. That last point matters for security: typing a response as Omit of User without a password hash doesn't remove the field from the object, so I use explicit mappers or serializers at the boundary. Because TypeScript is structural, domain identifiers like a user ID and an order ID are interchangeable strings by default, so for domain primitives like IDs, money, validated emails and sanitized HTML I use branded types: an intersection with a phantom property, created only through a validating constructor that contains the single type assertion. That follows the parse-don't-validate idea, the validation result is carried in the type so downstream code doesn't re-check, but I'm clear that brands are erased at runtime, so values crossing JSON, a database or a URL must be re-parsed. For workflows I sometimes use type-state, where a phantom type parameter and this-parameters make invalid transitions fail to compile, and for expected failures I prefer a Result discriminated union so the failure path is visible in the signature, reserving exceptions for programmer errors. I keep custom utilities in a tested shared package, with type-level tests, and I avoid deep recursive utilities on large models because they dominate checker time."

**Likely follow-ups**: *How do branded types work and what are their limits? Why is `Omit<User, 'passwordHash'>` not a security control? `Partial` vs `RequireAtLeastOne` for update DTOs? Enum vs const object + union? When would you use a Result type instead of exceptions? How does type-state work with `this` parameters?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Utility Types"; `lib.es5.d.ts` source (read the actual definitions)
- `sindresorhus/type-fest` (curated, documented utility types)
- Alexis King, "Parse, don't validate" (essay)
- TypeScript Deep Dive / Effective TypeScript chapters on branding and nominal typing
- Zod / Valibot docs: `.brand()` (preview of 4.10); `neverthrow` for Result patterns

---

## 4.7 Assignability, Variance, Excess-Property Checks & Soundness Holes

### 1. Detailed Conceptual Explanation

4.1 me kaha tha ki TS **intentionally unsound** hai. Ab ye precisely dekhte hain: kaunsi relations hain, kahan holes hain, aur senior engineer unhe design me kaise handle karta hai.

**Relations** (checker internally kai relations chalata hai):
- **Identity**: types bilkul same.
- **Assignability** (`S` → `T`): har `T`-expected jagah `S` de sakte ho. 99% error messages ("Type 'X' is not assignable to type 'Y'") isi relation se aate hain.
- **Subtype**: assignability se strict, union reduction ke liye use hota hai.
- **Comparable**: `===`, `switch` case aur **type assertions** (`x as T`) me use hoti hai. `x as T` tab allowed hai jab `S` comparable `T` ho ya `T` comparable `S`. Isiliye `as unknown as T` "double assertion" zaroori hota hai jab types overlap hi na karein.

**Assignability ke core rules** (`S` → `T`):
- **Objects**: `T` ki har required property `S` me honi chahiye, aur uska type assignable hona chahiye. Extra properties theek hain (structural).
- **Optionality**: required → optional OK. Optional → required ❌.
- **Functions**: parameters **contravariant** (`strictFunctionTypes` me, function-type literals ke liye), return **covariant**. Kam parameters wala function zyada parameters expect karne wali jagah assign ho sakta hai (JS callbacks ka pattern: `arr.forEach(x => ...)`).
- **`void` return**: `() => number` ko `() => void` me assign kar sakte ho (return value ignore hoti hai).
- **Unions**: `S` union ho to har member assignable hona chahiye. `T` union ho to `S` kisi ek member ko match kare.
- **Literal → base**: `'a'` → `string` OK, ulta ❌.
- **`any`** dono taraf compatible (`never` ko chhodkar). `never` kisi bhi type me assign hota hai. `unknown` sirf `unknown`/`any` me.
- **Classes**: `private`/`protected`/`#private` members hone par same declaration se aana zaroori (nominal-ish, 4.1).

**Object literals ke special checks**:
- **Excess property check**: sirf **fresh object literal** par. `{ x:1, y:2, z:3 }` seedha `Point2D` expected jagah dene par error; variable me daal kar dene par nahi.
- **Weak type detection**: jis type ki saari properties optional hain (`{ color?: string; size?: number }`), uske liye `S` me **kam se kam ek matching property** honi chahiye, warna error ("has no properties in common"). Typos (`colour`) isi se pakde jate hain.
- **Implicit index signature**: **type alias / object literal type** ko `Record<string, unknown>` me assign kar sakte ho, lekin **`interface`** ko nahi (interfaces open/mergeable hain, isliye implicit index signature nahi milta). Exception: `{ [k: string]: any }` almost har object-like type accept karta hai.

**Soundness holes ki list** (interview me 4–5 yaad rakho, production me 1–7 sabse zyada kaat-te hain):

1. **Array covariance**: `Dog[]` → `Animal[]` allowed. Phir `animals.push(new Cat())` compile hota hai, aur original `dogs` array me Cat aa jata hai.
2. **Mutable property covariance**: `{ v: string }` → `{ v: string | number }` allowed, phir wider alias se number likh do.
3. **`readonly` assignability ko affect nahi karta**: `{ readonly n: number }` → `{ n: number }` allowed. (Exception: `readonly T[]` → `T[]` ❌, arrays/tuples me readonly enforced hai.)
4. **Method bivariance** (4.4): method-shorthand params bivariant. DOM/React handler typings isi par rely karte hain.
5. **`void` callbacks**: `() => void` expected jagah `async () => {...}` de do to promise ignore ho jata hai, rejection unhandled (ESLint: `no-misused-promises`).
6. **Narrowing function calls ke baad invalidate nahi hoti** (4.3).
7. **Index access** (`noUncheckedIndexedAccess` ke bina `arr[i]` hamesha defined maana jata hai).
8. **Assertions, `!`, type predicates, `any`**: sab "trust me" hain.
9. **Fresh vs non-fresh**: excess-property check sirf literals par; spread (`{...extra}`) bhi bypass karta hai.
10. **Overload implementations** loosely checked hote hain.
11. **Enums** (4.8): numeric enum me non-literal `number` assign ho sakta hai.

**Design philosophy**: TS ne ye holes ergonomics ke liye choose kiye. Tumhara kaam: jahan hole **business-critical** hai (security, money, shared mutable state), wahan runtime guard ya design pattern lagana.

### 2. Why the Concept Exists

- **JS idioms ko ban nahi karna tha**: array mutation, callbacks with fewer args, optional-heavy options bags, duck typing.
- **Soundness vs usability trade-off** (TS design goals me explicitly likha hai ki 100% sound type system non-goal hai).
- **Gradual typing**: `any` + holes se existing JS code ko incrementally type kiya ja sakta hai.
- **Variance computation** asli generics relations ke liye zaroori thi (4.4): `Promise<Dog>` → `Promise<Animal>` natural hai.

### 3. Internal Working & Execution Flow

1. `isTypeRelatedTo(source, target, relation)` entry point hai. **Relation caches** (`assignableRelation`, `comparableRelation`, ...) har pair ka result memoize karte hain.
2. **Fast paths**: identical types, `any`/`unknown`/`never`, literal vs base, **same generic alias with variance info** (annotation ya computed), union discriminant matching (4.3).
3. **Structural comparison**: `T` ki har property par recursion. Recursive/cyclic types me checker "assume related" maan kar aage badhta hai (maybe-cache) taaki infinite loop na ho.
4. **Freshness**: object literal expression ka type "fresh" flag ke saath aata hai. Assignment par excess-property check karke flag hata diya jata hai ("widened").
5. **Variance of type parameters**: checker marker types se probe karke compute karta hai ki `T` covariant/contravariant/invariant hai. Phir `Box<A>` vs `Box<B>` me sirf `A` vs `B` relation dekhta hai, poora structure nahi.
6. **Error elaboration**: failure par checker sabse relevant sub-reason dhoondta hai ("Property 'x' is missing", "Types of property 'y' are incompatible"). Error ki **last line** aksar asli wajah hoti hai.

### 4. ASCII Diagrams

```
 Assignability quick map (S → T)
  never ─► anything ─► unknown            (any: dono taraf)
  'a' ─► string ─► string | number
  {x,y,z} ─► {x,y}                        ✅ extra props OK (non-fresh)
  {x,y,z} literal ─► {x,y}                ❌ excess property (fresh)
  (a)=>void ◄─ ()=>void                   ✅ fewer params
  ()=>number ─► ()=>void                  ✅ return ignored
```
```
 Soundness hole: array covariance
   dogs: Dog[] ──(alias)──► animals: Animal[]
                              animals.push(Cat)   ✅ compiles
   dogs now contains Cat ──► dog.bark() 💥 runtime
```
```
 Readonly: kahan enforce, kahan nahi
   readonly number[]  ─► number[]            ❌ enforced
   { readonly n }     ─► { n }               ✅ NOT enforced (hole)
```
```
 interface vs type alias
   type  T = { a: number }   ─► Record<string, unknown>   ✅ implicit index signature
   interface I { a: number } ─► Record<string, unknown>   ❌ (open for merging)
```

### 5. Production-Grade Code Examples

**(a) Soundness-hole lab (khud chalao aur samjho)**

```ts
class Animal { name = 'animal'; }
class Dog extends Animal { bark() { return 'woof'; } }
class Cat extends Animal { meow() { return 'meow'; } }

// 1) Array covariance
const dogs: Dog[] = [new Dog()];
const animals: Animal[] = dogs;              // ✅ compiles
animals.push(new Cat());                      // ✅ compiles: dogs ke andar ab Cat hai
// for (const d of dogs) d.bark();            // 💥 runtime: d.bark is not a function

// 2) Mutable property covariance
const a: { v: string } = { v: 'x' };
const b: { v: string | number } = a;          // ✅
b.v = 42;
// a.v.toUpperCase();                         // 💥 runtime TypeError

// 3) readonly property assignability ignore hoti hai
const ro: { readonly n: number } = { n: 1 };
const rw: { n: number } = ro;                 // ✅
rw.n = 2;                                     // ro.n bhi ab 2

// 4) void-returning callback me async function: rejection kho jata hai
const cb: () => void = async () => { throw new Error('lost'); };   // ✅
cb();                                         // unhandled rejection, TS chup

// 5) Excess property check sirf fresh literals par
interface Point2D { x: number; y: number }
const extra = { x: 1, y: 2, z: 3 };
const p1: Point2D = extra;                    // ✅ non-fresh
const p2: Point2D = { ...extra };             // ✅ spread: excess check nahi
// @ts-expect-error  fresh literal: excess property 'z'
const p3: Point2D = { x: 1, y: 2, z: 3 };
```
Is lab ka point: har ✅ ke baad poochho **"runtime me kya hoga?"** Ye hi senior-level soch hai.

**(b) Weak type detection aur index-signature surprise**

```ts
interface Opts { color?: string; size?: number }
const o = { colour: 'red' };                  // typo
// @ts-expect-error  weak type: koi common property nahi
const x: Opts = o;

type T1 = { a: number };
interface I1 { a: number }
declare const t1: T1;
declare const i1: I1;

const r1: Record<string, unknown> = t1;       // ✅ type alias: implicit index signature
// @ts-expect-error  interface ko implicit index signature nahi milta
const r2: Record<string, unknown> = i1;
const r3: Record<string, any> = i1;           // ✅ `any` value wala index signature special-case hai
```
Practical fix jab library `Record<string, unknown>` maangti hai aur tumhare paas `interface` hai: ya to type alias use karo, ya function signature ko `object`/generic (`T extends object`) rakho (4.4 ke emitter me yehi kiya tha).

**(c) Sound-er API design (jahan hole hurt karta hai)**

```ts
// 1) Input arrays readonly: "main mutate nahi karunga" ka compile-time promise
export function total(xs: readonly number[]): number {
  return xs.reduce((a, b) => a + b, 0);
}
const nums: number[] = [1, 2];
total(nums);                                   // ✅ mutable → readonly OK
declare const frozen: readonly number[];
// @ts-expect-error  readonly array → mutable array ❌ (arrays me enforced)
const m: number[] = frozen;

// 2) Callbacks: strictness chahiye to property syntax, bivariance chahiye to method syntax
interface Source<T> {
  subscribe: (handler: (v: T) => void) => () => void;   // property: contravariant (strict)
}

// 3) Internal state ko mutable alias se bachao: readonly view + copy
interface Item { id: string; qty: number }
export class Cart {
  #items: Item[] = [];
  add(item: Item) { this.#items.push({ ...item }); }       // defensive copy in
  get items(): readonly Readonly<Item>[] {                  // readonly out
    return this.#items;
  }
}
```
Note: `readonly Readonly<Item>[]` sirf compile-time promise hai. Property-level `readonly` assignable hai (hole #3), isliye critical state ke liye **runtime freeze/copy** (`structuredClone`, `Object.freeze`) bhi socho.

**(d) Mass-assignment: type system ye nahi rokta (security-relevant)**

```ts
interface User { id: string; name: string; isAdmin: boolean }
type UpdateDto = { name?: string };

// ❌ Types pass, runtime par attacker ka body `isAdmin: true` bhi laata hai
function updateBad(user: User, dto: UpdateDto) {
  Object.assign(user, dto);                    // ya `{ ...user, ...dto }`
}
const body = JSON.parse('{"name":"x","isAdmin":true}') as UpdateDto;   // `as` jhooth bolta hai (4.1)

// ✅ Explicit mapping: sirf allow-listed fields (runtime par)
function update(user: User, dto: UpdateDto): User {
  return { ...user, name: dto.name ?? user.name };
}
// Aur boundary par schema (strict / strip unknown keys): 4.10
```

**(e) Assignability decisions ko type-tests me document karo**

```ts
// 4.5 ke helpers (ek jagah import karo)
type Equal<A, B> =
  (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
type Expect<T extends true> = T;
type Assignable<S, T> = [S] extends [T] ? true : false;

// Documented holes (agar TS behavior badle to build tootega)
type _h1 = Expect<Assignable<Dog[], Animal[]>>;                          // covariance hole
type _h2 = Expect<Assignable<{ readonly n: number }, { n: number }>>;    // readonly ignored
type _s1 = Expect<Equal<Assignable<readonly number[], number[]>, false>>;   // enforced
type _s2 = Expect<Equal<Assignable<Animal, Dog>, false>>;                // subtype direction
```
Ye `tsc --noEmit` me chalte hain, runtime ya bundle me kuch nahi jaata.

### 6. Real Enterprise Production Scenarios

- **Shared mutable state via alias**: ek component ne `Animal[]`/`Item[]` ka reference pakda aur doosre ne wider type se push kar diya. Redux ke immutable-update discipline aur `readonly` types ka ek kaaran yahi hai (→ 5.x, 6.x).
- **Mass assignment / over-posting**: `PATCH /users/:id` handlers jahan `Object.assign(entity, body)` hota hai. Type `UpdateDto` ne safe dikhaya, runtime ne admin flag badal diya.
- **Async handler bugs**: `addEventListener('click', async () => ...)` ya `Array.forEach(async ...)`. Rejection kisi ne handle nahi kiya, aur UI "kuch nahi hua" dikhata hai.
- **`Record<string, unknown>` constraint ke saath `interface`** fail hona (generic helpers, logging libraries) aur team ka `as any` lagana.
- **Library upgrade**: dependency ne method ko property-style signature me badla (variance strict ho gayi), downstream callbacks tootne lage.
- **Config/options bags**: typo'd option (`colour`) weak-type detection se pakdi gayi, lekin spread/merge karne par chhup gayi (`{...defaults, ...userOpts}` excess check nahi karta).
- **Discriminated union + `Omit`** (4.5) combinations jahan assignability "ajeeb" errors deti hai.

### 7. Common Implementation Mistakes

- TS ko sound maan lena ("compile ho gaya to safe").
- `readonly` property ko immutability guarantee samajhna.
- Array parameters ko mutate karna jabki API `readonly` accept kar sakti thi.
- `Object.assign`/spread se untrusted body ko entity me merge karna.
- Excess-property check par depend karna (spread/variable se bypass).
- `async` function ko `void` callback me pass karna bina error handling ke.
- Error message ki sirf pehli line padhna (asli reason aakhri line me hoti hai).
- `as unknown as T` ko "error silence" button banana.
- `interface` vs `type` farak (implicit index signature) ignore karke `as any` lagana.
- Variance ke baare me guess karna instead of type-test likhna.

### 8. Performance Implications

- **Assignability checks checker ki core cost** hain. Relation cache ke baad bhi bade unions (O(n×m) pairwise), deeply nested object types aur recursive generics mehenge hote hain.
- **Discriminated unions** (literal discriminant) fast path hain (4.3). Non-discriminated large unions slow.
- **Named types** (interfaces/aliases) identity/relationship cache me aate hain; deep anonymous intersections baar-baar compare hote hain.
- **Explicit variance annotations** (4.4) recursive generic comparisons ko short-circuit karte hain.
- **Intersection-heavy types** (`A & B & C & D`) property resolution aur comparison dono me bhari ho sakte hain. `interface extends` zyada cache-friendly hai.
- Runtime par zero cost. Defensive copies (`structuredClone`) ka cost real hai, sirf boundaries par karo.

### 9. Security Implications

- **Types security boundary nahi hain** (4.1), aur soundness holes is par aur roshni daalte hain: validated object ko `readonly` type ke baad bhi koi mutable alias se badal sakta hai (**TOCTOU**: check ke baad, use se pehle mutation).
- **Mass assignment** (5.d): excess-property checks fresh literals par hi hote hain, runtime JSON par nahi. Allow-list mapping + schema validation.
- **Prototype pollution** type-level issue nahi, lekin `Object.assign`/deep-merge helpers se `__proto__`/`constructor` keys aa sakti hain, typed `Record<string, T>` is par chup rehta hai (→ 11.x).
- **Async void callbacks**: unhandled rejections process crash/`unhandledRejection` handlers ka rasta hain (Node), ya silent failures jisme security checks skip ho jate hain.
- **Type predicates/assertions** (4.3) auth decisions me tabhi safe hain jab body server-verified data par ho.
- **`any` flows**: ek `any` poore call chain ka type-safety khatam kar deta hai. ESLint `no-unsafe-*` rules (→ 4.12).

### 10. Alternatives & Architectural Trade-Offs

| Concern | Option | Trade-off |
|---|---|---|
| Immutability | `readonly` types / `Object.freeze` / Immer / persistent structures | Types: free, unenforced; freeze: runtime shallow; Immer: ergonomic, runtime cost |
| Excess-key safety | Schema `.strict()` / explicit mapping / DTO classes + whitelist | Runtime cost vs real enforcement (→ 4.10) |
| Nominal identity | Brands (4.6) / `#private` classes | Zero-cost vs runtime class overhead |
| Callback strictness | Property syntax vs method syntax | Strict vs ergonomic (library API decision) |
| Sound language | ReScript/Elm/Flow-sound subsets | Stronger guarantees, interop/hiring cost |
| Async safety | `no-floating-promises` + `no-misused-promises` lint | Catches `void`-callback hole statically |

### 11. Best Practices & When NOT to Use Them

- **Boundary = runtime validation; interior = types.** Holes tab tak chhote hain jab data trusted ho.
- Input parameters `readonly`; state ko encapsulate karo (`#private` + readonly getters + copies).
- Never merge untrusted objects into entities; explicit allow-list.
- Lint: `no-floating-promises`, `no-misused-promises`, `no-unsafe-assignment`, `no-unnecessary-type-assertion` (→ 4.12).
- `noUncheckedIndexedAccess` ON.
- Variance/assignability ki public contracts par type-tests.
- **Kab NOT**: har object ko deep-freeze karna (perf + ergonomics), `readonly` everywhere jab internal mutation hot path ho, soundness ke naam par TS ke idioms ko over-engineer karna.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "TypeScript decides compatibility with an assignability relation that is structural and, by design, not sound. Objects are compatible if they have the required properties with assignable types; function parameters are contravariant and returns covariant, except that method-shorthand parameters are bivariant; and extra properties are only rejected for fresh object literals, which is why spreading or going through a variable bypasses the check. The deliberate holes I keep in mind are array and mutable-property covariance, so a Dog array can be aliased as an Animal array and polluted; readonly properties being assignable to mutable ones, though readonly arrays are enforced; void-returning callback types accepting async functions, which swallows rejections; narrowing surviving function calls; and unchecked index access. I don't try to fight those holes everywhere. I decide where they matter, which is shared mutable state, money, and anything security-related, and compensate with design: readonly parameters, encapsulated state with defensive copies, explicit allow-list mapping instead of Object.assign, noUncheckedIndexedAccess, and lint rules for floating and misused promises. The most important security consequence is mass assignment: a DTO type says what fields should exist, not what the runtime JSON contains, so unknown keys must be stripped by a runtime schema or an explicit mapper. When I'm unsure how a relation behaves, I write a compile-time test, such as an assignability assertion, rather than reasoning from memory, and I read error messages from the last line upward because that's usually the real cause."

**Likely follow-ups**: *Why does array covariance exist? Is `readonly` enforced? Difference between assignable and comparable? Why can't an `interface` be assigned to `Record<string, unknown>`? What is weak type detection? How would you prevent mass assignment in a NestJS endpoint?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Type Compatibility"; the TS FAQ "Why are functions with fewer parameters assignable?" and "Why is unsoundness allowed?"
- TypeScript Design Goals wiki (non-goals: sound type system)
- Release notes: 2.0 (strict null), 2.6 (`strictFunctionTypes`), 4.4 (`exactOptionalPropertyTypes`), 5.0 (enum changes)
- typescript-eslint docs: `no-floating-promises`, `no-misused-promises`, `no-unsafe-*`
- Dan Vanderkam, *Effective TypeScript* (items on assignability and `readonly`)

---

## 4.8 Runtime-Emitting Features: Enums, Namespaces, Parameter Properties, Class Fields, Decorators, `using`, and `erasableSyntaxOnly`

### 1. Detailed Conceptual Explanation

4.1 ka rule: *TypeScript = erasure*. Lekin **kuch TS syntax JS code generate karta hai**. Ye "non-erasable" features hain, aur modern tooling (Node type stripping, per-file transpilers, `erasableSyntaxOnly`) me inka asar bada hai.

**Erasable vs non-erasable cheat sheet**:

| Feature | Erasable? | Kya emit hota hai |
|---|---|---|
| Type annotations, `interface`, `type`, generics, `satisfies`, `as`, `declare`, `abstract`, `override` | ✅ Erasable | Kuch nahi |
| `enum` (aur `const enum`) | ❌ | Runtime object (IIFE) / inlined values |
| `namespace` with values | ❌ | IIFE object |
| Type-only `namespace` | ✅ | Kuch nahi |
| Parameter properties (`constructor(private x: T)`) | ❌ | `this.x = x` assignments |
| `import x = require()` / `export =` | ❌ | CJS code |
| Legacy decorators (`experimentalDecorators`) | ❌ | `__decorate` helpers (+ metadata) |
| Standard decorators / `accessor` | JS feature (TS transform karta hai) | Helpers ya native |
| `using` / `await using` | JS feature (TS downlevel karta hai) | try/finally + helpers (target ke hisaab se) |

**Enums**:
- **Numeric enum**: `enum Dir { Up, Down }` runtime par **reverse mapping** wala object banata hai: `Dir[0] === 'Up'`. Isiliye `Object.values(Dir)` me names aur numbers dono aate hain.
- **String enum**: `enum Color { Red = 'RED' }`: reverse mapping nahi, nominal-ish (plain string `'RED'` string enum type me assign nahi hota, enum member chahiye).
- **`const enum`**: usage sites par values **inline** hoti hain, runtime object nahi (agar `preserveConstEnums` off ho). Problems: per-file transpilers (esbuild/SWC/Babel) cross-file inline nahi kar sakte, aur libraries jo `.d.ts` me ambient const enums dete hain consumers ko tod dete hain (`isolatedModules` isko error banata hai).
- **TS 5.0 ke baad** saare enums "union enums" hain: enum member apna type hai, aur out-of-domain *literal* assignment error hai. Lekin non-literal `number` abhi bhi numeric enum me assign ho jata hai (soundness hole, 4.7).
- **Alternative**: `as const` object + derived union (4.6). Erasable, iterable, tree-shakeable, reverse-mapping quirks nahi.

**Namespaces**: `namespace Foo { export const x = 1 }` runtime par IIFE object banata hai. Modern code me ES modules ne iski jagah le li. Bache hue valid uses: (1) declaration merging with functions/classes/enums, (2) **type-only** namespaces (erasable), (3) `declare namespace` / `declare global` in `.d.ts`. TS 6 me purana `module Foo {}` keyword namespaces ke liye hard error hai (`namespace` likho), aur `declare module "specifier" {}` jaise ambient module declarations abhi bhi supported hain.

**Parameter properties**: `constructor(private readonly repo: Repo) {}` ek shortcut hai: field declare + assign. NestJS/Angular style DI me bahut aam. **DI ke liye zaroori nahi**: constructor parameter types ka metadata parameter-property se nahi, constructor signature se aata hai.

**Class fields aur `useDefineForClassFields`**:
- Class field semantics do tarah ki hain: **[[Set]]** (purana TS: constructor me `this.x = ...`) vs **[[Define]]** (ES2022 standard: `Object.defineProperty`).
- Default: `useDefineForClassFields` **true** jab `target` ES2022 ya upar (ESNext) ho. TS 6 me default target `es2025` hai, isliye define semantics default hain (4.2).
- Classic bug: derived class me `value!: string;` (redeclare, no initializer) define semantics me emit hota hai aur super() ke baad value ko `undefined` kar deta hai. Fix: `declare value: string;` (type-only redeclare, erasable).
- Ye Ch 1.7 (class field initializers `super()` ke baad chalte hain) se seedha linked hai.

**`private` vs `#private`**:
- TS `private`/`protected` **sirf compile-time** hain. Runtime par normal property, `obj['secret']` (bracket notation) ya `(obj as any).secret` se access ho jati hai.
- `#private` **runtime-enforced** hai (JS engine level).

**Decorators** (do alag systems, ye interview ka favorite confusion hai):

1. **Legacy / experimental** (`experimentalDecorators`): TC39 standardization se *pehle* ka version. Class, method, accessor, property **aur parameter** decorators. `emitDecoratorMetadata` + `reflect-metadata` ke saath design-time type info emit karta hai. NestJS, TypeORM, class-validator/class-transformer, InversifyJS jaise ecosystems isi par bane hain. TS docs isko explicitly aisa version batate hain jo TC39 standardization process se pehle ka hai.
2. **Standard (TC39) decorators** (TS 5.0): flag ke bina valid syntax. Class, method, getter/setter, field, auto-accessor (`accessor` keyword). Decorator ko `(value, context)` milta hai (`ClassMethodDecoratorContext` jaise types, `context.addInitializer`, `context.metadata` from 5.2). TS 5.0 beta notes ke mutabiq ye naya proposal `--emitDecoratorMetadata` ke saath compatible nahi hai aur parameters ko decorate nahi karne deta. TS ne kaha ki `--experimentalDecorators` "foreseeable future" tak rahega, aur type-checking rules aur emit itne alag hain ki purane decorator functions ke dono modes me chalne ki sambhavna kam hai.

Runtime support context: Node ka type stripping decorators ko transform nahi karta, isliye decorators parser error dete hain. TS 7 me legacy decorators + metadata ka exact status: ek third-party migration scanner `experimentalDecorators` + `emitDecoratorMetadata` ko 6→7 review checklist me daalta hai, isliye apne Nest/TypeORM stack ke liye typescript-go release notes/`CHANGES` file aur framework docs se verify karo (ye pichhle parts ka "verify" item hai, 4.2).

**`using` / Explicit Resource Management** (TS 5.2, ES feature):
- `using x = acquire();` scope exit par (normal return **ya** exception) `x[Symbol.dispose]()` call hota hai, reverse order me.
- `await using x = await acquire();` async cleanup (`Symbol.asyncDispose`).
- `DisposableStack` / `AsyncDisposableStack`: multiple cleanups ko ek jagah register karne ke liye (`use`, `adopt`, `defer`).
- TS `target` ke hisaab se downlevel helpers emit karta hai. **Runtime par `Symbol.dispose`, `DisposableStack` available hone chahiye** (engine support ya polyfill). Support matrix apne Node/browser targets ke liye verify karo.
- Ye `1.9`/`2.10` ke "cleanup contract" ka language-level solution hai: listeners, locks, connections, timers ka deterministic cleanup.

**`erasableSyntaxOnly`** (TS 5.8): compiler option jo enums, runtime namespaces, parameter properties, `import =`/`export =` jaisi non-erasable syntax par error deta hai. Goal: code ko **type-stripping-compatible** banana (Node `--strip-types` default, esbuild, Deno, Bun). Node ke docs batate hain ki type-only namespaces support hote hain, jabki runtime code wale features error dete hain. Node `tsconfig.json` ko ignore karta hai, isliye policy compile-time (tsconfig flag + lint) se enforce karni padti hai.

### 2. Why the Concept Exists

- **TS 2012–2015 me JS me enums/classes/modules/decorators nahi the.** TS ne unhe khud implement kiya (enums, namespaces, parameter properties, decorators). Baad me JS ne classes, modules, private fields (`#`) standard kiye, aur TS ke purane versions "legacy" ban gaye.
- **Decorators**: Angular (AtScript) ki demand par experimental implementation aayi, TC39 proposal baar-baar badla, aur 2023 me TS 5.0 ne naya (stage 3) version implement kiya.
- **Type stripping ecosystem**: Node/esbuild/Babel/Deno/Bun sirf types hata sakte hain, code generate nahi kar sakte (aur karna bhi nahi chahte). Isliye "erasable subset" ek natural boundary ban gayi.
- **`using`**: JS me deterministic cleanup ka standard tareeka nahi tha (`try/finally` boilerplate). C#/Python/Java ke patterns se inspired proposal.
- **`useDefineForClassFields`**: ES standard ne class fields ko Define semantics diye, TS ko apna purana Set behavior badalna pada.

### 3. Internal Working & Execution Flow

- **Enum emit**: transformer enum declaration ko IIFE me convert karta hai jo object par properties assign karta hai. Numeric enums me `E[E["A"] = 0] = "A"` pattern reverse mapping banata hai. `const enum` ke usage sites me checker value resolve karke literal inline karta hai (cross-file info chahiye, isliye per-file tools ye nahi kar paate).
- **Parameter properties**: constructor body ke start me (super() ke baad, derived class me) `this.x = x` statements insert hote hain. Ye order field initializers ke saath interplay karta hai (define-semantics ke saath ordering subtle ho sakti hai).
- **Class fields**: `target >= ES2022` aur `useDefineForClassFields` true ho to native class fields emit hote hain. Warna constructor me assignments.
- **Legacy decorators**: `__decorate` helper call, class definition ke baad chalta hai (static initialization time). `emitDecoratorMetadata` ke saath `__metadata("design:paramtypes", [...])` calls emit hote hain jo constructor/method types ko runtime reference me badal dete hain, isliye **type ko value ki tarah import hona zaroori hai** (isi se `isolatedModules`/`verbatimModuleSyntax` ke saath TS1272 jaisi conflicts aati hain, 4.2).
- **Standard decorators**: decorator function class definition ke time chalte hain, `context` object ke saath. Method decorators replacement function return karte hain, `addInitializer` instance/class initialization time par callbacks chalata hai.
- **`using`**: transformer block ko try/catch/finally me wrap karta hai, resources ka stack maintain karta hai (target < ESNext me helper functions: dispose errors ko `SuppressedError` me combine karna), aur scope exit par reverse order me dispose karta hai.
- **`isolatedModules` + enums**: `export enum` theek hai (file ke andar hi), lekin ambient `const enum` import (declaration file se) per-file tool resolve nahi kar sakta.

### 4. ASCII Diagrams

```
 Erasable boundary
   ┌─────────────── ERASABLE (strip-friendly) ───────────────┐
   │ types · interfaces · generics · `as` · `satisfies`      │
   │ declare · abstract · override · type-only namespace     │
   └──────────────────────────────────────────────────────────┘
   ┌─────────────── NON-ERASABLE (code generate) ─────────────┐
   │ enum · const enum · namespace(values) · param properties │
   │ import = require · legacy decorators (+metadata)         │
   └──────────────────────────────────────────────────────────┘
   erasableSyntaxOnly: second box = compile error
```
```
 Numeric enum runtime object
   enum Dir { Up, Down }   →  { 0:'Up', 1:'Down', Up:0, Down:1 }
   Object.values(Dir)      →  ['Up','Down',0,1]      ← reverse mapping leaks
   string enum Color       →  { Red:'RED', Blue:'BLUE' }   (no reverse map)
```
```
 Class field: [[Set]] vs [[Define]]
   class Base    { value; constructor(){ this.value = 'from-base' } }
   class Derived extends Base { value!: string }     // redeclare, no initializer
   useDefineForClassFields=true  → Derived.value = undefined  (field defined AFTER super())
   `declare value: string`       → no emit, 'from-base' safe
```
```
 `using` lifecycle
   { using a = open('A');  using b = open('B');  work(); throw ... }
        └──────── scope exit (even on throw): b[Symbol.dispose]() → a[Symbol.dispose]()
```

### 5. Production-Grade Code Examples

**(a) Enum lab + erasable replacement**

```ts
enum Dir { Up, Down }                         // numeric
enum Color { Red = 'RED', Blue = 'BLUE' }     // string

// Numeric enum emit (concept):
// var Dir; (function (Dir) { Dir[Dir["Up"] = 0] = "Up"; Dir[Dir["Down"] = 1] = "Down"; })(Dir || (Dir = {}));

console.log(Dir[0]);                          // 'Up'   → reverse mapping
console.log(Object.values(Dir));              // ['Up', 'Down', 0, 1]   ← gotcha
console.log(Object.values(Color));            // ['RED', 'BLUE']

declare const n: number;
const d1: Dir = n;                            // ✅ non-literal number allowed (hole, 4.7)
// @ts-expect-error  TS ≥ 5.0: out-of-domain literal error
const d2: Dir = 42;
// @ts-expect-error  string enum: plain string literal assign nahi hota
const c1: Color = 'RED';

// ✅ Erasable alternative (4.6 recap): as const object + derived union
export const Direction = { Up: 'up', Down: 'down' } as const;
export type Direction = (typeof Direction)[keyof typeof Direction];   // 'up' | 'down'
export const directions = Object.values(Direction);                   // ['up', 'down'] (clean)
export const isDirection = (x: unknown): x is Direction =>
  typeof x === 'string' && (directions as readonly string[]).includes(x);
```
Wire/DB values ke liye string-literal unions ya const objects better hain: serialize-friendly, no reverse mapping, erasable.

**(b) `const enum` jaal**

```ts
// lib/colors.d.ts  (library ship karti hai)
export declare const enum Level { Info = 0, Error = 1 }

// app/main.ts  (esbuild/SWC/Babel se transpile hota hai)
import { Level } from 'lib/colors';
console.log(Level.Info);
// tsc (full program): 0 inline ho jata hai.
// per-file transpiler: `Level` runtime object chahiye jo exist hi nahi karta → ReferenceError / wrong output
// isolatedModules: ambient const enum use par error deta hai.
```
Rule: libraries me `const enum` public API me kabhi mat do. Apps me bhi default policy: enum hi mat use karo (const object + union).

**(c) Parameter properties vs erasable DI-friendly class**

```ts
interface OrdersRepo { find(id: string): Promise<unknown> }
interface Logger { info(msg: string): void }

// Non-erasable shortcut (Nest/Angular me aam)
export class OrdersService {
  constructor(private readonly repo: OrdersRepo, private readonly log: Logger) {}
}

// Erasable equivalent: explicit ES private fields
export class OrdersService2 {
  readonly #repo: OrdersRepo;
  readonly #log: Logger;
  constructor(repo: OrdersRepo, log: Logger) {
    this.#repo = repo;
    this.#log = log;
  }
  async get(id: string) {
    this.#log.info(`get ${id}`);
    return this.#repo.find(id);
  }
}
```
Framework DI decorators ke saath `#private` fields tests me mock karna mushkil ho sakta hai. Framework-specific code me parameter properties theek hain; shared/library/script code me erasable style.

**(d) Class field semantics aur `declare`**

```ts
class Base {
  value: string;
  constructor() { this.value = 'from-base'; }
}

class Derived extends Base {
  value!: string;                 // useDefineForClassFields (ES2022+): `value;` field emit → super() ke baad undefined
}
class Derived2 extends Base {
  declare value: string;          // ✅ type-only redeclaration, kuch emit nahi
}

console.log(new Derived().value);   // undefined  (define semantics)
console.log(new Derived2().value);  // 'from-base'
```
Isi category me: `useDefineForClassFields: false` rakhna legacy ORMs/decorators ke saath kabhi-kabhi zaroori hota hai (TypeORM entities). Ye team ka explicit decision hona chahiye.

**(e) `private` vs `#private` runtime reality**

```ts
class Wallet {
  private secret = 's3cr3t';          // compile-time only
  #pin = 1234;                        // runtime-enforced
  hasPin(p: number) { return p === this.#pin; }
}
const w = new Wallet();
// w.secret;                          // ❌ compile error
console.log(w['secret']);             // 's3cr3t'  ← bracket notation TS ka known escape hatch, compile bhi hota hai
console.log((w as any).secret);       // 's3cr3t'
console.log((w as any).pin);          // undefined — #pin ko property se access hi nahi kiya ja sakta
```
Secrets (keys/tokens) ko class `private` me rakhna "security" nahi hai. `#private` bhi debugger/heap snapshot/serialization se bachne ka guarantee nahi (→ 1.9, 11.x).

**(f) Standard decorators (TS ≥ 5.0, `experimentalDecorators` OFF)**

```ts
function logged<This, Args extends unknown[], Return>(
  target: (this: This, ...args: Args) => Return,
  context: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => Return>,
) {
  const name = String(context.name);
  return function (this: This, ...args: Args): Return {
    console.log(`→ ${name}`, args);
    try {
      return target.call(this, ...args);
    } finally {
      console.log(`← ${name}`);
    }
  };
}

function bound<This extends object, Args extends unknown[], Return>(
  target: (this: This, ...args: Args) => Return,
  context: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => Return>,
) {
  context.addInitializer(function (this: This) {
    Reflect.set(this, context.name, target.bind(this));   // har instance par bound copy
  });
}

class Svc {
  name = 'svc';
  @logged
  greet(who: string) { return `hi ${who} from ${this.name}`; }

  @bound
  onClick() { return this.name; }
}

const s = new Svc();
const handler = s.onClick;
console.log(handler());           // 'svc': `this` bound hai
```
Legacy vs standard ke code shape alag hain: legacy `(target, key, descriptor)`, standard `(value, context)`. Ek hi decorator function dono me chalane ki umeed mat rakho.

**(g) `using` aur `DisposableStack`**

```ts
// tsconfig: "lib": ["esnext"] (ya es2025 + esnext.disposable). Runtime par Symbol.dispose chahiye (engine ya polyfill).
class FileLock implements Disposable {
  #released = false;
  constructor(readonly path: string) { console.log('lock', path); }
  [Symbol.dispose]() {
    if (this.#released) return;                // idempotent dispose
    this.#released = true;
    console.log('unlock', this.path);
  }
}

function run() {
  using lock = new FileLock('/tmp/a.lock');
  throw new Error('boom');                     // lock phir bhi release hoga
}

class DbConn implements AsyncDisposable {
  async [Symbol.asyncDispose]() { await this.close(); }
  async close() { console.log('db closed'); }
}
async function query() {
  await using conn = new DbConn();             // async cleanup
  return 'rows';
}

// Listeners/timers ka grouped cleanup (2.10 ke cleanup contract ka language-level version)
function mount(el: HTMLElement) {
  const stack = new DisposableStack();
  const ac = new AbortController();
  el.addEventListener('click', () => console.log('click'), { signal: ac.signal });
  stack.defer(() => ac.abort());               // listener removal
  const id = setInterval(() => console.log('tick'), 1000);
  stack.defer(() => clearInterval(id));
  return stack;                                // caller: using s = mount(el) ya s.dispose()
}
```
Dhyan: `DisposableStack` runtime par bhi exist hona chahiye. Old engines/React Native Hermes jaise targets par availability aur polyfills verify karo. (Is example me `constructor(readonly path: string)` ek parameter property hai, jo `erasableSyntaxOnly` me error dega. Erasable policy wale package me explicit field use karo.)

**(h) Erasable policy enforce karna**

```jsonc
// tsconfig.json (backend scripts / shared packages)
{
  "compilerOptions": {
    "erasableSyntaxOnly": true,        // enum / runtime namespace / parameter properties / import= → error
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "module": "nodenext",
    "target": "esnext"
  }
}
```
```bash
# Same files ko Node se seedha chalana (type stripping): type-check alag, run alag
npx tsc --noEmit && node src/main.ts
```
Nest/Angular apps jahan decorators + metadata core hain, wahan ye flag nahi lagega. Policy **per-package** rakho (scripts/shared libs strict-erasable, framework apps legacy-compatible).

### 6. Real Enterprise Production Scenarios

- **NestJS/TypeORM/Angular services**: legacy decorators + metadata + parameter properties, `useDefineForClassFields` kabhi-kabhi false. TS 7/standard decorators migration ek real roadmap item hai (framework release notes follow karo).
- **Shared libraries consumed by Vite/esbuild**: `const enum` ya runtime namespaces publish karna consumers ko tod deta hai.
- **Node scripts/CLIs (`node script.ts`)**: erasable subset me likhne se build step khatam; enum/parameter-property aate hi "ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX"-type failure.
- **DB/API enums**: numeric enum values DB me store hone par reorder karne se data corrupt hota hai. String literal unions/const objects.
- **Resource leaks**: DB connections/locks/streams jo `finally` blocks me manually release hote the. `using`/`await using` se cleanup language-level guarantee.
- **React cleanup**: effect cleanup + listeners + AbortController; `DisposableStack` UI frameworks me abhi mostly non-React-specific utilities me use hota hai (→ 5.x).
- **Entity classes me `value!: string` redeclare**: define semantics ke baad data `undefined` aane ka production bug (ORM hydration order).
- **`private` fields me secrets**: security review me flag, kyunki runtime par readable hain.

### 7. Common Implementation Mistakes

- Numeric enum ko DB/API wire format banana, ya `Object.values(Enum)` se list banana (reverse mapping).
- Library public API me `const enum` ya runtime `namespace`.
- Derived class me field redeclare (`!`) bina `declare` ke (define semantics).
- TS `private` ko security feature samajhna.
- Legacy aur standard decorators ko mix karna, `emitDecoratorMetadata` ko standard decorators ke saath enable karna (compatible nahi).
- Type-only imports ko decorated constructor params me bina value import ke use karna (TS1272 / DI token undefined).
- `using` use karke runtime par `Symbol.dispose` support check na karna.
- Dispose methods ko idempotent na banana, ya dispose me throw karna jo original error ko mask kare (`SuppressedError` semantics).
- `erasableSyntaxOnly` enable karna bina yeh dekhe ki framework decorators/parameter properties par depend karta hai.
- Node type stripping me enums/decorators chalane ki koshish.

### 8. Performance Implications

- **Enums**: runtime IIFE object bundle me jaata hai. Tree-shaking IIFE patterns me bundlers par depend karta hai (const object + union simpler to optimize). `const enum` inlining zero runtime cost, lekin tooling issues.
- **Decorators**: legacy `__decorate` ya standard wrappers har call par extra function layer. Hot paths me measure karo. `reflect-metadata` global metadata store memory/startup cost badhata hai (bahut classes wale Nest apps me boot time).
- **Class fields**: native `#private` fields V8 me fast. `target < ES2022` par WeakMap-based downlevel slower aur bigger.
- **`using`**: try/finally + stack records ka chhota overhead. Downlevel helpers bundle size badhate hain. Resource-correctness ka fayda cost se zyada hai.
- **Parameter properties**: negligible.
- **`useDefineForClassFields`**: define semantics ki tulna me set semantics ka perf farak practical me nahi dikhta; correctness/compat decision hai.
- Build side: non-erasable syntax per-file transpilers ke liye aur kaam (enum transform), Node type stripping ke liye impossible.

### 9. Security Implications

- **`private` ≠ secret** (5.e). `#private` runtime-enforced hai lekin memory dump/debugger se bachata nahi. Secrets ko code me rakhna hi galat hai (env/secret manager, → 11.x).
- **Decorators arbitrary code hain**, class definition time par chalte hain. Third-party decorator libraries supply-chain surface hain. Decorator-based authorization (`@Roles('admin')`, guards) tabhi safe hai jab **default-deny** ho: decorator missing = access denied, na ki allowed.
- **Validation decorators** (`class-validator`) *runtime* validation karte hain (types ke ulat), lekin tabhi jab pipeline sahi configure ho (whitelist/forbid unknown properties, 4.7 mass assignment).
- **`reflect-metadata`** global polyfill hai (`Reflect` ko extend karta hai). Metadata me type names/param info runtime par accessible hota hai, sensitive naming conventions leak ho sakti hain (minor).
- **Enums reverse mapping** internal names expose karta hai agar enum object API response me serialize ho jaye.
- **`using`/`await using`** availability aur correctness ke liye security-positive hai: locks/handles/connection leaks DoS ka rasta hote hain.
- **Node type stripping** security note: Node `node_modules` ke andar TS files process nahi karta, taaki packages TS source publish na karein, jo supply chain surface kam karta hai.
- **Build-time code execution**: ts-node/tsx/loaders aur decorator metadata emit tools CI par arbitrary code chala sakte hain, untrusted PRs ke liye sandbox.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Named constants | const object + union / string-literal union / `enum` | Erasable & serializable vs enum's runtime reverse map |
| DI metadata | Legacy decorators + metadata / explicit tokens / factory functions | Magic & Nest-compatible vs explicit & erasable |
| Class cleanup | `using` / try-finally / callbacks / framework lifecycle | Language-level vs manual; runtime support needed |
| Private data | `#private` / closures / WeakMap / TS `private` | Runtime enforcement vs compile-only |
| Namespacing | ES modules / type-only namespace / `namespace` | Modules are the standard |
| Decorators future | Standard decorators / legacy / explicit wrappers (HOFs) | Standard: no param decorators, no metadata; legacy: ecosystem-compatible |
| Run TS | Node strip / tsx / bundler | Erasable-only vs full TS support |

### 11. Best Practices & When NOT to Use Them

- **Default policy**: erasable TS. Enums → const objects/unions. Namespaces → modules. Parameter properties → framework code me hi.
- Decorator-heavy frameworks (Nest/Angular/TypeORM) me legacy flags **ek jagah documented**, aur upgrade path ke liye framework roadmap track.
- `declare` for type-only field redeclaration; `#private` for real privacy.
- `using` for deterministic cleanup jahan runtime support confirmed ho; dispose idempotent.
- Public library APIs me enums/const enums/runtime namespaces avoid.
- **Kab NOT**: `erasableSyntaxOnly` DI-heavy backends par; `using` un runtime targets par jahan polyfill unreliable; standard decorators migrate karna jab framework abhi legacy requires; const enums ke performance claims par decision lena.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "TypeScript is mostly erasable, but a handful of features generate runtime code: enums, namespaces with values, parameter properties, import-equals, and legacy decorators with metadata. That matters more now because Node's type stripping, esbuild and other per-file tools can remove annotations but can't generate code, and TypeScript has an erasableSyntaxOnly flag that turns those features into errors. My default is to avoid enums, using a const object plus a derived union, which is serializable, iterable and has no reverse-mapping surprises. I never ship const enums in library APIs, because per-file transpilers can't inline them. I also watch class field semantics: with ES2022 targets, useDefineForClassFields makes a redeclared field in a subclass reset the value to undefined after super, so I use declare for type-only redeclarations. TypeScript's private is compile-time only and bracket access bypasses it, so real privacy means hash-private fields, and secrets never belong in class state anyway. Decorators come in two incompatible flavours: the legacy experimental implementation, used by NestJS, TypeORM and class-validator with parameter decorators and emitted metadata, and the standard TC39 decorators from TypeScript 5, which have no parameter decorators and no metadata emit, so I treat migration as a framework-level decision and verify what TypeScript 7 supports before committing. Finally, I like using declarations for deterministic cleanup of locks, connections and listeners, as long as the runtime has Symbol.dispose. In practice I set the policy per package: strictly erasable for scripts and shared libraries, and legacy-compatible only in the framework apps that need it."

**Likely follow-ups**: *Why are enums controversial? What is `erasableSyntaxOnly` and why does it exist? Legacy vs standard decorators? Why doesn't `emitDecoratorMetadata` work with standard decorators? What does `useDefineForClassFields` change? `private` vs `#private`? What does `using` compile to and when is it safe to use?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Enums", "Namespaces", "Decorators" (legacy), "Classes"; TSConfig: `experimentalDecorators`, `emitDecoratorMetadata`, `useDefineForClassFields`, `erasableSyntaxOnly`, `verbatimModuleSyntax`
- Release notes: 5.0 (decorators, enums), 5.2 (`using`, decorator metadata), 5.8 (`erasableSyntaxOnly`)
- TC39 proposals: decorators, explicit resource management
- Node.js docs: "Modules: TypeScript" (type stripping limits)
- NestJS / TypeORM / Angular release notes for decorator-mode roadmap; typescript-go `CHANGES` notes for TS 7 behaviour differences

---

## 4.9 Modules, Declaration Files, Augmentation, Library Authoring, `exports` & Dual Packages

### 1. Detailed Conceptual Explanation

4.2 me module resolution aaya tha (consumer ki taraf). Ab **producer ki taraf**: tum types kaise publish karte ho, third-party untyped code kaise type karte ho, global/module types kaise extend karte ho, aur library kaise ship karte ho jo Node, bundlers aur TS sab me sahi chale.

**Script vs module (sabse classic gotcha)**: TS file me top-level `import` ya `export` hai to wo **module** hai (apna scope). Nahi hai to **script** (global scope). Isiliye:
- `declare global { ... }` sirf **module** file me kaam karta hai. Fix: file me `export {}` daal do.
- Do script files me same top-level naam conflict karte hain (global scope).
- `moduleDetection` option (`auto` default; `force` har file ko module maanta hai) is behavior ko control karta hai.

**Import/export syntax toolkit**:
- `import type { X } from`, `import { type X }`, `export type { X }`, `export type * from './x'` (TS 5.0).
- `export *` re-exports values (aur types); `import * as ns`.
- **Import attributes**: `import data from './x.json' with { type: 'json' }` (TS 6 me `assert {}` deprecated, `with {}` use karo).
- Dynamic `import('./x')` ka type `Promise<typeof import('./x')>`.
- **`esModuleInterop`/`allowSyntheticDefaultImports`**: TS 6 me dono ab hamesha safe behavior par hain (default `true`, `false` deprecated), isliye `import express from 'express'` CJS packages ke saath kaam karta hai.
- **`export =`** (CJS single export) aur `export as namespace Foo` (UMD global declaration): purane libs ke `.d.ts` me milte hain.

**Declaration files (`.d.ts`)**: sirf types, koi runtime code nahi.
- **Ambient module declarations**: `declare module 'untyped-lib' { export function f(x: string): number }`. **Wildcard**: `declare module '*.css'` / `'*.svg'` asset imports ke liye. TS 6 me `noUncheckedSideEffectImports` default true hone se `import './x.css'` ke liye aisi declaration (ya setting off) chahiye hoti hai.
- **`declare global`**: global scope extend (e.g., `Window`, `ImportMeta`/`ImportMetaEnv`).
- **Module augmentation**: existing module ke types extend karna (interface merging): `declare module 'express-serve-static-core' { interface Request { user?: AuthUser } }`. Augmentation file me kam se kam ek top-level import/export hona chahiye (module bane), aur module path **exactly** wahi jo type define karta hai (express ke case me `express-serve-static-core`, `express` nahi).
- **Triple-slash directives**: `/// <reference types="vite/client" />`, `/// <reference lib="esnext" />`. Modern code me `tsconfig.types` ya imports prefer.
- **`typeRoots`/`types`** (4.2): global `@types` auto-include control. TS 6 default `types: []`.

**Declaration emit** (library author ke liye): `declaration: true` har `.ts` se `.d.ts` banata hai.
- `declarationMap`: "Go to definition" source par jaye.
- `emitDeclarationOnly`: JS bundler banaye, TS sirf types.
- `stripInternal`: `/** @internal */` members `.d.ts` se hata do.
- **`isolatedDeclarations`** (4.1): per-file, checker ke bina emit, parallel/fast.
- **Error TS2742** ("The inferred type of X cannot be named without a reference to Y"): exported value ka inferred type kisi non-exported/indirect dependency ke type par depend karta hai. Fix: explicit annotation ya type import.
- Declaration emit **inferred types ko expand** kar sakta hai (huge, unreadable `.d.ts`). Public API par explicit types likho.

**`package.json` ka type-related contract**:

- **`exports`**: modern entry-point map. Conditions: `types`, `import`, `require`, `default` (plus custom). **Order matters**: first match wins, isliye `types` **hamesha pehle** (har condition ke andar).
- **Legacy fields**: `main`, `module`, `types`/`typings`. `moduleResolution: node10` (deprecated, 4.2) inhe padhta hai, `nodenext`/`bundler` `exports` ko priority dete hain.
- **`typesVersions`**: TS version-specific `.d.ts` mapping (legacy-resolution subpaths ke liye bhi use hota tha).
- **`files`**: publish allow-list. **`sideEffects`**: bundlers ko tree-shaking hint.
- **`imports` field**: package-internal aliases (`#internal/*`, aur TS 6 me `#/` prefix bhi supported hai nodenext/bundler resolution me).

**Dual package (ESM + CJS)** ke problems:
1. **Types ko format ke hisaab se alag chahiye**: ESM consumer ko `.d.mts`/`.d.ts` (jahan `type: module`), CJS consumer ko `.d.cts`. Ek hi `.d.ts` dono ke liye galat ho sakti hai ("**Masquerading as CJS/ESM**" problem: TS ko lagta hai module CJS hai jabki runtime me ESM).
2. **Dual package hazard**: ek hi process me app ESM copy aur dependency CJS copy dono load kar de to **do alag module instances** (singletons/state/`instanceof`/context duplicate).
3. **Ecosystem trend**: ESM-only libraries ban rahi hain. Node ab `require(esm)` support karta hai (naye releases me default; exact versions verify karo), jisse dual publishing ka need kam hua hai.

**Tools**: `@arethetypeswrong/cli` (`attw`): types resolution check, `publint`: package.json sanity, **API Extractor** (public API report + `.d.ts` rollup), **Changesets** (versioning), `tsup`/`tsdown`/`unbuild`/Rollup+dts plugin (bundle + d.ts), plain `tsc`.

**Untyped JS dependencies**: pehle `@types/x` dekho (DefinitelyTyped), warna chhoti ambient declaration likho, ya `allowJs`+`checkJs`. `declare module '*'` (sab kuch any) type-safety ka end hai, avoid.

**`@types/react` duplication**: monorepo me multiple versions install ho jaye to "JSX element type does not have any construct or call signatures" jaise confusing errors. Fix: lockfile/overrides se single version.

**TS 7 impact on library tooling**: API Extractor, typedoc, ts-morph, dts-bundle tools compiler API par depend karte hain. 7.0 stable ke saath programmatic API nahi aayi (7.1 me nayi API expected), aur TS 6 side-by-side chalane ka path diya gaya hai. Ek third-party scanner bhi ts-morph, typedoc aur type-aware typescript-eslint jaise tools ko is gap ke affected examples ke taur par list karta hai.

### 2. Why the Concept Exists

- **JS ecosystem ka bada hissa untyped hai**; `.d.ts` ek *sidecar* describe karta hai bina source badle.
- **`@types` / DefinitelyTyped** community-maintained types ka centralized model bana.
- **Module augmentation / interface merging** isliye ki frameworks (Express, Vite, Vue, Jest matchers) users ko extension points dete hain jo user-land me type-safe hon.
- **`exports` map**: encapsulation (internal files ko deep-import se bachana), conditional entry points (import vs require, browser vs node), aur **ESM/CJS coexistence**.
- **Dual package complexity** Node ke ESM transition ki wajah se aayi: do module systems ek hi registry me aa gaye.

### 3. Internal Working & Execution Flow

1. Import `lib` par resolution `exports` (nodenext/bundler) ya legacy fields (node10) me chalta hai. TS conditions: `types`, phir `import` ya `require` (importing file ke format ke hisaab se), `default`, aur `customConditions`.
2. Resolved file `.d.ts` (ya `.ts`/`.js` with `allowJs`) hoti hai. Agar package me types nahi hain to TS `@types/lib` try karta hai.
3. `.d.ts` files **program me aati hain** aur checker unhe parse+bind karta hai. `skipLibCheck` sirf unki *internal consistency checks* skip karta hai, parsing/binding nahi.
4. **Ambient declarations** global symbol table me merge hoti hain. Module augmentations target module ke symbol table me merge hoti hain (same module identity resolve hone par).
5. **Declaration emit** ek **printer** hai: exported declarations ke types (inferred ya annotated) text me likhta hai, non-exported types ko reference karna ho to error TS2742/TS4xxx deta hai.
6. **`isolatedDeclarations`** me emit sirf syntax par based hota hai, isliye har exported symbol ka type annotation se **syntactically** nikal aana chahiye.
7. **Publish time**: `files` allow-list se tarball banta hai, `exports` runtime resolution decide karta hai, consumer ka TS `exports` + `types` condition se `.d.ts` dhoondta hai. Do alag resolutions (runtime vs types) align hone zaroori hain, warna "types kuch aur batate hain, runtime kuch aur".

### 4. ASCII Diagrams

```
 Script vs module
   a.ts:  const x = 1            → SCRIPT  (global scope; conflicts with other scripts)
   b.ts:  const x = 1; export {} → MODULE  (own scope; `declare global` allowed)
```
```
 `exports` resolution (consumer: TS nodenext, file = ESM)
 "exports": {
   ".": {
     "import":  { "types": "./dist/index.d.ts",  "default": "./dist/index.js"  },   ◄── chosen (importing file is ESM)
     "require": { "types": "./dist/index.d.cts", "default": "./dist/index.cjs" }
   }
 }
 Order: condition list top→bottom, first match wins; "types" ALWAYS before "default" inside each branch
```
```
 Dual package hazard
   app (ESM) ──import──► lib/index.js   (instance A: state = {…})
   plugin (CJS) ─require─► lib/index.cjs (instance B: state = {…})   ← alag copy
   A.instance !== B.instance  ⇒ singleton/context/instanceof mismatch
```
```
 Declaration emit pipeline
   src/*.ts ──tsc (declaration)──► dist/*.d.ts ──(optional rollup / API Extractor)──► index.d.ts
        │ TS2742: inferred type refers to something unexportable → annotate/export it
        └ isolatedDeclarations: every export must be annotated (fast per-file emit)
```

### 5. Production-Grade Code Examples

**(a) Ambient types, augmentation, globals (app-side `types/` folder)**

```ts
// types/assets.d.ts  → script file (no imports): global wildcard declarations
declare module '*.css' {
  const classes: Readonly<Record<string, string>>;    // CSS Modules
  export default classes;
}
declare module '*.svg' {
  const url: string;
  export default url;
}
```
```ts
// types/express.d.ts  → MODULE file (export {} zaroori) for augmentation
import type { AuthUser } from '../src/auth/types';

declare module 'express-serve-static-core' {          // exact module jahan Request define hota hai
  interface Request {
    user?: AuthUser;                                  // ⚠️ yeh claim hai, auth middleware actually set kare
  }
}
export {};
```
```ts
// types/env.d.ts → Vite env typing (module file)
interface ImportMetaEnv {
  readonly VITE_API_URL: string;                      // sirf VITE_ prefix wale client me expose hote hain (secrets nahi!)
}
interface ImportMeta { readonly env: ImportMetaEnv }

// types/globals.d.ts → global augmentation from a module file
export {};
declare global {
  interface Window { __APP_VERSION__: string }
}
```
Aur `tsconfig.include` me `types` folder aana chahiye (4.2). `req.user?: AuthUser` jaisi augmentation sirf compile-time claim hai: middleware ne user set kiya ya nahi, types nahi batate.

**(b) Library `package.json` (ESM+CJS dual, types sahi branch me)**

```jsonc
{
  "name": "@acme/ui-utils",
  "version": "1.0.0",
  "type": "module",
  "sideEffects": false,
  "files": ["dist"],                                   // allow-list: .env, src maps with secrets bahar
  "exports": {
    ".": {
      "import":  { "types": "./dist/index.d.ts",  "default": "./dist/index.js"  },
      "require": { "types": "./dist/index.d.cts", "default": "./dist/index.cjs" }
    },
    "./package.json": "./package.json"
  },
  "main": "./dist/index.cjs",                          // legacy fallbacks (node10 / old bundlers)
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsup src/index.ts --format esm,cjs --dts --clean",
    "check:pkg": "publint && attw --pack . --profile node16"
  },
  "devDependencies": { "tsup": "^8.0.0", "publint": "*", "@arethetypeswrong/cli": "*" }
}
```
`tsup --dts` ESM ke liye `.d.ts` aur CJS ke liye `.d.cts` generate karta hai (apne tool version me verify karo). `tsup` internally TS compiler API use karta hai, isliye TS 7 migration me tool ka TS-6 compatibility dekho (4.1, aliases).

**(c) CI: package type-resolution gate**

```bash
npm pack --dry-run                      # tarball me kya jayega
npx publint                             # package.json / exports sanity
npx attw --pack . --profile node16      # ESM/CJS types resolution problems (masquerading etc.)
```
```powershell
# Windows PowerShell: wahi commands; `attw --pack .` tarball banata hai, antivirus/file-lock issues me temp dir check karo
npx publint; if ($LASTEXITCODE -eq 0) { npx attw --pack . --profile node16 }
```
Ye gate consumers ke "works on my machine, types broken in yours" bugs ko publish se pehle pakadta hai.

**(d) Declaration emit pitfalls: TS2742 aur `isolatedDeclarations`**

```ts
// store.ts (library)
import { createStore } from 'some-store-lib';

// ❌ TS2742 jaisa error: inferred type internal dependency ke type par depend karta hai jo public nahi
export const store = createStore({ count: 0 });

// ✅ Public type explicit karo (aur use library ke exported type se banao)
import type { Store } from 'some-store-lib';
export const store2: Store<{ count: number }> = createStore({ count: 0 });

// isolatedDeclarations: exported function ka return type bhi annotate karo
export function makeCounter(): { inc(): number } {
  let n = 0;
  return { inc: () => ++n };
}
```
Library ka public API **explicit types** me hona chahiye: `.d.ts` chhoti, stable aur reviewable (API Extractor report me diff dikhta hai).

**(e) Untyped dependency ko chhoti `.d.ts` se wrap karna**

```ts
// types/legacy-chart.d.ts
declare module 'legacy-chart' {
  export interface ChartOptions { width: number; height: number; theme?: 'light' | 'dark' }
  export class Chart {
    constructor(el: HTMLElement, opts: ChartOptions);
    render(data: ReadonlyArray<{ x: number; y: number }>): void;
    destroy(): void;
  }
}
// Sirf wahi surface type karo jo tum use karte ho; baaki ko mat chhedo.
// ❌ declare module 'legacy-chart';   // (shorthand = sab `any`) type-safety khatam
```

**(f) Barrel files: kya karein**

```ts
// ❌ shared/index.ts (barrel): har import pura graph load karwata hai, circular deps, slow checker + bundler
export * from './date';
export * from './money';
export * from './http';         // sirf `formatMoney` chahiye tha, http bhi aa gaya

// ✅ Subpath exports (library) / direct imports (app)
// package.json: "exports": { "./money": {...}, "./date": {...} }
import { formatMoney } from '@acme/shared/money';

// Types ke liye barrel acceptable: type-only re-exports erase ho jate hain
export type * from './types';   // TS ≥ 5.0
```

**(g) Dual-package hazard ka lab aur mitigations**

```ts
// lib/state.ts: singleton registry
const registry = new Map<string, unknown>();
export const register = (k: string, v: unknown) => registry.set(k, v);
export const get = (k: string) => registry.get(k);

// ESM consumer: import { register } from '@acme/lib'   → dist/index.js     (instance A)
// CJS consumer: require('@acme/lib').get('x')          → dist/index.cjs    (instance B → registry khali!)

// Mitigations:
// 1) ESM-only publish (+ consumers ke liye require(esm) support, Node version verify karo)
// 2) Shared state ko ek hi CJS file me rakho jo dono entry points import karte hain
// 3) Stateless library design: singletons/instanceof checks avoid, `Symbol.for('acme.registry')` jaisa global key
const KEY = Symbol.for('acme.registry');                        // globalThis-based singleton: dono copies same object
const g = globalThis as { [KEY]?: Map<string, unknown> };
export const sharedRegistry: Map<string, unknown> = (g[KEY] ??= new Map());
```
`Symbol.for` + `globalThis` ek pragmatic mitigation hai (React-style context libraries me common), lekin version skew ke saath different shapes ka risk rehta hai.

**(h) Monorepo: single `@types/react`**

```jsonc
// root package.json (npm)
{ "overrides": { "@types/react": "19.x", "@types/react-dom": "19.x" } }
// pnpm: "pnpm": { "overrides": { "@types/react": "19.x" } }   // yarn: "resolutions"
```
Dono ke baad `npm ls @types/react` / `pnpm why @types/react` se single version confirm karo. Exact major apne React version ke hisaab se.

### 6. Real Enterprise Production Scenarios

- **Internal design system as npm package**: consumers me Vite, Next, Jest (CJS), aur Storybook sab. `exports` map galat ho to ek environment me runtime fail, doosre me types fail.
- **Express/NestJS `req.user` augmentation** jo middleware ke bina `undefined` rehta hai aur handlers `req.user!.id` se crash karte hain (type ne jhooth bola).
- **Vite env typing**: `VITE_` prefix wale env vars client bundle me embed hote hain. "Secrets" ko `ImportMetaEnv` me type kar dena security incident ban sakta hai.
- **Untyped legacy widget libs**: chhoti ambient `.d.ts` se incremental typing, `declare module '*'` shortcut se nahi.
- **Version skew**: app aur plugin ki `@types/react` alag major → impossible-lagne wale JSX errors.
- **Barrel-file regressions**: ek `index.ts` ne poore design system ko har page ke bundle/typecheck me kheench liya, editor lag.
- **Dual-package incidents**: auth/context singleton do copies me bat gaya (login state "gayab").
- **TS 7 migration**: API Extractor/typedoc/ts-morph-based docs/codegen pipelines ko TS 6 alias chahiye.
- **Publishing mistakes**: `files` allow-list ke bina `.env`, sourcemaps (with `sourcesContent`) npm par chale gaye.

### 7. Common Implementation Mistakes

- `declare global` ko script file me likhna (kaam nahi karta) / `export {}` bhoolna.
- Module augmentation me galat module path (`express` ki jagah `express-serve-static-core`) ya augmentation file `include` se bahar.
- `"types"` condition ko `exports` me `default`/`import` ke **baad** rakhna.
- Ek hi `.d.ts` ko ESM aur CJS dono ke liye share karna.
- `main`/`types` legacy fields hi rakhna, `exports` map na dena (deep imports unprotected).
- `declare module 'x';` shorthand (sab `any`) ko permanent solution banana.
- Public API me inferred types, `export *` se internals leak.
- Barrel files har jagah.
- `skipLibCheck: true` par library apni `.d.ts` check na karna.
- `@types/*` ko `dependencies` me rakhna jab consumers ko types chahiye hi nahi (ya ulta: public API kisi type package par depend karti ho aur wo `dependencies` me na ho).
- `files` allow-list na dena, aur `npm pack --dry-run` na dekhna.
- Dual package me stateful singletons.

### 8. Performance Implications

- **Types ki cost consumers bharte hain.** Library ki heavy generic `.d.ts` har consumer ke checker time me jaati hai. Public types simple rakho, explicit annotations (+ `isolatedDeclarations`) do.
- **Barrel files** TS ko saare re-exported modules resolve karne par majboor karte hain (checker aur editor), aur bundlers ko tree-shaking me mushkil (side-effect analysis).
- **`skipLibCheck`** app builds me bada win. **`types: []`** (4.2) global `@types` load kam karta hai.
- **`declaration` emit** ka cost: `isolatedDeclarations` + fast emitters parallel/faster; classic path checker par depend karta hai.
- **Dual packages** bundle size duplicate kar sakte hain (dono copies load ho jayein). ESM-only + `sideEffects:false` + subpath exports bundle chhota rakhte hain.
- **Project references / source-resolving custom conditions** monorepo me dev loop fast rakhte hain (4.11).
- Runtime par `.d.ts` ka zero cost.

### 9. Security Implications

- **Supply chain**: `@types/*` aur `.d.ts` third-party code hain. Typosquatting (`@types/…` jaise lookalike packages), malicious `postinstall` scripts. Lockfile, provenance (`npm publish --provenance`), review.
- **`exports` map encapsulation**: internal files ko deep-import se chhupata hai (attack surface kam, API stability zyada). Lekin `"./*"` wildcard exports sab kuch expose kar dete hain.
- **`files` allow-list** accidental secret leakage (`.env`, sourcemaps with embedded sources, test fixtures) rokta hai.
- **Augmentation = unchecked claim**: `Request.user?`/`Window.__APP_VERSION__` type-level promises hain. Auth decisions hamesha runtime middleware/guards par based hon (4.1, 4.7).
- **Wildcard ambient modules** (`declare module '*'`) type-safety hata dete hain: attack surface (unvalidated `any`) badhti hai.
- **Env typing leak**: client-exposed env variables (`VITE_*`, `NEXT_PUBLIC_*`) me secrets nahi hone chahiye, types is par warn nahi karte.
- **Dynamic `import()` with user-controlled specifier** = code injection/path traversal; allow-list karo.
- **Dual package hazard security angle**: do copies me security-related singleton/state (rate limiter, auth context) divergence ka risk.
- **Type-level DoS** (heavy `.d.ts`): untrusted/generated types ko CI timeouts ke saath.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Publish format | ESM-only / dual ESM+CJS / CJS-only | ESM-only: simple, modern (require(esm) support verify); dual: max compat, hazard + 2× types |
| Library build | `tsup`/`tsdown`/`unbuild` / Rollup+dts / plain `tsc` | Convenience & bundling vs fidelity; check TS 7 API compatibility |
| Types for lib | Hand-written `.d.ts` / generated / JSDoc-typed JS | Control vs drift |
| Internal sharing | Workspace packages (`exports` → src via custom condition) / built packages / path aliases | Fast DX vs publish-realism |
| API governance | API Extractor / manual review / type-tests | Diffable public surface vs setup cost |
| Untyped deps | `@types` / local `.d.ts` / `allowJs` / replace dependency | Cost vs safety |
| Global types | Augmentation / explicit imports / DI of config | Convenience vs hidden coupling |

### 11. Best Practices & When NOT to Use Them

- Libraries: `nodenext` build, **`exports` with `types` first**, `files` allow-list, `sideEffects` accurate, **CI: publint + attw**, explicit public types, API report diff.
- Prefer **ESM-only** for new libraries unless you must support CJS consumers; avoid stateful singletons if you ship both.
- App-side augmentation: ek folder (`types/`), module files with `export {}`, har augmentation ke saath runtime enforcement.
- Barrels: sirf types ke liye ya package-boundary par; app internals me direct imports.
- Single `@types/*` version in monorepo (overrides).
- TS 7 migration: doc/codegen/API tooling ke liye TS 6 alias.
- **Kab NOT**: dual publishing bina strong reason ke; custom `typesVersions` jahan `exports` kaafi hai; `declare module '*'`; hand-written `.d.ts` for large, fast-moving libs (use `@types` ya generate); global augmentation jahan explicit import/DI cleaner ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "On the producer side, a published TypeScript package has two resolutions that must agree: what Node or the bundler loads at runtime and what the consumer's compiler reads for types. I use a package.json exports map with conditions per module format, and inside each branch the types condition comes first, because the first match wins. If I ship both ESM and CJS I emit separate declaration files, dts for ESM and dcts for CJS, since a single declaration file can make TypeScript treat an ESM package as CJS or the reverse, and I gate CI with publint and the Are-the-Types-Wrong CLI. I'm also wary of the dual-package hazard, where an app and a plugin load two copies of the library and any singleton or instanceof check breaks, so for new libraries I prefer ESM-only and stateless designs. I keep the public API explicitly typed, which keeps declaration files small, avoids inferred-type errors like TS2742, and enables isolated declarations for fast emit, because the cost of heavy library types is paid by every consumer's type-check. On the app side, I remember that a file without top-level import or export is a global script, so global augmentations need a module file, and that augmentations like adding a user to the Express Request are unchecked claims that middleware must make true at runtime. I avoid wildcard ambient modules and barrel files, dedupe @types packages in monorepos, and when moving to TypeScript 7 I keep a TypeScript 6 alias for tools that need the compiler API, such as API Extractor, typedoc or ts-morph."

**Likely follow-ups**: *Why must the `types` condition come first? What is the dual package hazard? How do you augment Express's `Request` safely? Why does `declare global` sometimes do nothing? What does `isolatedDeclarations` buy a library? Why are barrel files bad for performance? What would you check before publishing a package?*

### 13. Official Documentation & Further Reading

- TypeScript Handbook: "Modules" (theory, reference, guides), "Declaration Files" (Introduction, Do's and Don'ts, Publishing), "Declaration Merging"
- Node.js docs: "Packages" (`exports`, `imports`, conditions, dual package hazard), "Modules: TypeScript"
- `@arethetypeswrong/cli` and `publint` docs; API Extractor docs; Changesets docs
- TS 5.0 (`export type *`, `verbatimModuleSyntax`), 5.5 (`isolatedDeclarations`), 6.0/7.0 announcements (deprecations, compiler API gap)
- DefinitelyTyped contribution guide (how `@types` are authored)

---

## 4.10 Type-Safe Boundaries: Runtime Validation, Schema-First Contracts, and Codegen

### 1. Detailed Conceptual Explanation

4.1 me hi bol diya tha: **types erase ho jate hain.** 4.6 me "parse, don't validate" aaya. 4.7 me mass assignment dikha. Ye topic in sabko jodta hai: system ke **boundaries** par runtime validation kaise design hota hai taaki interior me types sach bolein.

**Boundary kya hai?** Jahan data tumhare type-checked code ke *bahar se* andar aata hai:
- HTTP request body/query/params/headers (server), HTTP response (client)
- DB rows aur JSON columns, cache (Redis), message queues
- `process.env`, config files
- `localStorage`/`sessionStorage`/cookies/URL hash, `postMessage`, WebSocket frames
- Third-party SDK/API responses, file uploads, CSV/JSON imports
- `JSON.parse`, `Response.json()` (dono `any` return karte hain)

**Rule**: boundary par data `unknown` hai. Validate karo, tab typed domain object me badlo (4.3 ka `unknown` + narrowing, 4.6 ka brand/constructor). Interior code ko dobara check nahi karna padta.

**Teen architectures (single source of truth kahan hai?)**

| Style | Source of truth | Types kaise milte hain | Example |
|---|---|---|---|
| **Schema-first (runtime schema)** | Zod/Valibot/ArkType schema | `z.infer<typeof Schema>` | Express/Next/tRPC inputs |
| **Contract-first (IDL)** | OpenAPI / GraphQL SDL / protobuf | **Codegen** types + client | `openapi-typescript`, GraphQL Code Generator |
| **Code-first (decorated classes / types)** | TS classes or types | Runtime schema derived (decorators, or compiler plugin) | NestJS DTO + `class-validator`, typia |

Aur ek hybrid: **tRPC**: server procedures ke types client tak seedhe import hote hain (codegen nahi), lekin **input validation schema phir bhi runtime par chahiye** (types erase hote hain).

**Schema libraries ka 2026 landscape**: TS schema validation ab sirf Zod nahi hai. Zod, Valibot aur ArkType teeno ab Standard Schema specification implement karte hain, jo ek shared interface hai jisse framework authors ek baar target kar sakte hain. Lekin Standard Schema validation aur type inference cover karta hai, library-specific features (jaise Zod ke transforms ya ArkType ke morphs) nahi, isliye unka heavy use phir bhi lock-in rakhta hai. Sath hi runtime contract me coercion, defaults, error shape aur **unknown-key handling** bhi aate hain, wo library migration me behavior badal sakte hain. Performance/bundle-size ke claims blogs/benchmarks me alag alag aate hain (workload-dependent, vendor-published), isliye unhe interview me numbers ki tarah mat quote karo, apne payload par measure karo. Ek relevant development: Zod 4.5 ne `z.compile()` joda jo schema ko pre-compile karke parsing speed badhata hai. Zod/Valibot/ArkType ke exact API aur versions apne lockfile se verify karo.

**Key concepts jo har schema library me aate hain**:
- **Input type vs output type**: transforms/defaults/coercion ke baad type badal jata hai (`z.input<S>` vs `z.output<S>`). Form ke andar input type, domain ke andar output type.
- **Unknown keys policy**: `strip` (default, hata do), `strict` (error), `passthrough` (rakh lo). Security ke liye strip/strict (4.7 mass assignment).
- **Coercion**: query/env values strings hote hain. `z.coerce.number()` convenient hai lekin `''` aur `null` ko `0` bana deta hai (code (f)).
- **Discriminated unions** (4.3): wire messages ke liye `type` field se parse.
- **Brands** (4.6): `.brand<'UserId'>()` se validated primitives.
- **`safeParse` → Result shape** (4.6): exceptions vs values ka same trade-off.
- **Async validation** (uniqueness checks) aur **refinements/regex** ke cost aur ReDoS risk.

**Kahan validate karein**:
1. **Server inbound**: hamesha, har endpoint (HTTP, queue consumers, webhooks).
2. **Client inbound (API responses)**: selective. Critical flows (payment, auth, permissions) ya third-party APIs me; baaki jagah contract tests + codegen drift checks kaafi ho sakte hain (cost vs safety).
3. **Config/env**: startup par fail-fast.
4. **Persistence**: ORM-generated types (Prisma etc.) schema se aate hain, lekin **JSON columns, legacy rows, migrations ke beech ki data** phir bhi validate karo.
5. **Outbound**: tests me response schema se verify (contract tests), production me sampling.

**Contract-first details**:
- OpenAPI → `openapi-typescript` (types only), Orval/hey-api (clients), GraphQL → GraphQL Code Generator (typed documents). Generated types **compile-time only** hain, runtime validation nahi dete (jab tak generator zod/valibot schemas emit na kare).
- **Drift detection in CI**: regenerate karo aur `git diff --exit-code`. Backend aur frontend repos alag hon to schema registry/versioned contract package.
- **Evolution rules**: additive changes safe; field remove/rename breaking; enums me naya value forward-compat ka common bug (purane clients crash).

**Server frameworks**: NestJS me `ValidationPipe` + `class-validator`/`class-transformer` (decorator-based, legacy-decorator ecosystem, 4.8) ya Standard-Schema/Zod pipes. Next.js server actions/route handlers: `FormData`/`request.json()` ko server par validate karo, client-side validation sirf UX hai.

### 2. Why the Concept Exists

- **Erasure** (4.1): TS compile ke baad kuch enforce nahi karta.
- **"Works in dev, breaks in prod"**: backend field rename, nullable field, string-vs-number drift, extra fields.
- **Duplication problem**: TS interface + validator + docs + form rules alag alag likhne se drift. Single source of truth (schema) se sab derive hota hai.
- **Team boundaries**: frontend/backend/mobile teams ko ek contract chahiye, aur contract ko machine-checkable hona chahiye (OpenAPI/SDL/schema package).
- **Security**: untrusted input ko typed domain object banane ka standard rasta.

### 3. Internal Working & Execution Flow

1. Schema ek **runtime object tree** hai (ya compiled validator function). `parse(input)` input ko recursively walk karta hai, har node par check/transform karta hai, aur issues collect karta hai.
2. **Type inference** compile-time par alag chalta hai: schema ka TS type (generic builder types, 4.4/4.5) se `Output` type derive hota hai. Runtime aur compile-time dono ek hi schema se aate hain, isliye "1:1" rehte hain.
3. **Standard Schema**: schema object par ek `'~standard'` property hoti hai jisme `validate(value)` function aur type metadata hoti hai. Framework glue sirf is interface par depend karta hai.
4. **Result shape**: success par `{ value }`, failure par `{ issues }` (path + message).
5. **Compiled validators** (jaise Zod 4.5 `z.compile()`, typia ke AOT validators): schema ko ek specialized function me convert karte hain jo interpretive tree-walk se tez ho sakta hai. Trade-off: build/compile step ya startup cost.
6. **Codegen pipeline**: IDL file → generator (AST printer) → `.ts`/`.d.ts` committed ya build-time generated → CI drift check.
7. **tRPC-style**: router ka type `typeof appRouter` client me import hota hai (type-only, erased), runtime par HTTP + input schema validation hi chalte hain.

### 4. ASCII Diagrams

```
 Trust boundary
   untrusted world                       │       typed interior
   HTTP body / env / JSON / WS / storage │
   ───────── unknown ─────────► [ schema.parse ] ───► DomainType (branded, validated)
                                    │ fail
                                    └─► 400 + stable error codes (no internals leaked)
```
```
 Single source of truth
   schema ──┬─► z.infer / z.output  ─► TS types (compile-time)
            ├─► parse()             ─► runtime validation
            ├─► JSON Schema / OpenAPI (generators)  ─► docs, other languages
            └─► form resolver       ─► UI validation (UX only; server re-validates)
```
```
 Contract-first drift gate (CI)
   openapi.yaml ─► codegen ─► src/api/schema.d.ts ─► git diff --exit-code
                                                       └─ diff hai? ─► build fail ("regenerate & commit")
```
```
 Unknown-key policy
   input {name:'a', isAdmin:true}
     strip       → {name:'a'}                 (silent drop)
     strict      → ❌ error "unrecognized key"
     passthrough → {name:'a', isAdmin:true}   ⚠️ mass assignment risk
```

### 5. Production-Grade Code Examples

**(a) Schema-first domain (Zod 4 style): types, brands, input vs output**

```ts
import { z } from 'zod';

// Branded, validated primitive (4.6)
export const UserId = z.uuid().brand<'UserId'>();
export type UserId = z.infer<typeof UserId>;

const Role = z.enum(['admin', 'editor', 'viewer']);

// strictObject: unknown keys = error (mass assignment defence)
export const CreateUserInput = z.strictObject({
  email: z.email().max(254),
  name: z.string().trim().min(1).max(80),
  role: Role.default('viewer'),
});
export type CreateUserInput = z.input<typeof CreateUserInput>;      // role optional (caller side)
export type CreateUserCommand = z.output<typeof CreateUserInput>;   // role required (domain side)

// Output type input se alag: string → Date
export const UserDto = z.object({
  id: UserId,
  email: z.email(),
  createdAt: z.iso.datetime().transform((s) => new Date(s)),
});
export type User = z.output<typeof UserDto>;                        // { id: UserId; email: string; createdAt: Date }

// WebSocket frames: discriminated union (4.3)
export const WsMessage = z.discriminatedUnion('type', [
  z.object({ type: z.literal('price'), symbol: z.string().max(12), cents: z.number().int().nonnegative() }),
  z.object({ type: z.literal('ping') }),
]);
export type WsMessage = z.infer<typeof WsMessage>;

export function handleFrame(raw: string): void {
  let json: unknown;
  try { json = JSON.parse(raw); } catch { return; }                  // malformed JSON: drop
  const r = WsMessage.safeParse(json);
  if (!r.success) { console.warn('bad frame', r.error.issues.length); return; }   // issues ka count; raw payload log mat karo
  switch (r.data.type) {                                             // narrowing from the schema's union
    case 'price': updatePrice(r.data.symbol, r.data.cents); break;
    case 'ping':  break;
  }
}
declare function updatePrice(symbol: string, cents: number): void;
```
Zod 4 me top-level `z.email()`, `z.uuid()`, `z.iso.datetime()` hain (v3 me `z.string().email()`). Apne Zod version ke docs se verify karo.

**(b) Library-agnostic boundary helper (Standard Schema)**

```ts
import type { StandardSchemaV1 } from '@standard-schema/spec';

export class ValidationError extends Error {
  readonly issues: ReadonlyArray<StandardSchemaV1.Issue>;          // explicit field (erasable style, 4.8)
  constructor(issues: ReadonlyArray<StandardSchemaV1.Issue>) {
    super('Validation failed');
    this.name = 'ValidationError';
    this.issues = issues;
  }
}

export async function validate<S extends StandardSchemaV1>(
  schema: S,
  input: unknown,
): Promise<StandardSchemaV1.InferOutput<S>> {
  const result = await schema['~standard'].validate(input);        // sync ya async dono handle
  if (result.issues) throw new ValidationError(result.issues);
  return result.value;
}

// Client ko sirf stable, safe shape do (schema internals/values leak nahi)
export function toProblem(e: ValidationError) {
  return {
    status: 400 as const,
    code: 'VALIDATION_FAILED' as const,
    errors: e.issues.map((i) => ({
      path: (i.path ?? []).map((p) => (typeof p === 'object' ? String(p.key) : String(p))).join('.'),
      message: i.message,
    })),
  };
}
```
Ye wahi pattern hai jo 4.4(e) ke `as Endpoints[K]['response']` ko replace karta hai.

**(c) Typed fetch jo `as` ke bina chalta hai**

```ts
export class HttpError extends Error {
  readonly status: number;
  constructor(status: number) { super(`HTTP ${status}`); this.name = 'HttpError'; this.status = status; }
}

export async function getJson<S extends StandardSchemaV1>(
  url: string,
  schema: S,
  init?: RequestInit,
): Promise<StandardSchemaV1.InferOutput<S>> {
  const res = await fetch(url, init);
  if (!res.ok) throw new HttpError(res.status);
  const body: unknown = await res.json();                          // `any` ko turant `unknown`
  return validate(schema, body);
}

// const user = await getJson('/api/users/1', UserDto);            // user: User (validated, runtime-safe)
```

**(d) Env validation: fail fast at startup**

```ts
// env.ts
import { z } from 'zod';

const EnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),   // env strings hote hain: coerce yahan sensible
  DATABASE_URL: z.url(),
  JWT_SECRET: z.string().min(32),
});

const parsed = EnvSchema.safeParse(process.env);
if (!parsed.success) {
  // keys + messages hi print karo, process.env ya values nahi
  console.error('Invalid environment:', parsed.error.issues.map((i) => `${i.path.join('.')}: ${i.message}`));
  process.exit(1);
}
export const env = parsed.data;                                     // typed + validated
```
Next.js/Vite me client bundle me sirf prefixed vars (`NEXT_PUBLIC_*`, `VITE_*`) jaate hain: secrets ko client schema me kabhi mat daalo (4.9).

**(e) NestJS: DTO + strict pipeline**

```ts
// main.ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,                    // DTO me na hone wali properties strip
  forbidNonWhitelisted: true,         // unknown key = 400 (mass assignment rok)
  transform: true,                    // payload ko DTO class instance banao
  transformOptions: { enableImplicitConversion: false },   // silent type coercion band
}));

// create-user.dto.ts
import { IsEmail, IsString, Length } from 'class-validator';
export class CreateUserDto {
  @IsEmail() email!: string;
  @IsString() @Length(1, 80) name!: string;
}
```
Dhyan: TS type `email: string` aur decorators do alag cheezein hain. Decorators runtime validation karte hain, lekin **tabhi** jab pipe configure ho. DTO field type aur validator mismatch ho sakta hai (schema-first me ye drift structurally impossible hai). Ye legacy-decorators stack hai (4.8); migration plan framework docs ke saath.

**(f) Coercion gotchas lab**

```ts
import { z } from 'zod';

z.coerce.number().parse('');         // 0   ← Number('') === 0 (empty form field → 0!)
z.coerce.number().parse(null);       // 0
z.coerce.boolean().parse('false');   // true ← Boolean('false') truthy string

// Explicit, intention-revealing alternatives
const BoolFromString = z.enum(['true', 'false']).transform((v) => v === 'true');
const PortFromString = z.string().regex(/^\d+$/).transform(Number).pipe(z.number().int().min(1).max(65535));
```
Forms/query params me coercion ka rule: **explicit parse**, convenience coercion sirf jahan empty/null semantics clear ho.

**(g) Forward-compatible enums (server naya value bheje to client na tute)**

```ts
// UI-only display enum: unknown future values ko 'unknown' me map karo (jaan-boojh kar lenient)
const Status = z.enum(['active', 'suspended', 'unknown']).catch('unknown');
// Business-critical enums (payment state): lenient mat banao, fail loudly aur alert karo.
```

**(h) Contract-first: codegen + drift gate**

```jsonc
// package.json
{
  "scripts": {
    "gen:api": "openapi-typescript ./openapi.yaml -o src/api/schema.d.ts",
    "gen:gql": "graphql-codegen --config codegen.ts",
    "check:contracts": "npm run gen:api && npm run gen:gql && git diff --exit-code -- src/api src/gql"
  }
}
```
Windows PowerShell me same npm scripts chalti hain, `git diff --exit-code` cross-platform hai. Generated files ko commit karna ya CI me generate karna team policy hai: commit karne se review me diff dikhta hai.

### 6. Real Enterprise Production Scenarios

- **Backend ne field rename/nullable kiya**, frontend ka `as User` chupchap `undefined` render karta raha. Schema validation + contract tests se "loud failure" milti hai.
- **Webhooks (payments/CRM)**: signature verify karna aur payload schema validate karna dono. Provider apne payload me naye fields/events add karta hai, isliye strip/passthrough policy soch kar rakho.
- **Number precision**: 64-bit IDs JSON number me bhejne par JS me precision loss (Ch 1). IDs strings, money integers (cents) with brand.
- **Dates/timezones**: ISO string ko explicit transform se `Date`/`Temporal`, aur UTC convention.
- **Mobile + web clients**: purane app versions naye enum values par crash. Forward-compat strategy + API versioning.
- **BFF / GraphQL**: SDL types server-validated hain, lekin custom scalars aur `JSON` fields par runtime validation chahiye.
- **Env misconfiguration**: staging me `JWT_SECRET` short/missing, service half-working boot hoti hai. Startup validation se fail fast.
- **Form flows**: client validation (UX) + server validation (authority). Dono ka same schema share kar sakte ho (monorepo), lekin server me re-run zaroori.
- **Migration/legacy data**: DB me purani rows schema se match nahi karti. Read-time validation ya backfill job.

### 7. Common Implementation Mistakes

- `await res.json() as T` / `JSON.parse(x) as T` (4.1 ka classic).
- Sirf client-side validation, server par trust.
- `passthrough`/default `Object.assign(entity, body)` (mass assignment).
- `z.coerce.*` ko blindly use karna (`''` → 0, `'false'` → true).
- Generated types ko "validation" samajhna.
- Types aur validators alag alag maintain karna (drift), jabki schema se derive ho sakta tha.
- Validation errors me raw input/PII/stack log karna ya client ko schema internals bhej dena.
- Unbounded input: `.max()` limits, array length, depth, body size set nahi.
- Regex refinements me ReDoS (nested quantifiers).
- Enum forward-compat ignore karna, ya critical enums ko `.catch` se chhupa dena.
- Env vars ko `process.env.X!` se use karna.
- Schema libraries ke transforms par itna depend karna ki migration impossible ho jaye bina unko Standard Schema ke peeche wrap kiye.

### 8. Performance Implications

- **Validation = runtime CPU + allocation** har request/message par. Hot paths (WebSocket ticks, high-QPS APIs) me measure karo. Compiled validators (jaise `z.compile()`, typia) interpretive parsing se tez ho sakte hain, lekin build/startup trade-offs hain. Benchmarks workload-specific hain (blog/vendor numbers ko ceiling samjho).
- **Bundle size**: client me schema library ka size matter karta hai. Valibot jaisi modular/tree-shakable libraries aur Zod ke "mini" variants is ke liye hain (versions verify karo). Server-side validation me size irrelevant.
- **Type-check cost**: bahut bade/deeply nested schemas ke inferred types checker slow kar sakte hain (4.5, 4.11). Schemas ko modules me todo, inferred types ko ek jagah `export type` se name karo.
- **Validate once**: boundary par ek baar, interior me dobara nahi (brand/validated type pass karo).
- **Large payloads**: stream/limit karo, poore body ko memory me parse karke validate karna DoS surface hai.
- **Codegen**: generated `.d.ts` bade ho sakte hain (huge OpenAPI). Sirf zaroorat ke paths/operations generate karo.

### 9. Security Implications

- **Validation = security control; types nahi.** Har trust boundary par allow-list approach (jo schema me hai wahi allowed).
- **Mass assignment** (4.7): `strict`/strip + explicit mapping. `passthrough` default mat rakho.
- **Injection/ReDoS/DoS**: string max lengths, array/object size limits, regex review, request body size limits, timeouts. Schema validation khud DoS ban sakti hai agar unbounded recursion/regex ho.
- **Prototype pollution**: `JSON.parse` `__proto__` ko own property banata hai (pollute nahi karta), lekin unsafe deep-merge/`Object.assign` utilities pollute kar sakti hain. Strict schemas + safe merge (→ 11.x).
- **Error handling**: stable error codes, no raw input echo, no stack traces. Validation logs me PII mask.
- **Env/secrets**: validate presence/format, kabhi log mat karo. Client-exposed prefixes me secrets nahi.
- **Server-side validation of authorization-relevant fields** (role, tenantId, ownerId): kabhi client se mat lo, session/token se derive karo.
- **SSRF/URL fields**: `z.url()` format check hai, safety nahi. Allow-list hosts, scheme (`https`), private IP ranges block (→ 11.x).
- **File uploads**: type/size/magic bytes server-side; MIME header par trust nahi.
- **Supply chain**: validation/codegen libraries aur generators CI me code chalate hain. Lockfile + review.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Runtime schema | Zod / Valibot / ArkType / Effect Schema / TypeBox / typia | DX & ecosystem vs bundle size vs speed vs AOT/compiler-plugin complexity |
| Interop | Standard Schema glue | Vendor-neutral, but only common subset |
| Contract-first | OpenAPI / GraphQL / protobuf+Connect | Cross-language contracts, codegen step; types only unless runtime validators generated |
| Type sharing | tRPC / shared monorepo types / codegen | Zero-codegen DX but tight coupling vs language-neutral contracts |
| Code-first server | NestJS DTO + class-validator / schema pipes | Familiar decorators (legacy) vs single source of truth |
| Contract testing | Pact / schema diff in CI / runtime sampling | Catches drift early vs maintenance |
| Forms | Schema resolver (react-hook-form) / native constraint validation | Reuse vs UX; server authority regardless |

### 11. Best Practices & When NOT to Use Them

- **Parse at the boundary, trust the interior.** `unknown` → schema → branded/domain type.
- Schema-first jahan TS full-stack ho; contract-first jahan multiple languages/teams.
- `strict`/strip unknown keys, explicit limits, explicit coercion, stable error codes.
- Fail-fast env validation; contract drift gate in CI; forward-compat plan for enums/versions.
- Schemas ko ek shared package me rakho (monorepo) aur type-tests do (4.12).
- **Kab NOT**: har internal function call par validation (waste); client-side response validation har endpoint par high-traffic UI me bina need; compiled/AOT validators bina profiling; heavy schema DSL jahan 3-field internal config ke liye plain guard kaafi ho.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Because TypeScript types are erased, I treat every trust boundary as untrusted unknown data: HTTP bodies, query strings, environment variables, WebSocket frames, local storage, and even responses from our own backend. At each boundary I parse with a runtime schema into a validated domain type, ideally branded for identifiers and money, so the interior of the code can rely on the types and doesn't re-validate. I prefer schema-first where the stack is TypeScript end to end, because one schema gives me the runtime check, the inferred type, and often the JSON Schema or form resolver, so types and validation can't drift; and contract-first with OpenAPI or GraphQL codegen when multiple languages or teams are involved, with a CI step that regenerates and fails on any diff. I'm careful about the runtime contract details: unknown keys are stripped or rejected to prevent mass assignment, coercion is explicit because coercing an empty string to a number gives zero, input and output types differ when transforms are involved, and every string, array and body has a size limit to avoid denial of service. On the client I validate responses selectively for critical or third-party data rather than everywhere, and enums need a forward-compatibility strategy so older clients survive new server values. Validation errors return stable codes without echoing raw input. I'd use Standard Schema at the seams so the validator library isn't hard-wired into the framework glue, while knowing library-specific transforms still create lock-in. And I'd fail fast at startup when environment configuration is invalid."

**Likely follow-ups**: *Why is `res.json() as T` a bug waiting to happen? Schema-first vs contract-first vs tRPC? What's the difference between input and output types? How do you prevent mass assignment? When would you validate API responses on the client? How would you evolve an enum without breaking old clients? What is Standard Schema?*

### 13. Official Documentation & Further Reading

- Zod, Valibot and ArkType docs (schema API, `safeParse`, strictness, coercion); Standard Schema specification repository (`@standard-schema/spec`)
- OpenAPI Specification; `openapi-typescript`, Orval/hey-api docs; GraphQL Code Generator docs
- tRPC docs (input validation, end-to-end types); NestJS "Validation" docs (`ValidationPipe`, whitelist options)
- OWASP: Input Validation Cheat Sheet, Mass Assignment Cheat Sheet
- Alexis King, "Parse, don't validate" (essay, from 4.6)

---

## 4.11 TypeScript in Large Codebases: Monorepos, Migration, and Checker Performance

### 1. Detailed Conceptual Explanation

Ab tak language aur boundaries the. Ab **scale**: 500k+ lines, 50+ packages, 10+ teams. Yahan problems technical aur organizational dono hain:

1. **Time**: `tsc` aur editor responsiveness.
2. **Structure**: packages ke beech types kaise share hon, build order kya ho.
3. **Migration**: JS → TS aur loose → strict ka controlled ramp.
4. **Governance**: type-level API stability, `any` leakage, breaking changes.
5. **Upgrades**: TS 6/7 jaise toolchain migrations.

**Monorepo ke teen internal package models**:

| Model | Kaise kaam karta hai | Fayda | Nuksan |
|---|---|---|---|
| **Built packages** | Har package `dist` + `.d.ts` emit karta hai, consumers `exports` se dist padhte hain | Real publish-shape, consumers cheap check | Build order, stale dist, slow dev loop |
| **Source/JIT packages** | `exports` seedha `./src/index.ts`; bundler transpile karta hai | Zero build step, instant edits | Har consumer source dobara type-check karta hai; Node runtime ko TS support chahiye |
| **Project references** (`composite` + `tsc -b`) | Har project `.d.ts` + `.tsbuildinfo`; dependents un outputs se check karte hain | Incremental, cacheable, editor ko boundaries pata | Config overhead, emit setup (`emitDeclarationOnly`) |
| **Custom conditions** | `exports` me ek custom condition (e.g., `@acme/source`) dev me source par, prod me dist par resolve karti hai | Dev DX + publish-realism | Bundler aur TS dono me condition set karni padti hai |

TS 7 ke baad project-reference builds ka speed profile badla: TS 7.0 ek project ke andar parallelism ke saath multiple projects ko ek saath build bhi kar sakta hai. Lekin wahi RC post ye bhi batata hai ki sab kuch parallel nahi hota, isliye real speedup apne repo ke dependency graph par depend karta hai.

**Type-check strategy**:
- Root `tsc -b` (references graph) vs per-package `tsc --noEmit` Turborepo/Nx task graph ke saath.
- **Caching**: `.tsbuildinfo` + task-runner remote cache (inputs: source, tsconfig, TS version, lockfile).
- **Affected-only checks** (Nx affected / Turborepo filters) PRs me.
- Editor: ek workspace, kai tsconfigs; "solution" tsconfig se editor sahi project select karta hai.

**Migration JS → TS aur loose → strict** (ratchet approach):

1. **Boundary types pehle** (API clients, shared models, event contracts: 4.10).
2. **`allowJs` + `checkJs`** ya per-file `// @ts-check`: JS files ko bhi type-check me laao.
3. **Leaf-first renaming**: jo files kuch import nahi karti unhe pehle `.ts` banao, phir upar ki taraf.
4. **Strictness ramp** (typical order): `noImplicitAny` → `strictFunctionTypes`/`strictBindCallApply`/`noImplicitThis` → **`strictNullChecks` + `strictPropertyInitialization`** (sabse bada) → `useUnknownInCatchVariables` → extra-strict flags (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`). TS 6 me `strict` default true hai, isliye "greenfield" projects ko ramp ki zarurat nahi, legacy ko explicit `strict: false` rakhna padta hai (4.2).
5. **Per-folder strict configs**: ek `tsconfig.strict.json` jo sirf migrated folders ko include kare. Pitfall: strict config me **imported files bhi check hote hain**, isliye leaf-first order important hai.
6. **Ratchet in CI**: `any`, `@ts-ignore`, `@ts-expect-error` ki counts baseline se sirf kam ho sakti hain.
7. **`@ts-expect-error` with description + ticket** (lint se enforce), `@ts-ignore` ban.

**Checker performance (diagnose → fix)**:

Diagnose tools:
- `tsc --extendedDiagnostics`: Files, Lines, Types, **Instantiations**, Symbols, Memory used, Parse/Bind/Check/Emit time.
- `tsc --generateTrace <dir>` + `@typescript/analyze-trace`: kaunsi file/type sabse mehngi.
- `--explainFiles`, `--listFilesOnly` (program size).
- Editor: tsserver logs/performance, memory limits (editor-specific setting).

Common hotspots aur fixes (TS performance wiki ke themes):
1. **Program size**: `types: []`, tight `include`, `skipLibCheck`, kam `@types` (4.2).
2. **Intersections vs interfaces**: `interface A extends B, C` named aur cacheable; `B & C & D` har baar compute hota hai (aur conflicting members silently `never` ban sakte hain, interface error deta hai).
3. **Explicit annotations on exports**: inferred big return types har consumer par dobara expand hote hain. `isolatedDeclarations` isi disziplin ko enforce karta hai (4.9).
4. **Union size, conditional/recursive types** (4.5): bounded, tail-recursive, named aliases.
5. **Barrel files / circular imports** (4.9): checker ko poora graph resolve karna padta hai.
6. **Huge schemas/ORM types** (4.10): modules me todo, inferred type ko ek baar `export type` se naam do.
7. **Library choice**: type-heavy libraries ka check cost.
8. **Project references / incremental** unchanged code ko skip karte hain.

**TS 7 aur performance**: native + parallel speedup ka bada fayda hota hai, lekin **algorithmic blow-ups** (deeply recursive conditional types, exploding unions) ka per-type cost parallelism se khatam nahi hota. TS 7 ke benchmark numbers (Microsoft ke vscode/sentry/etc. repos par) full-build speedups 7.7x se 11.9x ke beech dikhate hain, aur editor side par Loop ki monorepo team ne purane experience ko "unusable" aur naye ko "amazing" bataya. Ye vendor-published case studies hain, apne repo par measure karo.

**Governance (cross-team type API)**:
- Shared `types`/`contracts` package ka **CODEOWNERS**, **API Extractor** report ya type-tests (4.12) se public type surface diffable.
- **Type-level semver**: return type narrow karna ya parameter type widen karna aam taur par safe; parameter narrow/return widen/required field add breaking hai. `@deprecated` JSDoc + codemods.
- **`any` leakage** shared packages se downstream sab type-safety khatam kar deta hai: shared packages ke liye strictest lint rules.
- Dependency hygiene: single `@types/react` version (4.9), Renovate/Dependabot grouping for `@types/*` + runtime package.

**TS upgrade playbook (6 → 7)**: sources: TS 6 bridge release hai jo 7 ke liye deprecations aur naye defaults laata hai, aur `ignoreDeprecations: "6.0"` 7.0 me kaam nahi karta. 7.0 ke saath compiler API nahi aati (7.1 me nayi API expected), aur ek third-party scanner ts-morph, typedoc aur type-aware typescript-eslint jaise tools ko is gap ke affected examples ke roop me list karta hai. Isliye: (1) pehle TS 6 par jao aur deprecations fix karo (`ts5to6` jaise tools, 4.2), (2) CI me `tsc` ko TS 7 se parallel chalao (non-blocking), (3) API-dependent tooling ke liye TS 6 alias (4.1), (4) phir cut over.

### 2. Why the Concept Exists

- **Single-program checker ka scale limit**: ek giant program me har edit/commit par poora graph. References, incremental builds aur ab native parallel compiler isi ke jawab hain.
- **Organizational reality**: ek hi din me poori codebase strict nahi ho sakti. Ratchet + per-folder strict migration "boil the ocean" avoid karta hai.
- **Cross-team contracts**: shared types ek de-facto API hain, jinke breaking changes bina governance ke har team ko rok dete hain.
- **Cost of types**: type-level cleverness ka bill aakhir me CI minutes aur editor lag ke roop me aata hai.

### 3. Internal Working & Execution Flow

1. **Program graph**: roots + imports se transitive closure. Program jitna bada, parse/bind/check utna zyada. `tsc -b` references ke DAG ko topologically chalata hai.
2. **`.tsbuildinfo`**: file hashes/versions, dependency graph, semantic diagnostics cache. Agle run me sirf changed files + unke dependents dobara check.
3. **Project reference boundary**: dependent project referenced project ki **`.d.ts` outputs** padhta hai (source nahi). Isliye declaration emit/`composite` rules (4.2) zaroori hain.
4. **Checker caches**: type instantiation cache, relation caches (4.7), signature/resolution caches. Memory = in caches ka size; big monorepo me editor ka tsserver GBs le sakta hai.
5. **Trace output**: Chrome-trace format events: `checkSourceFile`, `structuredTypeRelatedTo`, `getVariancesWorker`, instantiation spans. `analyze-trace` hot spots aur "hot types" print karta hai.
6. **Editor**: language service per-tsconfig project. TS 7 me LSP-based server (stability aur memory improvements ke vendor-reported numbers upar).
7. **Ratchet scripts** TS compiler ke bahar chalte hain (regex/AST scan) aur ek baseline JSON se compare karte hain.

### 4. ASCII Diagrams

```
 Package models
  built:   core ─build→ dist/*.js + d.ts ─► ui ─build→ ─► web         (order matters, stale dist risk)
  source:  core/src ◄── ui/src ◄── web   (bundler transpiles all)     (each consumer re-checks source)
  refs:    core(.d.ts,.tsbuildinfo) ◄─ ui(.d.ts) ◄─ web                (tsc -b: incremental DAG)
  custom condition:
     dev:  exports["@acme/source"] → src/index.ts
     prod: exports["types"/"default"] → dist/*
```
```
 Strict ramp (ratchet)
   noImplicitAny ─► function strictness ─► strictNullChecks ─► unknown catch ─► noUncheckedIndexedAccess
        │                                       ▲ biggest
        └── per-folder tsconfig.strict.json: folders graduate (leaf-first)
   CI ratchet: any / @ts-ignore / @ts-expect-error  ≤ baseline (only decreases)
```
```
 Perf triage
   slow check? ─► --extendedDiagnostics: Files? Instantiations? Memory?
        ├ Files huge ─► types:[], include, skipLibCheck, barrels, @types
        ├ Instantiations huge ─► recursive/conditional types, big generics, schema types
        └ one file slow ─► --generateTrace + analyze-trace ─► annotate exports / split types
```
```
 TS 6 → TS 7 migration
   TS5.x ─► TS 6.x (fix deprecations, set types/rootDir/strict explicitly)
        ─► run tsc (7) in parallel CI job (non-blocking)
        ─► alias TS6 for API tools (eslint/codegen/docs) ─► cut over tsc ─► remove ignoreDeprecations
```

### 5. Production-Grade Code Examples

**(a) Custom condition: dev me source, prod me dist (monorepo)**

```jsonc
// packages/core/package.json
{
  "name": "@acme/core",
  "type": "module",
  "exports": {
    ".": {
      "@acme/source": "./src/index.ts",             // custom condition: dev/typecheck/bundler
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  }
}
```
```jsonc
// tsconfig.base.json
{ "compilerOptions": { "moduleResolution": "bundler", "module": "preserve", "customConditions": ["@acme/source"] } }
```
```ts
// vite.config.ts (dev/build of apps)
import { defineConfig } from 'vite';
export default defineConfig({ resolve: { conditions: ['@acme/source'] } });
```
Idea: TS aur bundler dono **source** resolve karte hain (instant edits, go-to-definition sahi), jabki publish/consumers ko `dist` milta hai. `customConditions` TS 5.0 se hai aur bundler/node16+ resolution chahiye. Apne tooling versions me test karo. Condition order me custom condition **sabse pehle** rakho (first match wins, 4.9).

**(b) Strict-ramp config (folders graduate hote hain)**

```jsonc
// tsconfig.strict.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noEmit": true
  },
  "include": ["src/features/billing", "src/features/auth", "src/shared/money"]
}
```
```jsonc
// package.json
{ "scripts": { "typecheck": "tsc --noEmit", "typecheck:strict": "tsc -p tsconfig.strict.json" } }
```
CI dono chalaye. Nayi folder strict banani ho to `include` me add karo, errors fix karo, merge. Pitfall: `include` ki files jo bahar ki files import karti hain unke errors bhi report hote hain, isliye leaf-first (shared utilities pehle).

**(c) Ratchet script (`any`/ignores sirf kam ho sakte hain)**

```js
// scripts/ratchet.mjs  → node scripts/ratchet.mjs [--update]
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { execFileSync } from 'node:child_process';

const files = execFileSync('git', ['ls-files', '*.ts', '*.tsx'], { encoding: 'utf8' })
  .split('\n').filter(Boolean);

const count = (re) =>
  files.reduce((n, f) => n + (readFileSync(f, 'utf8').match(re)?.length ?? 0), 0);

const current = {
  tsIgnore: count(/@ts-ignore/g),
  tsExpectError: count(/@ts-expect-error/g),
  explicitAny: count(/:\s*any\b|\bas any\b|<any>/g),
  nonNullAssertions: count(/[\w)\]]!\s*[.\[)]/g),          // rough heuristic: `x!.y`, `x![0]`
};

const baselinePath = 'ts-ratchet.json';
if (!existsSync(baselinePath) || process.argv.includes('--update')) {
  writeFileSync(baselinePath, JSON.stringify(current, null, 2) + '\n');
  console.log('Baseline written:', current);
  process.exit(0);
}

const baseline = JSON.parse(readFileSync(baselinePath, 'utf8'));
const regressions = Object.entries(current).filter(([k, v]) => v > (baseline[k] ?? 0));
if (regressions.length) {
  console.error('Ratchet violated (counts must not increase):');
  for (const [k, v] of regressions) console.error(`  ${k}: ${baseline[k]} → ${v}`);
  process.exit(1);
}
console.log('Ratchet OK:', current);
```
Regex heuristics approximate hain (false positives/negatives); precise result ke liye ESLint rules (`no-explicit-any`, `no-non-null-assertion`) ko folder-wise error karo, ya `type-coverage` (4.12). `--update` sirf tab chalao jab count **kam** hua ho (review me check).

**(d) Perf diagnosis workflow**

```bash
npx tsc --noEmit --extendedDiagnostics            # Files / Instantiations / Memory / Check time
npx tsc --noEmit --generateTrace ./.tstrace       # trace.json + types.json
npx @typescript/analyze-trace ./.tstrace          # hot spots (file/type level)
```
```powershell
# Windows: same commands; trace folder ko .gitignore me daalo
npx tsc --noEmit --extendedDiagnostics | Select-String "Files|Instantiations|Memory|Check time"
```
Flags ka output/format TS 7 me alag ho sakta hai, parity verify karo. Fallback: `tsc6` (TS 6 alias) se diagnose karo.

**(e) Typical fixes**

```ts
// 1) Intersections → interface extends (named, cached, conflicts error dete hain)
type PropsSlow = BaseProps & ThemeProps & A11yProps & LayoutProps;
interface PropsFast extends BaseProps, ThemeProps, A11yProps, LayoutProps {}

// 2) Exported function: explicit return type (inference + .d.ts expansion cost bachta hai)
export function selectVisibleOrders(state: AppState) {          // ❌ inferred, big conditional chain
  return state.orders.filter((o) => o.visible).map(toRow);
}
export function selectVisibleOrdersFast(state: AppState): OrderRow[] {   // ✅
  return state.orders.filter((o) => o.visible).map(toRow);
}

// 3) Giant schema type: ek baar naam do, baar-baar infer mat karwao
export const OrderSchema = /* big z.object(...) */ undefined as never;
export type Order = z.infer<typeof OrderSchema>;                // import { type Order } karo, `z.infer<typeof OrderSchema>` har jagah nahi
```
Sabse reliable method: trace dekho, **measure → change → measure**. Micro-optimizations bina trace ke guesswork hain (2.12 ki methodology).

**(f) Type-perf budget gate (CI)**

```js
// scripts/type-budget.mjs  → node scripts/type-budget.mjs
import { execFileSync } from 'node:child_process';

const out = execFileSync('npx', ['tsc', '--noEmit', '--extendedDiagnostics'], {
  encoding: 'utf8', shell: process.platform === 'win32',
});
const num = (re) => Number(out.match(re)?.[1] ?? NaN);

const instantiations = num(/Instantiations:\s+(\d+)/);
const checkSeconds = num(/Check time:\s+([\d.]+)s/);

const budget = { instantiations: 5_000_000, checkSeconds: 60 };      // apni repo ke baseline se set karo
console.log({ instantiations, checkSeconds, budget });

if (Number.isNaN(instantiations) || Number.isNaN(checkSeconds)) {
  console.error('Could not parse diagnostics output (format changed?)'); process.exit(2);
}
if (instantiations > budget.instantiations || checkSeconds > budget.checkSeconds) {
  console.error('Type-check budget exceeded'); process.exit(1);
}
```
Instantiations (deterministic count) check-time (noisy, CI hardware) se zyada stable signal hai. Output parsing fragile hai: TS 7 me format badle to script `exit(2)` se loudly fail hota hai, silently pass nahi.

**(g) Turborepo task graph (typecheck cacheable)**

```jsonc
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "typecheck": {
      "dependsOn": ["^typecheck"],                      // dependencies pehle (agar d.ts outputs consume ho rahe hon)
      "outputs": [".tsbuildinfo", "dist-types/**"]      // cache restore ke liye outputs declare
    }
  }
}
```
Syntax task-runner version par depend karta hai (Turborepo 2.x `tasks`, Nx me `targetDefaults`). Cache key me TS version, tsconfig aur lockfile ka aana zaroori hai.

**(h) Upgrade playbook as CI jobs**

```yaml
# .github/workflows/ts-canary.yml (concept)
jobs:
  ts-next:
    runs-on: ubuntu-latest
    continue-on-error: true                 # non-blocking: early warning only
    steps:
      - uses: actions/checkout@<pinned-sha>
      - uses: actions/setup-node@<pinned-sha>
        with: { node-version: 24 }
      - run: npm ci
      - run: npm i -D typescript@next        # ya TS 7 line; apne alias strategy ke hisaab se
      - run: npx tsc --noEmit
```
Actions ko commit SHA se pin karo (supply chain, → 11.x). Version selection apni alias strategy ke hisaab se (4.1(d)).

### 6. Real Enterprise Production Scenarios

- **CI type-check 15+ minutes**: references + cache + affected-only + TS 7 (measure), aur trace se ek-do giant types fix karne par bada win aata hai.
- **Editor "TS server crashed/OOM"** large monorepo me: ek tsconfig ke andar bahut zyada files, barrel files, ya ek schema ka inferred type. Solution-style tsconfigs, TS 7 language service try, giant types todna.
- **Strict migration on 400 files**: `strictNullChecks` ne 3000 errors diye; per-folder graduation + ratchet se 6 months me complete, bina feature-freeze ke.
- **Shared `types` package me `any` leakage**: ek `any` export ne 30 services ke type-safety ko neutralize kar diya; lint rules aur API report review se roka.
- **Breaking type change**: shared package me field required kar diya, 14 teams ki builds toote. Type-level semver, deprecation window, codemod.
- **`@types/react` duplicates** (4.9) CI me confusing JSX errors.
- **TS 6→7**: docs/codegen pipelines (typedoc, ts-morph) tut gaye; alias se resolve, 7.1 ke API ka wait.
- **Library upgrade (ORM/validator) type slowdown**: Instantiations 3× ho gaye; trace se culprit pakda, schema split kiya.

### 7. Common Implementation Mistakes

- Sab kuch ek giant tsconfig/program me rakhna.
- `skipLibCheck` ko hi "perf strategy" samajhna (sirf lib `.d.ts` self-check skip karta hai).
- Barrel files aur circular dependencies.
- Intersection-heavy types, inferred exports ko public API me rakhna.
- Strict flags ek saath on karna ("big bang") aur phir `any`/`@ts-ignore` se dabana.
- `@ts-ignore` (aur bina description ke `@ts-expect-error`).
- Per-folder strict config me imported legacy files ko ignore karna (errors unexpectedly aate hain).
- Perf guesswork bina trace ke.
- Shared types package ka koi owner na hona.
- TS upgrade ko "ek PR" samajhna; tooling (lint/codegen/docs) ke compiler-API dependency ko ignore karna.
- Remote cache me TS version/tsconfig ko key me na rakhna (stale/incorrect cache hits).
- Source/JIT packages me Node runtime par `.ts` run karne ki assumption (4.2, 4.8 limits).

### 8. Performance Implications

- **Measure with deterministic counters** (Instantiations, Types, Files) + wall time. CI hardware noise ke liye relative thresholds.
- **Incremental + cache** unchanged work skip karte hain, lekin cold CI par full cost lagti hai. Remote cache hit-rate monitor karo.
- **Parallelism** (TS 7, task runners) graph shape se limited hai: ek giant "core" package sab ko serialize kar deta hai. Package graph ko flatten/split karna kabhi-kabhi compiler upgrade se zyada effective hota hai.
- **Memory** CI runners par limit hit kar sakti hai (OOM). TS 7 ke memory deltas vendor numbers me dikhte hain (4.1), apne repo par check karo.
- **Editor perf** vs CI perf alag problems hain: editor ko lazily per-open-file check chahiye, CI ko whole-program.
- **Type cleverness ka price**: har recursive/conditional utility ka cost poori team ke editors me.

### 9. Security Implications

- **Supply chain**: monorepo me hundreds of dev dependencies (type packages, generators, build plugins). Lockfile integrity, provenance, minimal postinstall scripts, pinned CI actions.
- **CI cache poisoning**: remote cache keys me untrusted PR inputs; cache sirf trusted branches se write ho (→ 13.x).
- **Codegen tools** CI me code execute karte hain; untrusted OpenAPI/GraphQL schemas ko generator me daalne se pehle review.
- **Ratchet/strictness = security hygiene**: `any`/non-null assertions ki density boundary bugs ka proxy signal hai. Security-critical folders (auth, billing) ko pehle strict karo.
- **Shared package ownership**: auth/permissions types ke changes security review ke saath (CODEOWNERS).
- **Trace/diagnostic artifacts** me source paths aur type names hote hain; public artifacts me upload mat karo.
- **Workspace TS prompt** (4.1): untrusted repos me workspace TS/plugins mat chalao.

### 10. Alternatives & Architectural Trade-Offs

| Concern | Option | Trade-off |
|---|---|---|
| Package model | Built / source (JIT) / refs / custom conditions | Realism vs speed vs config cost |
| Orchestration | Turborepo / Nx / Bazel / plain workspaces | Setup & caching power vs simplicity |
| Compiler | TS 6 / TS 7 native | API gap, speed; migrate via alias |
| Type check in CI | `tsc -b` / per-package `tsc --noEmit` | Incremental graph vs task-level cache |
| Migration | Strict ramp + ratchet / big-bang / rewrite | Slow-but-safe vs risky |
| Lint speed | ESLint+typescript-eslint / Oxlint+tsgolint (4.12) | Ecosystem vs speed |
| Type governance | API Extractor / type-tests / review only | Formal diff vs lightweight |
| Repo shape | Monorepo vs polyrepo + published packages | Atomic changes vs independence |

### 11. Best Practices & When NOT to Use Them

- Solution-style root tsconfig, per-environment configs, **project references** ya source-conditions, aur **cache everything** (task-runner + `.tsbuildinfo`).
- Perf: `types: []`, tight `include`, explicit exported annotations, `interface extends`, bounded recursion, no barrels in hot paths, trace-first fixes, **budgets in CI**.
- Migration: boundaries first, leaf-first, per-folder strict, ratchet, `@ts-expect-error` with description.
- Governance: owners, API reports/type-tests, `@deprecated` windows, codemods.
- Upgrades: canary job, fix deprecations first, alias for compiler-API tools.
- **Kab NOT**: project references in small repos (overhead); custom-condition tricks jab built packages enough; `strict` big-bang; chasing compile-time microseconds before checking program size; rewriting types for perf bina trace.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "At scale, TypeScript problems are about time, structure, migration and governance. For time, I diagnose before I change anything: extended diagnostics tell me whether the cost is program size, type instantiations or memory, and a generated trace analyzed with the TypeScript analyze-trace tool points at the specific files and types. The usual fixes are shrinking the program with an explicit types list and tight includes, avoiding barrel files and circular imports, preferring interface extends over big intersections, annotating exported return types, bounding recursive types, and splitting giant schema types. For structure, I choose between built packages, source packages and project references depending on the team's dev loop, and a custom export condition is a nice middle path: the bundler and the compiler resolve to source in development while consumers get built output. I cache aggressively, using tsbuildinfo and the task runner's remote cache keyed on the TypeScript version and tsconfig, and I run only affected packages on pull requests. For migrations I don't flip strict on in one go: I type the boundaries first, move leaf-first, graduate folders into a stricter tsconfig, and enforce a ratchet in CI so counts of any, ts-ignore and non-null assertions can only go down. For governance, shared type packages get owners, diffable API reports or type tests, and semver rules for type changes. And for the TypeScript 6-to-7 transition I fix deprecations on 6 first, run the native compiler in a parallel non-blocking CI job, and keep a TypeScript 6 alias for tools that still need the compiler API. I'd also measure the native compiler's speedup on our repo rather than assuming the vendor numbers, because algorithmic type blow-ups don't disappear with parallelism."

**Likely follow-ups**: *How do you diagnose a slow type-check? Project references vs source packages? How would you migrate a 500k-line JS codebase to strict TS? Why can intersections be slower than interfaces? What breaks moving to TypeScript 7? How do you prevent `any` leaking from shared packages?*

### 13. Official Documentation & Further Reading

- TypeScript Wiki: "Performance" and "Performance Tracing" pages; Handbook: "Project References"
- `@typescript/analyze-trace` repository; `microsoft/TypeScript-Compiler-Notes`
- TS 6.0 and 7.0 announcement posts (migration, API gap, parallel builds); `andrewbranch/ts5to6`
- Turborepo / Nx docs on TypeScript monorepos and caching
- Dan Vanderkam, *Effective TypeScript* (migration and `any`-hygiene items)

---

## 4.12 Testing Types, Linting, Tooling & Type-Level Debugging

### 1. Detailed Conceptual Explanation

Is chapter ke har pichhle topic me "type-test likho", "lint rule lagao" aur "trace dekho" bola gaya tha. Ye topic unka system banata hai: **types ko test kaise karte hain, lint/tooling gate kaise banate hain, aur type-level bugs debug kaise karte hain.**

**A. Type testing (types bhi code hain, unka regression hota hai)**

Kab zaroori: public type APIs (libraries, shared packages), type-level utilities (4.5, 4.6), schema inference (4.10), aur TS upgrades (6→7) jahan semantics badal sakte hain.

Approaches:
1. **`@ts-expect-error` (negative tests)**: line me error **hona hi chahiye**. Agar error nahi aata to `@ts-expect-error` khud error deta hai ("unused directive"). Isi mechanism par poora type-testing khada hai.
2. **`Expect<Equal<A, B>>` (positive tests)**: 4.5 ke helpers. Limitation: ye **identity-style** comparison hai, isliye `{a:1} & {b:2}` aur `{a:1; b:2}` unequal maane jate hain. Intersection ko `Prettify` (4.6) se flatten karke compare karo.
3. **`expect-type` library / Vitest `expectTypeOf`**: fluent API (`toEqualTypeOf`, `toMatchTypeOf`, `toBeCallableWith`, `parameters`, `returns`). Vitest me `*.test-d.ts` files + `typecheck` mode.
4. **`tsd`**: `expectType`, `expectError`, `expectAssignable`; package ke `index.d.ts` ko test karta hai.
5. **TSTyche** jaise dedicated runners (apne use-case ke liye evaluate karo).
6. **DefinitelyTyped ka `dtslint`/`$ExpectType`** legacy convention (ab alag tooling).

Type tests **runtime par chalte hi nahi**; `tsc`/test runner ke typecheck me compile hote hain. Isliye wo files typecheck `include` me honi chahiye, aur CI me chalni chahiye.

**B. Linting**

- **typescript-eslint**: syntax-level aur **type-aware** rules. Config presets: `recommended`, `strict`, `*TypeChecked` variants, `stylistic`. v8 me `parserOptions.projectService: true` se project/tsconfig discovery simple hui. Type-aware rules me asli safety hai:
  - `no-floating-promises`, `no-misused-promises` (4.7 ke `void` callback hole)
  - `no-unsafe-assignment/-call/-member-access/-return/-argument` (`any` leakage)
  - `switch-exhaustiveness-check` (4.3)
  - `no-unnecessary-type-assertion`, `no-unnecessary-condition`
  - `consistent-type-imports` (4.2: `verbatimModuleSyntax`/Node strip)
  - `ban-ts-comment` (description required), `no-explicit-any`, `no-non-null-assertion`
- **Cost**: type-aware lint ko TS program banana padta hai, isliye slow. Mitigations: `projectService`, tight tsconfig `include`, changed-files-only in PR, type-aware rules ko sirf CI me.

**2026 update: Oxlint + tsgolint.** Type-aware linting ka ek naya stable option aaya hai. tsgolint v7 (Oxlint ka type-aware engine) TypeScript v7.0.2 track karta hai aur typescript-eslint ke 61 type-aware rules me se 59 cover karta hai, aur `oxlint --type-aware --type-check` se lint aur compiler errors ek hi TS program share karte hain. Vendor benchmarks me ye ESLint + typescript-eslint se 12 se 18 guna tez bataya gaya hai (repo README me alag benchmark me aur bada number likha hai, isliye numbers ko apni repo par measure karo). Constraints: type-aware linting yahan TypeScript 7.0 ya upar maangti hai, aur kuch legacy tsconfig options (jaise `baseUrl`) unsupported hain, aur TS 6 ke removed features wale projects ko pehle migrate karna padta hai. Aur typescript-eslint team apne tsgolint fork ko experiment batati hai jo active development me nahi hai. Trade-off: speed vs ESLint ecosystem (custom plugins, rule coverage 59/61, project-specific rules). Practical approach: ESLint (custom rules) aur Oxlint (fast type-aware) dono ko evaluate karo, migration tool `@oxlint/migrate` hai, lekin config parity khud verify karo.

**C. Type-level debugging toolkit**

- **Editor hover** + "Expand type" (VS Code), `Prettify`-style helpers (4.6).
- **Twoslash queries** (`// ^?`) docs/blog tooling aur Playground me type dikhate hain.
- **TypeScript Playground**: version selector (6.x vs 7.x/next), compiler flags (`strict`, `exactOptionalPropertyTypes`), "d.ts" output tab, shareable URLs, minimal repro ka standard.
- **Deliberate error probe**: `const _probe: never = value;` error message me `value` ka type print ho jata hai.
- **Reading errors**: pehli line summary, **aakhri line aksar root cause** (4.7). Long unions me "…and N more".
- **`TS2589` (excessively deep)** / `TS2590` (union too complex): minimal repro banao, recursion ko bisect karo (depth counter), tail-recursion (4.5).
- **`tsc --declaration --emitDeclarationOnly`**: dekho TS exported types ko kaise print karta hai (exploding inferred types pakadne ke liye).
- **`--traceResolution`, `--explainFiles`** (4.2) module/type-resolution bugs ke liye; **`--generateTrace`** (4.11) perf ke liye.
- **Minimal reproduction discipline**: `strict` on, ek file, no dependencies jahan possible; phir issue/PR/Stack Overflow/internal doc.

**D. Supporting tools**

- **`type-coverage`**: percentage identifiers jinka type `any` nahi hai (`--strict` ke saath), ratchet (4.11) ka metric.
- **`knip`**: unused files/exports/dependencies (type-surface chhota rakhne me).
- **`dependency-cruiser` / `madge` / boundary lint rules**: circular imports, layer violations (architecture tests).
- **API Extractor**: public API report diff (compiler API dependency: TS 6 alias).
- **`@arethetypeswrong/cli`, `publint`** (4.9): package types.
- **`ts-reset`**: global type fixes (JSON.parse → unknown, etc.) lekin **global effect** hai, library code me nahi.
- **Debugging runtime**: source maps, `tsx`/`vitest` inspector; types ka runtime debugging se koi link nahi (erasure).

**E. Gate composition (CI me kya kya chalta hai)**

| Gate | Tool | Kya pakadta hai |
|---|---|---|
| Typecheck | `tsc --noEmit` (or `-b`) | Type errors, config policy (4.2) |
| Lint (type-aware) | typescript-eslint / Oxlint | Floating promises, `any` flow, exhaustiveness |
| Type tests | Vitest typecheck / tsd / `tsc` on `*.test-d.ts` | Public type regressions |
| Ratchet | script / type-coverage | `any`/ignore creep |
| Package checks | publint + attw | ESM/CJS/types resolution |
| Perf budget | extended diagnostics script | Type-check regressions |
| Contract drift | codegen + `git diff` | API/schema drift |

### 2. Why the Concept Exists

- **Types ke tests ke bina "type refactor" blind hota hai.** Ek utility type ka chhota change downstream 100 inferences badal sakta hai.
- **TS upgrades semantics badalte hain** (inference changes, ordering, defaults). Type tests canaries hain.
- **Types ki limits** (4.7 holes) ko lint se cover kiya jata hai: floating promises, unsafe `any`, missing exhaustiveness.
- **Debugging**: type errors cryptic hote hain. Tools aur discipline ke bina juniors hi nahi, seniors bhi time khote hain.
- **Speed**: type-aware lint ka cost team adoption rok deta tha. Native toolchains (tsgolint) isi bottleneck ko target karte hain.

### 3. Internal Working & Execution Flow

1. **`@ts-expect-error`**: checker line par diagnostics collect karta hai; agar koi error nahi mila to khud diagnostic "Unused '@ts-expect-error' directive" emit karta hai. Isliye negative type tests self-verifying hain.
2. **`Equal<A, B>`**: do generic function types ke assignability se compare karta hai, jo effectively "identical types" check hai (any/intersections/readonly/optional differences pakadta hai).
3. **Vitest typecheck mode**: `*.test-d.ts` files par `tsc`-like type-check chalata hai aur errors ko test failures me map karta hai. Runtime par ye files execute nahi hoti.
4. **typescript-eslint type-aware rules**: parser ek TS `Program` banata hai (`projectService`/`project`) aur rules `TypeChecker` APIs (`getTypeAtLocation`, `isTypeAssignableTo`-style helpers) se type info query karte hain. Isliye lint cost ≈ program build + checker queries. (TS 7 me compiler API ka gap isi layer ko affect karta hai, 4.1/4.9.)
5. **tsgolint**: real TypeScript programs `typescript-go` (TS 7 compiler) ke upar banata hai, aur Oxlint file discovery/config/output handle karta hai. Linter aur type-checker ek program share kar sakte hain.
6. **Playground / twoslash**: compiler ko in-browser (ya build time) run karke hover info extract karte hain.
7. **Trace-based debugging**: `--generateTrace` events (checkSourceFile, relation checks, instantiations) record karta hai, `analyze-trace` unko aggregate karta hai (4.11).

### 4. ASCII Diagrams

```
 Type test = compile-time assertion
   // @ts-expect-error                ──► error EXPECTED. No error? ──► "unused directive" ❌ (test fails)
   type _ = Expect<Equal<A, B>>        ──► A≠B ⇒ Expect<false> violates constraint ❌ (test fails)
   (nothing executes at runtime)
```
```
 CI gates (fast → slow)
  ratchet / format ─► tsc typecheck ─► type-aware lint ─► type tests ─► package checks ─► perf budget
        └────────── all must pass; each catches a different lie ──────────┘
```
```
 Debug a type
   hover/Expand ─► Prettify/Show ─► `const _p: never = x` (error prints type)
        │
        ├ too deep (TS2589)? ─► minimal repro ─► bisect recursion / add depth cap
        ├ weird d.ts? ─► --emitDeclarationOnly ─► inspect printed types
        └ slow? ─► --extendedDiagnostics ─► --generateTrace ─► analyze-trace
```
```
 Lint stack options (Dec 2026)
   ESLint + typescript-eslint  ─ rich plugin ecosystem, slower, uses TS compiler API (TS 6 alias if on TS 7)
   Oxlint + tsgolint (v7)      ─ native, fast, needs TS ≥ 7.0, 59/61 type-aware rules, fewer plugins
```

### 5. Production-Grade Code Examples

**(a) Type tests with `@ts-expect-error` + `Equal/Expect`**

```ts
// types/route-params.test-types.ts  (typecheck include me hona chahiye)
import type { RouteParams } from './route-params';

type Equal<A, B> =
  (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
type Expect<T extends true> = T;
type Prettify<T> = { [K in keyof T]: T[K] } & {};

// Positive tests
type _p1 = Expect<Equal<RouteParams<'/users/:id'>, { id: string }>>;
type _p2 = Expect<Equal<Prettify<RouteParams<'/users/:id/posts/:postId'>>, { id: string; postId: string }>>;

// Negative tests (error HONA chahiye)
declare function buildPath<P extends string>(pattern: P, params: RouteParams<P>): string;
// @ts-expect-error  missing param
buildPath('/users/:id', {});
// @ts-expect-error  unknown extra param
buildPath('/users/:id', { id: '1', extra: 'x' });

// Documented limitation: intersection vs flattened object identity-equal nahi
type _i = Expect<Equal<Equal<{ a: 1 } & { b: 2 }, { a: 1; b: 2 }>, false>>;
```
Naming convention (`_p1`) ke saath unused-type lint rule exempt karo. Ye file runtime me kuch generate nahi karti.

**(b) Vitest `expectTypeOf` + typecheck mode**

```ts
// route-params.test-d.ts
import { expectTypeOf, test } from 'vitest';
import type { RouteParams } from './route-params';

test('RouteParams extracts params', () => {
  expectTypeOf<RouteParams<'/users/:id/posts/:postId'>>().toEqualTypeOf<{ id: string; postId: string }>();
});

test('buildPath rejects missing params', () => {
  expectTypeOf(buildPath).toBeCallableWith('/users/:id', { id: '1' });
  // @ts-expect-error  missing id
  buildPath('/users/:id', {});
});
declare function buildPath<P extends string>(pattern: P, params: RouteParams<P>): string;
```
```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: { typecheck: { enabled: true, include: ['**/*.test-d.ts'] } },
});
```
```bash
npx vitest --typecheck.only     # sirf type tests (flag/option names apne Vitest version me verify karo)
```
`expectTypeOf<A>().toEqualTypeOf<B>()` `toMatchTypeOf`/`toExtend`-style looser checks se alag hai (exact vs assignable). API names Vitest/expect-type version-dependent hain.

**(c) ESLint flat config (typescript-eslint, type-aware)**

```js
// eslint.config.mjs
import { defineConfig } from 'eslint/config';               // ESLint ≥ 9.22: helper API; apne ESLint version me verify karo
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';

export default defineConfig(
  { ignores: ['dist', 'coverage', '**/*.d.ts'] },
  eslint.configs.recommended,
  tseslint.configs.strictTypeChecked,
  tseslint.configs.stylisticTypeChecked,
  {
    languageOptions: {
      parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname },
    },
  },
  {
    rules: {
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-misused-promises': 'error',
      '@typescript-eslint/switch-exhaustiveness-check': 'error',
      '@typescript-eslint/consistent-type-imports': ['error', { fixStyle: 'inline-type-imports' }],
      '@typescript-eslint/no-non-null-assertion': 'error',
      '@typescript-eslint/ban-ts-comment': [
        'error',
        { 'ts-expect-error': 'allow-with-description', 'ts-ignore': true, minimumDescriptionLength: 10 },
      ],
    },
  },
  {
    files: ['**/*.test.ts', '**/*.test-d.ts', '**/*.test-types.ts'],
    rules: { '@typescript-eslint/no-unsafe-assignment': 'off', '@typescript-eslint/no-unused-vars': 'off' },
  },
);
```
Flat-config helper aur preset names typescript-eslint/ESLint versions ke saath badalte hain: apni installed versions ke docs se verify karo. TS 7 par type-aware ESLint chalane ke liye `typescript` ko TS 6 alias par rakhna padega (4.1).

**(d) Oxlint + tsgolint (TS 7 stacks)**

```bash
pnpm add -D oxlint oxlint-tsgolint@7
pnpm oxlint --type-aware                       # type-aware rules (TS ≥ 7.0 chahiye)
pnpm oxlint --type-aware --type-check          # compiler errors bhi, ek shared program me
pnpm oxlint --type-aware --debug timings       # per-rule time: kaunsa rule slow
```
```jsonc
// .oxlintrc.json (concept: rule names `typescript/*` namespace me)
{
  "rules": {
    "typescript/no-floating-promises": "error",
    "typescript/no-misused-promises": "error"
  }
}
```
Migration: ESLint config se parity check manually karo (59/61 rules, custom plugins ka koi equivalent nahi). Parallel run ek release cycle tak rakho, phir ESLint type-aware rules hatao.

**(e) Type debugging toolkit**

```ts
// debug-types.ts
export type Prettify<T> = { [K in keyof T]: T[K] } & {};               // intersections flatten (hover/error readability)
export type Show<T> = T extends infer U ? { [K in keyof U]: U[K] } : never;   // distribute karke expand

declare const something: Show<ReturnType<typeof makeThing>>;
const _probe: never = something;        // ❌ deliberate error: message me `something` ka expanded type print hota hai

// Playground/twoslash style (docs tooling me):
const x = [1, 'a'] as const;
//    ^?   (twoslash query: x ka type dikhata hai)

// Hover me "..." truncation ho to: type alias me naam do, aur `Prettify`.
declare function makeThing(): { a: 1 } & { b: 2 };
```
Workflow: minimal repro file banao (`strict: true`), `Prettify/Show`, `never`-probe, phir TS version badal kar (Playground version selector) dekho ki behavior version-specific hai ya nahi.

**(f) Type coverage ratchet**

```bash
npx type-coverage --at-least 98 --strict --ignore-catch      # flags: apne version ke docs se verify karo
npx type-coverage --detail | head -n 30                       # sabse zyada `any` kahan
```
```powershell
npx type-coverage --detail | Select-Object -First 30
```
Isko 4.11 ke ratchet script ke saath use karo: percentage sirf badh sakti hai.

**(g) Composite CI pipeline (conceptual)**

```yaml
# .github/workflows/ci.yml
name: ci
on: [pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<pinned-sha>          # SHA pin (supply chain)
      - uses: pnpm/action-setup@<pinned-sha>
      - uses: actions/setup-node@<pinned-sha>
        with: { node-version: 24, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm typecheck                           # tsc --noEmit (policy: tsc --showConfig gate, 4.2)
      - run: pnpm lint                                # type-aware
      - run: pnpm test:types                          # vitest typecheck / tsd
      - run: pnpm ratchet && pnpm type-budget         # 4.11 scripts
      - run: pnpm check:pkg                           # publint + attw (libraries)
      - run: pnpm check:contracts                     # codegen drift (4.10)
```
Gates ko parallel jobs me bhi baant sakte ho. Sabse mehenge (type-aware lint) ko cache/affected-only se bachao.

### 6. Real Enterprise Production Scenarios

- **Design-system library**: har release par type tests + API Extractor report diff, kyunki consumers ke builds type changes se tootte hain.
- **TS 5→6→7 upgrade**: type-tests ne inference changes (4.4 me `this`-less method inference) pakde, ordering diffs `--stableTypeOrdering` ke saath debug hue.
- **Async bug class**: `no-floating-promises` ne ek hafte me dozens silent-failure bugs dhoondhe.
- **`any` leakage audit**: `no-unsafe-*` + type-coverage se dashboards.
- **Lint time 12 min → seconds**: type-aware rules ko native toolchain par shift ya CI-only/changed-files strategy (measure aur parity verify).
- **"Type instantiation excessively deep"** after library upgrade: minimal repro + trace se culprit schema/util type, depth cap.
- **Cross-team repro culture**: Playground link + TS version + flags har type bug report me.
- **Architecture tests**: boundary lint se "feature A ne feature B ka internal import kiya" CI me fail.

### 7. Common Implementation Mistakes

- Type tests likhna lekin unhe `tsc`/CI include me na rakhna (silently kabhi nahi chalte).
- `Equal` ke limits (intersection vs flattened) na jaanna aur false negatives par confuse hona.
- `@ts-ignore`/bina description ke `@ts-expect-error`.
- Type-aware rules ko locally off rakhna ("slow hai"), CI me bhi enable na karna.
- Linter config me `parserOptions.project` ko galat tsconfig par point karna (files program me nahi) ya `include` bahut bada.
- `no-explicit-any` ko error karke hi `any` ko `as any`/`unknown as` se bypass hone dena (iske liye `no-unsafe-*` + review).
- Lint migration me rule parity verify na karna (59/61 matlab 2 missing rules, aur custom plugins ka equivalent nahi).
- Perf/type debugging me guesswork, trace nahi.
- Playground me alag TS version/flags par repro karke "bug" file karna.
- `ts-reset` jaisi global changes ko library code me use karna.
- Type tests me implementation details assert karna (brittle), public behavior assert karna chahiye.

### 8. Performance Implications

- **Type-aware lint** poore TS program ka cost leta hai (program build + per-rule checker queries). Rule-level timings (`--debug timings` jaise tools) se top-heavy rules (e.g., `no-floating-promises`) pehchano. Oxlint ke timings example me ek hi rule total lint time ka lagbhag 28% le raha tha.
- **Shared program** (lint + typecheck ek hi pass: `--type-check`) duplicate setup cost bachata hai.
- **Type tests** extra type-check work hain, lekin chhote; heavy generic tests me instantiations badhte hain (ek hi file me hazaron cases mat daalo).
- **CI parallelism**: gates alag jobs me; cache `.tsbuildinfo`, lint cache, pnpm store.
- **Editor**: ESLint type-aware extension ke saath tsserver aur lint server dono memory lete hain; incremental/changed-only linting.
- Runtime par in sab ka cost zero (sirf CI/dev time).

### 9. Security Implications

- **Lint rules = security controls ke early warning**: `no-floating-promises`, `no-unsafe-*`, `no-implied-eval`, `no-non-null-assertion`, `restrict-template-expressions`, `no-unnecessary-type-assertion`. Dedicated security linters (eslint-plugin-security, Semgrep) type info ke bina limited hote hain, dono ko combine karo (→ 11.x).
- **Tooling supply chain**: ESLint plugins, Oxlint/tsgolint binaries (native), type-test libs, generators CI me execute hote hain. Lockfile, provenance, pinned actions (SHA), minimal permissions (`permissions: contents: read`).
- **Untrusted PR code + lint/typecheck**: `tsc`/lint config files (eslint.config.js, vitest.config.ts) executable code hain. Forked PRs par secrets ke bina, sandboxed runners par chalao.
- **Trace/diagnostic artifacts** me source paths aur type names; public artifacts me upload mat karo (4.11).
- **Type tests security guarantee nahi dete.** Ye API contracts ke regressions pakadte hain, runtime safety nahi (4.1).
- **Native binaries (Go/Rust)** ki trust: checksums/provenance, version pinning.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Type tests | `@ts-expect-error` + `Expect/Equal` / expect-type (Vitest) / tsd / TSTyche | Zero-dep vs ergonomic fluent API vs dedicated runner |
| Lint (type-aware) | typescript-eslint / Oxlint+tsgolint / Biome | Ecosystem+plugins vs speed (needs TS 7) vs all-in-one coverage differences (verify rules) |
| Architecture rules | eslint boundaries / dependency-cruiser / Nx module boundaries | Granularity vs setup |
| Type metrics | `type-coverage` / ESLint `no-unsafe-*` counts / custom ratchet | Single number vs rule-level detail |
| API governance | API Extractor / type-tests / manual review | Diffable report vs lightweight |
| Debugging | Playground + minimal repro / trace / editor hover | Shareable vs deep |
| Global fixes | `ts-reset` / local wrappers | Convenience vs global surprise |

### 11. Best Practices & When NOT to Use Them

- **Public type APIs ke liye type tests mandatory**; internal app code me selective.
- Type-aware lint CI me hamesha; local me fast subset. `no-floating-promises`, `no-misused-promises`, `no-unsafe-*`, `switch-exhaustiveness-check`, `consistent-type-imports`, `ban-ts-comment(description)`.
- Gates ko cheap-to-expensive order me; **budgets** (instantiations), **ratchets** (any/ignores/type-coverage), **drift checks**.
- Bug reports me Playground link + TS version + flags.
- Lint toolchain migrations parallel-run karke, parity verify karke.
- **Kab NOT**: type tests har internal helper par; `strict-boolean-expressions`/over-pedantic rules jo noise banate hain bina value ke; global `ts-reset` library code me; native lint toolchain par jump bina rule/plugin parity check ke; perf gates jo flaky wall-time par depend karein (deterministic counters prefer).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I treat types as code that needs tests, lint and observability. For public type APIs and utility types, I write compile-time tests: positive assertions using an equality helper or expect-type's toEqualTypeOf, and negative tests with ts-expect-error, which fails if the expected error disappears, so the test is self-verifying. These run in the typecheck pipeline, not at runtime, and they act as canaries for TypeScript upgrades, which can change inference. I know the equality helper is identity-based, so I flatten intersections before comparing. TypeScript's type system has deliberate holes, so I cover them with type-aware lint rules: no-floating-promises and no-misused-promises for the async void-callback hole, the no-unsafe family for any leakage, switch-exhaustiveness-check, consistent-type-imports for transpiler compatibility, and ban-ts-comment requiring a description. Type-aware linting is expensive because it builds a full TypeScript program, so I run it in CI, keep tsconfig includes tight, and in 2026 I would evaluate native options like Oxlint's tsgolint, which tracks TypeScript 7 and covers most typescript-eslint type-aware rules, while checking rule parity and custom-plugin needs, since it's not a drop-in for every setup. My CI composition runs from cheap to expensive: ratchets and format, typecheck, type-aware lint, type tests, package checks like publint and Are-the-Types-Wrong, and a deterministic type-check budget on instantiation counts. For debugging types, I make a minimal repro in the Playground, expand types with a Prettify helper or a deliberate never-probe, check d.ts emit to see how inferred types print, and use extended diagnostics and traces for performance. I also pin CI actions, avoid secrets on forked PRs, and remember that none of these checks replaces runtime validation at trust boundaries."

**Likely follow-ups**: *How do you test types? Why does `@ts-expect-error` make a good test? What are the limits of the `Equal` helper? Which lint rules do you consider essential and why? How would you speed up type-aware linting? How do you debug "Type instantiation is excessively deep"? How would you gate type-level regressions in CI?*

### 13. Official Documentation & Further Reading

- typescript-eslint docs: "Linting with Type Information", rule docs (`no-floating-promises`, `no-misused-promises`, `no-unsafe-*`, `switch-exhaustiveness-check`, `ban-ts-comment`, `consistent-type-imports`)
- Oxlint docs: "Type-Aware Linting" guide; the tsgolint v7 announcement and repository
- Vitest docs: "Testing Types" (`expectTypeOf`, typecheck mode); `expect-type`, `tsd`, TSTyche docs
- TypeScript Playground docs; TypeScript Wiki "Performance" and "Performance Tracing"
- `type-coverage`, `knip`, `dependency-cruiser` docs

---

# Chapter 4: Recap, Mental Models & Cross-References

**12 mental models jo aage ke chapters me kaam aayenge**:

1. **Types erase hote hain** (4.1). TS compile-time layer hai. Checker aur transpiler alag kaam hain, aur TS 7 native compiler API ke bina aata hai (7.1 tak alias).
2. **tsconfig = build contract** (4.2). `module` (emit) vs `moduleResolution` (lookup). Critical options explicit likho, kyunki TS 6 ne defaults badal diye.
3. **Narrowing = control-flow evidence** (4.3). Discriminated unions + `assertNever` + `satisfies` se impossible states unrepresentable. `unknown` boundaries par.
4. **Generics = relationships** (4.4). Type parameter ≥ 2 jagah; return-only `T` = disguised assertion. Variance (`in`/`out`) library design ka hissa hai.
5. **Type-level programming = budgeted** (4.5). Distribution, `infer`, recursion limits. Public API boundaries par, tests ke saath.
6. **Brands + Result + exhaustive tables** (4.6). Domain primitives ko brand karo, validating constructor me ek hi `as`.
7. **TS intentionally unsound** (4.7). Array/property covariance, `readonly` assignable, `void` callbacks, mass assignment. Holes jahan hurt karte hain wahan design/runtime guard lagao.
8. **Erasable subset** (4.8). Enums/namespaces/parameter properties/legacy decorators code emit karte hain. Policy per-package, `using` for cleanup.
9. **Publish = two resolutions** (4.9). `exports` with `types` first, publint + attw, dual-package hazard, script vs module, augmentation = unchecked claim.
10. **Parse at the boundary** (4.10). Schema-first ya contract-first, strict unknown keys, explicit coercion, fail-fast env, drift gates.
11. **Scale = measure + ratchet** (4.11). Trace-first perf, project references/custom conditions, strict ramp, governance, TS 6→7 playbook.
12. **Types need tests, lint, tooling** (4.12). `@ts-expect-error` self-verifying tests, type-aware lint (typescript-eslint / tsgolint), CI gates, minimal-repro debugging.

**Forward references (inhe wahan deep karunga, yahan repeat nahi)**:

| Concept (Ch 4) | Deep dive |
|---|---|
| Typed props, generic components, hooks, discriminated props, `useReducer` unions | 5.x, 6.x |
| Redux Toolkit / React Query generics, state modeling | 5.x, 6.x |
| Bundle/code-splitting, type-only imports and tree-shaking, barrel files in bundles | 6.x, 12.x |
| Typed SSR/route data, server actions validation | 7.x |
| Module Federation / micro-frontend shared types, `remoteEntry` contracts | 9.x |
| Schema validation, mass assignment, prototype pollution, CSP/Trusted Types, supply chain, CI hardening | 11.2, 11.3, 11.5, 11.6 |
| Performance budgets in CI, RUM, CWV | Ch 12 |
| Chunk-load recovery, version skew, rollout/rollback, CI caching | 13.4, 13.8 |
| Interview question banks (consolidated) | 17.9 |

**Note on "no practice yet"**: Chapters 1–2 ki tarah is chapter me bhi koi quiz/exercise nahi diya. Interview question banks Chapter 17 (17.9) me consolidated aayenge.

---

# Verification notes (sources consulted while writing)

Version-sensitive claims in this chapter were checked against these sources at the time of writing (December 2026). Re-verify before quoting exact version numbers in an interview.

**Checked against sources:**
- **TS 7.0 (stable July 2026), no programmatic API until 7.1, `tsc6` compat package, benchmark table (7.7x–11.9x), memory deltas, Canva/Loop anecdotes, fixed number of checker workers, parallel project-reference builds:** Microsoft DevBlogs TS 7.0 announcement, 7.0 RC and 7.0 Beta posts. Numbers are vendor-published.
- **TS 6.0 defaults, deprecations, `ignoreDeprecations`, `--stableTypeOrdering`, `types` default, `rootDir` behaviour, `tsc file.ts` + tsconfig error, `#/` imports, `ts5to6`:** a detailed community migration guide citing TS 6.0 PRs (secondary source). Re-check against the official TS 6.0 post.
- **Node type stripping (stable since v25.2.0/v24.12.0, no warning in v26, `--experimental-transform-types` removed, decorators unsupported, namespaces without runtime code supported, tsconfig ignored, `node_modules` refused):** Node.js "Modules: TypeScript" docs (nightly docs for v26/v28).
- **Standard vs legacy decorators:** TypeScript 5.0 release notes and 5.0 beta post (new decorators not compatible with `--emitDecoratorMetadata`, no parameter decorators; `--experimentalDecorators` continues for the foreseeable future); TSConfig reference for `experimentalDecorators`.
- **TS 7 compiler-API gap and affected tools (ts-morph, typedoc, type-aware typescript-eslint) and the `experimentalDecorators` + `emitDecoratorMetadata` review flag:** a third-party migration scanner repo (`tsgo-ready`). Secondary source.
- **tsgolint v7 / Oxlint type-aware linting (stable 22 July 2026, tracks TS 7.0.2, 59 of 61 rules, needs TS ≥ 7.0, `--type-aware`/`--type-check`/`--debug timings`, 12–18x vendor benchmark, typescript-eslint fork status, legacy-option limits):** Oxc project blog, the tsgolint repository README and an InfoQ report (Sept 2026). The README also shows larger benchmark numbers in places: treat all speedups as vendor-reported.
- **Schema libraries (Zod 4.x, Valibot 1.x, ArkType 2.x all implementing Standard Schema; Zod 4.5 `z.compile()`; Standard Schema's scope limits):** Zod's 4.5 release post plus several 2026 comparison articles (blogs, secondary). Benchmarks differ per source and workload, so none are quoted as numbers here.

**From background knowledge, not re-checked (verify before quoting):**
- 4.1: exact `isolatedDeclarations` semantics per tool; TS 7 flag parity for `--generateTrace`/`--extendedDiagnostics`; exact npm alias names for the TS 6/7 side-by-side setup.
- 4.2: `experimentalDecorators`/`emitDecoratorMetadata` status in TS 7; NestJS compatibility with `verbatimModuleSyntax`; `${configDir}` support details.
- 4.3: exact conditions for inferred type predicates (5.5); `TS2590` union-size limit; interface-vs-intersection performance claims (version-dependent heuristics).
- 4.4: literal-widening rule details; `NoInfer` (5.4), `const` type parameters (5.0), explicit variance annotations (4.7), method-vs-property variance under `strictFunctionTypes`; React 19 `ref` as a prop and generic components.
- 4.5: exact instantiation-depth limits (~100 non-tail, ~1000 tail-recursive) and the TS2589/TS2590 thresholds; tail-recursion elimination (4.5); template-literal `infer` matching behaviour; `Equal<A, B>` trick semantics across versions.
- 4.6: `Omit`'s `K extends keyof any`, `type-fest` definitions of `RequireAtLeastOne`/`XOR`, NestJS serializer behaviour, `unique symbol` brand pattern with declaration emit.
- 4.7: the exact list of soundness holes' current behaviour per TS version; implicit-index-signature rule for `interface`; weak-type-detection wording; `readonly T[]` → `T[]` enforcement.
- 4.8: whether TS 7.0 keeps `experimentalDecorators`/`emitDecoratorMetadata` (check the typescript-go `CHANGES` file and your framework's docs); numeric-enum assignability after 5.0; `useDefineForClassFields` default per target; runtime support for `Symbol.dispose` / `DisposableStack` per engine; TS1272 behaviour.
- 4.9: `tsup --dts` output file naming per version; the Node versions in which `require(esm)` is unflagged; `moduleDetection` details; exact `attw --profile` names.
- 4.10: exact Zod 4 top-level helpers (`z.email()`, `z.uuid()`, `z.url()`, `z.iso.datetime()`), `.brand()`, `.catch()`, `.pipe()` semantics; Standard Schema type names (`StandardSchemaV1.InferOutput`, `Issue` shape); `z.coerce` edge cases (`''`/`null` → `0`, `'false'` → `true`); NestJS `ValidationPipe` options; `openapi-typescript`/GraphQL Codegen CLI flags.
- 4.11: `customConditions` interplay with specific bundlers; Turborepo `tasks` vs Nx `targetDefaults` syntax; `--extendedDiagnostics` output format (and whether TS 7 keeps it identical); `@typescript/analyze-trace` behaviour under TS 7; ratchet-script regex heuristics.
- 4.12: typescript-eslint flat-config helper API (`defineConfig` from `eslint/config` vs the older `tseslint.config`), preset names, `projectService` behaviour with TS 7; Vitest typecheck option names; `type-coverage` flags; `@oxlint/migrate` coverage; `ts-reset` behaviour; GitHub Action versions (pin to SHAs per your org policy).
- Chapter 3 content was not available while writing this chapter, so cross-references point to Chapters 1, 2 and later chapters only.

---

**End of Chapter 4 (4.1 – 4.12).**
