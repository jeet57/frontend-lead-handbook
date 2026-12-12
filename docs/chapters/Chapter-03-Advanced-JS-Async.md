---
title: 3. Advanced JavaScript & Asynchronous Execution
---

# CHAPTER 3: Advanced JavaScript & Asynchronous Execution

> **Language rule:** explanations in Hinglish (technical terms in English). **Point 12 ("Senior / Lead / Staff-Level Interview Explanation") of every topic is pure English** so it can be spoken directly in interviews.
>
> **Per-topic structure (13 points):** 1 Conceptual Explanation · 2 Why It Exists · 3 Internal Working · 4 ASCII Diagrams · 5 Production-Grade Code · 6 Enterprise Scenarios · 7 Common Mistakes · 8 Performance · 9 Security · 10 Alternatives & Trade-Offs · 11 Best Practices & When NOT to Use · 12 Interview Explanation · 13 Official Docs & Further Reading

### Terminology locks (Chapter 1 and Chapter 2 locks still apply, with these additions)

- **tick** = one hop through the microtask queue. Informal unit used to analyse ordering. It is *not* a libuv loop iteration. The libuv unit is always called a "**loop iteration**", and its stages are "**libuv phases**".
- **promise job** = the microtask that promise machinery enqueues (the spec's *PromiseReactionJob* / *PromiseResolveThenableJob*).
- **settled** = fulfilled or rejected. **resolved** = "locked in", which may still be *pending* (for example, resolved with another promise).
- **thenable** = any object with a callable `then`.
- **cancellation** = always *cooperative*, via `AbortSignal`. A Promise itself cannot be cancelled.
- **ELU** = Node's event loop utilization.
- **chunk** = one unit of stream data · **backpressure** = consumer's "slow down" signal to the producer · **highWaterMark (HWM)** = soft buffer limit.
- **operational error** = expected runtime failure (network, bad input) · **programmer error** = bug.
- **structural sharing** = a new immutable value reuses unchanged parts of the old one by reference.
- **observer** = subscriber to events/values · **hot vs cold** observable (hot = source independent of subscribers, cold = new execution per subscribe).
- **dependency graph** = reactive sources → computeds → effects · **glitch** = a derived value briefly observed in an inconsistent state · **fine-grained** = only the dependent node updates.
- **agent** (Ch 1–2 lock) = thread + event loop; a Worker is a separate agent.
- **instant** = exact point on the timeline (UTC epoch) · **wall-clock time** = what a wall clock shows (no zone) · **IANA zone ID** = e.g. `Europe/Berlin` (carries rules) · **offset** = `+01:00` (a snapshot, not a rule).
- **view vs copy** = `subarray` (aliases the same memory) vs `slice` (copies).

### Chapter 3 contents

| # | Topic |
|---|---|
| 3.1 | Event Loop Deep Dive: Browser vs Node (libuv phases, `nextTick`, `setImmediate`, thread pool, ELU) |
| 3.2 | Promises & `async`/`await` Internals (jobs, ticks, thenables, unhandled rejections, combinators) |
| 3.3 | Async Concurrency Control & Cancellation (AbortSignal, pools, retries, single-flight, races, idempotency) |
| 3.4 | Generators, Async Iterators & the Streams API (backpressure) |
| 3.5 | Error Handling & Resilience Design in Async Code (`cause`, `AggregateError`, Result types, taxonomies, circuit breakers) |
| 3.6 | Functional Patterns, Immutability & Structural Sharing |
| 3.7 | Event-Driven Patterns: `EventTarget`, EventEmitter, Pub/Sub, Observables |
| 3.8 | Reactivity Models: Dirty-checking, Virtual DOM, Proxy-based tracking, Signals (and the TC39 Signals proposal) |
| 3.9 | Workers, `SharedArrayBuffer`, `Atomics`, Transferables & WebAssembly Interop |
| 3.10 | Dates & Time Correctness: `Date` pitfalls, `Temporal`, `Intl`, Time Zones |
| 3.11 | Modern ECMAScript Tour: Iterator Helpers, Set Methods, `groupBy`, Explicit Resource Management & Safe Adoption |
| 3.12 | Binary Data & Serialization: ArrayBuffer, TypedArrays, `DataView`, `structuredClone`, JSON cost, Compression |

---

## 3.1 Event Loop Deep Dive: Browser vs Node (libuv Phases, `nextTick`, `setImmediate`, Thread Pool, ELU)

### 1. Detailed Conceptual Explanation

2.6 me browser ka event loop (HTML Standard) cover hua tha. **Node ka event loop alag cheez hai**: HTML spec ka nahi, **libuv** ka loop hai. Node = **V8 + libuv + C++ bindings + core JS modules**. JS ek hi **main thread** par chalti hai, lekin libuv ke paas ek **thread pool** bhi hai, aur kernel-level async I/O (epoll/kqueue/IOCP) bhi.

**Do alag baatein confuse mat karo**:
- **Network I/O** (sockets, HTTP) kernel ke async mechanism se hota hai, thread pool use nahi karta.
- **Thread pool** (default size **4**, `UV_THREADPOOL_SIZE` se max 1024) in kaamon ke liye hai: `fs.*`, `dns.lookup`, `crypto` (pbkdf2, scrypt, randomBytes...), `zlib`, aur kuch native addons (bcrypt/argon2 jaise).

**libuv loop iteration ke phases** (har iteration me is order me):

1. **timers**: expired `setTimeout`/`setInterval` callbacks.
2. **pending callbacks**: kuch deferred system-level I/O callbacks.
3. **idle, prepare**: internal.
4. **poll**: naye I/O events retrieve karo aur unke callbacks chalao. Poll phase **block** bhi kar sakta hai (I/O ka wait), lekin sirf tab jab koi immediate/timer pending na ho.
5. **check**: `setImmediate` callbacks.
6. **close callbacks**: `socket.on('close')` jaise.

**Microtasks aur `process.nextTick`** (Node-specific):
- `process.nextTick` queue aur promise microtask queue **dono alag** hain. Jab bhi native se JS callback return hota hai, Node pehle **nextTick queue poori drain** karta hai, phir **microtask queue poori drain** karta hai, aur agar microtask ne naya nextTick queue kar diya to dobara. Matlab nextTick **promise jobs se pehle** chalta hai.
- **Node 11 se** microtasks har individual timer/immediate callback ke **beech** me drain hote hain (pehle sirf phase ke end par). Isse browser behaviour se match hua (2.6 ka `t1, p1, t2` example).
- Dono queues **recursive** hon to I/O ko starve kar dete hain (2.6 ki microtask starvation ka Node version).

**`setTimeout(fn, 0)` vs `setImmediate(fn)`**:
- Main module se call karo to order **non-deterministic** hai (process kitni jaldi loop start karta hai us par depend karta hai).
- **I/O callback ke andar** se call karo to `setImmediate` **hamesha pehle** (kyunki poll ke baad check phase aata hai, aur timers agli iteration me).
- Node me `setTimeout` ka delay <1 ho to 1 ms kar diya jata hai. Delay sirf **minimum threshold** hai, guarantee nahi.

**Event loop health ke do metrics**: **event loop delay** (kitni der se callbacks late chal rahe hain) aur **ELU** (event loop utilization: loop kitna waqt *active* raha vs idle). 2.6 me delay histogram dikha chuka hoon. ELU `performance.eventLoopUtilization()` deta hai.

**Worker threads** (`node:worker_threads`): har Worker ka **apna Isolate aur apna event loop** hota hai (→ 3.9).

### 2. Why the Concept Exists

- **2009, Node ka original idea**: thread-per-connection servers memory aur context-switch me bahut mehenge the. Single-threaded event loop + non-blocking I/O se hazaron idle connections sasti ho gayin.
- **libuv ka aana**: Node pehle Unix-only tha. Windows support ke liye **IOCP** ko Unix ke epoll/kqueue ke saath ek common abstraction ke peeche chhupana tha. Wahi libuv hai.
- **Thread pool kyun**: filesystem aur `getaddrinfo` jaise operations ke liye portable true-async kernel API nahi thi. To blocking call ko pool ke thread par chalakar completion ko loop me wapas post kiya jata hai.
- **Node 11 ka microtask change**: browser aur Node me promise/timer ordering alag hone se isomorphic code me bugs aate the. Isliye align kiya gaya.

### 3. Internal Working & Execution Flow

**libuv `uv_run` (simplified)**:

```
while (loop alive) {
  update loop time (cached: timers isi "now" se compare hote hain)
  run due timers
  run pending callbacks
  idle / prepare handles
  poll timeout = 0     if: setImmediate pending / closing handles / no active work
               = next timer's due time   else if a timer exists
               = infinite                else
  poll for I/O (block up to timeout) → run I/O callbacks
  check handles  (setImmediate)
  close callbacks
}
```
- Loop time **cached** hoti hai. Agar ek sync callback 500 ms le leta hai to uske baad due timers late chalte hain (loop starvation ka direct asar).
- **JS ↔ native boundary**: har native callback `MakeCallback` se JS me aata hai. Callback khatam hote hi `InternalCallbackScope` close hota hai aur nextTick + microtask drain hota hai. Isi jagah "per-callback drain" implement hota hai.

**Ek `fs.readFile` ka safar**: JS → C++ binding → `uv_queue_work` (thread pool) → worker thread blocking read karta hai → completion loop ko `uv_async` se signal → poll phase me callback → JS callback → nextTick/microtasks drain.

**`dns.lookup` ka gotcha**: `dns.lookup` (jo `http.request`/`fetch` default me use karte hain) `getaddrinfo` ko **thread pool** me chalata hai. `dns.resolve*` c-ares se network par chalta hai, pool nahi. Agar DNS slow ho aur bahut saari lookups ek saath pending hon, to 4 threads bhar jate hain aur **unrelated `fs`/`crypto` calls bhi wait karti hain**. Ye classic "random slowdowns" incident hai.

### 4. ASCII Diagrams

```
 Node loop iteration (libuv phases)

   ┌──────────┐   ┌────────────────┐   ┌──────────────┐   ┌────────────────────────────┐
   │ timers   │──►│ pending cbs    │──►│ idle/prepare │──►│ POLL (I/O callbacks;       │
   └──────────┘   └────────────────┘   └──────────────┘   │  may block for I/O)        │
        ▲                                                  └─────────────┬──────────────┘
        │                                                                ▼
   ┌──────────────────┐                                         ┌─────────────────┐
   │ close callbacks  │◄────────────────────────────────────────│ check:          │
   └──────────────────┘                                         │ setImmediate    │
                                                                └─────────────────┘
 Har JS callback ke baad:  drain nextTick queue ─► drain microtasks ─► (repeat jab tak dono khaali)
```
```
 Kaun kahan chalta hai
 ┌──────────── main thread ───────────┐      ┌──────── libuv thread pool (default 4) ────────┐
 │ V8 + JS + event loop               │◄────►│ fs · dns.lookup · crypto (pbkdf2/scrypt) ·    │
 └──────────────┬─────────────────────┘      │ zlib · native addons (bcrypt/argon2)          │
                │ kernel async (epoll/kqueue/IOCP)  └───────────────────────────────────────┘
                ▼
        sockets / HTTP / TCP  (pool use NAHI karte)
```
```
 Browser (2.6) vs Node
                      Browser                           Node
 rendering step       haan (vsync par)                  nahi
 nextTick             nahi                              haan (microtasks se pehle)
 setImmediate         nahi (MessageChannel hack)        haan (check phase)
 microtask drain      har task ke baad                  har callback ke baad (Node ≥ 11)
 timers               nested clamp ~4ms, bg throttling  min 1ms, throttling nahi
 input events         haan, priority queues             nahi
```

### 5. Production-Grade Code Examples

**(a) Ordering lab (CommonJS file, `node order.cjs`)**

```js
// order.cjs
const fs = require('node:fs');
console.log('start');
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
queueMicrotask(() => console.log('queueMicrotask'));
console.log('end');

fs.readFile(__filename, () => {                      // I/O callback ke andar
  setTimeout(() => console.log('io: timeout'), 0);
  setImmediate(() => console.log('io: immediate'));  // yeh HAMESHA timeout se pehle
});
```
Expected: `start, end, nextTick, promise, queueMicrotask`, phir `timeout`/`immediate` (main module se: order machine par depend), aur `io: immediate` **hamesha** `io: timeout` se pehle. ESM entry file me microtask/nextTick ka relative order alag ho sakta hai (module evaluation khud promise job context me chalta hai), isliye apne Node version par confirm karo.

**(b) Thread pool lab (Windows-friendly)**

```js
// pool-lab.mjs
import crypto from 'node:crypto';
const N = 8;
const t0 = performance.now();
await Promise.all(Array.from({ length: N }, () =>
  new Promise((res, rej) =>
    crypto.pbkdf2('pw', 'salt', 200_000, 64, 'sha512', (e) => (e ? rej(e) : res())))));
console.log(`UV_THREADPOOL_SIZE=${process.env.UV_THREADPOOL_SIZE ?? '4 (default)'} → ${(performance.now() - t0).toFixed(0)} ms`);
```
```powershell
# PowerShell (Windows): env var pehle set karo, phir run
node pool-lab.mjs
$env:UV_THREADPOOL_SIZE = 8; node pool-lab.mjs
Remove-Item Env:UV_THREADPOOL_SIZE
```
```bash
# bash/zsh
UV_THREADPOOL_SIZE=8 node pool-lab.mjs
```
`UV_THREADPOOL_SIZE` **process start se pehle** set hona chahiye (script ke andar baad me set karna Windows par kaam nahi karta, aur pool pehli use par ban jata hai). Expected: 8 tasks par 4 threads me do "waves" lagte hain, to 8 threads (aur ≥8 cores) par time lagbhag aadha. Cores kam hon to gap chhota hoga.

**(c) Loop health: delay + ELU + load shedding (Express/Nest middleware)**

```ts
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';
import type { Request, Response, NextFunction } from 'express';

const hist = monitorEventLoopDelay({ resolution: 10 });
hist.enable();

let lagP99Ms = 0;
let elu = 0;
let lastElu = performance.eventLoopUtilization();

setInterval(() => {
  lagP99Ms = hist.percentile(99) / 1e6;                       // ns → ms
  hist.reset();
  const delta = performance.eventLoopUtilization(lastElu);    // pichhle sample se ab tak ka delta
  elu = delta.utilization;
  lastElu = performance.eventLoopUtilization();
}, 1000).unref();                                             // timer process exit na roke

export const loopMetrics = () => ({ lagP99Ms, elu });

export function loadShedding({ maxLagMs = 250, maxElu = 0.97 } = {}) {
  return (req: Request, res: Response, next: NextFunction) => {
    if (req.path === '/healthz') return next();               // liveness ko shed mat karo (restart loop ban jata hai)
    if (lagP99Ms > maxLagMs || elu > maxElu) {
      res.set('Retry-After', '2').status(503).json({ error: 'overloaded' });  // jaldi fail, queue mein na ghuso
      return;
    }
    next();
  };
}
```
Fastify me ye kaam `@fastify/under-pressure` plugin karta hai. Thresholds apne SLO aur load test se nikaalo, ye numbers illustrative hain.

**(d) Yield to I/O (microtask nahi, `setImmediate`)**

```ts
import { setImmediate as yieldIO } from 'node:timers/promises';

export async function processChunked<T>(items: readonly T[], fn: (x: T) => void, budgetMs = 8) {
  let i = 0;
  while (i < items.length) {
    const deadline = performance.now() + budgetMs;
    while (i < items.length && performance.now() < deadline) fn(items[i++]);
    await yieldIO();           // poll phase chalne do: naye requests/timers serve ho sakte hain
  }
}
// ❌ await Promise.resolve() yahan kaam nahi karta: microtask hai, I/O ko wapas control nahi milta (2.6)
```
Heavy CPU (big `JSON.parse`, SSR render, image/PDF) ke liye asli fix Worker/alag process hai (→ 3.9). Chunking sirf medium kaam ke liye.

**(e) Graceful shutdown (loop drain karna)**

```ts
const server = app.listen(3000);
let closing = false;
async function shutdown(signal: string) {
  if (closing) return;
  closing = true;
  console.log(`${signal}: stop accepting, drain in-flight`);
  server.close(() => process.exit(0));                // naye connections band, in-flight khatam hone do
  setTimeout(() => process.exit(1), 10_000).unref();  // hard deadline: Kubernetes terminationGracePeriod se chhota rakho
}
process.on('SIGTERM', () => void shutdown('SIGTERM'));
process.on('SIGINT', () => void shutdown('SIGINT'));
```
Keep-alive connections `server.close` ko rok sakte hain: `server.closeIdleConnections()` (Node 18.2+) use karo.

### 6. Real Enterprise Production Scenarios

- **BFF / Next.js SSR server**: React render CPU-bound hai aur ek event loop par chalta hai. Ek heavy page render baaki requests ka p99 kharab kar deta hai. Capacity planning me "pod ka concurrency" sochna padta hai, sirf RPS nahi (→ 7.x).
- **Password hashing** (bcrypt/argon2) thread pool bharta hai. Login spike me unrelated `fs`/DNS slow.
- **Kubernetes**: liveness probe event loop par chalti hai. Loop blocked → probe fail → pod restart → load dusre pods par → cascade. Autoscaling CPU par karoge to async-I/O-bound service ka CPU low rehta hai, lekin ELU high ho sakta hai. ELU ya request latency par scale karo.
- **`dns.lookup` stampede** (service discovery flap ke dauran) se pool starvation.
- **Large JSON/CSV export** endpoint jo `JSON.stringify` sync karta hai: sab requests freeze.
- **Sync logging / `fs.*Sync` in request path** (config reload, template read).
- **Isomorphic code** jo `process.nextTick` pe depend karta hai aur browser me chalna band.

### 7. Common Implementation Mistakes

- `setTimeout(0)` vs `setImmediate` ka order assume karna (main module me non-deterministic).
- Recursive `process.nextTick` ya recursive promise chain (I/O starvation).
- `*Sync` APIs request path me (`readFileSync`, `pbkdf2Sync`, `execSync`).
- Maan lena ki `async function` ka matlab non-blocking hai. Sync CPU work async function ke andar bhi loop block karta hai.
- Thread pool size blindly badhana. Zyada threads + kam cores = context switching. Pehle measure karo ki pool saturate ho raha hai.
- `process.on('uncaughtException')` me log karke process chalate rehna (state corrupt ho sakta hai).
- Liveness probe ko heavy dependency checks se jodna.
- Load shedding me health endpoints ko bhi shed kar dena.

### 8. Performance Implications

- Node ka throughput I/O-bound kaam me excellent hai, CPU-bound kaam me single core par saturate hota hai. Scale-out = multiple processes/pods (cluster, PM2, containers) ya Workers.
- **ELU** loop ki saturation dikhata hai: sustained >0.9 matlab headroom nahi. Latency queueing se badhti hai (Little's law, → 3.3).
- Thread pool wait time invisible hota hai (callbacks late). Pool pressure ko `perf_hooks` se ya `--cpu-prof` me native frames se dekho.
- Per-callback microtask drain ka overhead negligible hai, lekin unbounded drain nahi.
- Timers: bahut saare timers ek hi duration par efficiently group hote hain. Har request par `setTimeout` banana aur `clearTimeout` na karna memory + CPU waste hai.

### 9. Security Implications

- **Event loop blocking = DoS**: ReDoS, bade JSON, sync crypto, deeply nested input (→ 1.2). Defence: input size/depth limits, timeouts, regex safe-lists, worker offload, load shedding (upar).
- **`--inspect` / diagnostics ports** public interface par = remote code execution jaisa risk (→ 2.12).
- **Prototype pollution → RCE gadgets**: research ("Silent Spring", USENIX Security 2023) ne dikhaya ki polluted `Object.prototype` child-process spawn options (env/`NODE_OPTIONS`-type gadgets) ko hijack kar sakta hai. Isliye 1.6 ka pollution defence server par aur zaroori hai (→ 11.6).
- **Unhandled errors crash the process** by design (3.2). Crash-loop ko attacker amplify kar sakta hai: error-causing request bhej bhej kar. Fail-fast + isolation + rate limits.
- **Timing side channels**: secrets ka constant-time compare (`crypto.timingSafeEqual`).
- Sync logging me user-controlled data se log injection aur disk-fill DoS.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| CPU parallelism | `worker_threads` (+ pool like Piscina) | Message/transfer cost, memory per Isolate |
| Isolation per task | `child_process` / separate service | IPC overhead, ops complexity |
| Scale-out | cluster / PM2 / containers + LB | State must be externalized |
| Different runtime | Deno (Rust/Tokio), Bun (JavaScriptCore) | Loop internals differ, ecosystem/compat (verify) |
| Heavy native work | Native addon / WASM | Build/portability complexity |
| Backpressure at edge | Load shedding + queue/worker service | Complexity vs graceful degradation |

### 11. Best Practices & When NOT to Use Them

- Request path me sync APIs nahi. Heavy CPU Worker/pool/service me.
- Event loop delay (p99) aur ELU ko dashboards/alerts me rakho (→ 13.x). Liveness light, readiness load-aware.
- Graceful shutdown + hard deadline. Thread-pool saturation sandeh ho to `UV_THREADPOOL_SIZE` test karo, magar pehle culprit (DNS/hash/zlib) dhoondo.
- **Kab NOT**: Worker/chunking ko har chhote kaam par lagana; thread pool size blindly badhana; Node ko CPU-heavy batch workloads ke liye single process me chalana jab queue-based workers better hon.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Node's event loop is libuv's loop, not the HTML Standard's, so there is no rendering step and no input prioritization. Each iteration runs timers, pending callbacks, then the poll phase where I/O callbacks run and the loop may block waiting for events, then the check phase for setImmediate, then close callbacks. After every callback that crosses from native code into JavaScript, Node drains the nextTick queue completely and then the promise microtask queue, and since Node 11 that happens between individual timer and immediate callbacks, which matches browser ordering. Network I/O uses kernel async primitives, while filesystem work, dns.lookup, crypto key derivation and zlib run on a small libuv thread pool, four threads by default, so a burst of slow DNS lookups or password hashes can starve unrelated operations. The consequence for production is that one synchronous stretch, whether a huge JSON.stringify, a regex backtrack or a server-side render, delays every other request on that process. So I measure event loop delay and utilization, shed load before the loop saturates, keep liveness probes cheap, move CPU-heavy work to worker threads or separate services, and never use recursive nextTick or promise chains that can starve I/O. I'd also remember that setTimeout versus setImmediate ordering is only deterministic inside an I/O callback."

**Likely follow-ups**: *nextTick vs microtask vs setImmediate ordering? Why can `await` in a loop still block the server? What uses the thread pool and what doesn't? How would you detect and handle event loop saturation? How does Node differ from browser event loop? When would you pick worker threads vs cluster?*

### 13. Official Documentation & Further Reading

- Node.js docs: "The Node.js Event Loop, Timers, and `process.nextTick()`", `perf_hooks` (`monitorEventLoopDelay`, `eventLoopUtilization`), `timers/promises`, `worker_threads`
- libuv design overview (docs.libuv.org: "Design overview", threadpool)
- Node.js docs: `UV_THREADPOOL_SIZE`, `dns.lookup` implementation considerations
- Shcherbakov et al., *"Silent Spring: Prototype Pollution Leads to Remote Code Execution in Node.js"* (USENIX Security 2023)

---

## 3.2 Promises & `async`/`await` Internals (Jobs, Ticks, Thenables, Unhandled Rejections, Combinators)

### 1. Detailed Conceptual Explanation

**Promise** ek object hai jo eventual result represent karta hai. States: **pending → fulfilled** ya **pending → rejected**. Ek baar settled hone ke baad state kabhi nahi badalta.

**Resolved ≠ settled** (interview ka favourite):
- `resolve(value)` call karne se promise **resolved (locked in)** ho jata hai. Agar `value` ek thenable/promise hai to promise **pending hi rehta hai** jab tak wo thenable settle na ho.
- **Settled** = fulfilled ya rejected.

**`then(onFulfilled, onRejected)`** ek **naya promise** return karta hai. Callback ka return value naye promise ko resolve karta hai, aur throw usko reject karta hai. Isi se chaining aur error propagation hoti hai. Callback **hamesha asynchronously** (microtask me) chalta hai, chahe promise pehle se settled ho. (Isse "Zalgo" problem nahi hoti.)

**Promise jobs (microtasks)**: spec do tarah ke jobs define karta hai:
- **PromiseReactionJob**: settled promise ke `then` handlers chalane ke liye.
- **PromiseResolveThenableJob**: jab promise ko kisi *thenable* se resolve kiya jaye, to us thenable ka `then` call karne ke liye ek **extra job**.

**Isliye "promise ko promise se resolve karna" extra ticks leta hai** (neeche experiment me dikhega: C ka output delay).

**`async function`**: hamesha promise return karta hai. Body **pehle `await` tak synchronously chalti hai**. `throw` = rejection. `return x` = resolve(x) (agar `x` promise hai to upar wala extra-ticks wala resolve).

**`await v`** (simplified spec): `PromiseResolve(%Promise%, v)`. Agar `v` already native promise hai (same constructor) to wahi use hota hai, warna naya resolved promise banta hai. Phir `PerformPromiseThen` se continuation register. Matlab:
- `await nativePromise` → promise settle hone ke **1 tick baad** continuation.
- `await nonPromise` → **1 tick**.
- `await thenable` → thenable ko wrap karna padta hai, to **extra job** lagta hai.

**V8 7.2 (2019) "await optimization"**: pehle `await` native promise par 3 ticks leta tha, spec change ke baad 1 tick. Isi liye purane blog posts ke tick counts galat hain.

**`return await p` vs `return p`** async function me:
- `return p` → async function ka result promise `p` se resolve hota hai → thenable resolve ke extra ticks.
- `return await p` → pehle value mil jati hai, phir plain value se fulfill. **Kam ticks**, aur sabse important: **`try/catch` ke andar `return await` zaroori hai**, warna `p` ki rejection catch block me nahi pakdi jati.

**Combinators**:
- `Promise.all`: sab fulfill ho to array; **pehli rejection par fail-fast**. Baaki promises **cancel nahi hote**, bas unka result ignore hota hai.
- `Promise.allSettled`: kabhi reject nahi, har item ka `{status, value|reason}`.
- `Promise.race`: pehla settle (fulfill ya reject).
- `Promise.any`: pehla **fulfill**. Sab reject hon to `AggregateError`.
- `Promise.withResolvers()` (ES2024): `{ promise, resolve, reject }` bina executor ke. Recent engines me available (versions verify karo).
- `Promise.try(fn)` (ES2025): sync throw aur async rejection dono ko ek promise me uniform karta hai (recent engines, verify).

**Unhandled rejection**: rejected promise jiska koi handler us waqt tak attach nahi hua jab host check karta hai.
- **Browser**: `unhandledrejection` event (aur baad me handler attach ho to `rejectionhandled`). Ye ek **task** me fire hota hai, microtask checkpoint ke baad.
- **Node**: `unhandledRejection` event. **Node 15 se default mode `throw`**: agar handler na ho to process crash hota hai (uncaught exception ki tarah).

**Async stack traces**: V8 `await` chains ke liye "zero-cost async stack traces" deta hai (promise chain se reconstruct). `.then` chains me aur `Promise.all` ke beech context aksar kam milta hai. Error me `cause` (→ 3.5) se context bachao.

### 2. Why the Concept Exists

- **Callback hell (2010–2014)**: nested callbacks, inverted control, error handling har level par manual, aur "callback do baar call ho gaya" jaise bugs.
- **Promises/A+ (2012)** ne ek interoperable spec diya (thenable assimilation isi se aaya), **ES2015** me native hue.
- **`async/await` (ES2017)** ne promise chains ko sequential-looking code banaya, aur `try/catch` natural ho gaya.
- **Always-async `then`** isliye ki API ya to hamesha sync ya hamesha async ho (predictability).
- **Unhandled rejection tracking** isliye ki "silently swallowed error" sabse bura failure mode hai.

### 3. Internal Working & Execution Flow

**Tick-by-tick model** (3.2 ka core skill):

```
 promise.then(cb):
   promise pending   → reaction list me add
   promise settled   → PromiseReactionJob turant microtask queue me enqueue

 resolve(thenable):
   NewPromiseResolveThenableJob enqueue  (tick 1: thenable.then(resolveFns) call hota hai)
   thenable settled hone par uske reaction job (tick 2) → outer promise settle
   outer ke handlers ka job (tick 3)
```
**Engine level (V8)**: Promise ek heap object hai jisme state, result aur reactions list hoti hai. Har `then` naya promise allocate karta hai. `await` par async function ka generator-jaisa state suspend hota hai (register file heap me save), aur continuation promise job ke zariye resume hota hai (isi liye `await` stack ko unwind karta hai, 1.2).

**Rejection tracking**: V8 `PromiseRejectWithNoHandler` host ko batata hai; host (Blink/Node) microtask checkpoint ke baad check karta hai ki handler lag gaya ya nahi. Isi liye "pehle reject, thodi der baad `.catch` attach" kabhi-kabhi false unhandled warning deta hai.

### 4. ASCII Diagrams

```
 Microtask queue (FIFO) ka ek example:  [A1] [B1cont] [ThenableJob]
 A1 chala ─► A2 queue me peeche jata hai ─► [B1cont][ThenableJob][A2] ...
 (isi tarah "kaun pehle chalega" trace karte hain)
```
```
 resolve(promise) ka extra cost
 new Promise(res => res(inner)) .then(C)
   tick1: ThenableJob      → inner.then(resolveOuter)
   tick2: inner's reaction → resolveOuter(value)   (outer ab fulfilled)
   tick3: C chalta hai
 vs  new Promise(res => res(5)).then(C)  → C tick1 par
```
```
 Async function body
 async function f() {
   A();            ◄── sync part (caller ke stack par)
   await x;        ◄── yahan suspend; stack unwind; caller ko pending promise mil gaya
   B();            ◄── continuation: microtask me resume
 }
```
```
 Combinators
 all       : ✔✔✔ → array | pehli ✖ → reject (baaki chalte rehte hain)
 allSettled: hamesha fulfill, har ek ka outcome
 race      : pehla settle (✔ ya ✖)
 any       : pehla ✔ | sab ✖ → AggregateError
```

### 5. Production-Grade Code Examples

**(a) Tick lab: output predict karo, phir chalao**

```js
const out = [];
const log = (m) => out.push(m);

Promise.resolve().then(() => log('A1')).then(() => log('A2')).then(() => log('A3')).then(() => log('A4'));

(async () => { await null; log('B1'); await null; log('B2'); })();

new Promise((res) => res(Promise.resolve())).then(() => log('C'));   // promise se resolve → extra ticks

setTimeout(() => console.log(out.join(' ')), 0);
// Expected: A1 B1 A2 B2 A3 C A4
```
Trace: C normal case me tick 1 par aata, lekin thenable-resolve ki wajah se tick 3 par aaya (A3 ke baad). `B` chain har `await null` par ek tick leti hai, isliye A aur B interleave hoti hain.

```js
async function f1() { return Promise.resolve('x'); }        // extra ticks
async function f2() { return await Promise.resolve('x'); }  // kam ticks
f1().then(() => console.log('f1'));
f2().then(() => console.log('f2'));
// Output: f2 pehle, f1 baad me (f1 pehle call hua tha, phir bhi)
```

**(b) `withResolvers` polyfill + ready-gate**

```ts
export function withResolvers<T>() {
  const native = (Promise as unknown as { withResolvers?: <U>() => PromiseWithResolvers<U> }).withResolvers;
  if (native) return native.call(Promise) as PromiseWithResolvers<T>;
  let resolve!: (v: T | PromiseLike<T>) => void;
  let reject!: (r?: unknown) => void;
  const promise = new Promise<T>((res, rej) => { resolve = res; reject = rej; });   // executor sync chalta hai: resolve/reject assigned
  return { promise, resolve, reject };
}

// Use case: third-party SDK jo callback se ready hota hai
const sdkReady = withResolvers<void>();
(window as any).onPaymentSdkLoaded = () => sdkReady.resolve();
export const whenSdkReady = () => sdkReady.promise;
```
Types ke liye TS lib `ES2024` (ya `PromiseWithResolvers` apni interface) chahiye hoga, apne TS version me check karo.

**(c) `forEach(async)` aur sequential/parallel patterns**

```ts
// ❌ forEach promises ko await nahi karta: function turant return, errors unhandled
items.forEach(async (it) => { await save(it); });

// ✅ sequential (order/dependency ya rate-limit zaroori ho)
for (const it of items) await save(it);

// ✅ parallel (independent, chhota fixed set)
await Promise.all(items.map((it) => save(it)));

// ✅ parallel + limit (bade/unbounded set): 3.3 ka mapLimit
await mapLimit(items, 5, (it) => save(it));

// ❌ reduce + await: har step me accumulator promise ban jata hai, confusing aur error-prone
```

**(d) Global rejection handlers: log karo, phir sahi policy**

```ts
// Browser
addEventListener('unhandledrejection', (e) => {
  navigator.sendBeacon('/rum/error', JSON.stringify({
    type: 'unhandledrejection',
    message: String((e.reason as Error)?.message ?? e.reason).slice(0, 500),   // PII/token redact karo
    stack: (e.reason as Error)?.stack?.slice(0, 2000),
  }));
  // e.preventDefault() sirf tab jab console noise rokni ho: errors ko chhupao mat
});
```
```ts
// Node: log + fail fast (orchestrator restart karega)
process.on('unhandledRejection', (reason) => {
  logger.fatal({ err: reason }, 'unhandledRejection');
  throw reason instanceof Error ? reason : new Error(String(reason));   // uncaughtException path: process exit
});
process.on('uncaughtException', (err) => {
  logger.fatal({ err }, 'uncaughtException');
  setTimeout(() => process.exit(1), 100).unref();   // log flush ka mauka, phir exit: state par bharosa nahi
});
```

**(e) Lint guardrails (typescript-eslint, flat config)**

```js
// eslint.config.js
import tseslint from 'typescript-eslint';

export default tseslint.config(
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: { parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname } },
    rules: {
      '@typescript-eslint/no-floating-promises': 'error',          // await/.catch/void ke bina promise nahi
      '@typescript-eslint/no-misused-promises': 'error',           // async fn jahan void callback expected
      '@typescript-eslint/await-thenable': 'error',                // non-promise par await
      '@typescript-eslint/return-await': ['error', 'in-try-catch'],// try/catch me return await zaroori
    },
  },
);
```
Rule option names apne typescript-eslint version me verify karo. Intentional fire-and-forget ke liye explicit `void doThing().catch(report)`.

**(f) Thenable injection lab (sirf isolated REPL me)**

```js
// node REPL ya throwaway script
Object.prototype.then = function (resolve) { console.log('then called on', this); resolve('hijacked'); };
(async () => console.log(await { a: 1 }))();   // object ke paas 'then' inherit ho gaya: await us par chal gaya
delete Object.prototype.then;
```
Ye dikhata hai ki `await obj`/`resolve(obj)` object ke `then` ko call karta hai. Prototype pollution se `then` aa jaye to har object thenable ban sakta hai (neeche Security).

### 6. Real Enterprise Production Scenarios

- **Silent data loss**: `forEach(async)` ya missing `await` pe save call, aur UI "success" dikhata hai.
- **Node process crash after upgrade**: Node 15+ me pehle ignore hone wale unhandled rejections ab crash karte hain. Legacy services me ye migration incident hota hai.
- **Hung requests**: kisi promise ka `resolve` kabhi call nahi hota (callback branch miss). Request, DB connection aur closures (1.3) retain rehte hain.
- **Ordering bugs**: code jo "ek tick me X ho jayega" maan kar likha, framework upgrade ya engine change me tootta hai.
- **Error context kho jana**: `.catch(() => { throw new Error('failed') })` original error ko chhod deta hai. `cause` use karo (→ 3.5).
- **Test flakiness**: fake timers + microtasks ka interplay, `await flushPromises()` hacks.
- **Zalgo-style inconsistent APIs**: cache hit par sync value, miss par promise. Hamesha promise return karo (ya hamesha sync).

### 7. Common Implementation Mistakes

- `await` bhool jana (floating promise), `forEach(async)`.
- Promise constructor anti-pattern: `new Promise(r => r(fetch(...)))` ya existing promise ko redundant wrap karna.
- `try { return p } catch` jahan `return await p` chahiye.
- Sequential `await` independent calls par (waterfall) jab parallel ho sakta tha, aur uska ulta: unbounded `Promise.all` (→ 3.3).
- `Promise.all` ko cancel mechanism samajhna.
- Rejection ko `.catch(console.log)` karke swallow karna (caller ko success dikhta hai).
- `.then(a, b)` me `b` se `a` ke errors pakadne ki ummeed.
- Async function ke andar sync CPU loop (1.2/2.6).
- Hot loops me `await` har iteration par jab values already sync available hon (microtask hop + render starvation).

### 8. Performance Implications

- Har promise ek heap allocation, aur har `then` ek aur (plus closure). Hot paths me millions of promises GC pressure hain (1.9).
- Async function ka overhead chhota par non-zero: suspended state heap par. Tight numeric loops me `async` mat banao.
- "Maybe-async" fast path (cache hit par sync return) allocation bachata hai, lekin API consistency tootti hai (Zalgo). Internal-only helpers me theek, public API me nahi.
- `Promise.all` par lakhon items: lakhon promises ek saath. Chunk/limit (3.3).
- Await loop of already-resolved values render ko starve karta hai (2.6): chunk + `scheduler.yield` (2.8).
- Async stack traces V8 me zero-cost hain, lekin `Error.captureStackTrace`/bahut errors banana mehenga hai (1.2).

### 9. Security Implications

- **Thenable hijack via prototype pollution**: polluted `Object.prototype.then` har `await obj` ya `resolve(obj)` ko attacker-controlled function me bhej sakta hai (DoS ya logic hijack). Defence: pollution rokna (→ 1.6, 11.6), `Object.create(null)` data objects, aur untrusted objects ko promise machinery me jane se pehle validate/clone.
- **Unhandled rejection = remote crash**: attacker ek request jo rejection leak kare, bar-bar bhejkar Node process crash-loop kara sakta hai. Har request path me rejections pakdo, process-level handler last resort hai.
- **Async TOCTOU**: `check → await → act` ke beech state badal sakta hai (→ 2.6). Authorization aur invariants server side atomic.
- **Error messages leak**: rejection reasons me internal paths/queries. Client ko generic message, logs me detail.
- Promise-based timing side channels bahut coarse hain, lekin secrets compare me constant-time APIs hi use karo.

### 10. Alternatives & Architectural Trade-Offs

| Model | Plus | Minus |
|---|---|---|
| Callbacks | No allocation, universal, Node-style `(err, data)` | Nesting, inversion of control |
| Promises | Composable, standard | Not cancellable, eager (starts immediately) |
| `async/await` | Readable, `try/catch` | Hides concurrency (accidental waterfalls) |
| Observables (RxJS) | Multi-value, cancellable, operators | Learning curve, bundle size (→ 3.7) |
| Async iterators / streams | Backpressure, lazy (→ 3.4) | More ceremony |
| Effect-style fibers / structured concurrency libs | Cancellation, typed errors | Paradigm shift, ecosystem |
| Workflow engines (server) | Durable, retries | Infra complexity |

Core trade-off: promises **eager hote hain** (create hote hi chal paDte hain) aur **cancel nahi hote**. Lazy aur cancellable chahiye to function-returning-promise + `AbortSignal` (3.3) ya Observable.

### 11. Best Practices & When NOT to Use Them

- Har promise ya to `await` ho, ya `return` ho, ya explicit `void p.catch(report)`. Lint se enforce.
- Independent kaam parallel (`Promise.all`, with limit), dependent kaam sequential.
- `return await` try/catch ke andar. Errors ko `cause` ke saath wrap karo.
- Public APIs consistent (hamesha async). Global rejection handlers sirf observability + fail-fast ke liye.
- **Kab NOT**: `Promise.all` jab partial results chahiye (allSettled), `async` hot numeric loops me, `Promise.race` ko timeout ka akela mechanism banana (loser cancel nahi hota; AbortSignal use karo).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "A promise is a state machine with a one-way transition from pending to fulfilled or rejected, and its reactions always run as microtasks, so callbacks are never invoked synchronously. It's important to distinguish resolved from settled: resolving a promise with another promise or thenable locks it in but leaves it pending, and the spec handles that with an extra promise job that calls the thenable's then method, which is why resolving with a promise costs extra ticks compared with resolving with a plain value. An async function runs synchronously until its first await, then suspends, unwinding the stack; await wraps the operand into a promise and resumes as a microtask, and since the 2019 V8 and spec optimization awaiting a native promise costs one tick. In practice that explains subtle ordering differences, including why return await inside try/catch is both necessary for catching rejections and cheaper than returning the promise. The operational points are that Promise.all fails fast without cancelling the others, that unhandled rejections crash modern Node by default and should be treated as bugs with fail-fast process-level handlers, and that promises are eager and non-cancellable, so I pair them with AbortSignal. I enforce no-floating-promises in lint, and I treat the thenable protocol as a security surface because a polluted Object.prototype.then can hijack every await."

**Likely follow-ups**: *Predict the output of this interleaved promise/async snippet. Resolved vs settled? `return await` vs `return` in async? Why does `Promise.all` not cancel? What happens on an unhandled rejection in browser vs Node? Why is `forEach(async)` a bug? What is a thenable and why can it be dangerous?*

### 13. Official Documentation & Further Reading

- ECMA-262: "Promise Objects" (`PromiseReactionJob`, `NewPromiseResolveThenableJob`), "Await", "Async Function Objects"
- Promises/A+ specification (thenable assimilation)
- v8.dev blog: "Faster async functions and promises", "Fast async" (await optimization), async stack traces notes
- MDN: Promise, `Promise.withResolvers`, `unhandledrejection`; Node.js docs: `unhandledRejection`, `--unhandled-rejections`
- typescript-eslint docs: `no-floating-promises`, `return-await`

---

## 3.3 Async Concurrency Control & Cancellation (AbortSignal, Pools, Retries, Single-Flight, Races, Idempotency)

### 1. Detailed Conceptual Explanation

3.2 ne dikhaya ki promises **eager aur non-cancellable** hain. Production me asli sawaal ye hota hai: *kitne kaam ek saath, kab rokna hai, fail hone par kya, aur purane result ka kya?* Is topic me wo toolbox hai.

**Cancellation (cooperative)**: JS me standard mechanism **`AbortController` / `AbortSignal`** hai.
- `controller.abort(reason?)` signal ko aborted karta hai aur `abort` event fire hota hai.
- `signal.aborted`, `signal.reason`, `signal.throwIfAborted()`.
- `AbortSignal.timeout(ms)`: ms ke baad auto-abort, reason `TimeoutError` (DOMException).
- `AbortSignal.any([s1, s2])`: koi bhi abort ho to combined signal abort.
- `fetch(url, { signal })` abort par `signal.reason` ke saath reject hota hai. Signal response **body streaming** par bhi apply hota hai.
- Cancellation **cooperative** hai: kaam karne wala code signal ko sunta hai. Jo code signal ignore kare wo cancel nahi hota. (JS me native "kill this promise" nahi hai, aur koi standard cancel-token nahi hai, `AbortSignal` hi de-facto standard hai.)
- Node me bhi `AbortSignal` kai APIs ke saath chalta hai: `timers/promises`, `events.once`, `stream.pipeline`, `fs.promises`, `fetch`.

**Concurrency patterns ka map**:

| Pattern | Kab |
|---|---|
| Sequential | Order/dependency ya strict rate limit |
| Parallel (`Promise.all`) | Chhota, bounded, independent set |
| **Pool / limit (N at a time)** | Bade/unbounded set, rate-limited upstream |
| **Single-flight / dedupe** | Same request ek saath kai callers se |
| **Latest-wins (switchMap)** | Search-as-you-type, route change, out-of-order responses |
| **Mutex / semaphore** | Async critical section (token refresh, write ordering) |
| **Retry with backoff + jitter** | Transient failures (idempotent ops) |
| **Timeout + deadline propagation** | Har outbound call par |
| Debounce / throttle | High-frequency triggers |
| Circuit breaker / bulkhead | Failing dependency se bachav (→ 3.5) |

**Concurrency sizing: Little's law** (**L = λ × W**): system me average in-flight requests (L) = arrival rate (λ) × average latency (W). Agar upstream 200 ms me jawab deta hai aur tumhe 100 req/s chahiye to ~20 in-flight chahiye. Isse zyada concurrency sirf queueing/overload badhati hai.

**Retry design**:
- **Sirf idempotent** operations (GET, PUT, DELETE) ya jahan **idempotency key** ho (POST).
- **Exponential backoff + jitter**: "full jitter" (`delay = random(0, min(cap, base × 2^attempt))`) retry storms (thundering herd) kam karta hai.
- `Retry-After` header ka respect, retryable errors ka classification (network error, 502/503/504, 429; 4xx business errors nahi).
- **Retry budgets**: har layer par retries multiply hote hain (3 layers × 3 retries = 27 attempts). Ek jagah retry karo ya budget rakho.

**Idempotency key**: client `Idempotency-Key` (UUID) header bhejta hai, server pehle result store karke same key par same response replay karta hai. Ye "double charge" jaisi problems rokta hai (retry aur double-click dono me).

### 2. Why the Concept Exists

- **Promises cancel nahi hote**: search box me tez typing se purane responses naye ke baad aa sakte hain (stale overwrite). Users ne `isCancelled` flags aur library-specific tokens banaye. DOM spec me `AbortController` (2017) ne common primitive diya, aur dheere dheere sab APIs ne apna liya. (TC39 ka alag cancel-token proposal withdraw hua.)
- **Unbounded fan-out**: `Promise.all(10_000 fetches)` browser me connection queue bharta hai (HTTP/1.1 me ~6 per host, 2.2) aur server par overload (thundering herd).
- **Distributed systems reality**: network fail hota hai aur retry zaruri hai, lekin naive retry outages ko amplify karta hai (AWS ke "Exponential Backoff and Jitter" analysis se standard guidance bani).

### 3. Internal Working & Execution Flow

**AbortSignal ke internals**:
- Signal ek `EventTarget` hai. `abort()` synchronously `aborted = true`, `reason` set, phir listeners fire karta hai. Isliye abort handler me heavy kaam mat karo.
- `fetch` internally signal ke abort event par network request terminate karta hai aur promise reject karta hai.
- Already-aborted signal par naya `addEventListener('abort')` kabhi fire **nahi** hota: isliye listener lagane se pehle `signal.aborted` check karna padta hai.
- `AbortSignal.timeout()` ka timer **unref/weak** hai (signal garbage collect ho sakta hai agar kisi ne sunna band kar diya). `AbortSignal.any()` source signals ko weakly follow karta hai (cleanup ka bojh developer par nahi).

**Pool ka mechanism**: N "runner" loops chalte hain, har runner shared index se agla item uthata hai aur `await` karta hai. Ek item fail ho to baaki runners ko stop signal. Ye **work-stealing without queue** simple pattern hai.

**Race condition model (UI)**: request A (purani) aur B (nayi). Network order guarantee nahi deta. Agar A baad me aaye aur state overwrite kare to UI galat. Do fix: (1) A ko abort karo, (2) response aane par check karo ki wo abhi bhi "latest" hai (ek token/counter ya `current === ac`).

### 4. ASCII Diagrams

```
 Pool (limit = 3, 7 items)
 runner1: [i0 ■■■■][i3 ■■][i6 ■■■]
 runner2: [i1 ■■][i4 ■■■■■]
 runner3: [i2 ■■■][i5 ■■]
 ek hi shared "next" index; jo runner free hota hai wo agla item le leta hai
```
```
 Out-of-order response race
 t0 ── request A("ab") ─────────────────────────────► response A (slow, late)
 t1 ──── request B("abc") ───────► response B (fast)
 UI: B render ✔ ... phir A aaya ➜ A overwrite ✖ (stale!)
 Fix: B start hote hi A.abort()  YA  A ka result "latest nahi hai" check karke drop
```
```
 Retry with full jitter (cap=5s, base=200ms)
 attempt0: wait random(0, 200)     attempt1: random(0, 400)    attempt2: random(0, 800) ...
 (sab clients ek saath retry nahi karte → thundering herd nahi)
```
```
 Timeout + user cancel combine
 userSignal ─────┐
                 ├─ AbortSignal.any ─► fetch(url, {signal})
 AbortSignal.timeout(8000) ┘
```

### 5. Production-Grade Code Examples

**(a) `sleep` with abort + `fetchJson` with deadline**

```ts
export function sleep(ms: number, signal?: AbortSignal): Promise<void> {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) return reject(signal.reason);        // pehle se aborted: listener fire nahi hota
    const id = setTimeout(() => { signal?.removeEventListener('abort', onAbort); resolve(); }, ms);
    function onAbort() { clearTimeout(id); reject(signal!.reason); }
    signal?.addEventListener('abort', onAbort, { once: true });
  });
}

export class HttpError extends Error {
  constructor(readonly status: number, readonly retryAfterMs?: number) {
    super(`HTTP ${status}`);
  }
}

export async function fetchJson<T>(
  url: string,
  { timeoutMs = 8000, signal, init }: { timeoutMs?: number; signal?: AbortSignal; init?: RequestInit } = {},
): Promise<T> {
  const signals = [AbortSignal.timeout(timeoutMs), ...(signal ? [signal] : [])];
  const res = await fetch(url, { ...init, signal: AbortSignal.any(signals) });   // timeout body read par bhi lagta hai
  if (!res.ok) {
    const ra = Number(res.headers.get('retry-after'));
    throw new HttpError(res.status, Number.isFinite(ra) ? ra * 1000 : undefined);
  }
  return (await res.json()) as T;
}
// err.name === 'TimeoutError' → deadline; 'AbortError' → caller ne cancel kiya
```
`AbortSignal.any`/`timeout` ka browser/Node version support apne targets me verify karo (Safari 17.4+, Node 20.3+ type baatein), warna ek chhota polyfill chahiye.

**(b) `mapLimit`: bounded concurrency + fail-fast cancel**

```ts
export async function mapLimit<T, R>(
  items: readonly T[],
  limit: number,
  worker: (item: T, index: number, signal: AbortSignal) => Promise<R>,
  { signal }: { signal?: AbortSignal } = {},
): Promise<R[]> {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError('limit must be an integer >= 1');
  const results = new Array<R>(items.length);
  const inner = new AbortController();                       // pehli failure par baaki workers ko rokne ke liye
  const forward = () => inner.abort(signal!.reason);
  if (signal?.aborted) inner.abort(signal.reason);
  else signal?.addEventListener('abort', forward, { once: true });

  let next = 0;
  async function runner(): Promise<void> {
    while (!inner.signal.aborted) {
      const i = next++;                                      // single-threaded: ye increment atomic hai
      if (i >= items.length) return;
      results[i] = await worker(items[i], i, inner.signal);
    }
    inner.signal.throwIfAborted();                           // abort ki wajah se loop chhoda: reject karo
  }

  try {
    await Promise.all(
      Array.from({ length: Math.min(limit, items.length) }, () =>
        runner().catch((e) => { inner.abort(e); throw e; })),// ek fail → sab ko signal
    );
    return results;
  } finally {
    signal?.removeEventListener('abort', forward);
  }
}
```
Single-threaded JS me `next++` race-free hai (sync section me interrupt nahi hota, 2.6). Ye pattern `p-limit`/`p-map` jaisi libraries ka core hai, production me unka tested version prefer karo.

**(c) `retry`: full jitter + `Retry-After` + abort**

```ts
export interface RetryOptions {
  retries?: number; baseMs?: number; capMs?: number;
  shouldRetry?: (err: unknown, attempt: number) => boolean;
  signal?: AbortSignal;
}

export const isTransient = (err: unknown): boolean =>
  err instanceof HttpError
    ? [408, 425, 429, 500, 502, 503, 504].includes(err.status)   // business 4xx retry nahi
    : err instanceof TypeError;                                  // fetch network failure TypeError deta hai

export async function retry<T>(
  fn: (attempt: number, signal?: AbortSignal) => Promise<T>,
  { retries = 3, baseMs = 200, capMs = 5000, shouldRetry = isTransient, signal }: RetryOptions = {},
): Promise<T> {
  for (let attempt = 0; ; attempt++) {
    signal?.throwIfAborted();
    try {
      return await fn(attempt, signal);                          // return await: catch yahin pakadega (3.2)
    } catch (err) {
      if (signal?.aborted || attempt >= retries || !shouldRetry(err, attempt)) throw err;
      const hinted = err instanceof HttpError ? err.retryAfterMs : undefined;
      const backoff = Math.random() * Math.min(capMs, baseMs * 2 ** attempt);   // full jitter
      await sleep(Math.max(hinted ?? 0, backoff), signal);
    }
  }
}

// Idempotent GET: retry theek
const user = await retry((_a, s) => fetchJson<User>('/api/users/42', { signal: s }), { signal });
// POST: sirf idempotency key ke saath
const key = crypto.randomUUID();                                 // retries ke beech SAME key
await retry((_a, s) => fetchJson('/api/payments', {
  signal: s, init: { method: 'POST', headers: { 'Idempotency-Key': key, 'Content-Type': 'application/json' }, body }
}), { signal });
```
Retry sirf **ek layer** par rakho (aam taur par edge/client), warna retries multiply hote hain.

**(d) `singleFlight` aur `latestOnly`**

```ts
export function singleFlight<A extends unknown[], R>(
  fn: (...a: A) => Promise<R>, keyOf: (...a: A) => string,
) {
  const inflight = new Map<string, Promise<R>>();
  return (...args: A): Promise<R> => {
    const key = keyOf(...args);
    const hit = inflight.get(key);
    if (hit) return hit;                                        // same key: wahi in-flight promise share
    const p = fn(...args).finally(() => inflight.delete(key));  // settle par entry hatao (success ya fail)
    inflight.set(key, p);
    return p;
  };
}
// Caveat: shared flight me per-caller signal mat do (ek caller ka abort sabko maar dega).
// Chahiye to ref-count: sab callers abort karein tabhi underlying abort.

export function latestOnly<A extends unknown[], R>(
  fn: (signal: AbortSignal, ...a: A) => Promise<R>,
) {
  let current: AbortController | undefined;
  return async (...args: A): Promise<R | undefined> => {
    current?.abort(new DOMException('superseded', 'AbortError'));
    const ac = (current = new AbortController());
    try {
      const result = await fn(ac.signal, ...args);
      return current === ac ? result : undefined;               // fn ne abort ignore kiya to bhi stale drop
    } catch (e) {
      if (ac.signal.aborted) return undefined;                  // superseded: error nahi, bas ignore
      throw e;
    }
  };
}

const search = latestOnly((signal, q: string) => fetchJson<Result[]>(`/api/search?q=${encodeURIComponent(q)}`, { signal }));
```

**(e) `Mutex` (async critical section: token refresh)**

```ts
export class Mutex {
  #tail: Promise<void> = Promise.resolve();
  async run<T>(fn: () => Promise<T> | T): Promise<T> {
    const prev = this.#tail;
    let release!: () => void;
    this.#tail = new Promise<void>((r) => (release = r));       // agla caller isi par wait karega
    await prev;                                                 // pichhle ka wait (FIFO)
    try { return await fn(); } finally { release(); }           // fail ho to bhi lock chhodo
  }
}

const refreshLock = new Mutex();
let token: Token | null = null;
export async function getToken(): Promise<Token> {
  return refreshLock.run(async () => {                          // 20 parallel 401s → refresh ek hi baar
    if (token && !isExpiringSoon(token)) return token;          // double-check lock ke andar
    token = await refreshToken();
    return token;
  });
}
```
Multiple **tabs** ke beech lock chahiye to Web Locks API (`navigator.locks`, 2.11).

**(f) React effect cleanup + Node `timers/promises`**

```tsx
useEffect(() => {
  const ac = new AbortController();
  fetchJson<User>(`/api/users/${id}`, { signal: ac.signal })
    .then(setUser)
    .catch((e) => { if (!ac.signal.aborted) setError(e); });   // abort ko error mat banao
  return () => ac.abort();                                      // id badla/unmount: purani request band
}, [id]);
// Production me aksar TanStack Query (dedupe + cancel + retry built-in): 10.x
```
```ts
import { setTimeout as delay } from 'node:timers/promises';
await delay(1000, undefined, { signal });     // abort par AbortError se reject
```

### 6. Real Enterprise Production Scenarios

- **Typeahead/search**: out-of-order responses se galat results. `latestOnly` + debounce + cancel.
- **Bulk operations** (1000 rows update, bulk upload): `Promise.all` se 429 aur browser connection exhaustion. Pool + partial-failure report (allSettled style).
- **Token refresh stampede**: dashboard par 20 parallel API calls ek saath 401, 20 refresh requests, refresh-token rotation me invalidation. Mutex + single-flight.
- **Retry storm**: upstream ek minute down gaya, 3 layers ke retries se load 20× ho gaya aur recovery late. Single retry layer, jitter, budgets, circuit breaker.
- **Double-click / duplicate order**: idempotency key aur UI disable dono.
- **Missing timeouts**: ek dependency hang hui, saari requests wait me phans gayin, memory/connections bhar gaye. Har outbound call par deadline.
- **Route change par pending requests** state update kar dete hain (stale/unmounted).
- **BFF fan-out**: ek page request 8 microservice calls me fan-out hoti hai. Deadline propagation (remaining budget) aur partial degradation.

### 7. Common Implementation Mistakes

- Timeout ke liye sirf `Promise.race([p, timeoutPromise])`: loser cancel nahi hota, timer leak, request chalti rehti hai.
- Abort ko "error" ki tarah show karna (user ne khud cancel kiya).
- Already-aborted signal par listener lagakar fire hone ka intezar.
- Retry non-idempotent POST par bina key ke; 4xx par retry; retry bina jitter.
- Retry har layer par (multiplication).
- Shared single-flight me per-caller abort.
- Unbounded `Promise.all` user-controlled array par.
- `next++`-style shared state ko galat sochna: threads nahi hain, lekin `await` ke baad state badal sakti hai.
- Lock ko `finally` me release na karna (deadlock).
- Debounce ko feedback par lagana (2.8): feedback turant, kaam debounced.

### 8. Performance Implications

- Concurrency limit throughput aur latency ka balance hai: kam = underutilized, zyada = queueing/overload. **Little's law** se starting point nikalo, load test se tune.
- Browser par per-origin connection limits (h1: ~6; h2/h3 me multiplexing, par server/stream limits) fan-out ko queue karte hain (2.2).
- Cancel karne se bandwidth, server work aur memory bachti hai (aur battery). Lekin abort ke baad bhi server pe kaam chalta reh sakta hai: server side bhi `request.signal`/connection close handle karo.
- Retry ke saath tail latency badhti hai (p99 = attempts × timeout). Deadline total budget me fit karo.
- Single-flight/dedupe thundering herd aur duplicate computation kam karta hai.
- `AbortSignal.any` ke saath bahut saare long-lived composed signals memory pressure bana sakte hain: per-operation signals banao, global nahi.

### 9. Security Implications

- **Resource exhaustion**: user-controlled fan-out (batch endpoint par 10k IDs) bina limit ke apni hi infra ko DoS karta hai. Max batch size, pool limits, per-user quotas.
- **Missing timeouts** = slow-upstream/slowloris-style resource retention.
- **Retry amplification** security incident bhi ban sakta hai (self-inflicted DDoS), aur lockout/rate-limit policies trigger karta hai.
- **Idempotency keys**: user/tenant ke scope me store karo (cross-user replay nahi), TTL do, request body fingerprint match karo (same key, alag payload = reject).
- **Abort reasons / error messages** me internal URLs/tokens log mat karo.
- **Race conditions → authorization bugs**: "check balance → await → debit" client par bharosa mat karo, server par atomic transaction (→ 11.x).
- **SSRF-style fan-out**: server-side fetch of user-supplied URLs me timeout + size + allow-list.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Pool/limit | `p-limit`, `p-queue`, Bottleneck, custom | Dependency vs 30 lines own code |
| Cancel + dedupe + retry in UI | TanStack Query / SWR / RTK Query (→ 10.x) | Library model, cache semantics |
| Declarative async streams | RxJS `switchMap`/`concatMap`/`exhaustMap` (→ 3.7) | Operator learning curve |
| Structured concurrency | Effect-style libs, fibers | Paradigm shift, adoption cost |
| Cross-tab locking | Web Locks API | Same-origin browsers only |
| Distributed retries/durability | Queues + workers, workflow engines | Infra, eventual consistency |
| Fault isolation | Circuit breaker, bulkheads, rate limiters (→ 3.5) | Tuning complexity |

### 11. Best Practices & When NOT to Use Them

- **Har outbound call par deadline** (`AbortSignal.timeout`) aur caller ka signal combine.
- UI me `latestOnly`/query-library cancel; effect cleanup me abort.
- Retry: idempotent ya key ke saath, full jitter, `Retry-After`, ek layer, budget.
- Bounded concurrency, Little's law se sizing, load test.
- **Kab NOT**: retry har error par (permanent errors), single-flight jab responses user-specific ho (key me user daalo), mutex jab server-side transaction asli fix ho, custom pool jab proven library already stack me hai.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Promises are eager and not cancellable, so I design async code around three things: bounded concurrency, explicit deadlines and cooperative cancellation through AbortSignal. Every outbound call gets a timeout and can also be cancelled by the caller, which I express by combining AbortSignal.timeout with the caller's signal, and I remember that abort handling is cooperative: code that ignores the signal keeps running. For fan-out I use a worker-pool style limiter instead of unbounded Promise.all, sizing it from Little's law, in-flight requests equal arrival rate times latency, and then validating under load. For UI races like search-as-you-type I use latest-wins semantics: abort the previous request and also drop any stale result, because an aborted promise might still resolve. For shared resources like token refresh I use a mutex plus a re-check inside the lock so twenty parallel 401s cause one refresh. Retries are only for idempotent operations or those protected by an idempotency key, use exponential backoff with full jitter, honor Retry-After, and live in a single layer, because retries multiply across layers and can turn a small outage into a retry storm. I'd pair those with a circuit breaker and load shedding, and I'd use a mature library like TanStack Query on the client for dedupe, cancellation and retry rather than rewriting it."

**Likely follow-ups**: *Why isn't `Promise.race` with a timeout enough? How do you implement a concurrency limiter? How do you prevent stale responses in search? What is Little's law and how does it size a pool? What makes a retry safe? How do idempotency keys work and what can go wrong? How would you avoid a refresh-token stampede?*

### 13. Official Documentation & Further Reading

- DOM Standard: `AbortController`, `AbortSignal` (`timeout()`, `any()`); MDN: AbortSignal, Fetch API cancellation
- Node.js docs: `AbortSignal` support in `timers/promises`, `events`, `stream`
- AWS Architecture Blog: *"Exponential Backoff and Jitter"*; Google SRE Book: "Handling Overload", "Addressing Cascading Failures"
- IETF `Idempotency-Key` HTTP header draft; Stripe API docs on idempotent requests
- TanStack Query docs: query cancellation, retries, deduping; MDN: Web Locks API

---

## 3.4 Generators, Async Iterators & the Streams API (Backpressure)

### 1. Detailed Conceptual Explanation

Ye topic ek hi sawaal ke teen levels hain: **data ek saath nahi, tukdon me aur "pull" ke hisaab se kaise process karein?**

**Generators (`function*`)**: aisa function jo **pause aur resume** ho sakta hai. `yield` value bahar bhejta hai aur execution rok deta hai.
- Generator object **iterator bhi hai aur iterable bhi** (1.10 ka protocol).
- `gen.next(v)`: resume karo, aur `v` paused `yield` expression ki value ban jati hai (**two-way communication**).
- `gen.throw(err)`: paused jagah par exception inject.
- `gen.return(v)`: generator ko khatam karo, aur **`finally` blocks chalte hain** (cleanup contract, 1.10).
- `yield*` dusre iterable ko delegate karta hai.
- Generator **lazy** hai: jab tak consumer `next()` nahi bulata, kuch nahi chalta.

**Async iterators / async generators**:
- Async iterable: `[Symbol.asyncIterator]()` jo ek async iterator de, jiska `next()` **promise** return karta hai.
- `async function*` = async generator. Andar `await` aur `yield` dono.
- Consumer: `for await (const x of source)`. `break`/`return`/`throw` par engine `await iterator.return()` call karta hai (cleanup).
- Async generator par `next()` calls **queue** hoti hain: pehla call khatam hone se pehle doosra aaye to wo wait karta hai.
- `for await` **sync iterable** par bhi chalta hai (values/promises ko await karta hai).

**Streams API (WHATWG)** — browser, Node, Deno, Workers me common:
- **`ReadableStream`**: source jo chunks produce karta hai. `fetch` ka `response.body` ek ReadableStream hai.
- **`WritableStream`**: sink jo chunks consume karta hai.
- **`TransformStream`**: dono sides (writable → transform → readable).
- **Reader/Writer locks**: ek stream par ek waqt me ek reader (`getReader()`).
- `pipeTo(writable)`, `pipeThrough(transform)`, `tee()` (do branches).
- Built-in transforms: `TextDecoderStream`/`TextEncoderStream`, `CompressionStream`/`DecompressionStream` (gzip/deflate).
- **Byte streams + BYOB readers**: consumer apna buffer deta hai (allocation bachti hai).

**Backpressure** (is topic ka core):
- Producer tez, consumer slow ho to beech me data jama hota rehta hai. Bina control ke **memory unbounded** ho jati hai.
- Web Streams me signal: `controller.desiredSize = highWaterMark − queuedSize`. `desiredSize ≤ 0` matlab "ruko". Source ka `pull()` tabhi call hota hai jab `desiredSize > 0`. Writer ka `ready` promise isi se resolve hota hai.
- `pipeTo`/`pipeThrough` ye signal **chain me automatically propagate** karte hain.
- Defaults: TransformStream me writable side HWM = 1, readable side HWM = 0 (chunks count se).

**Node streams** (alag, purani API, `node:stream`): `Readable`, `Writable`, `Duplex`, `Transform`, `objectMode`. Backpressure ka tareeka: `writable.write(chunk)` **`false` return karta hai** jab buffer HWM se upar ho, aur tab `'drain'` event ka wait karna hota hai. `pipe()` ye karta hai lekin **error par cleanup nahi karta**; **`stream/promises.pipeline()`** errors par sab streams destroy karta hai aur `AbortSignal` leta hai. Interop: `Readable.toWeb()` / `Readable.fromWeb()`. Node ka bytes-stream default HWM version-dependent hai: **Node 22 me 64 KiB** (pehle 16 KiB; objectMode ke liye 16 objects). Ek recent Node docs commit ke mutabiq byte-stream default **Windows par 16 KiB** hi hai. Apne environment me `stream.getDefaultHighWaterMark(false)` se check karo.

**Kab kya**:

| Need | Tool |
|---|---|
| Lazy in-memory sequence | generator |
| Paginated / event-driven async sequence | async generator + `for await` |
| Bytes/text over network, browser | Web Streams (`fetch().body`) |
| Server-side files/HTTP/compress | Node streams + `pipeline` |

### 2. Why the Concept Exists

- **Generators (ES2015)**: lazy sequences aur coroutines ke liye. `async/await` bhi isi idea par bana hai (pehle `co` library, Babel `regenerator`, Redux-Saga). Generators ne "function ko beech me rokna" language ka part banaya.
- **Async iteration (ES2018)**: network pages, DB cursors, event feeds *pull-based* aur *async* hote hain. Callbacks/events me consumer ki speed ka control nahi tha.
- **Streams**: `await res.json()` / `await blob()` poora payload memory me laate hain aur processing tabhi shuru hoti hai jab sab download ho jaye. Streaming se **time-to-first-byte-of-work** kam hota hai aur memory flat rehti hai.
- **Backpressure** Unix pipes se aaya idea hai: slow consumer producer ko roke, warna OOM.

### 3. Internal Working & Execution Flow

**Generator state machine**: `suspendedStart → (next) → executing → suspendedYield → (next) → executing → … → completed`. Pause par frame ke registers/locals **heap me save** hote hain (1.2: async functions ka bhi yahi mechanism hai, 3.2). Running generator ko dobara `next()` karo to `TypeError: already running`.

**Async generator**:
```
 consumer: it.next()  ──► request queue [req1]  ──► generator body chalti hai
 consumer: it.next()  ──► request queue [req1, req2]  (req2 wait karta hai)
 `yield x` in async gen = `yield await x`  (operand await hota hai)
```

**`for await` loop ka flow**:
1. `it = obj[Symbol.asyncIterator]()` (nahi mila to sync iterator ko `AsyncFromSyncIterator` me wrap).
2. Har iteration: `result = await it.next()`; `done` true → exit.
3. Early exit → `await it.return()`.

**ReadableStream internals**:
```
 source.start() ─► internal queue ◄── controller.enqueue(chunk)
                       │ desiredSize = HWM − queued
 consumer reader.read() ──► queue se chunk (queue khaali: pull() trigger agar desiredSize>0)
```
- `pull()` ek baar me ek hi call outstanding hota hai. Ek `pull` ke andar `enqueue` multiple chunks kar sakte ho (HWM **soft limit** hai, hard nahi).
- `pipeTo` internally writer ka `desiredSize/ready` dekhta hai aur tabhi read karta hai jab sink ready ho.
- `tee()` do branches banata hai, aur **slow branch ke liye data unbounded buffer** hota hai (memory trap).
- Error/cancel propagation: sink error → `pipeTo` source ko cancel karta hai; source error → sink abort (options: `preventAbort`, `preventCancel`, `preventClose`).

### 4. ASCII Diagrams

```
 Generator lifecycle
  new ─► suspendedStart ──next()──► executing ──yield──► suspendedYield ──next(v)──► executing ─► … ─► completed
                                         │                    │  └─ throw(e): yield jagah exception
                                         └─ return/throw ─►   └─ return(v): finally chalta hai ─► completed
```
```
 Pull model + backpressure (Web Streams)

  source ──pull()──► [ queue  ■■■□□ ] ──read()──► transform ──► [ queue ] ──► sink
            ▲            desiredSize = HWM − queued             │
            └──────── desiredSize ≤ 0 ⇒ pull() ruk jata hai ◄───┘  (slow sink pura chain slow kar deta hai)
```
```
 Push (events) vs Pull (iterators/streams)
  push: producer jab chahe bhejta hai ─► consumer ko bachna padta hai (buffer ya drop)
  pull: consumer jab ready ho tab maangta hai ─► natural backpressure
```
```
 tee() trap
  source ─► tee ─┬─► fast branch (consumes)
                 └─► slow branch (nahi padhi) ─► buffer badhta rehta hai ─► memory ↑
```

### 5. Production-Grade Code Examples

**(a) Generator: two-way, cleanup aur lazy pipeline**

```js
function* idGen(prefix) {
  let n = 0;
  try {
    while (true) {
      const reset = yield `${prefix}-${++n}`;   // next(true) bhejo to counter reset
      if (reset) n = 0;
    }
  } finally {
    console.log('idGen cleanup');               // return()/break par chalta hai
  }
}
const g = idGen('ord');
console.log(g.next().value, g.next().value);    // ord-1 ord-2
console.log(g.next(true).value);                // ord-1 (reset ke baad)
g.return();                                     // 'idGen cleanup'

function* take(iterable, n) {
  if (n <= 0) return;
  let i = 0;
  for (const x of iterable) {
    yield x;
    if (++i >= n) return;                       // return par for-of upstream iterator.return() call karta hai
  }
}
// take(infiniteSource(), 5): sirf 5 elements, upstream cleanup bhi ho jata hai
```

**(b) Async generator: lazy pagination with cancellation**

```ts
export async function* paginate<T>(
  fetchPage: (cursor: string | null, signal?: AbortSignal) => Promise<{ items: T[]; next: string | null }>,
  { signal }: { signal?: AbortSignal } = {},
): AsyncGenerator<T, void, void> {
  let cursor: string | null = null;
  do {
    signal?.throwIfAborted();                         // 3.3: cooperative cancellation
    const page = await fetchPage(cursor, signal);
    yield* page.items;                                // page ke items ek-ek karke
    cursor = page.next;
  } while (cursor !== null);
}

// Consumer: naya page tabhi fetch hota hai jab consumer maange (natural backpressure)
for await (const order of paginate(listOrders, { signal })) {
  if (order.status === 'FOUND') break;                // break → return() → aage ke pages kabhi fetch nahi
  process(order);
}
```

**(c) NDJSON streaming client (fetch + TransformStream + cancel)**

```ts
export function ndjson<T>(maxLineChars = 1_000_000): TransformStream<string, T> {
  let buffer = '';
  return new TransformStream<string, T>({
    transform(chunk, controller) {
      buffer += chunk;
      let idx: number;
      while ((idx = buffer.indexOf('\n')) >= 0) {
        const line = buffer.slice(0, idx).trim();
        buffer = buffer.slice(idx + 1);
        if (line) controller.enqueue(JSON.parse(line) as T);   // parse error → stream error
      }
      if (buffer.length > maxLineChars) throw new RangeError('NDJSON line too long');  // newline-less flood se bachao
    },
    flush(controller) {
      const rest = buffer.trim();
      if (rest) controller.enqueue(JSON.parse(rest) as T);
    },
  });
}

export async function* streamNdjson<T>(url: string, signal?: AbortSignal): AsyncGenerator<T> {
  const res = await fetch(url, { signal });
  if (!res.ok || !res.body) throw new Error(`HTTP ${res.status}`);
  const reader = res.body
    .pipeThrough(new TextDecoderStream())             // stateful decode: multi-byte char chunk boundary par bhi safe
    .pipeThrough(ndjson<T>())
    .getReader();
  try {
    for (;;) {
      const { value, done } = await reader.read();
      if (done) return;
      yield value;
    }
  } finally {
    await reader.cancel().catch(() => {});            // early break par upstream (aur network) band
  }
}

// Use: for await (const row of streamNdjson<Row>('/api/export', ac.signal)) appendRow(row);
```
`chunk.toString()` ya har chunk par naya `TextDecoder().decode()` karna galat hai: UTF-8 character do chunks me bant sakta hai.

**(d) Pull-based ReadableStream with backpressure**

```ts
export function pagesToStream<T>(
  fetchPage: (cursor: string | null) => Promise<{ items: T[]; next: string | null }>,
): ReadableStream<T> {
  let cursor: string | null = null;
  return new ReadableStream<T>(
    {
      async pull(controller) {                        // sirf tab jab desiredSize > 0
        const page = await fetchPage(cursor);
        for (const it of page.items) controller.enqueue(it);
        cursor = page.next;
        if (cursor === null) controller.close();
      },
      cancel() { /* upstream cleanup (connections/cursors) */ },
    },
    new CountQueuingStrategy({ highWaterMark: 100 }),  // ~100 items se zyada pehle se mat banao
  );
}
```

**(e) Node: backpressure-correct `write` aur `pipeline` export (Express)**

```ts
import { once } from 'node:events';
import type { Writable } from 'node:stream';

export async function writeLines(out: Writable, lines: Iterable<string>) {
  for (const line of lines) {
    if (!out.write(line)) await once(out, 'drain');   // buffer full: consumer ke drain tak ruko
  }
  out.end();
}
```
```ts
import { pipeline } from 'node:stream/promises';
import { Readable } from 'node:stream';
import { createGzip } from 'node:zlib';

const csvEscape = (v: unknown) => {
  let s = String(v ?? '');
  if (/^[=+\-@\t\r]/.test(s)) s = "'" + s;           // CSV/formula injection guard (neeche Security)
  return /[",\n\r]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
};

app.get('/export.csv.gz', async (req, res, next) => {
  res.setHeader('Content-Type', 'text/csv; charset=utf-8');
  res.setHeader('Content-Encoding', 'gzip');
  const ac = new AbortController();
  res.on('close', () => { if (!res.writableFinished) ac.abort(); });   // client chala gaya: DB cursor roko
  try {
    await pipeline(
      Readable.from(rowsFromDb(ac.signal)),           // async generator → Readable
      async function* (rows: AsyncIterable<Row>) {    // async generator as transform
        yield 'id,name\n';
        for await (const r of rows) yield `${csvEscape(r.id)},${csvEscape(r.name)}\n`;
      },
      createGzip(),
      res,                                            // backpressure: slow client = slow DB read
      { signal: ac.signal },
    );
  } catch (e) {
    if (!res.headersSent) next(e); else res.destroy(e as Error);
  }
});
```
`pipeline` error par saare streams destroy karta hai, isse generator ke `finally` (DB cursor close) chalte hain. Numeric columns par formula-guard mat lagao (sirf untrusted strings par).

**(f) `for await` + promise array ka gotcha**

```js
const ps = [
  Promise.reject(new Error('a')),
  new Promise((_, rej) => setTimeout(() => rej(new Error('b')), 10)),
];
try { for await (const x of ps) {} } catch (e) { console.log(e.message); }   // 'a'
// 'b' kabhi await nahi hua → unhandled rejection (3.2)
// Fix: const results = await Promise.allSettled(ps)  ya  mapLimit (3.3)
```

### 6. Real Enterprise Production Scenarios

- **LLM / AI chat UIs**: token streaming (`fetch` body ya SSE). Stop button = `AbortController.abort()`. Har token par `setState` render storm banata hai: tokens ko buffer karke rAF me ek update (2.6).
- **Large exports** (CSV/Excel/audit logs): buffer karke `res.send` OOM karta hai. Streaming + `pipeline` + abort on disconnect.
- **BFF proxy**: upstream response ko client tak stream karna, aur dono taraf abort/error propagate karna.
- **Log/metric tails, ndjson feeds** (trading, monitoring): consumer slow ho to drop/aggregate policy chahiye (conflation), unbounded queue nahi (→ Ch 6/8 data-intensive UI).
- **Streaming SSR** (React `renderToPipeableStream` / `renderToReadableStream`): HTML stream hota hai, aur preload scanner jaldi kaam shuru kar deta hai (2.3; → 7.x).
- **Client-side file processing**: `Blob.stream()` + `DecompressionStream` + parser, memory flat.
- **Resumable/paginated sync jobs** async generators se, cursor checkpointing ke saath.

### 7. Common Implementation Mistakes

- `await res.json()` bade payloads par; `Readable` ko array me collect karna "simplicity" ke liye.
- `pipe()` use karna (error par leak) instead of `pipeline`.
- `write()` ka return ignore karna (memory blowup).
- Chunk boundaries ko ignore karna: ek chunk = ek line/ek JSON/ek UTF-8 char maanna.
- `tee()` ke ek branch ko na padhna.
- Early exit par `reader.cancel()` / `releaseLock()` na karna: connection khuli rehti hai.
- Generator me `finally` na lagana jab resources hon.
- Async generator me bahut bada eager prefetch (laziness khatam).
- Infinite generator ko `Array.from`/spread karna.
- Stream chain me error handler na lagana (Node `error` event unhandled = crash).
- `ReadableStream` ko do baar lock karna (`getReader` dobara → TypeError).

### 8. Performance Implications

- **Memory**: streaming se peak memory O(chunk) rehti hai, O(payload) nahi. Ye sabse bada fayda hai.
- **Chunk size trade-off**: bahut chhote chunks = per-chunk promise/microtask overhead (3.2); bahut bade = latency aur memory. Bytes ke liye 16–64 KiB range common hai, measure karo.
- **Per-item async overhead**: `for await` har item par promise hop leta hai. Chhote items par millions ke liye batch karke chunks yield karo.
- **HWM tuning**: HWM = latency-vs-throughput buffer. Zyada HWM = smoother throughput, zyada memory.
- Web Streams Node me historically Node streams se slower the, server hot paths me Node streams/`pipeline` prefer karo (benchmark karo).
- BYOB readers allocations bachate hain (large binary pipelines).
- Compression CPU lagta hai: gzip level aur threadpool (3.1: zlib thread pool me chalta hai).

### 9. Security Implications

- **Decompression bombs**: chhota compressed input bahut bada expand hota hai. `maxOutputLength` (zlib), byte-count guard transform, aur upload size limits.
- **Slow-consumer / slowloris**: backpressure ignore karke buffer karna server memory bharta hai. Timeouts + max buffered bytes + connection limits (3.3).
- **Unbounded line/record**: delimiter-based parsers (NDJSON) me max line length (upar code me hai).
- **CSV/formula injection**: cells jo `=`, `+`, `-`, `@` se shuru hon Excel me formula chala sakte hain. Untrusted strings ko prefix/escape karo (OWASP "CSV Injection").
- **Path traversal** `createReadStream(userPath)`: allow-listed base dir + `path.resolve` check (→ 11.x).
- **Mid-stream auth expiry** aur authorization: stream shuru hone ke baad permission badal sakti hai (long-lived export me re-check/short TTL).
- Partial responses ko cache/CDN me store hone se bachao (`no-store`, correct `Vary`, 2.9).
- Error leak: stream beech me fail ho to client ko truncated-but-200 response milta hai; integrity ke liye checksum/trailer ya explicit end marker.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Small payloads | `await res.json()` | Simple; memory O(n) |
| Server push to browser | SSE / WebSocket / streaming fetch | Connection mgmt, proxies, reconnect logic |
| Multi-value + operators | RxJS Observables (→ 3.7) | Push-based, operator power; backpressure manual |
| Heavy transform | Worker + transferable streams (→ 3.9) | Complexity; DOM nahi |
| Binary protocols | WebTransport / WebSocket binary | Support, infra |
| Durable pipelines | Queues/Kafka + consumers | Infra, ops |

Core trade-off: **pull (iterators/streams) = safe memory, push (events/observables) = low latency, manual backpressure.**

### 11. Best Practices & When NOT to Use Them

- Large/unbounded data = stream. Hamesha cancel/cleanup path (`finally`, `cancel()`, `pipeline`, AbortSignal).
- Parsers me chunk boundaries aur size limits sochkar likho. Node me `pipeline`, Web me `pipeThrough` chains.
- Slow consumer ke liye explicit policy: buffer-bounded, drop, conflate, ya fail.
- **Kab NOT**: chhote (KBs) payloads par stream machinery; per-item async iteration jahan array loop kaafi ho; `tee()` jab branches ki speed bahut alag ho; Web Streams ko Node hot path me blindly.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Generators are pausable functions whose frame lives on the heap between yields; they're lazy, two-way through next, and cleanup-safe because return triggers finally blocks. Async generators add await and a request queue, and for-await-of consumes any async iterable in a pull-based way, calling return on early exit so resources are released. The Streams API generalizes that to bytes and chunks: a ReadableStream, WritableStream and TransformStream, composed with pipeThrough and pipeTo, where backpressure is built in, because each queue has a high-water mark, desiredSize tells the producer to stop, and pipes propagate that signal all the way back to the source. The practical payoff is that memory stays proportional to the chunk size rather than the payload, and processing can start before the download finishes. In production I use it for exports, proxying, LLM token streaming and streaming SSR, and I'm careful about the failure modes: parsers must handle chunk boundaries and multi-byte characters, tee can buffer without bound, Node's pipe doesn't clean up on error so I use pipeline, and every stream needs a cancellation path tied to AbortSignal or connection close. Security-wise I cap line length and decompressed size, and I escape untrusted cells to prevent CSV formula injection."

**Likely follow-ups**: *How does backpressure work in Web Streams vs Node streams? Why use `pipeline` instead of `pipe`? What does `break` in `for await` do to the generator? How would you stream a 2 GB export without OOM? What is `tee()` and its danger? How do you parse NDJSON across chunk boundaries?*

### 13. Official Documentation & Further Reading

- ECMA-262: "Generator Objects", "AsyncGenerator Objects", `for await...of` (`AsyncFromSyncIterator`)
- WHATWG Streams Standard (ReadableStream, queuing strategies, `pipeTo`, BYOB)
- MDN: Streams API, `TextDecoderStream`, `CompressionStream`, `for await...of`; web.dev: "Streams API"
- Node.js docs: `stream`, `stream/promises` (`pipeline`), backpressure guide ("Backpressuring in Streams"), `Readable.from`, `toWeb`/`fromWeb`
- OWASP: CSV Injection

---

## 3.5 Error Handling & Resilience Design in Async Code (`cause`, `AggregateError`, Result Types, Taxonomies, Circuit Breakers)

### 1. Detailed Conceptual Explanation

3.2 aur 3.3 ne mechanics diye (rejections, timeouts, retries). Ye topic **design level** hai: *errors ko represent kaise karein, kahan handle karein, user ko kya dikhayein, aur dependency fail hone par system kaise zinda rahe?*

**Error object anatomy**:
- `name`, `message`, `stack` (non-standard par universal), aur **`cause`** (ES2022): `new Error('msg', { cause: original })`. Wrapping karte waqt original context bachata hai.
- **`AggregateError`** (ES2021): `errors[]` rakhta hai. `Promise.any` isi se reject hota hai.
- **`DOMException`**: `AbortError`, `TimeoutError`, `QuotaExceededError` jaise web errors (3.3, 2.11).
- `throw` kuch bhi ho sakta hai (`throw 'x'` valid hai, lekin stack nahi milta). TS strict me `catch (e)` ka type **`unknown`** hai: pehle narrow karo.
- Error ke properties (`message`, `stack`, `cause`) **non-enumerable** hain, isliye `JSON.stringify(err)` aksar `{}` deta hai. Serialize karne ke liye custom function chahiye.
- Custom error classes (1.7): `instanceof` same-realm me chalta hai, cross-realm/minified names par fail (1.12). Branching ke liye **stable `code` field**.

**Operational vs programmer errors** (Node community ka core idea):
- **Operational**: expected runtime problems (network down, timeout, invalid user input, 404). Inhe **handle** karo (retry, fallback, user message).
- **Programmer errors**: bugs (`undefined` property read, wrong argument). Inhe **handle karke chalate mat raho**: log + fail fast + fix. (3.1 me process-level handlers isi logic se.)

**Error taxonomy** (backend aur frontend dono ke liye ek hi vocabulary):

| Category | Example | Retry? | User sees |
|---|---|---|---|
| Validation | bad input | Nahi | Field-level message |
| Auth | 401/403 | Nahi (401: refresh phir 1 baar) | Login / "no access" |
| Not found | 404 | Nahi | Not-found UI |
| Conflict | 409 (version mismatch) | Nahi (reload/merge) | Resolve UI |
| Rate limited | 429 | Haan (`Retry-After`) | "Try later" |
| Upstream/transient | 502/503/504, timeout | Haan (bounded) | Retry/degraded UI |
| Internal | 500 | Shayad nahi | Generic + trace ID |

**Exceptions vs Result types**:
- **Exceptions**: unexpected/exceptional paths, deep stacks se bubble up. Downside: signature me dikhte nahi, aur `catch` me type `unknown`.
- **Result / Either** (`{ ok: true, value } | { ok: false, error }`): expected domain failures ko **type system me visible** banata hai. Libraries: `neverthrow`, Effect. Mixed approach: boundaries (network, parsing) par Result, truly exceptional par throw.

**Resilience patterns** (Release It!/Hystrix tradition):
- **Timeout + retry** (3.3), **fallback** (stale cache, default, degraded UI), **circuit breaker**, **bulkhead** (resource isolation per dependency), **rate limiting**, **load shedding** (3.1), **idempotency** (3.3).
- **Circuit breaker states**: **closed** (normal) → failures threshold cross → **open** (calls turant reject, dependency ko saans lene do) → cooldown ke baad **half-open** (ek probe call) → success → closed / fail → open.
- **Timeout ≠ failure**: timeout par operation **server par succeed ho chuka ho sakta hai** (payment!). Isliye idempotency key + reconciliation/status-check, blind retry nahi.

**Frontend error surfaces** (har ek alag mechanism):
- **React error boundaries**: render/lifecycle/constructor errors pakadte hain. **Nahi pakadte**: event handlers, async code (promises/timeouts), SSR, boundary ke khud ke errors. React 19 me `createRoot`/`hydrateRoot` ke root options `onCaughtError`, `onUncaughtError` (aur `onRecoverableError`) hain, jo boundaries ke andar/bahar ke errors ko ek jagah report karne dete hain.
- `window` `error` event (sync runtime errors) aur `unhandledrejection` (3.2).
- Resource load failures: `error` event **bubble nahi karta**, capture phase me sunna padta hai (2.10).
- **Cross-origin scripts** ka error sirf `"Script error."` dikhta hai jab tak script `crossorigin` attribute aur CORS headers ke saath na ho (CDN bundles ka classic gotcha).
- Chunk load failures (deploy skew, 2.9, → 13.4), `ResizeObserver loop` (2.10 benign), CSP violation reports (`securitypolicyviolation`).
- **Source maps**: minified stack ko readable banane ke liye, lekin public expose karna source leak hai (neeche Security).

**API error format**: **RFC 9457 Problem Details** (`application/problem+json`, RFC 7807 ka successor): `type`, `title`, `status`, `detail`, `instance` + custom fields (`code`, `traceId`).

### 2. Why the Concept Exists

- **Callbacks ka `(err, data)` convention** aur **promises ke rejections** ne error flow ko alag-alag channels me bant diya. Design ke bina errors swallow ho jate hain ya duplicate log hote hain.
- **`cause`** isliye aaya ki `catch → throw new Error('failed')` pattern original ka context mita deta tha.
- **Resilience patterns** distributed systems ki reality se aaye (Netflix Hystrix, Nygard ki *Release It!*): ek slow dependency poore system ko cascade me gira deti hai.
- **Problem Details** isliye ki har API apna error shape banata tha aur clients ko custom parsing karni padti thi.

### 3. Internal Working & Execution Flow

- **Error creation cost**: V8 `Error` banate waqt call stack ke frames **capture** karta hai (limit: `Error.stackTraceLimit`, default 10). `stack` string **lazily format** hoti hai pehli baar access par. Isliye errors ko control-flow ki tarah hot path me banana mehenga hai (1.2). `try/catch` khud modern V8 me sasta hai (1.1 ka myth).
- **Sync throw**: frames unwind hote hain jab tak koi `catch` na mile. **Async**: rejection promise ke zariye propagate hoti hai (stack unwind pehle hi ho chuka, 3.2), aur V8 `await` chains ke liye async stack traces reconstruct karta hai.
- **Browser global handlers**: `window.onerror(message, source, line, col, error)`; `addEventListener('error')`; `unhandledrejection` (task, 3.2).
- **Error boundary mechanism**: React render ke dauran thrown error ko ancestors me khojta hai jo `getDerivedStateFromError`/`componentDidCatch` define karte hain, aur fallback render hota hai (→ 5.x).
- **Circuit breaker**: sirf in-memory state machine hai (per process, per dependency). Multi-instance system me har instance ka apna breaker hota hai.

### 4. ASCII Diagrams

```
 Circuit breaker
        failures ≥ threshold
 ┌────────┐ ───────────────────► ┌────────┐   cooldown khatam   ┌───────────┐
 │ CLOSED │                      │  OPEN  │ ──────────────────► │ HALF-OPEN │
 └────────┘ ◄─────────────────── └────────┘ ◄────────────────── └───────────┘
      ▲        probe success          ▲          probe fail          │
      └──────────────────────────────────────────────────────────────┘
 OPEN me calls turant reject (CircuitOpenError) → fallback chalta hai
```
```
 Error flow design (ek hi jagah log, ek hi jagah map)
 deep layer: throw typed error (+cause)
      │  wrap with context at boundaries (no log here)
      ▼
 boundary: centralized handler ─► log ONCE (structured + traceId)
                               ─► map to Problem Details / UI state
```
```
 Timeout ambiguity
 client ──POST /pay──► server ✔ (charge ho gaya)       response ✖ timeout
 client ko "fail" dikha ──► user retry ──► DOUBLE CHARGE   (idempotency key ya status check se bachao)
```

### 5. Production-Grade Code Examples

**(a) `serializeError`: `cause` chain + `AggregateError` (logging/RUM ke liye)**

```ts
export function serializeError(e: unknown, depth = 0): Record<string, unknown> {
  if (depth > 5) return { truncated: true };                    // cycle/depth guard
  if (e instanceof AggregateError) {
    return { ...base(e), errors: e.errors.map((x) => serializeError(x, depth + 1)) };
  }
  if (e instanceof Error) return base(e);
  let value: string;
  try { value = typeof e === 'object' ? JSON.stringify(e) : String(e); } catch { value = '[unserializable]'; }
  return { nonError: true, type: typeof e, value: value?.slice(0, 500) };

  function base(err: Error): Record<string, unknown> {
    return {
      name: err.name,
      message: err.message,
      code: (err as { code?: unknown }).code,
      stack: err.stack,
      cause: err.cause !== undefined ? serializeError(err.cause, depth + 1) : undefined,
    };
  }
}
```

**(b) Problem Details mapping + centralized Express handler**

```ts
const STATUS_BY_CODE: Record<string, number> = {
  VALIDATION: 422, NOT_FOUND: 404, CONFLICT: 409, RATE_LIMITED: 429, UPSTREAM_TIMEOUT: 504,
};

export interface Problem {
  type: string; title: string; status: number; detail?: string; code: string; traceId: string;
}

export function toProblem(err: unknown, traceId: string): Problem {
  const code = err instanceof Error ? (err as { code?: unknown }).code : undefined;
  if (typeof code === 'string' && code in STATUS_BY_CODE) {       // operational error: message user ko dikha sakte hain
    return {
      type: `https://errors.example.com/${code.toLowerCase()}`,
      title: code, status: STATUS_BY_CODE[code],
      detail: (err as Error).message, code, traceId,
    };
  }
  return {                                                         // unknown/programmer error: kuch leak nahi
    type: 'about:blank', title: 'Internal Server Error', status: 500,
    detail: 'Unexpected error', code: 'INTERNAL', traceId,
  };
}

// Express 5 async handler errors khud forward karta hai; Express 4 me wrapper chahiye
app.use((err: unknown, req: Request, res: Response, _next: NextFunction) => {
  const traceId = String(req.headers['x-request-id'] ?? crypto.randomUUID());
  const problem = toProblem(err, traceId);
  logger[problem.status >= 500 ? 'error' : 'warn'](
    { err: serializeError(err), traceId, route: req.route?.path }, 'request failed');   // sirf yahan log
  res.status(problem.status).type('application/problem+json').json(problem);
});
```
NestJS me yahi logic `ExceptionFilter` me jati hai (→ Ch 14). "Log and throw" avoid karo: har layer par log karoge to ek error 5 baar dikhta hai.

**(c) Result type for expected failures**

```ts
export type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };
export const ok = <T>(value: T): Result<T, never> => ({ ok: true, value });
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error });

export async function attempt<T>(p: Promise<T>): Promise<Result<T, unknown>> {
  try { return ok(await p); } catch (e) { return err(e); }       // await yahin: rejection yahin pakdi jaye (3.2)
}

type ParseError = { kind: 'invalid-json' } | { kind: 'schema'; issues: string[] };
export function parseOrder(raw: string): Result<Order, ParseError> {
  let data: unknown;
  try { data = JSON.parse(raw); } catch { return err({ kind: 'invalid-json' }); }
  const issues = validateOrder(data);                            // runtime schema (→ 4.10)
  return issues.length ? err({ kind: 'schema', issues }) : ok(data as Order);
}

const r = parseOrder(input);
if (!r.ok) return showFieldErrors(r.error);                      // TS narrowing: r.error available
render(r.value);
```

**(d) Circuit breaker (single-process, minimal)**

```ts
export class CircuitOpenError extends Error {
  readonly code = 'CIRCUIT_OPEN';
  constructor() { super('Circuit open'); }
}

type State = 'closed' | 'open' | 'half-open';

export class CircuitBreaker {
  #state: State = 'closed';
  #failures = 0;
  #openedAt = 0;
  #probing = false;

  constructor(private readonly o: {
    failureThreshold: number; cooldownMs: number; isFailure?: (e: unknown) => boolean;
  }) {}

  async exec<T>(fn: () => Promise<T>): Promise<T> {
    if (this.#state === 'open') {
      if (Date.now() - this.#openedAt < this.o.cooldownMs) throw new CircuitOpenError();
      this.#state = 'half-open';
    }
    const isProbe = this.#state === 'half-open';
    if (isProbe) {
      if (this.#probing) throw new CircuitOpenError();           // half-open me sirf ek probe
      this.#probing = true;
    }
    try {
      const result = await fn();
      this.#failures = 0;
      this.#state = 'closed';
      return result;
    } catch (e) {
      if (this.o.isFailure?.(e) ?? true) this.#onFailure();      // 4xx business errors breaker ko trip na karein
      throw e;
    } finally {
      if (isProbe) this.#probing = false;                        // sirf probe hi flag reset kare
    }
  }

  #onFailure() {
    this.#failures++;
    if (this.#state === 'half-open' || this.#failures >= this.o.failureThreshold) {
      this.#state = 'open';
      this.#openedAt = Date.now();
    }
  }
}

const recsBreaker = new CircuitBreaker({ failureThreshold: 5, cooldownMs: 10_000, isFailure: isTransient });  // 3.3
export async function getRecommendations(userId: string) {
  try {
    return await recsBreaker.exec(() => fetchJson<Rec[]>(`/rec/${userId}`, { timeoutMs: 800 }));
  } catch {
    return staleOrDefaultRecs(userId);                           // fallback: page chalta rahe, feature degrade ho
  }
}
```
Production me rolling-window failure rate wali tested library (jaise `opossum`) prefer karo. Ye version concept dikhane ke liye hai.

**(e) React: boundary + global reporting**

```tsx
import { ErrorBoundary } from 'react-error-boundary';

function Fallback({ error, resetErrorBoundary }: { error: Error; resetErrorBoundary: () => void }) {
  return (
    <div role="alert">
      <p>Kuch galat ho gaya. Please dobara try karein.</p>      {/* stack/message user ko nahi */}
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  );
}

<ErrorBoundary
  FallbackComponent={Fallback}
  resetKeys={[routeKey]}                                          // route badle to boundary reset
  onError={(error, info) => report(error, { componentStack: info.componentStack })}
>
  <OrdersPage />
</ErrorBoundary>
```
```ts
// Boundary ke bahar ki cheezen: global handlers (sampling + dedupe zaroori)
const seen = new Set<string>();
function report(error: unknown, extra: object = {}) {
  const s = serializeError(error);
  const fp = `${s.name}:${String(s.message).slice(0, 80)}`;
  if (seen.has(fp) && seen.size < 500) return;                    // simple dedupe: error storms se bachao
  seen.add(fp);
  navigator.sendBeacon('/rum/error', JSON.stringify({ ...s, ...extra, url: location.pathname }));  // query/PII strip karo
}
addEventListener('error', (e) => report(e.error ?? e.message));
addEventListener('unhandledrejection', (e) => report(e.reason));
addEventListener('error', (e) => {                                // resource load failures: capture phase
  const t = e.target as HTMLElement | null;
  if (t && t !== (window as unknown) && 'src' in t) report(new Error(`resource failed: ${(t as HTMLImageElement).src}`));
}, true);
```
Cross-origin scripts ke liye `<script crossorigin src=...>` + CDN par CORS header, warna sirf "Script error." milega. React 19 me `createRoot(el, { onCaughtError, onUncaughtError, onRecoverableError })` se bhi yahi `report` function jod sakte ho.

### 6. Real Enterprise Production Scenarios

- **Payment timeouts**: timeout par "failed" dikhana galat hai. Idempotency key + status-check/reconciliation (3.3).
- **BFF aggregation**: ek page 6 services se data laata hai. `Promise.allSettled` + per-widget fallback, ek service down = poora page down nahi.
- **Error-noise Sentry/Datadog me**: benign `ResizeObserver loop`, extension errors, bots, `Script error.` Triage: filter + group by fingerprint + release tag. Alert fatigue real incidents chhupa deta hai.
- **Chunk load errors after deploy**: global handler + controlled reload (→ 13.4).
- **Retry storms ke saath cascading failure**: breaker + bulkhead + load shedding.
- **Auth refresh failure loops**: 401 → refresh fail → redirect login → loop. Single-flight refresh + loop guard (3.3).
- **Micro-frontend ek remote crash**: boundary har remote ke ird-gird, host app zinda (→ 9.x).
- **Enterprise support**: user "error aaya" bolta hai. **Trace ID** UI me dikhao, logs/traces se correlate karo (→ 13.x).

### 7. Common Implementation Mistakes

- Errors swallow karna: `catch {}` ya `.catch(console.log)`.
- Log-and-throw (har layer par log).
- `throw 'string'` ya plain objects; `catch (e) { e.message }` bina narrowing.
- Rethrow karte waqt `cause` na dena (context loss), ya naya error banakar stack kho dena.
- User ko raw `error.message`/stack dikhana.
- Programmer errors ko "handle" karke process chalate rehna.
- Har error par retry (4xx, validation).
- Error boundary se async/event-handler errors pakadne ki ummeed.
- Class name par branching (minification), `instanceof` cross-realm.
- Breaker ko 4xx par trip karna, ya per-request naya breaker banana (state hi nahi bachta).
- Fallback ko silently chalana bina metric ke (degradation invisible).

### 8. Performance Implications

- **Error construction mehenga** (stack capture). Hot path me expected "failures" (cache miss, not-found lookup) ko exceptions nahi, return values banao.
- `Error.stackTraceLimit` kam karna server par overhead ghatata hai lekin debuggability kam. Control-flow errors ke liye Result type better.
- Breaker/fallback tail latency ko bounded rakhte hain: open circuit = turant fail (queueing nahi).
- Error reporting ka volume khud load ban sakta hai: sampling, dedupe, batching, `sendBeacon`.
- Boundary fallback re-render cost chhoti, lekin remount se state kho jata hai.
- `Promise.allSettled` partial failure me bhi sab ka wait karta hai: tail latency = slowest. Per-item timeouts (3.3).

### 9. Security Implications

- **Information disclosure**: stack traces, SQL errors, internal URLs/hostnames, library versions. Client ko generic message + trace ID; detail sirf logs me.
- **User enumeration**: "email exists" vs "wrong password" alag errors. Uniform messages aur timing.
- **Log injection / forging**: user input me newlines/control chars structured logger se escape karo (JSON logs).
- **PII/secrets in error reports**: URLs ke query strings, request bodies, tokens. Reporting SDK me scrubbing rules.
- **Source maps**: publicly serve karne se original source leak. Hidden/uploaded-only maps (error tracker ko upload, CDN par nahi).
- **Crash-loop DoS**: attacker error-triggering request se pods restart karaye (3.2). Isolation + validation + rate limits.
- **Fail-open vs fail-closed**: authorization/feature-flag service down ho to default kya? Security paths fail-closed, availability paths soch-samajh kar fail-open.
- CSP violation reports aur `Reporting-Endpoints` attack signals hain, par noise/abuse (spam) ke liye rate-limit.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Expected failures typed | Result/Either (`neverthrow`, Effect) | Verbose, team adoption, ecosystem uses throw |
| Unexpected failures | Exceptions + boundaries | Hidden in signatures |
| Retries/breakers | Library (`opossum`, `cockatiel`, service mesh/Envoy/Istio) | Mesh handles at infra layer, app-level semantics (idempotency) phir bhi chahiye |
| Error tracking | Sentry/Datadog/Rollbar vs self-hosted | Cost, data residency (EU/GDPR), PII control |
| API error format | RFC 9457 vs custom vs GraphQL `errors[]` (partial data + errors) | Standardization vs flexibility |
| Failure isolation | Bulkheads, separate pools/queues | Resource underutilization |

### 11. Best Practices & When NOT to Use Them

- Errors ko classify karo (taxonomy + `code` + `retryable`), boundaries par wrap with `cause`, **ek jagah log**, ek jagah map.
- Operational errors handle, programmer errors fail fast. Timeouts ambiguous maano.
- Har dependency ke liye timeout + (idempotent par) retry + fallback + metric; breaker jahan cascading risk ho.
- UI: boundaries route/widget level par, actionable message + trace ID + retry; chunk/auth errors ke special flows.
- **Kab NOT**: breaker har internal function par; Result types poori codebase me (library/framework throw par based hai to friction); fallback jahan stale data unsafe ho (balance, permissions); try/catch har line par.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I design error handling as a system, not as scattered try/catch blocks. First I separate operational errors, which are expected runtime conditions like timeouts or invalid input and need handling, from programmer errors, which should fail fast and be fixed. I use a small taxonomy of error codes with attributes like retryable and user-visible, I wrap errors at layer boundaries with the cause option so context survives, and I log exactly once at the boundary with a trace ID, mapping to a standard shape such as RFC 9457 problem details on APIs and to actionable UI states on the front end. For expected domain failures I'm comfortable with Result types so the signature tells the truth, and I keep exceptions for the unexpected. On the resilience side I combine timeouts, idempotent retries with jitter, fallbacks and circuit breakers, and I remember that a timeout is ambiguous: the operation may have succeeded, so payments need idempotency keys and reconciliation. On the front end, React error boundaries only catch render-time errors, so I add global handlers for errors and unhandled rejections, remember cross-origin scripts need CORS to surface real errors, and I sample and dedupe reports so error storms don't become load. I also never leak stack traces or internal details to users, I scrub PII from reports, and I keep source maps private."

**Likely follow-ups**: *What does an error boundary not catch? Why can a timeout not be treated as failure? How would you implement/size a circuit breaker? Operational vs programmer errors? How do you avoid duplicate logging? What is `Error.cause` and why does `JSON.stringify(err)` return `{}`? Result types vs exceptions?*

### 13. Official Documentation & Further Reading

- ECMA-262: Error objects, `cause`, `AggregateError`; MDN: `Error.cause`, `AggregateError`, `DOMException`
- RFC 9457 (Problem Details for HTTP APIs, obsoletes RFC 7807)
- Node.js docs: "Error handling", `process` events; Joyent's "Error Handling in Node.js" (operational vs programmer errors)
- React docs: Error boundaries, `createRoot` error callbacks (`onCaughtError`, `onUncaughtError`); `react-error-boundary`
- M. Nygard, *Release It!*; AWS Builders' Library: "Timeouts, retries and backoff with jitter"; Martin Fowler: CircuitBreaker
- OWASP: Error Handling Cheat Sheet, Logging Cheat Sheet

---

## 3.6 Functional Patterns, Immutability & Structural Sharing

### 1. Detailed Conceptual Explanation

**Functional programming (FP)** JS me ek *style* hai, language ka mandatory part nahi. Core ideas:

- **Pure function**: same input → same output, aur koi **side effect** nahi (no mutation, I/O, time, randomness). Pure functions test karna, memoize karna aur parallelize karna aasan hai (referential transparency).
- **Side effects ko edges par rakho**: core logic pure, I/O boundary par.
- **First-class + higher-order functions**: functions ko values ki tarah pass/return karna (`map`, `filter`, `reduce`; closures 1.3).
- **Composition**: chhote functions ko jodna: `pipe(f, g, h)(x)` = `h(g(f(x)))`.
- **Currying vs partial application**: currying `f(a, b, c)` ko `f(a)(b)(c)` me todta hai. Partial application kuch args fix karke naya function deta hai (`fn.bind(null, a)`; `bind` ke `this` caveat ke saath, 1.5).
- **Declarative style**: *kya* chahiye, *kaise* nahi.

**Immutability**: data banne ke baad badalta nahi; "change" ka matlab **naya value banana**. JS me language-level immutability weak hai:
- `const` sirf **binding** lock karta hai (1.4).
- `Object.freeze` **shallow** hai (1.10).
- Spread (`{...o}`) aur `Object.assign` **shallow copy** hain: nested objects share hote hain.
- `structuredClone` **deep copy** hai (lekin prototypes/functions/class identity khota hai, 1.7; DOM nodes/functions par throw).
- `JSON.parse(JSON.stringify(x))` deep clone ka bura tareeka: `undefined`, `Date`, `Map`, `Set`, `BigInt` (throw) sab toot-te hain (1.8).

**Non-mutating array methods (ES2023)**: `toSorted`, `toReversed`, `toSpliced`, `with`. Purane `sort`/`reverse`/`splice` **in-place mutate** karte hain (aur `sort` ek classic bug source hai jab state array par chalaya jaye). Browser/Node versions apne targets me verify karo.

**Structural sharing** (immutability ko affordable banane wali cheez): update par poora tree copy nahi hota. **Sirf us path ke nodes naye bante hain jo badle**, baaki branches ka **same reference** reuse hota hai.
- Fayda 1: update cost O(path depth) copies, O(total size) nahi.
- Fayda 2: **change detection O(1)**: `prev === next` reference check batata hai ki kuch badla ya nahi. Yehi React ke `memo`/dependency arrays, Redux selectors, aur reselect ki foundation hai (`Object.is`, 1.8; → 5.x, 6.x, 10.5).

**Persistent data structures** (Immutable.js, Clojure-style HAMT/tries): bade collections me efficient structural sharing. **Immer**: tum "mutable-looking" code likhte ho ek **draft** par (Proxy, 1.10), aur Immer copy-on-write se immutable result banata hai. Redux Toolkit ke reducers isi par chalte hain.

**Record & Tuple** (deeply immutable primitives-by-value) ka TC39 proposal **April 2025 me withdraw ho gaya** (ek "Composites" naam ka follow-up explore ho raha hai), isliye native immutable value types abhi nahi hain.

### 2. Why the Concept Exists

- **UI correctness**: agar state kahin bhi mutate ho sakti hai to "kyun re-render nahi hua / kyun galat data dikha" debug karna mushkil hai. One-way data flow + immutable updates se changes **traceable** ho jate hain (time-travel debugging, undo/redo).
- **Cheap change detection**: deep-equal compare mehenga hai (O(n)), reference compare O(1).
- **Concurrency safety**: shared mutable state races ka source hai (JS me threads nahi, lekin `await` ke beech aur Workers me bhi, 3.2/3.9).
- **FP ki ideas** (Lisp/ML/Haskell se) JS me closures, `map/filter/reduce` aur React/Redux ke through mainstream hui.

### 3. Internal Working & Execution Flow

**Structural sharing, step by step** (`setIn(state, ['user','prefs','theme'], 'light')`):
```
 state ──► user ──► prefs ──► theme:'dark'
   │         └──► name
   └──► items ──► [...]

 next  ──► user' ──► prefs' ──► theme:'light'      (naye objects: sirf path par)
   │         └──► name  (SAME reference)
   └──► items (SAME reference)  ← items ko dekhne wale components re-render nahi hote
```
**Cost model**: spread copy O(k) hota hai, k = us object ki keys. Deep path update = depth × (har level ke keys). Bade flat object ya array ko **bar-bar** copy karna (loop me) **O(n²)** ban jata hai (neeche code (c)).

**Immer ka copy-on-write**: `produce(base, recipe)` draft Proxy banata hai. Draft par pehli write par us node ki shallow copy banti hai (aur ancestors ki). Untouched nodes base ke hi rehte hain. End me draft finalize hota hai, aur result auto-freeze ho sakta hai (settings/version par depend, verify). Agar kuch bhi nahi badla to **same base reference** wapas aata hai.

**Engine-level**: har spread/copy ek naya object allocate karta hai, jisme hidden class (1.6) aur young-gen GC (1.9) ka asar hota hai. Short-lived copies young generation me jaldi mar jati hain, isliye cost aksar tolerable hai, lekin bahut bade/hot loops me dikhti hai.

### 4. ASCII Diagrams

```
 Mutation vs immutable update (reference equality)

 mutate:   state.items.push(x);   state === state  → "kuch nahi badla" dikhta hai (re-render miss, stale UI)
 immutable: next = {...state, items:[...state.items, x]};   next !== state  → change detect ho gaya
```
```
 pipe: data flow left → right
 x ─► [trim] ─► [lowercase] ─► [slugify] ─► result
 pipe(trim, lowercase, slugify)(x)
```
```
 O(n²) trap
 reduce((acc, r) => ({...acc, [r.id]: r}), {})
   iter1 copy 1 key · iter2 copy 2 keys · … · iterN copy N keys  ⇒ N(N+1)/2 copies
```

### 5. Production-Grade Code Examples

**(a) `pipe`, `compose`, currying (typed, same-type pipeline)**

```ts
export const pipe = <T>(...fns: Array<(x: T) => T>) => (x: T): T => fns.reduce((acc, f) => f(acc), x);
export const pipeAsync = <T>(...fns: Array<(x: T) => T | Promise<T>>) =>
  async (x: T): Promise<T> => { let acc = x; for (const f of fns) acc = await f(acc); return acc; };

export const curry2 = <A, B, R>(f: (a: A, b: B) => R) => (a: A) => (b: B) => f(a, b);

const slugify = pipe<string>(
  (s) => s.trim(),
  (s) => s.toLowerCase(),
  (s) => s.replace(/[^a-z0-9]+/g, '-'),
  (s) => s.replace(/^-+|-+$/g, ''),
);
console.log(slugify('  Hello, World!  '));   // 'hello-world'
```
Type-changing pipelines (string → number → User) ke liye overloads chahiye. Production me Remeda/lodash-fp jaisi typed libraries use hoti hain. (`fp-ts` ka maintenance Effect ecosystem me merge ho raha hai, status verify karo.)

**(b) `setIn`: structural sharing + no-op detection + pollution guard**

```ts
const FORBIDDEN = new Set(['__proto__', 'constructor', 'prototype']);   // 1.6 wala guard

export function setIn<T>(obj: T, path: readonly (string | number)[], value: unknown): T {
  if (path.length === 0) return value as T;
  const [head, ...rest] = path;
  if (typeof head === 'string' && FORBIDDEN.has(head)) throw new Error('forbidden path segment');
  const base = (obj ?? (typeof head === 'number' ? [] : {})) as Record<string | number, unknown>;
  const current = base[head];
  const child = setIn(current, rest, value);
  if (child === current) return obj;                    // no-op update: same reference (re-render bachta hai)
  if (Array.isArray(base)) { const copy = base.slice(); copy[head as number] = child; return copy as T; }
  return { ...base, [head]: child } as T;               // sirf is level ki shallow copy
}

const s1 = { user: { name: 'A', prefs: { theme: 'dark' } }, items: [{ id: 1 }, { id: 2 }] };
const s2 = setIn(s1, ['user', 'prefs', 'theme'], 'light');
console.log(s1 === s2, s1.user === s2.user, s1.user.prefs === s2.user.prefs, s1.items === s2.items);
// false false false true   ← items branch share hui
console.log(setIn(s1, ['user', 'prefs', 'theme'], 'dark') === s1);   // true (kuch badla hi nahi)
```

**(c) O(n²) reduce-spread trap aur fixes**

```ts
type Row = { id: string; name: string };

const slow = rows.reduce<Record<string, Row>>((acc, r) => ({ ...acc, [r.id]: r }), {});   // ❌ O(n²)
const fast = Object.fromEntries(rows.map((r) => [r.id, r] as const));                      // ✅ O(n)
const byId = new Map(rows.map((r) => [r.id, r] as const));                                  // ✅ dynamic keys ke liye Map (1.6)
const local = rows.reduce<Record<string, Row>>((acc, r) => { acc[r.id] = r; return acc; }, {});  // ✅ local mutation theek
```
Rule: **jo data tumne abhi banaya aur kisi ke saath share nahi kiya, use mutate karna safe hai.** Immutability **boundary** par chahiye (state, props, cache, return values), function ke andar ke local scratch data par nahi. (1.1 ka `bench.mjs` harness use karke apne data size par relative comparison karo.)

**(d) ES2023 non-mutating methods**

```js
const a = [3, 1, 2];
const sorted = a.toSorted((x, y) => x - y);   // [1,2,3], a unchanged
const rev = a.toReversed();                    // [2,1,3]
const edited = a.with(1, 99);                  // [3,99,2]
const spliced = a.toSpliced(1, 1);             // [3,2]
// ❌ state.items.sort(...)  → state mutate; React me stale/skipped re-render
```

**(e) Immer / RTK reducer**

```ts
import { createSlice, type PayloadAction } from '@reduxjs/toolkit';

const cart = createSlice({
  name: 'cart',
  initialState: { items: [] as { id: string; qty: number }[] },
  reducers: {
    increment(state, a: PayloadAction<string>) {          // "mutation" draft par hai: Immer immutable result banata hai
      const it = state.items.find((i) => i.id === a.payload);
      if (it) it.qty += 1;
    },
    // ❌ draft ko mutate KARO ya naya value RETURN karo, dono nahi
  },
});
```
Immer pitfalls: draft proxy producer ke bahar use mat karo; `Map`/`Set` ke liye `enableMapSet()`; class instances ke liye `[immerable]`; debugging me `current(draft)`; bahut bade arrays par Proxy overhead (measure).

**(f) Selector memoization aur reference-stability**

```ts
import { createSelector } from '@reduxjs/toolkit';

const selectItems = (s: RootState) => s.cart.items;
export const selectTotal = createSelector([selectItems], (items) =>   // items same reference ⇒ recompute nahi
  items.reduce((sum, i) => sum + i.qty * i.price, 0));

// ❌ har render naya reference: memoized child hamesha re-render
<Child options={{ dense: true }} onSelect={() => select(id)} />
// ✅ stable reference (module constant / useMemo / useCallback): 5.x, 6.x me deep dive
```

### 6. Real Enterprise Production Scenarios

- **Redux reducer me accidental mutation**: UI update nahi hota, ya time-travel/devtools ke diff galat. RTK me Immer + dev-time immutability checks se pakadte hain.
- **`memo`/selectors toot-te hain** kyunki inline objects/arrays/callbacks har render par naye reference bante hain: "memo laga hai phir bhi re-render" ka #1 reason (→ 6.2).
- **Server module-level shared object mutate karna**: Node server me ek module-level config/cache object ko request handler ke andar mutate karne se **requests ke beech data leak** hota hai (user A ka data user B ko). Request-scoped immutable copies ya `Object.freeze`d defaults.
- **Large normalized state** (50k entities) me reducer spread-based updates se jank (O(n) per action). Entity adapters, Map/indexed structures, ya mutable-inside Immer.
- **`JSON.parse(JSON.stringify())` deep clone** se Dates string ban gayi, `undefined` fields gayab, BigInt par crash.
- **Undo/redo aur optimistic updates**: immutable snapshots rakhna asaan hai (structural sharing se memory kam). Rollback = purani reference restore.
- **Deep-equal in `useEffect` deps** ya `JSON.stringify` compare: har render par O(n) cost.
- **Data grids**: sort/filter par `rows.sort()` in-place state mutate karta hai aur sorting stale dikhti hai.

### 7. Common Implementation Mistakes

- `const` ko immutable samajhna; `Object.freeze` ko deep maanna (1.4, 1.10).
- State array par `.sort()/.reverse()/.splice()/.push()`.
- Shallow copy karke nested object mutate karna (shared reference bug).
- `reduce` me spread (O(n²)); loop ke andar spread-copy of large arrays.
- Immer draft ko mutate karke saath me return karna; draft ko async callback me use karna.
- Premature immutability: function-local temp data ko bhi kathinaayi se immutable banana.
- Currying/point-free ko over-use karna: stack traces aur readability kharab, closures allocation.
- Impure "memoization": memoized function jo time/random/external state par depend karta hai.
- Unbounded memo cache (leak, 1.9). `memoizeOne` (1.3) ya LRU.
- `map(parseInt)`-type arity bugs (1.8).

### 8. Performance Implications

- **Immutable update cost** ≈ copied nodes ka size. Path-short, wide-flat structures (bade arrays/objects) me copy mehenga. Isliye state ko normalized aur shallow-ish rakhte hain (→ 10.x).
- Reference equality **re-render skipping** ka sabse bada lever hai (React `memo`, selectors). Immutability ka real performance fayda yahin hai, copy me nahi.
- Chained `map().filter().map()` har step par intermediate array banata hai. Hot paths me single loop, ya lazy iterator helpers (3.11), ya `flatMap`.
- Immer ka overhead Proxy + finalize. Bade batches ke liye `produce` ek baar me multiple changes (batch) karo, har item par alag `produce` nahi.
- `structuredClone` aur JSON clone O(size). Bade state par frequent deep clone avoid.
- Short-lived allocations young-gen GC me sasti hain (1.9), lekin allocation rate hot loops me dikhta hai: profile karo.

### 9. Security Implications

- **Prototype pollution aur immutable helpers**: `setIn`/lodash `set`/`merge` jaisi path-based utilities ko untrusted keys (`__proto__`, `constructor.prototype`) milen to pollution (1.6). Upar `setIn` me guard hai. `{...obj, [key]: v}` object literal me computed `"__proto__"` **own property** banata hai (setter nahi), lekin `obj[key] = v` setter trigger kar sakta hai. Untrusted keys par `Map`/`Object.create(null)`.
- **Cross-request contamination** (upar): shared mutable server state security incident bhi hai (data leak).
- **Immutability ≠ security**: freeze tamper-resistance deta hai (SES `lockdown`, 1.10), lekin XSS same-realm me sab kuch override kar sakta hai.
- **Deep clone of untrusted input**: recursion depth DoS (1.2); `structuredClone` cyclic data theek handle karta hai, JSON nahi (throw).
- **Immer auto-freeze** accidental mutation rokta hai, par third-party code jo state mutate karta hai usse break ho sakta hai: dev me hi pakdo.
- Audit/compliance: immutable event logs / append-only state (event sourcing) tampering evidence dete hain (→ Ch 10).

### 10. Alternatives & Architectural Trade-Offs

| Approach | Plus | Minus |
|---|---|---|
| Manual spread/`setIn` | No deps, explicit | Verbose, bug-prone at depth |
| **Immer** | Ergonomic, structural sharing, RTK default | Proxy overhead, draft pitfalls |
| Immutable.js / persistent structures | Efficient big collections | Different API, interop cost, low momentum |
| Mutable + fine-grained reactivity (MobX, Valtio, Signals → 3.8) | Fast updates, simple code | Change tracking "magic", different mental model |
| Normalized + entity adapters | Cheap updates by id | Denormalization at read time |
| Struct-of-arrays / typed arrays | Extreme perf (data-intensive UI) | Awkward, manual |
| WASM/Rust core with persistent structs | Predictable perf | Interop/serialization cost |

Core trade-off: **immutability = predictability + cheap change detection** vs **allocation/copy cost + ergonomics**. Mutable-with-tracking models (signals) ulta tradeoff karte hain.

### 11. Best Practices & When NOT to Use Them

- **Boundaries par immutable, andar local mutation theek.** State/props/cache/return values immutable.
- Reference stability ko first-class rakho: no-op updates par same reference return, selectors memoized.
- Pure core + effects at edges. Reducers/selectors pure. State ko normalized aur serializable (1.7: class instances nahi).
- Library: RTK/Immer ya `setIn`-style tested helpers; pollution-safe.
- **Kab NOT**: har helper ko curried/point-free banana; hot loops me spread-per-iteration; chhote local scratch data ko immutability ceremony; Immer jahan state tiny ho aur plain spread kaafi ho; deep-freeze har cheez par production me (cost) bina reason.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I treat functional style as a set of practical constraints rather than a religion: keep core logic pure, push side effects to the edges, compose small functions, and treat state as immutable at boundaries. JavaScript's immutability support is shallow, so const only locks the binding, freeze is shallow, and spread is a shallow copy; the real tool is structural sharing, where an update copies only the nodes along the changed path and reuses every untouched branch by reference. That has two payoffs: updates cost proportional to path depth, and change detection becomes a constant-time reference check, which is what makes React memoization, Redux selectors and dependency arrays work. In practice I use Immer, which gives mutable-looking reducers on a draft proxy but produces structurally shared immutable results and returns the same reference when nothing changed. I also know where immutability backfires: spreading inside a reduce is quadratic, large flat collections are expensive to copy per action, and inline objects or callbacks defeat memoization by creating new references every render. So I mutate freely inside locally created data, keep state normalized and shallow, make no-op updates return the same reference, and guard path-based helpers against prototype pollution. In server code I also avoid mutating module-level shared objects, because that causes cross-request data leaks."

**Likely follow-ups**: *Is `const` immutable? What is structural sharing and why does it matter for React? Why is reduce-with-spread slow? How does Immer work internally? When is mutation fine? How do you make `memo` actually effective? `structuredClone` vs JSON clone vs spread?*

### 13. Official Documentation & Further Reading

- MDN: `Object.freeze`, `structuredClone`, `Array.prototype.toSorted`/`toReversed`/`toSpliced`/`with`, spread syntax
- Immer docs (pitfalls, performance, `enableMapSet`, auto-freeze); Redux Toolkit docs: "Writing Reducers with Immer"
- Redux docs: "Immutable Update Patterns", "Normalizing State Shape"; React docs: "Updating Objects/Arrays in State", "Keeping Components Pure"
- Rich Hickey: *"The Value of Values"*; Okasaki, *Purely Functional Data Structures* (background)
- TC39 Record & Tuple proposal repo (status/withdrawal notes)

---

## 3.7 Event-Driven Patterns: `EventTarget`, `EventEmitter`, Pub/Sub, Observables

### 1. Detailed Conceptual Explanation

2.10 me **DOM events** (capture/bubble, delegation) cover hue the. Ye topic **application-level event-driven design** ka hai: producers aur consumers ko decouple kaise karein, aur uske hidden costs kya hain.

**Patterns ka map**:
- **Observer**: subject apne observers ko seedha jaanta hai (`subject.subscribe`).
- **Pub/Sub**: beech me **broker/bus** hota hai. Publisher aur subscriber ek doosre ko nahi jaante, sirf topic/event name jaante hain.
- **Mediator**: ek central object components ke beech coordination karta hai.
- **Event sourcing / domain events**: state changes ko events ki sequence ki tarah store karna (→ Ch 10, backend side).

**`EventTarget` (web + Node global)**:
- `addEventListener(type, listener, { once, capture, passive, signal })`, `removeEventListener`, `dispatchEvent(new CustomEvent(type, { detail }))`.
- Listeners **synchronously, registration order me** chalte hain.
- Ek listener exception throw kare to **baaki listeners phir bhi chalte hain** (error report hota hai, jaise `window.onerror`).
- Subclass kar sakte ho (`class Store extends EventTarget`).

**Node `EventEmitter`**:
- `on/once/off/emit/prependListener`. `emit` bhi **synchronous** hai.
- **Listener exception `emit()` se propagate hota hai** aur baaki listeners **nahi chalte** (EventTarget se ulta behaviour).
- **`'error'` event special hai**: listener na ho to `emit('error', err)` **throw** karta hai (process crash tak ja sakta hai).
- **`maxListeners` (default 10)**: zyada listeners par `MaxListenersExceededWarning`. Ye **leak detector** hai, ise silence karne se pehle leak dhoondo (1.9).
- `events.once(emitter, 'x', { signal })` → promise. `events.on(emitter, 'x', { signal })` → **async iterator** (3.4 se link).
- `captureRejections` option async listener ki rejection ko `'error'` event me route karta hai (support/stability verify).

**Observables (RxJS)**:
- **Push-based, lazy, multi-value, cancellable** stream. `subscribe()` par kaam shuru, `unsubscribe()` par teardown.
- **Cold**: har subscriber ke liye naya execution (jaise `fromFetch`). **Hot**: source subscribers se independent (jaise DOM events, WebSocket) aur `share`/`shareReplay` se cold ko hot banate hain.
- **Subjects**: `Subject` (multicast), `BehaviorSubject` (current value yaad rakhta hai), `ReplaySubject` (last N replay).
- **Higher-order operators** (3.3 ke patterns ka declarative roop):

| RxJS | Behaviour | 3.3 ka equivalent |
|---|---|---|
| `switchMap` | naye input par purana inner cancel | `latestOnly` |
| `concatMap` | queue me ek ke baad ek | sequential / Mutex |
| `mergeMap(fn, n)` | parallel, optional concurrency limit | `mapLimit` |
| `exhaustMap` | busy ho to naye inputs ignore | double-submit guard |

- Native web **`Observable` API** (WICG) aur `EventTarget.when()`: **Chrome/Edge 135+ me ship hua hai; Firefox aur Safari me abhi nahi** (web-features/caniuse ke mutabiq). Isliye production me cross-browser use ke liye RxJS ya polyfill. TC39 ka purana Observable proposal stalled hai.

**Cross-context events**: `BroadcastChannel`, `MessageChannel/postMessage`, `storage` event, SharedWorker (2.11, 3.9). **Server→client**: SSE, WebSocket.

**Backpressure push systems me nahi hota** (3.4 ka contrast): producer tez ho to consumer ko buffer/drop/sample/conflate/throttle policy khud choose karni padti hai (RxJS: `throttleTime`, `auditTime`, `sampleTime`, `bufferTime`).

### 2. Why the Concept Exists

- **Decoupling**: UI components, services aur modules ko ek doosre ke concrete types import kiye bina coordinate karna. Large teams me module boundaries (→ 6.8, 9.x) ke liye zaroori.
- **Async, multi-value sequences** (clicks, ticks, socket messages) promises se express nahi hote (promise = ek hi value). Observables ye gap bharte hain.
- **Node's design** shuru se event-driven tha, to `EventEmitter` core primitive bana (HTTP server, streams sab emitters hain).
- **Cost**: implicit control flow. "Kaun is event ko sunta hai?" code padhkar nahi dikhta, isliye event-driven systems me debuggability sabse bada trade-off hai.

### 3. Internal Working & Execution Flow

**EventEmitter internals** (simplified): `_events` map: event name → listener ya listeners array. `emit(name, ...args)`: listeners ka **snapshot (copy)** leta hai aur sequentially call karta hai. Isliye emit ke dauran `off()` karne par bhi **us round me** wo listener chalta hai (snapshot me tha), aur emit ke dauran add hua listener **us round me nahi** chalta.

**EventTarget (Node/web)**: listener list ka snapshot-like semantics DOM spec me bhi hai. Browser par `dispatchEvent` synchronous hai. Node me listener exceptions `process.nextTick` se uncaught exception ki tarah raise hoti hain.

**Re-entrancy hazard**: listener andar se `emit` kare to nested dispatch ho jata hai (stack me aur andar). Ordering aur state consistency tootne ka source (listener B ko event 2 pehle milta hai event 1 se, jab A ne beech me emit kar diya).

**Observable subscribe ka flow**:
```
 subscribe(observer)
   └─► producer function run hota hai (observer.next/error/complete call karta hai)
        └─► teardown function return hota hai
 unsubscribe() / complete / error  ─► teardown chalta hai (listeners remove, timers clear, fetch abort)
```
Operators har baar naya Observable wrap karte hain (`pipe` = function composition, 3.6). Subscription chain me har operator apna teardown register karta hai.

### 4. ASCII Diagrams

```
 Observer vs Pub/Sub
 Observer :  subject ──► observerA, observerB            (seedha reference)
 Pub/Sub  :  publisher ─► [ BUS / topic ] ─► subscriberA, subscriberB   (ek doosre ko nahi jaante)
```
```
 EventEmitter vs EventTarget: listener throw kare to?
 EventEmitter.emit : L1 ✔  L2 ✖(throw) ─► emit() throw karta hai, L3 NAHI chalta
 EventTarget       : L1 ✔  L2 ✖(throw) ─► error report, L3 chalta hai
```
```
 Hot vs Cold
 cold: sub1 ─► [execution 1]        sub2 ─► [execution 2]       (har subscriber ka apna fetch)
 hot : source ───────────────┬─► sub1                          (ek source, sab ko same events)
                             └─► sub2
```
```
 Higher-order operators (input ● ● ●, har ● ek async kaam start karta hai)
 switchMap : ●─────x(cancel)   ●─────x   ●──────✔     (sirf latest)
 concatMap : ●──✔ ●──✔ ●──✔                           (queue)
 mergeMap  : ●──✔                                      (parallel)
              ●──✔
 exhaustMap: ●──────✔  (beech ke ● ignore)  ●──✔
```

### 5. Production-Grade Code Examples

**(a) Typed event bus: unsubscribe contract, snapshot emit, error isolation**

```ts
type Handler<T> = (payload: T) => void;

export class EventBus<Events extends Record<string, unknown>> {
  #handlers = new Map<keyof Events, Set<Handler<any>>>();

  on<K extends keyof Events>(
    type: K, handler: Handler<Events[K]>, opts: { signal?: AbortSignal } = {},
  ): () => void {
    if (opts.signal?.aborted) return () => {};
    let set = this.#handlers.get(type);
    if (!set) this.#handlers.set(type, (set = new Set()));
    set.add(handler);
    const off = () => {
      set!.delete(handler);
      if (set!.size === 0 && this.#handlers.get(type) === set) this.#handlers.delete(type);
    };
    opts.signal?.addEventListener('abort', off, { once: true });   // AbortSignal = cleanup contract (1.9, 3.3)
    return off;
  }

  emit<K extends keyof Events>(type: K, payload: Events[K]): void {
    const set = this.#handlers.get(type);
    if (!set) return;
    for (const h of [...set]) {                                    // snapshot: emit ke dauran add/remove safe
      try { h(payload); }
      catch (err) { queueMicrotask(() => { throw err; }); }        // ek handler baaki ko na roke, error surface bhi ho
    }
  }
}

type AppEvents = { 'cart:changed': { count: number }; 'auth:logout': undefined };
const bus = new EventBus<AppEvents>();
const ac = new AbortController();
bus.on('cart:changed', ({ count }) => updateBadge(count), { signal: ac.signal });
bus.emit('cart:changed', { count: 3 });
// component unmount: ac.abort()
```

**(b) Event → Promise bridge (cleanup ke saath)**

```ts
export function waitForEvent(
  target: EventTarget, type: string, opts: { signal?: AbortSignal; timeoutMs?: number } = {},
): Promise<Event> {
  const signals = [
    ...(opts.signal ? [opts.signal] : []),
    ...(opts.timeoutMs ? [AbortSignal.timeout(opts.timeoutMs)] : []),
  ];
  const signal = signals.length ? AbortSignal.any(signals) : undefined;
  return new Promise<Event>((resolve, reject) => {
    if (signal?.aborted) return reject(signal.reason);
    const onAbort = () => { target.removeEventListener(type, onEvent); reject(signal!.reason); };
    const onEvent = (e: Event) => { signal?.removeEventListener('abort', onAbort); resolve(e); };
    // onEvent upar onAbort me use hua par const hai: call baad me hota hai, TDZ khatam ho chuka (1.4)
    target.addEventListener(type, onEvent, { once: true });
    signal?.addEventListener('abort', onAbort, { once: true });
  });
}
// await waitForEvent(iframe, 'load', { timeoutMs: 5000, signal });
```

**(c) Node `EventEmitter`: `error`, `once`, `on` (async iterator), leak check**

```js
import { EventEmitter, once, on, getEventListeners } from 'node:events';

const feed = new EventEmitter();
feed.on('error', (err) => logger.error({ err }, 'feed error'));         // 'error' listener ke bina emit('error') throw karta hai

const [snapshot] = await once(feed, 'ready', { signal: AbortSignal.timeout(5000) });   // TimeoutError par reject

const ac = new AbortController();
(async () => {
  try {
    for await (const [msg] of on(feed, 'message', { signal: ac.signal })) handle(msg);   // events → async iterator (3.4)
  } catch (e) { if (e.name !== 'AbortError') throw e; }
})();

console.log(getEventListeners(feed, 'message').length);                // leak audit: kitne listeners attached hain
// MaxListenersExceededWarning ko silence mat karo: pehle dekho kaun add kar raha hai aur remove nahi karta
```
`on()` ka internal buffer unbounded ho sakta hai agar consumer slow ho (push→pull bridge par backpressure nahi). Slow consumer ke liye bounded buffer/drop policy rakho.

**(d) Minimal Observable + `switchMap` (sirf concept samjhne ke liye)**

```ts
type Observer<T> = { next(v: T): void; error(e: unknown): void; complete(): void };
type Teardown = () => void;

export class Observable<T> {
  constructor(private readonly producer: (o: Observer<T>) => Teardown | void) {}

  subscribe(partial: Partial<Observer<T>> | ((v: T) => void)): Teardown {
    const o = typeof partial === 'function' ? { next: partial } : partial;
    let closed = false;
    let teardown: Teardown | void;
    const safe: Observer<T> = {
      next: (v) => { if (!closed) o.next?.(v); },
      error: (e) => { if (closed) return; closed = true; try { o.error?.(e); } finally { teardown?.(); } },
      complete: () => { if (closed) return; closed = true; try { o.complete?.(); } finally { teardown?.(); } },
    };
    teardown = this.producer(safe);
    if (closed) teardown?.();                          // producer ne sync complete kiya: teardown ab tak assign nahi tha
    return () => { if (!closed) { closed = true; teardown?.(); } };
  }
  pipe<R>(op: (src: Observable<T>) => Observable<R>): Observable<R> { return op(this); }
}

export const fromEvent = <E extends Event>(target: EventTarget, type: string) =>
  new Observable<E>((o) => {
    const h = (e: Event) => o.next(e as E);
    target.addEventListener(type, h);
    return () => target.removeEventListener(type, h);  // teardown = cleanup contract
  });

export const fromFetchJson = <T>(url: string) =>
  new Observable<T>((o) => {
    const ac = new AbortController();
    fetchJson<T>(url, { signal: ac.signal }).then(
      (v) => { o.next(v); o.complete(); },
      (e) => { if (!ac.signal.aborted) o.error(e); },
    );
    return () => ac.abort();                           // unsubscribe = request cancel
  });

export const map = <T, R>(f: (v: T) => R) => (src: Observable<T>) =>
  new Observable<R>((o) => src.subscribe({ next: (v) => o.next(f(v)), error: (e) => o.error(e), complete: () => o.complete() }));

export const switchMap = <T, R>(project: (v: T) => Observable<R>) => (src: Observable<T>) =>
  new Observable<R>((o) => {
    let inner: Teardown | undefined, outerDone = false, innerActive = false;
    const outer = src.subscribe({
      next: (v) => {
        inner?.();                                     // purana inner cancel (3.3 ka latestOnly)
        innerActive = true;
        inner = project(v).subscribe({
          next: (r) => o.next(r),
          error: (e) => o.error(e),
          complete: () => { innerActive = false; if (outerDone) o.complete(); },
        });
      },
      error: (e) => o.error(e),
      complete: () => { outerDone = true; if (!innerActive) o.complete(); },
    });
    return () => { inner?.(); outer(); };
  });
```
Missing (jo real RxJS me hai): error-safe operators, scheduling, multicasting, `debounceTime`, memory-safe teardown edge cases. **Production me RxJS use karo.**

**(e) RxJS: typeahead, correct error scoping**

```ts
import { fromEvent, of, debounceTime, distinctUntilChanged, map, switchMap, catchError } from 'rxjs';
import { fromFetch } from 'rxjs/fetch';

const results$ = fromEvent<InputEvent>(input, 'input').pipe(
  map((e) => (e.target as HTMLInputElement).value.trim()),
  debounceTime(250),
  distinctUntilChanged(),
  switchMap((q) =>
    q.length < 2
      ? of([] as Result[])
      : fromFetch(`/api/search?q=${encodeURIComponent(q)}`, { selector: (r) => r.json() as Promise<Result[]> }).pipe(
          catchError(() => of([] as Result[])),        // catchError INNER stream me: warna ek error poori outer stream maar deta hai
        ),
  ),
);
const sub = results$.subscribe(render);
// cleanup: sub.unsubscribe()  (React: useEffect return; Angular: takeUntilDestroyed / async pipe)
```
Double-submit guard: `fromEvent(btn,'click').pipe(exhaustMap(() => save$))`.

**(f) External store → React: `useSyncExternalStore`**

```tsx
import { useSyncExternalStore } from 'react';

export interface Store<T> { get(): T; set(next: T): void; subscribe(l: () => void): () => void }

export function createStore<T>(initial: T): Store<T> {
  let state = initial;
  const listeners = new Set<() => void>();
  return {
    get: () => state,
    set(next) {
      if (Object.is(next, state)) return;              // no-op update: notify nahi (3.6 reference stability)
      state = next;
      for (const l of [...listeners]) l();
    },
    subscribe(l) { listeners.add(l); return () => listeners.delete(l); },
  };
}

export const useStore = <T,>(s: Store<T>): T => useSyncExternalStore(s.subscribe, s.get, s.get);
// getSnapshot (s.get) ko stable reference lautana ZAROORI hai: har call par naya object = infinite re-render loop
```

### 6. Real Enterprise Production Scenarios

- **Trading / monitoring dashboards**: WebSocket feed → bus → UI. Message rate UI se zyada hota hai, to per-frame coalescing (2.6), conflation by key, aur worker me batching (3.9).
- **Micro-frontends**: host aur remotes ke beech event bus. Contracts versioned honi chahiye (event names/payload schema), warna silent breakage (→ 9.x). Global `window` event bus = hidden coupling aur security surface.
- **Multi-tab apps**: login/logout sync `BroadcastChannel` se (2.11); logout event cross-tab session clear.
- **Typeahead/forms**: `switchMap`/`exhaustMap` semantics 3.3 ke race bugs ko declaratively handle karte hain.
- **Analytics pipeline**: events batch + retry + `sendBeacon` on `visibilitychange` (2.11). Bina batching ke network storm.
- **Angular codebases**: RxJS default hai (HttpClient, forms, router). Subscription leaks `takeUntilDestroyed`/`async` pipe se rokte hain. Signals ke saath coexistence (3.8).
- **NestJS domain events** (`@nestjs/event-emitter`/CQRS): sync in-process events ko "reliable messaging" samajhna galti hai (process crash par events gayab). Durable queue chahiye (→ Ch 14).
- **Leak incidents**: SPA route changes par `window.addEventListener('resize', ...)`/subscriptions cleanup nahi, listener count badhta hai (1.9).

### 7. Common Implementation Mistakes

- Subscribe karke unsubscribe/off na karna (leak). `maxListeners` warning ko `setMaxListeners(0)` se chup karana.
- Anonymous function ke saath `removeEventListener` (kaam nahi karta, 1.5).
- `emit('error')` ke bina `'error'` listener ke (Node crash).
- User input ko event name banana: `emit(req.query.event, ...)` (attacker internal events trigger kar sakta hai).
- Sync emit ke andar re-entrant emit, ya listener me heavy kaam (emitter caller ko block karta hai).
- Event bus ko global state store ki tarah use karna: ordering, replay, aur "latest value" semantics nahi.
- RxJS: nested `subscribe` (callback hell ka naya roop), `catchError` outer stream par (stream mar jati hai), `shareReplay` bina `refCount` ke (source kabhi unsubscribe nahi hota), hot/cold confusion.
- `useSyncExternalStore` me unstable snapshot.
- Event payload me mutable shared objects (receivers ek doosre ka data badal dete hain, 3.6).
- Assumption ki listeners ka order dependency hai (fragile).

### 8. Performance Implications

- Emit cost O(listeners). Hot events par listeners kam rakho, aur per-event allocation (Event objects, payload copies) dekho. Node me `EventTarget` ka `Event` allocation `EventEmitter` se mehenga hota hai.
- High-frequency sources (`pointermove`, socket ticks) ko coalesce karo (rAF/`auditTime`/batching) varna render/GC storm.
- RxJS operator chains per-value overhead dete hain. Bahut hot paths me plain loop/handler; bundle size ke liye pipeable operators import karo (tree-shaking, 1.11).
- Per-subscription memory (closures, subscriber objects). Lakhon subscriptions (har row par) mehenge, delegation/shared source better.
- `BroadcastChannel`/`postMessage` structured clone cost lagta hai (3.9).
- Sync emit ordering predictable hai, async dispatch (queue/microtask) ordering aur batching deta hai par latency/ordering changes.

### 9. Security Implications

- **`postMessage`/`message` events**: hamesha `event.origin` aur `event.source` verify karo, aur payload ko untrusted maano (→ 11.x). Wildcard `targetOrigin: '*'` par secrets mat bhejo.
- **`CustomEvent.detail` untrusted ho sakta hai** (third-party script/iframe se): DOM me `innerHTML` se mat daalo (XSS), schema validate karo.
- **Event name injection** (Node/browser dono): untrusted string se `emit`/`dispatchEvent` mat chalao, allow-list.
- **`isTrusted` authorization nahi hai** (2.10). Global `window` events koi bhi same-origin script fire kar sakti hai.
- **Event bus across trust boundaries** (host ↔ third-party widget): capability-limited channels (`MessageChannel` ports) use karo, broad global bus nahi.
- **`EventEmitter` `error` crash DoS**: user-triggered error paths me listener lagao, rate-limit.
- Sensitive payloads (tokens/PII) events me carry mat karo, kyunki listeners (aur devtools/loggers) unhe dekh sakte hain.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Local decoupling | EventTarget / small typed bus | Implicit flow, debugging |
| Async multi-value + cancel | RxJS / native Observable | Learning curve; bundle; push (no backpressure) |
| Pull + backpressure | Async iterators/streams (3.4) | More ceremony, no multicast |
| Derived state, auto-wired | Signals (3.8) | Fine-grained, but explicit graph |
| App state | Redux/Zustand store + selectors (→ 10.x) | Central, traceable; boilerplate |
| Cross-tab/frame | BroadcastChannel / MessageChannel / SharedWorker | Same-origin; clone cost |
| Reliable server-side | Message broker (Kafka/RabbitMQ/SQS), outbox pattern | Infra; at-least-once, idempotency needed (3.3) |

### 11. Best Practices & When NOT to Use Them

- Har subscription ka **owner aur teardown** ho (`AbortSignal`/returned unsubscribe/`takeUntil`). Typed events, versioned contracts, schema validation at boundaries.
- Events ko **facts** (past tense: `order:placed`) banao, commands nahi. Handlers chhote, idempotent aur error-isolated.
- High-frequency streams ke liye explicit overflow policy.
- Explicit function calls prefer karo jab ek hi consumer ho: event bus se indirection mat banao.
- **Kab NOT**: event bus ko state management ki jagah; RxJS jab simple promise/async-await kaafi ho; sync `emit` ko reliable delivery samajhna; global window events as module API.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Event-driven design decouples producers from consumers, and I choose the mechanism by the semantics I need. DOM EventTarget and Node's EventEmitter dispatch synchronously in registration order, but they differ on failure: an exception in an EventEmitter listener propagates out of emit and skips the remaining listeners, while EventTarget reports it and keeps going, and an unhandled 'error' event on an emitter throws. For richer async streams I use observables, which are lazy, multi-valued and cancellable through unsubscribe, with higher-order operators that map directly onto concurrency policies: switchMap is latest-wins, concatMap is a queue, mergeMap is bounded parallelism, exhaustMap ignores input while busy. The main trade-offs are that push-based systems have no built-in backpressure, so I define an overflow policy such as throttle, sample or conflate, and that implicit control flow is hard to debug, so I keep events typed, versioned and facts-not-commands, and I avoid using a bus as a state store. Operationally, the dominant risk is leaks: every subscription needs an owner and a teardown, using AbortSignal or an unsubscribe function, and MaxListeners warnings are a signal to investigate, not to silence. Security-wise I verify origin on postMessage, validate event payloads, never build event names from user input, and use dedicated message ports rather than a global bus across trust boundaries. And I remember that in-process events aren't reliable messaging, so durable delivery needs a broker and idempotent consumers."

**Likely follow-ups**: *EventEmitter vs EventTarget differences? What are hot and cold observables? switchMap vs mergeMap vs concatMap vs exhaustMap? How do you prevent subscription leaks in React/Angular? Why does `useSyncExternalStore` need a stable snapshot? How would you implement a typed event bus? What does `shareReplay` do and what's the leak risk?*

### 13. Official Documentation & Further Reading

- DOM Standard: `EventTarget`, `CustomEvent`; Node.js docs: `events` (`EventEmitter`, `once`, `on`, `captureRejections`, `getEventListeners`)
- RxJS docs: operators (`switchMap`, `mergeMap`, `concatMap`, `exhaustMap`), "Hot vs Cold", `shareReplay`
- WICG Observable API explainer; MDN: `BroadcastChannel`, `MessageChannel`, `postMessage` security
- React docs: `useSyncExternalStore`
- Hohpe & Woolf, *Enterprise Integration Patterns* (pub/sub, outbox, idempotent receiver)

---

## 3.8 Reactivity Models: Dirty-Checking, Virtual DOM, Proxy-Based Tracking, Signals (and the TC39 Signals Proposal)

### 1. Detailed Conceptual Explanation

**Reactivity** = state badalne par uspar depend karne wale derived values aur side effects (DOM update, network call) **automatically** update hon. Frameworks ka sabse bada difference yahi hai ki wo ye **kaise** karte hain. 1.10 me Proxy-based `reactive()` ka mini-example aaya tha, ab poora map.

**Model 1: Manual/imperative**: state badli to developer khud DOM/derived update karta hai. Simple, lekin sync tootne ka sabse bada source.

**Model 2: Dirty-checking** (AngularJS digest, Angular + zone.js):
- AngularJS: `$scope` par watchers (expression + listener). **Digest cycle** sab watchers ko dobara evaluate karta hai, aur value badli to listener chalta hai. Kuch bhi dirty rahe to digest dobara chalta hai, jab tak stable na ho (max ~10 iterations, warna "infinite digest" error).
- Modern Angular (zone.js): async APIs (timers, events, XHR) patch hote hain, aur har async event ke baad **component tree ka change detection pass** chalta hai (`OnPush` se subtrees skip). Zoneless Angular signals ke saath aa raha hai: **Angular v20 me zoneless developer preview me tha** (uske baad ke versions ka status apne Angular version ke docs me check karo).
- Cost ∝ **watchers/bindings ki sankhya** × har trigger.

**Model 3: Virtual DOM re-render** (React):
- State change → **component function dobara chalta hai** → naya element tree → previous se **diff** → minimal DOM ops. Granularity **component-level** (poora subtree re-render hota hai jab tak memo na ho). Dependency tracking nahi hoti, developer **dependency arrays/memo** se control karta hai (→ 5.x, 6.2). **React Compiler (1.0 stable, Oct 2025)** auto-memoization se ye boilerplate kam karta hai, lekin "Rules of React" follow karne wale code par hi kaam karta hai.

**Model 4: Proxy-based transparent tracking** (Vue 3, MobX, Valtio, Solid stores):
- `reactive(obj)` Proxy hai: **get trap par track, set trap par trigger** (1.10 ka code). Tum plain object ki tarah code likhte ho.
- Gotchas: destructuring (`const { count } = state`) value copy kar leta hai, reactivity chali jati hai. `Map/Set/Date` special handling. Proxy identity (`proxy !== target`).

**Model 5: Signals**:
- Explicit reactive primitives: **`signal(v)`** (source), **`computed(fn)`** (derived, lazy+cached), **`effect(fn)`** (side effect).
- Reading ek signal (`.value`/`get()`/`count()`) **current running computation ke saath subscribe** kar deta hai. Isse ek **dependency graph** banta hai, aur write par **sirf dependents** update hote hain (**fine-grained**), poora component ya tree nahi.
- Implementations: Solid (`createSignal/createMemo/createEffect`), Preact Signals (`@preact/signals-core`), Vue (`ref/computed/watchEffect`, same idea), Angular signals (`signal/computed/effect`; `signal`/`computed` pehle stable the, **`effect`, `linkedSignal`, `toSignal` v20 me stable hue**), Svelte 5 runes (`$state/$derived/$effect`), Qwik, Lit/others.
- **TC39 Signals proposal** (early stage; 2024 me Stage 1 tha, current stage verify karo): ek shared minimal signals model (`Signal.State`, `Signal.Computed`, watcher API) jo frameworks ke beech interoperate kare. **Abhi language me nahi hai**, aur API badal sakti hai.

**Model 6: Compile-time reactivity** (Svelte 3/4): compiler assignments ko dekhkar update code generate karta hai.

**Signals ke core concepts**:
- **Push-pull hybrid**: write par **staleness push** hoti hai (dependents ko "dirty" mark), aur **values pull** (lazy recompute) hoti hain jab koi padhe. Effects scheduler se batch me chalte hain.
- **Glitch-freedom**: diamond graph (`A → B, A → C, (B,C) → D`) me `D` kabhi aisi state na dekhe jahan `B` naya ho aur `C` purana. Isse bachne ke liye topological ordering/versioning/coloring (clean/check/dirty) use hota hai.
- **Memoization + equality cutoff**: computed ka naya value purane se `Object.is` equal ho to downstream propagate nahi hota.
- **Dynamic dependencies**: har run par dependencies dobara track hoti hain (conditional reads), purani hat jati hain.
- **Ownership/disposal**: effects/computeds ek owner scope (component) ke saath bandhe hote hain, scope dispose = effects dispose (leak prevention, 1.9).
- **Untracked reads** (`peek`/`untracked`), **batching** (`batch`), cycle detection.

### 2. Why the Concept Exists

- UI = function of state. Jaise-jaise apps badi hui, "state badli to kya-kya update karna hai" manually track karna asambhav ho gaya.
- **Dirty-checking** simple tha lekin scale par slow (hazaron watchers). **VDOM** ne declarative simplicity di (re-run + diff), lekin coarse-grained re-render ka cost pada, aur memoization ka cognitive load.
- **Fine-grained reactivity** (Knockout, MobX, Vue, Solid ke roop me purani idea) wapas aayi, kyunki "sirf wahi update karo jo badla" kam kaam karta hai. **Signals** ne ise ek explicit, composable, framework-agnostic primitive me standardize karne ki koshish ki.

### 3. Internal Working & Execution Flow

**Signals graph ka mechanics**:
```
 global activeObserver = null
 effect/computed run hone par:  activeObserver = this ; fn() ; activeObserver = previous
 signal.get(): if (activeObserver) { link(signal ↔ activeObserver) }
 signal.set(v): if (!Object.is(v, old)) { value = v; mark dependents stale (push); schedule effects }
 computed.get(): if stale → recompute (re-track deps) else cached value
 effect scheduler: dirty effects ko batch me (ek hi baar, topological order me) chalao
```
**Diamond (glitch) example**:
```
        A
       / \
      B   C      D = f(B, C)
       \ /
        D        A badla: B aur C dono stale mark → D ek hi baar recompute (dono fresh)
```
Isliye effects **propagation poora hone ke baad** chalte hain, beech me nahi.

**React se contrast**: React me `setState` par component function dobara run hota hai (render phase), React diff karta hai, commit karta hai (→ 5.x). Signals me component function **ek baar** chalta hai (Solid) aur JSX expressions fine-grained effects me compile hote hain, jo seedha DOM text/attribute update karte hain, vdom diff ke bina. (Preact/Angular signals ka integration model alag hai, par graph idea wahi.)

**Proxy trade-off**: Proxy-based tracking property-level hota hai aur nested objects ko lazily wrap karta hai (1.10), lekin proxy access optimizer ke liye opaque hota hai. Signals me tracking **value-level explicit** hai (`.value`), isliye overhead predictable.

**Dirty-checking digest**:
```
 do { dirty = false; for (watcher of watchers) if (!Object.is(watcher.get(), watcher.last)) { listener(); dirty = true } } while (dirty && ttl++ < 10)
```

### 4. ASCII Diagrams

```
 Reactivity spectrum (granularity)
 dirty-check:   [ poora tree check ]  ───────────────  har async event par
 vdom (React):  [ component + subtree re-run ] ────── state change par, diff se DOM patch
 signals:       [ sirf dependent node/DOM binding ] ── write par, graph se direct
 coarse ───────────────────────────────────────────────────────────────► fine
```
```
 Signal graph
 count(signal) ──► double(computed) ──► effect: console.log / DOM text node
        └────────────────────────────► effect: document.title
 write(count) ⇒ double stale ⇒ dono effects scheduled (ek-ek baar)
```
```
 Dynamic deps
 effect(() => show.get() ? x.get() : y.get())
  show=true : deps = {show, x}      y badle → effect nahi chalta
  show=false: deps = {show, y}      x badle → effect nahi chalta
```

### 5. Production-Grade Code Examples

**(a) AngularJS-style dirty-checking (concept, ~15 lines)**

```js
class Scope {
  #watchers = [];
  $watch(get, listener) { this.#watchers.push({ get, listener, last: undefined }); }
  $digest() {
    let dirty, ttl = 10;
    do {
      dirty = false;
      for (const w of this.#watchers) {
        const v = w.get();
        if (!Object.is(v, w.last)) { w.listener(v, w.last); w.last = v; dirty = true; }
      }
      if (--ttl < 0) throw new Error('Infinite digest');   // listener ne watched value phir badal di
    } while (dirty);
  }
}
const s = new Scope(); s.count = 0;
s.$watch(() => s.count, (n) => console.log('count →', n));
s.count = 5; s.$digest();                                    // count → 5   (digest manually trigger karna pada)
```

**(b) Minimal signals: `Signal`, `Computed`, `Effect`, `batch` (concept)**

```ts
interface Source { observers: Set<Observer> }
interface Observer { deps: Set<Source>; markStale(): void }

let activeObserver: Observer | null = null;
let batchDepth = 0;
let flushing = false;
const queue = new Set<Effect>();

function track(src: Source) {
  if (activeObserver) { src.observers.add(activeObserver); activeObserver.deps.add(src); }
}
function unlink(o: Observer) {                              // re-track se pehle purani dependencies hatao (dynamic deps)
  for (const d of o.deps) d.observers.delete(o);
  o.deps.clear();
}
function flush() {
  if (flushing || batchDepth > 0) return;
  flushing = true;
  try {
    for (let guard = 0; queue.size; guard++) {
      if (guard > 1000) { queue.clear(); throw new Error('Effect loop detected'); }
      const batch = [...queue]; queue.clear();
      for (const e of batch) e.run();
    }
  } finally { flushing = false; }
}
export function batch(fn: () => void) {
  batchDepth++;
  try { fn(); } finally { if (--batchDepth === 0) flush(); }
}

export class Signal<T> implements Source {
  observers = new Set<Observer>();
  constructor(private value: T) {}
  get(): T { track(this); return this.value; }
  peek(): T { return this.value; }                          // untracked read
  set(next: T) {
    if (Object.is(next, this.value)) return;               // equality cutoff
    this.value = next;
    for (const o of [...this.observers]) o.markStale();
    flush();
  }
}

export class Computed<T> implements Source, Observer {
  observers = new Set<Observer>();
  deps = new Set<Source>();
  private stale = true;
  private cached?: T;
  constructor(private fn: () => T) {}
  markStale() {
    if (this.stale) return;
    this.stale = true;
    for (const o of [...this.observers]) o.markStale();     // staleness push
  }
  get(): T {
    track(this);
    if (this.stale) {                                       // value pull (lazy)
      unlink(this);
      const prev = activeObserver; activeObserver = this;
      try { this.cached = this.fn(); } finally { activeObserver = prev; }
      this.stale = false;
    }
    return this.cached as T;
  }
}

export class Effect implements Observer {
  deps = new Set<Source>();
  private disposed = false;
  private teardown?: () => void;
  constructor(private fn: () => void | (() => void)) { this.run(); }
  markStale() { if (!this.disposed) queue.add(this); }
  run() {
    if (this.disposed) return;
    this.teardown?.();
    unlink(this);
    const prev = activeObserver; activeObserver = this;
    try { const r = this.fn(); this.teardown = typeof r === 'function' ? r : undefined; }
    finally { activeObserver = prev; }
  }
  dispose() { this.disposed = true; this.teardown?.(); unlink(this); queue.delete(this); }
}

// Diamond: effect ek hi baar, consistent values ke saath
const a = new Signal(1);
const b = new Computed(() => a.get() * 2);
const c = new Computed(() => a.get() + 10);
const log: string[] = [];
new Effect(() => { log.push(`${b.get()}/${c.get()}`); });
a.set(2);
console.log(log);                                           // ['2/11', '4/12']   ← '4/11' (glitch) kabhi nahi
```
Ye toy implementation hai. **Missing**: computed par equality cutoff (recompute hone par bhi value same ho to downstream ko rokna), ownership scopes (auto-dispose), error handling, async scheduling, writes-inside-computed guard. Production: `@preact/signals-core`, Solid, Angular, `alien-signals`.

**(c) Real library usage + React bridge**

```ts
import { signal, computed, effect, batch } from '@preact/signals-core';

const price = signal(100);
const qty = signal(2);
const total = computed(() => price.value * qty.value);
const stop = effect(() => { document.title = `Total: ${total.value}`; });   // effect ka return = dispose function nahi, stop() hai
batch(() => { price.value = 120; qty.value = 3; });                          // ek hi effect run
stop();
```
```tsx
import { useSyncExternalStore } from 'react';
import type { ReadonlySignal } from '@preact/signals-core';

export function useSignalValue<T>(s: ReadonlySignal<T>): T {
  return useSyncExternalStore(
    (onChange) => s.subscribe(() => onChange()),     // unsubscribe function return hota hai
    () => s.peek(),                                   // snapshot: stable value (3.7 ka rule)
    () => s.peek(),
  );
}
// Production: official @preact/signals-react (JSX me automatic tracking), apni limitations ke saath: verify
```

**(d) Proxy store gotchas (1.10 ka `reactive` yaad karo)**

```ts
const state = reactive({ user: { name: 'A' }, count: 0 });

const { count } = state;            // ❌ plain number copy: ab count ka reactivity nahi
effect(() => console.log(state.count));   // ✅ property access effect ke andar rakho

const copy = { ...state };          // ❌ snapshot copy (non-reactive)
const toRawSnapshot = structuredClone(JSON.parse(JSON.stringify(state)));   // ❌ proxies par clone gotchas: library ki toRaw() use karo
```
Solid me props destructure karna isi wajah se reactivity tod deta hai. React me analog: **stale closure** (5.9), kyunki wahan values render-snapshots hain.

**(e) SSR safety: per-request state (module-level singleton nahi)**

```ts
// ❌ module-level signal: server par saare requests share karenge
export const currentUser = signal<User | null>(null);

// ✅ per-request container (framework context/factory)
export function createAppState(initial: Initial) {
  const user = signal(initial.user);
  const cart = signal(initial.cart);
  return { user, cart };
}
// request handler: const state = createAppState(await load(req));  render(state);
```
SSR me serialized state ko HTML me inject karte waqt `<` escape karo (`</script>` injection).

### 6. Real Enterprise Production Scenarios

- **High-frequency dashboards** (thousands of cells/ticks): fine-grained updates se sirf badle hue cells update. VDOM me bina memo/virtualization ke poora grid re-render (→ Ch 6/8).
- **Angular migrations**: zone.js + default change detection se OnPush/signals/zoneless. Large app me gradual migration, RxJS ↔ signals interop (`toSignal`/`toObservable`) ke saath.
- **React apps**: Redux/Zustand selectors + `memo` vs signals libraries. Org-level decision: ecosystem fit, DevTools, hiring, library compatibility. Compiler auto-memo se React ka coarse-grained cost kam.
- **Design-system / Web Components** (Lit): framework-agnostic reactivity ke liye signals ya events (2.10, 3.7).
- **Form libraries**: field-level subscriptions (uncontrolled inputs, per-field signals) se har keystroke par poora form re-render nahi.
- **SSR leaks**: module-level signals/stores se cross-request state leak (user A ka data B ko), serious incident.
- **Debuggability**: "ye effect kyun chala?" graph inspection tooling chahiye. Signals ka implicit tracking debugging challenge hai.
- **Memory leaks**: effects without owner/dispose (long-lived signals se component effects attach reh gaye).

### 7. Common Implementation Mistakes

- Signals ko React me bina bridge/official integration ke mix karna (double render models).
- Effects ke andar state likhna jo wahi effect padhta hai (loop).
- Computed me side effects (impure computed). Effect se derived state sync karna jab `computed` kaafi tha ("derived state in effect" anti-pattern, React me bhi).
- Destructuring/spread se reactivity todna. Async code me `await` ke baad reads track nahi hote (dependency tracking sync window tak).
- Object/array signals ko **mutate** karna (equality cutoff ko `Object.is` same dikhta hai, update nahi): immutable update ya nested signals (3.6).
- Module-level global signals SSR me.
- Disposal bhoolna (effects ownership ke bina).
- Dependency arrays ko hand-maintain karna jab library tracking deti hai (ya ulta: tracking assume karna React me).
- Bahut zyada chhote signals har primitive par (graph overhead) jahan coarse object kaafi tha.

### 8. Performance Implications

- **Work per update**: signals = O(dependents), VDOM = O(re-rendered subtree) + diff, dirty-checking = O(all watchers). Large UIs me ye farq measurable hai, lekin chhote UIs me nahi.
- **Memory/bookkeeping**: har signal/computed/effect ke saath Sets/links. Lakhon signals memory heavy ho sakte hain. Virtualization (→ 6.15) phir bhi chahiye.
- **Proxy**: opaque to optimizer, per-access trap (1.10). Signals me explicit `.value` access sasta aur predictable.
- **Batching**: bina batch ke ek logical update me multiple effect runs. Frameworks microtask/frame par auto-batch karte hain.
- React ka coarse rendering ka cost memo/selectors/virtualization se manage hota hai (→ 6.x). "Signals always faster" claim galat hai: benchmarks (js-framework-benchmark) synthetic hain, apni workload par profile karo (2.12).
- Equality cutoff propagation roke to bahut kaam bachta hai.

### 9. Security Implications

- **Cross-request state leak (SSR)**: module-level singletons (upar). Per-request containers, tests jo parallel requests simulate karein.
- **State serialization in HTML**: `JSON` ko `<script>` me inline karne par `</script>`/`<!--` escape (XSS), safe serializer (`devalue`-style) ya JSON `<` → `\u003c`.
- **Reactive bindings se XSS**: `innerHTML`/`dangerouslySetInnerHTML`-type bindings par untrusted state (→ 11.2). Reactivity ka matlab auto-render hai, sanitize karna phir bhi developer ka kaam hai.
- **Prototype pollution in store merges** (1.6, 3.6): deep merge utilities ke saath reactive stores.
- **Devtools/state exposure**: production me state inspectors off; Redux DevTools config.
- **Effects = arbitrary code on state change**: untrusted-derived state se effect me network/navigation (open redirect) trigger na ho.

### 10. Alternatives & Architectural Trade-Offs

| Model | Plus | Minus |
|---|---|---|
| Dirty-checking (zone.js CD) | Zero-config, familiar | Cost ∝ bindings, zone patching, hard to reason perf |
| VDOM re-render (React) | Simple mental model: UI = f(state), huge ecosystem | Coarse; memo/deps discipline; stale closures |
| React + Compiler | Auto-memoization | Rules-of-React compliance, tooling maturity |
| Proxy stores (Vue/MobX/Valtio) | Ergonomic, fine-grained | Proxy cost, identity/destructuring gotchas |
| Signals | Fine-grained, explicit, predictable cost | Different mental model, bridging, debugging graph |
| Compile-time (Svelte) | Small runtime, fast | Toolchain coupling |
| Atom stores (Jotai/Recoil-like) | Fine-grained in React | Another graph model, ecosystem |
| State machines (XState) | Explicit transitions | Verbosity; complements, not replaces |

Core trade-off: **explicitness vs ergonomics vs granularity**. Signals aur React ke beech choice team/ecosystem decision hai, "kaun sa fast" sawal nahi.

### 11. Best Practices & When NOT to Use Them

- Derived values ko `computed`/selector se express karo, effect se sync mat karo. Effects sirf **external world** (DOM, network, storage) ke liye.
- Update granularity soch-samajh kar: related fields ek object/atomic update (`batch`), unrelated alag.
- Ownership/disposal ko framework ke lifecycle se jodo. SSR me per-request state.
- Reactivity library ko apne framework ke official integration ke saath use karo. Mixed models avoid.
- **Kab NOT**: simple local state (`useState`/plain variable kaafi); migration sirf "signals trending" ki wajah se; TC39 Signals proposal par production dependency (abhi language me nahi, API badal sakti hai).

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Reactivity models differ mainly in granularity and in who tracks dependencies. Dirty-checking, as in AngularJS digests or zone.js-driven change detection, re-evaluates bindings after any potentially relevant event, so cost scales with the number of bindings. React's virtual DOM model re-runs a component when its state changes and diffs the output, which is simple to reason about but coarse-grained, so we manage cost with memoization, selectors and virtualization. Proxy-based stores like Vue, MobX and Valtio track reads and writes transparently at the property level, with gotchas such as destructuring losing reactivity. Signals make dependency tracking explicit: reading a signal inside a computed or effect subscribes that computation, so a write marks only dependents stale and they recompute lazily, with batching and topological ordering to avoid glitches in diamond-shaped graphs and equality cutoffs to stop needless propagation. That gives fine-grained updates with predictable cost, at the price of a different mental model, harder debugging of implicit graphs, and bridging work when combined with React. A TC39 Signals proposal exists at an early stage but is not something to depend on in production. In practice I decide based on workload and ecosystem, not slogans: high-frequency data views benefit most from fine-grained updates, and I always keep derived state in computeds, effects for external side effects only, and per-request state containers on the server to avoid cross-request leaks."

**Likely follow-ups**: *How do signals track dependencies and avoid glitches? Signals vs React's re-render model? Why does destructuring break Proxy/Solid reactivity? What is zone.js and what do zoneless Angular and signals change? Why is derived state in `useEffect` an anti-pattern? What does the TC39 Signals proposal add? How do you avoid SSR state leaks?*

### 13. Official Documentation & Further Reading

- TC39 Signals proposal repository (status, API sketch)
- Preact Signals docs; SolidJS docs ("Fine-grained reactivity"); Angular docs ("Signals"); Vue docs ("Reactivity in Depth"); Svelte docs ("Runes")
- React docs: "You Might Not Need an Effect", `useSyncExternalStore`; React Compiler docs
- Ryan Carniato's articles on fine-grained reactivity and signals algorithms; Milo's "Reactively" write-up (coloring algorithm)
- Vue 3 reactivity source (`@vue/reactivity`) for Proxy-based tracking implementation

---

## 3.9 Workers, `SharedArrayBuffer`, `Atomics`, Transferables & WebAssembly Interop

### 1. Detailed Conceptual Explanation

JS ka main thread ek hi hai (2.6). **Workers** wo tareeka hain jisse **CPU-heavy kaam main thread se hata** kar INP/jank bacha sakte hain (2.8). Har Worker ka **apna agent**: apna event loop, apna **Isolate** (alag heap/GC), apna **realm** (1.12, 2.1). Matlab **koi shared JS objects nahi**: sirf messages ya explicit shared memory.

**Worker types**:
- **Dedicated Worker**: ek page ka private worker (`new Worker(url, { type: 'module' })`).
- **SharedWorker**: same-origin multiple tabs/windows share karte hain (cross-tab coordination; browser support differences, verify).
- **Service Worker**: network proxy/offline (2.9). **Compute ke liye nahi**, aur event-driven aur kill ho sakta hai.
- **Worklets** (AudioWorklet, Paint): specialised.
- **Node `worker_threads`**: server-side threads (3.1).

**Workers me kya hai / nahi**: `fetch`, `WebSocket`, IndexedDB, `crypto.subtle`, timers, `OffscreenCanvas`, `navigator.hardwareConcurrency`, `importScripts`/ES modules. **Nahi**: DOM, `window`, `document`, localStorage.

**Communication**:
- **`postMessage(data, transferList?)`**: data **structured clone** hota hai (2.11 ka same algorithm): **copy**, cost O(size). Support: primitives, `Date`, `RegExp`, `Map/Set`, `ArrayBuffer`/TypedArrays, `Blob/File`, `ImageBitmap`, errors (partly). **Nahi**: functions, DOM nodes, class identity/prototypes (1.7), Proxies.
- **Transferables**: `ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas`, streams (ReadableStream etc.), `VideoFrame`... **Ownership move** hota hai: **zero-copy**, source side buffer **detach** ho jata hai (`byteLength === 0`). `ArrayBuffer.prototype.transfer()` (ES2024) bhi hai.
- **`MessageChannel`/`MessagePort`**: direct worker↔worker ya component↔worker private channel.
- **`SharedArrayBuffer` (SAB)**: **actual shared memory** dono agents ke beech (copy/transfer ke bina). Browsers me **cross-origin isolation (COOP+COEP) zaroori** (2.1). Node me COI ki zarurat nahi.
- **`Atomics`**: SAB par race-free operations: `load/store/add/sub/and/or/xor/exchange/compareExchange`, `wait` (blocking, sirf worker me; **main thread par browsers me allowed nahi**), `waitAsync` (non-blocking, support verify), `notify`. Plain (non-atomic) reads/writes par **data races** ho sakte hain aur ordering guarantee nahi.

**WebAssembly (WASM)**:
- Compact binary format, C/C++/Rust/Go/etc. se compile. Browser me sandboxed VM (V8 me **Liftoff** baseline → **TurboFan** optimizing tiers, 1.1 jaisa idea).
- Load: `WebAssembly.instantiateStreaming(fetch(url), imports)` (server ko `Content-Type: application/wasm` dena hota hai).
- **Linear memory**: ek bada resizable byte array (`WebAssembly.Memory`). JS usse `ArrayBuffer` view se padhta/likhta hai. `shared: true` memory = SAB-backed (WASM threads, COI chahiye).
- **JS↔WASM boundary**: natively sirf numbers (i32/i64/f32/f64) cross karte hain. Strings/objects ko memory me copy/encode karna padta hai (glue: wasm-bindgen, Emscripten). **Data copying aksar call overhead se zyada hota hai.**
- **WasmGC** (garbage-collected languages ke liye), SIMD, threads, exception handling: modern engines me available, versions verify karo.
- WASM "hamesha JS se tez" nahi hai: numeric/CPU-bound, predictable performance me jeet-ta hai. DOM access nahi, aur JS-heavy glue overhead.

**Kab kya**:

| Problem | Tool |
|---|---|
| CPU-heavy (parse, sort, aggregate, compress) | Worker |
| Huge binary data hand-off | Transferables |
| Real-time shared state (audio, progress, cancel flags) | SAB + Atomics (COI) |
| Pure numeric/native-library reuse | WASM (aksar Worker ke andar) |
| GPU-parallel compute | WebGL/WebGPU (alag topic) |

### 2. Why the Concept Exists

- Single-threaded UI ke liye safe model: shared mutable DOM state nahi, to threads nahi. Lekin heavy compute UI jam karta tha. **Workers (2009–2010)** message-passing concurrency (actor-style, shared-nothing) laaye: races nahi, lekin copy cost.
- Copy cost ke liye **Transferables**, aur low-latency/shared patterns ke liye **SAB + Atomics (ES2017)**. 2018 ke **Spectre** ne SAB ko disable karwaya (high-res timer attack), aur COI (2.1) ke saath wapas aaya.
- **WASM (2017)**: near-native performance aur existing C/C++/Rust codebases (codecs, SQLite, CAD, games) ko web par laane ke liye.

### 3. Internal Working & Execution Flow

**Worker lifecycle**: `new Worker(url)` → browser naya thread + naya Isolate + realm banata hai → script fetch (same-origin rule) → evaluate → `onmessage` events. Startup **tens of ms + MBs of memory** lagta hai, isliye **pool aur reuse**.

**`postMessage` flow**: sender par **synchronous serialize** (structured clone) → message task receiver ke event loop queue me → receiver par **deserialize**. Bade objects me **sender ka main thread block** hota hai serialize ke dauran (long task ban sakta hai!). Transfer me serialize O(1) hai.

**SAB memory model**:
```
 main thread                         worker
 Int32Array(sab)  ◄── same memory ──► Int32Array(sab)
 Atomics.store(ctl,0,1) ─────────────► Atomics.load(ctl,0) → 1
```
- Atomics operations **sequentially consistent** hote hain aur synchronization points banate hain. Non-atomic accesses par ordering/visibility guaranteed nahi (JS memory model).
- `Atomics.wait` thread ko **block** karta hai (isliye worker me hi, aur main thread par kabhi nahi). `Atomics.notify` waiters ko jagata hai.

**WASM memory growth**: `memory.grow()` par backing `ArrayBuffer` **detach** ho jata hai. Purane typed-array views invalid. Har call ke baad (jo allocate kar sakti ho) views dobara banao.

**Node `worker_threads`**: `new Worker(file, { workerData, resourceLimits })`, `parentPort.postMessage`, `isMainThread`. SAB COI ke bina chalta hai. Pooling ke liye Piscina.

### 4. ASCII Diagrams

```
 Copy vs Transfer vs Share
 structured clone:  main [██████]  ──copy──►  worker [██████]      (O(size), dono ke paas copy)
 transfer:          main [detached] ─move──►  worker [██████]      (O(1), main ka buffer gaya)
 SharedArrayBuffer: main ─┐
                          ├──► [██████ shared memory ] (Atomics se sync, COI chahiye)
                 worker ──┘
```
```
 Offload pattern
 UI thread:   click ─► post(job) ─────────────► (responsive: render/input chalte rehte hain)
 Worker:               ◄─ compute (500 ms) ─►  ─► post(result)
 UI thread:   ◄── result ── setState/render
```
```
 JS ↔ WASM boundary
 JS: string ──encode──► copy into wasm memory ──► wasm fn(ptr,len) ──► result ptr ──decode──► JS string
 (numbers directly cross; strings/objects = copy; memory.grow ⇒ views invalid)
```
```
 Worker pool
 requests ─► [queue] ─► worker1 ─┐
                        worker2 ─┼─► results
                        worker3 ─┘   (N = cores − 1; reuse, no per-task spawn)
```

### 5. Production-Grade Code Examples

**(a) Typed RPC client for a module worker (errors, timeout, abort, transfer)**

```ts
// worker-client.ts (main thread)
interface Req { id: number; method: string; args: unknown[] }
type Res =
  | { id: number; ok: true; value: unknown }
  | { id: number; ok: false; error: { name: string; message: string; stack?: string } };

type AnyFn = (...a: any[]) => any;

export class WorkerClient<Api extends Record<string, AnyFn>> {
  #worker: Worker;
  #seq = 0;
  #pending = new Map<number, { resolve: (v: any) => void; reject: (e: unknown) => void }>();

  constructor(url: URL) {
    this.#worker = new Worker(url, { type: 'module' });
    this.#worker.onmessage = (e: MessageEvent<Res>) => {
      const p = this.#pending.get(e.data.id);
      if (!p) return;                                         // abort/timeout ho chuka: late reply ignore
      this.#pending.delete(e.data.id);
      if (e.data.ok) p.resolve(e.data.value);
      else {
        const err = new Error(e.data.error.message);
        err.name = e.data.error.name; err.stack = e.data.error.stack;
        p.reject(err);
      }
    };
    this.#worker.onerror = (e) => this.#failAll(new Error(e.message || 'worker error'));
    this.#worker.onmessageerror = () => this.#failAll(new Error('worker message deserialization failed'));
  }

  call<K extends keyof Api & string>(
    method: K, args: Parameters<Api[K]>,
    opts: { transfer?: Transferable[]; signal?: AbortSignal; timeoutMs?: number } = {},
  ): Promise<Awaited<ReturnType<Api[K]>>> {
    const signals = [...(opts.signal ? [opts.signal] : []), ...(opts.timeoutMs ? [AbortSignal.timeout(opts.timeoutMs)] : [])];
    const signal = signals.length ? AbortSignal.any(signals) : undefined;
    return new Promise((resolve, reject) => {
      if (signal?.aborted) return reject(signal.reason);
      const id = ++this.#seq;
      this.#pending.set(id, { resolve, reject });
      signal?.addEventListener('abort', () => {
        if (this.#pending.delete(id)) reject(signal.reason);   // local cancel (worker kaam khatam karega, result ignore)
      }, { once: true });
      this.#worker.postMessage({ id, method, args } satisfies Req, opts.transfer ?? []);
    });
  }

  terminate() { this.#worker.terminate(); this.#failAll(new Error('worker terminated')); }   // hard cancel + leak stop
  #failAll(err: Error) { for (const p of this.#pending.values()) p.reject(err); this.#pending.clear(); }
}
```
```ts
// data.worker.ts  (/// <reference lib="webworker" />)
const api = {
  async aggregate(rows: Float64Array): Promise<{ sum: number }> {
    let sum = 0; for (let i = 0; i < rows.length; i++) sum += rows[i];
    return { sum };
  },
};
export type DataApi = typeof api;

self.onmessage = async (e: MessageEvent<{ id: number; method: string; args: unknown[] }>) => {
  const { id, method, args } = e.data;
  try {
    if (!Object.hasOwn(api, method)) throw new Error(`Unknown method: ${method}`);   // allow-list: arbitrary dispatch nahi
    const value = await (api as Record<string, (...a: any[]) => unknown>)[method](...args);
    (self as DedicatedWorkerGlobalScope).postMessage({ id, ok: true, value });
  } catch (err) {
    const e2 = err instanceof Error ? err : new Error(String(err));
    (self as DedicatedWorkerGlobalScope).postMessage({ id, ok: false, error: { name: e2.name, message: e2.message, stack: e2.stack } });
  }
};
```
```tsx
// React: lifecycle ke saath (StrictMode double-mount me terminate zaroori)
const client = useMemo(() => new WorkerClient<DataApi>(new URL('./data.worker.ts', import.meta.url)), []);
useEffect(() => () => client.terminate(), [client]);
```
`new Worker(new URL('./x.ts', import.meta.url), { type: 'module' })` pattern Vite/webpack 5/esbuild me bundle hota hai. String path (`new Worker('./x.js')`) bundler ko dikhta nahi. Comlink ye RPC layer ready-made deta hai.

**(b) Copy vs transfer measurement**

```js
const worker = new Worker(new URL('./sink.worker.js', import.meta.url), { type: 'module' });
const make = () => new ArrayBuffer(64 * 1024 * 1024);          // 64 MB

let buf = make();
let t0 = performance.now();
worker.postMessage({ buf });                                   // structured clone: copy
console.log('clone  post() call:', (performance.now() - t0).toFixed(1), 'ms');

buf = make();
t0 = performance.now();
worker.postMessage({ buf }, [buf]);                            // transfer: ownership move
console.log('transfer post() call:', (performance.now() - t0).toFixed(1), 'ms', '| detached byteLength =', buf.byteLength);  // 0
```
Clone me sender par serialize time main thread block karta hai. Exact numbers device par depend karte hain, direction hi important hai. Transfer ke baad us buffer ko mat chhuo (detached).

**(c) SAB + Atomics: shared cancel flag aur progress (COI required)**

```ts
// main.ts
import { hasSharedMemory } from './isolation';          // 2.1 ka feature-detect: SAB && crossOriginIsolated
const ctl = hasSharedMemory ? new Int32Array(new SharedArrayBuffer(8)) : null;   // [0]=cancel, [1]=progress %

worker.postMessage({ data, ctlBuffer: ctl?.buffer });
cancelBtn.onclick = () => ctl ? Atomics.store(ctl, 0, 1) : worker.postMessage({ type: 'cancel' });   // fallback: message
const timer = setInterval(() => { if (ctl) progress.value = Atomics.load(ctl, 1); }, 100);
```
```ts
// worker.ts
self.onmessage = (e) => {
  const ctl = e.data.ctlBuffer ? new Int32Array(e.data.ctlBuffer) : null;
  const data: Float64Array = e.data.data;
  let sum = 0;
  for (let i = 0; i < data.length; i++) {
    if (ctl && (i & 0xfff) === 0 && Atomics.load(ctl, 0) === 1) { self.postMessage({ cancelled: true }); return; }  // cooperative cancel
    if (ctl && (i & 0x3ff) === 0) Atomics.store(ctl, 1, Math.floor((i / data.length) * 100));
    sum += data[i];
  }
  self.postMessage({ sum });
};
```
Worker single-threaded loop me `onmessage` ka cancel message tab tak process nahi hota jab tak loop chal raha hai: isi liye shared flag pattern useful hai. SAB ke bina fallback: chunked processing + `await` yield, ya `terminate()`.

**(d) `SabMutex` (workers ke beech, `Atomics.wait` sirf worker me)**

```ts
export class SabMutex {
  constructor(private readonly i32: Int32Array, private readonly idx = 0) {}   // 0 = unlocked, 1 = locked
  lock() {
    while (Atomics.compareExchange(this.i32, this.idx, 0, 1) !== 0) {
      Atomics.wait(this.i32, this.idx, 1);                                      // locked hai to so jao (CPU spin nahi)
    }
  }
  unlock() {
    Atomics.store(this.i32, this.idx, 0);
    Atomics.notify(this.i32, this.idx, 1);                                      // ek waiter ko jagao
  }
}
// try { m.lock(); critical(); } finally { m.unlock(); }   // main thread par KABHI nahi: Atomics.wait throw karta hai
```

**(e) Node: Piscina pool (bounded queue = load shedding)**

```ts
// pool.ts
import Piscina from 'piscina';
import os from 'node:os';

export const pool = new Piscina({
  filename: new URL('./hash-worker.js', import.meta.url).href,
  maxThreads: Math.max(1, os.availableParallelism() - 1),      // ek core event loop ke liye
  maxQueue: 200,                                               // queue bounded: overload par reject (3.1 load shedding)
});

// hash-worker.js: export default ({ password }) => derive(password)   (CPU-bound)
export async function hashPassword(password: string, signal?: AbortSignal) {
  try { return await pool.run({ password }, { signal }); }
  catch (e) { if (String((e as Error).message).includes('queue')) throw new ServiceBusy(); throw e; }   // → 503 + Retry-After
}
```
Option/error names apne `piscina` version me verify karo.

**(f) WASM: load, memory views, grow-safety**

```ts
const { instance } = await WebAssembly.instantiateStreaming(fetch('/wasm/imgproc.wasm'), { env: {} });
// server: Content-Type: application/wasm   (warna instantiateStreaming fail; fallback: arrayBuffer() + instantiate)

const { memory, alloc, dealloc, grayscale } = instance.exports as unknown as {
  memory: WebAssembly.Memory;
  alloc(len: number): number; dealloc(ptr: number, len: number): void;
  grayscale(ptr: number, w: number, h: number): void;
};

export function toGrayscale(rgba: Uint8ClampedArray, w: number, h: number): Uint8ClampedArray {
  const ptr = alloc(rgba.length);
  new Uint8ClampedArray(memory.buffer, ptr, rgba.length).set(rgba);      // JS → wasm: copy
  grayscale(ptr, w, h);
  const out = new Uint8ClampedArray(memory.buffer, ptr, rgba.length).slice();   // view FRESH banao: alloc/grow se buffer detach ho sakta tha
  dealloc(ptr, rgba.length);
  return out;                                                            // wasm → JS: copy
}
```
Pehle JS baseline measure karo: boundary copy ke baad WASM ka fayda bacha ya nahi.

### 6. Real Enterprise Production Scenarios

- **Data grids / BI dashboards**: 100k+ rows ka sort/filter/aggregate Worker me, UI sirf result slice dikhaye (virtualization ke saath, → 6.15).
- **Client-side file processing**: CSV/Excel parse (Papa Parse `worker: true`), image resize/compress (`createImageBitmap` + `OffscreenCanvas`), PDF generation, before upload.
- **Search/indexing**: client-side full-text index (MiniSearch/FlexSearch) Worker me.
- **Trading/real-time**: WebSocket ko Worker me rakhkar messages batch karke main thread ko frame-rate par bhejna (3.7 backpressure policy, → Ch 6/8).
- **Offline DB**: SQLite WASM + OPFS (2.11), Worker me sync access handles.
- **Media**: ffmpeg.wasm, audio DSP (AudioWorklet + SAB ring buffer).
- **Third-party script offloading** (Partytown): scripts ko Worker me chalakar main thread free karna, DOM access sync-proxy se (SAB/service worker tricks). Compatibility/security trade-offs hain.
- **Node services**: password hashing, PDF/image/report generation pool me; request path event loop free (3.1).
- **Incident**: worker per request spawn karne se memory blowup; `terminate()` na karne se tab memory growth (har Worker ek Isolate hai).

### 7. Common Implementation Mistakes

- Worker per task (spawn cost) ya bina limit ke bahut saare workers.
- Bade objects clone karna jab transfer/SAB chalta; ya chhote kaam ke liye worker (message overhead compute se zyada).
- Transfer ke baad detached buffer use karna.
- Worker me DOM/`window` ki ummeed.
- `terminate()` na karna (React unmount, route change).
- `onerror`/`onmessageerror` wire na karna (silent hang: promise kabhi settle nahi).
- Cancellation sochna bina design ke: busy loop me message nahi sunega (cooperative flag ya chunking).
- SAB bina COI (`SharedArrayBuffer` undefined), `Atomics.wait` main thread par, non-atomic shared reads/writes.
- WASM `memory.buffer` views ko `grow` ke baad use karna; JS↔WASM boundary par chhote calls ki bauchhar (batch karo).
- Bundler-unfriendly worker URL, `application/wasm` MIME galat, CSP `worker-src`/`wasm-unsafe-eval` miss.
- Message protocol ka version/contract na hona (worker aur app alag cache versions: 2.9 skew).

### 8. Performance Implications

- **Offload rule of thumb**: task long-task range (>~50 ms, 2.8) ho aur data transfer cost compute se bahut chhota ho. Chhote tasks me messaging overhead hawa kar deta hai.
- **Structured clone** O(size) aur serialize main thread block karta hai. Large payload: transfer, SAB, ya streams (transferable). Flat typed arrays objects-graph se bahut sasti clone hoti hain.
- **Latency**: message round trip chhota hota hai (sub-ms se ms), lekin queueing aur worker busy hone par badhta hai.
- **Memory**: har Worker = alag heap (MBs). `hardwareConcurrency − 1` se zyada workers CPU-bound kaam ko fayda nahi dete.
- **Parallel speedup** Amdahl ke law se limited: serial parts aur merge cost.
- **WASM**: compile/instantiate cost (streaming compile + HTTP/code cache, 2.9), baseline tier se start aur optimized tier baad me. Memory kabhi shrink nahi hoti.
- Worker ke andar bhi long task other messages ko block karta hai (queue/pool + chunking).

### 9. Security Implications

- **SAB aur Spectre**: high-res timers (SAB-backed counter thread) side-channel attacks ka tool the, isiliye **COI gate** (2.1). Naya kaam ho to COI ke saath hi SAB.
- **Worker script origin**: same-origin (ya `blob:`/`data:` workarounds jo CSP me control hone chahiye). CSP `worker-src`/`script-src`. User-controlled worker URL = code injection.
- **WASM + CSP**: strict CSP me WASM compile ke liye `'wasm-unsafe-eval'` chahiye. Untrusted WASM modules ko run karna third-party code trust hai (memory sandboxed, par side channels aur CPU abuse).
- **`postMessage` input untrusted**: worker ko data milne par validate karo (type/size). RPC layer me **method allow-list** (upar code me `Object.hasOwn`), arbitrary dispatch/prototype methods nahi.
- **Resource exhaustion**: user-triggered worker spawning, SAB/WASM memory growth. Pool limits, queue bounds, `resourceLimits` (Node), timeouts + `terminate()`.
- **Secrets in workers**: `workerData`/messages heap snapshots me (1.9). Worker ko tokens do to scope minimal.
- **Supply chain**: worker/WASM bundles bhi third-party code hain (SRI, provenance, → 11.5).
- Workers same-origin attacker ke liye isolation nahi dete: XSS same origin me worker bhi spawn kar sakta hai.

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Responsive UI, light work | Chunking + `scheduler.yield` (2.8) | No parallelism, simple |
| CPU-heavy, isolated | Worker (+ Comlink/pool) | Clone/transfer cost, no DOM, lifecycle mgmt |
| Zero-copy shared state | SAB + Atomics | COI requirement, race-bug risk, complexity |
| Native-speed numeric/libs | WASM (in Worker) | Boundary copies, toolchain, debugging |
| Massive parallel numeric | WebGL/WebGPU compute | GPU-specific APIs, support/perf variance |
| Heavy server-side | Offload to service/queue | Latency, infra, privacy (data leaves device) |
| Cross-tab shared logic | SharedWorker / Web Locks + BroadcastChannel | Support differences, lifecycle |
| Server (Node) CPU work | `worker_threads` pool / child processes / separate service | Memory per thread vs isolation vs ops |

### 11. Best Practices & When NOT to Use Them

- **Measure first**: trace me long task dikhe aur wo pure compute ho, tab hi offload (2.12).
- Pool + reuse, bounded queue, `terminate()` on lifecycle end. Typed message protocol (versioned), method allow-list, error/timeout/abort wired.
- Transfer typed arrays, flat data; SAB sirf jahan zarurat ho, hamesha feature-detect + fallback.
- WASM tab jab profile bataye ki compute-bound hai aur boundary copies kam hon.
- **Kab NOT**: chhote/DOM-bound kaam; shared mutable state design jahan message passing simple tha; WASM "speed ke naam par" bina benchmark; Worker per request/per item; SAB jahan COI/embed constraints (3rd-party widgets) rule out karte hon.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "Workers give JavaScript real parallelism with a shared-nothing model: each worker has its own thread, event loop and isolate, so there are no data races on JS objects, but communication goes through postMessage, which uses structured clone and therefore copies data and blocks the sender while serializing. To avoid copies I transfer ownership of ArrayBuffers and other transferables, which is O(1) but detaches the source, and when I need true shared state, such as a cancellation flag, a progress counter or a ring buffer, I use SharedArrayBuffer with Atomics, which in browsers requires cross-origin isolation because of Spectre, and I always feature-detect and provide a message-based fallback. In practice I offload only work that a trace shows as a long task and where transfer cost is small relative to compute; I use a bounded pool sized to hardware concurrency rather than a worker per task, wire error, timeout and abort handling so promises can't hang, remember that cancellation in a busy worker needs either a shared flag or terminate, and always terminate workers on unmount. WebAssembly complements this for CPU-bound numeric work or reusing native libraries, but JS-to-WASM calls pass only numbers natively, so strings and objects are copied through linear memory, and memory growth detaches views; I benchmark against a plain JS baseline first. On the security side I allow-list worker RPC methods, validate messages, mind CSP for workers and WASM, and cap resources."

**Likely follow-ups**: *Structured clone vs transfer vs SharedArrayBuffer? Why does SAB need cross-origin isolation? How do you cancel work inside a busy worker? When is a Worker not worth it? What does `Atomics.wait` do and where can it run? How does JS talk to WASM and what's the cost? How would you size a Node worker pool?*

### 13. Official Documentation & Further Reading

- HTML Standard: Web workers, structured clone, transferable objects; MDN: Web Workers API, `SharedArrayBuffer`, `Atomics`, `ArrayBuffer.prototype.transfer`, `OffscreenCanvas`
- ECMA-262: "Memory Model", `Atomics`; web.dev: "Using WebAssembly threads from C, C++ and Rust", cross-origin isolation guides
- MDN/WebAssembly.org: JavaScript API, `instantiateStreaming`, WasmGC/SIMD feature status; V8 blog posts on Liftoff and WasmGC
- Node.js docs: `worker_threads`; Piscina docs; Comlink repository README
- Chrome Developers: Partytown/off-main-thread architecture articles (verify current)

---

## 3.10 Dates & Time Correctness: `Date` Pitfalls, `Temporal`, `Intl`, Time Zones

### 1. Detailed Conceptual Explanation

Time bugs sabse expensive "chhoti" bugs hain (billing, scheduling, reports). Pehle **concepts**, phir API.

**Time ke 5 alag concepts** (`Date` inhe ek hi type me mix kar deta hai):
- **Instant**: global timeline ka exact point (UTC se epoch). "Server ne ye log kab likha?"
- **Wall-clock / civil time**: calendar date + clock time bina zone ke (`2026-12-11T09:00`). "Meeting subah 9 baje."
- **Time zone**: **IANA zone ID** (`Asia/Kolkata`, `Europe/Berlin`) jo **rules ka set** hai: offsets, DST transitions, aur ye rules **politically badalte rehte hain** (tzdata updates).
- **Offset**: `+05:30`, `+01:00`. Ye ek **snapshot** hai, zone nahi. Sirf offset se "kal ka same time" nikaal nahi sakte (DST).
- **Duration**: do cheezon ke beech ka gap. **Calendar duration** ("1 month") aur **exact duration** ("30 days = 720 hours") alag cheezein hain.

**Legacy `Date` ki problems**:
- Ek type: instant hai, lekin local/UTC getters se wall-clock jaisa behave karta hai. **Sirf system zone aur UTC**, arbitrary zone nahi.
- **Mutable** (`setMonth` in-place). **Months 0-based** (`getMonth()` 0–11).
- **Parsing inconsistent**: `new Date('2026-12-11')` (date-only ISO) **UTC midnight** manta hai, jabki `new Date('2026-12-11T00:00:00')` **local** manta hai. Non-ISO formats implementation-defined.
- Overflow silently: `Jan 31 + setMonth(+1)` → **Mar 3** (Feb 31 nahi hota).
- DST gaps/overlaps ko control nahi kar sakte.
- Invalid date `NaN` ke roop me silently failta hai. Millisecond precision.

**`Temporal`** (naya API, distinct types for distinct jobs):

| Type | Matlab | Example |
|---|---|---|
| `Instant` | exact moment | `2026-12-11T08:00:00Z` |
| `ZonedDateTime` | instant + zone + calendar | `2026-12-11T09:00:00+01:00[Europe/Berlin]` |
| `PlainDateTime` | date+time, zone nahi | `2026-12-11T09:00` |
| `PlainDate` | sirf date | `2026-12-11` (birthdays, due dates) |
| `PlainTime` | sirf time | `09:00` (shop opens) |
| `PlainYearMonth`, `PlainMonthDay` | partial dates | `2026-12`, `12-25` |
| `Duration` | ISO 8601 duration | `P2M18D`, `PT90M` |
| `Temporal.Now` | current instant/zone/plain values | |

Key properties:
- **Immutable**: har operation naya object return karta hai.
- **1-based months**.
- **Strict parsing**: sirf ISO 8601 / **RFC 9557** (zone annotation `[Europe/Berlin]`). Non-compliant string par `RangeError`.
- **Nanosecond precision** (`epochNanoseconds` BigInt).
- **`valueOf()` throw karta hai**, isliye `a < b` jaise accidental comparisons nahi chalte. `Temporal.X.compare(a, b)` / `a.equals(b)` use karo.
- **DST-aware arithmetic**: `zdt.add({ days: 1 })` calendar day add karta hai (same wall time), `zdt.add({ hours: 24 })` exact 24 hours.
- **Disambiguation** (`compatible | earlier | later | reject`) jab local time DST gap me ho (exist nahi karta) ya overlap me ho (do baar aata hai). **Overflow** (`constrain | reject`): `Jan 31 + 1 month` → `Feb 28` (constrain) ya `RangeError`.

**Status (verified, December 2026)**:
- Firefox 139 (May 2025), Chrome/Edge 144 (Jan 2026), Opera 128 me native hai. **Safari ne abhi ship nahi kiya** (Technology Preview me flag ke peeche). Polyfill: `@js-temporal/polyfill`.
- TC39 **Stage 4** (March 2026 meeting). **Edition ka sawaal conflict me hai**: ek source "ES2026" kehta hai, doosre sources kehte hain ki ES2026 pehle hi cut ho chuka tha aur Temporal **ES2027** ke liye planned hai. Interview me "Stage 4, shipped in Chromium and Firefox" bolna safe hai, edition number tabhi bolo jab tc39.es se confirm kiya ho.
- TypeScript 6.0 me Temporal types hain (ek source ke mutabiq). Node support: apne Node version ke release notes check karo, warna polyfill.

**`Intl`** (formatting, locale-aware): `Intl.DateTimeFormat` (`timeZone`, `dateStyle/timeStyle`, `hourCycle`, `calendar`), `Intl.RelativeTimeFormat`, `Intl.ListFormat`, `Intl.PluralRules`, `Intl.Locale` (week info). `Intl.DurationFormat` newer hai (support verify).

**Storage ka golden rule**:
- **Past events / logs / audit** → **instant** (UTC).
- **Future events jo "local time" ke intent se bane hain** (meeting 09:00 Berlin) → **wall-clock + IANA zone ID** store karo, UTC nahi. Kyunki tzdata/DST rules badal sakte hain aur "09:00 Berlin" ka instant badal jayega.
- **Date-only** cheezein (birthday, invoice due) → `PlainDate` (`YYYY-MM-DD` string), `Date` nahi.
- **Durations measure karne ke liye** `performance.now()` (monotonic). `Date.now()` clock adjust hone par peeche/aage kood sakta hai.

### 2. Why the Concept Exists

- `Date` 1995 me Java ke `java.util.Date` se copy hua (Y2K-era quirks samet, jaise 0-based months). Tab web scripting simple thi, global scheduling nahi.
- **Moment.js** jaisi libraries ne gap bharaa, lekin ab maintenance-mode hai, aur bundle size bhi bada tha.
- **Temporal** ek dashak se zyada ke design ke baad aaya: `Date` ko patch karna backward compatibility ki wajah se possible nahi tha, isliye naya API.
- Time zones ki rules **politically badalti hain** (countries DST chhod dete hain/badalte hain). Isliye offset ke bajaye zone ID store karne ka concept zaroori hai.

### 3. Internal Working & Execution Flow

- `Date` internally ek **epoch milliseconds number** hai. Local getters har baar system zone rules (ICU/OS tzdata) se offset nikalte hain.
- **Temporal** engines me nanosecond integer + calendar + zone rules ke saath implement hota hai. V8 me Rust library **`temporal_rs`** use hoti hai (jo Boa aur Kiesel engines me bhi shared hai). Is wajah se behaviour engines ke beech zyada consistent hone ki ummeed hai.
- **DST arithmetic**: `ZonedDateTime.add({days})` pehle **local wall-clock** par add karta hai, phir zone rules se instant resolve karta hai (gap/overlap par disambiguation lagta hai). `add({hours})` seedha **instant** par exact hours add karta hai.
- **tzdata source**: browser/engine ka bundled ICU data (ya OS). Client aur server alag tzdata versions par ho sakte hain, to ek hi zone ke liye alag results aa sakte hain (rare, lekin real).
- `Intl.DateTimeFormat` objects banana **mehenga** hai (locale data load hota hai, 1.8), isliye cache karo.

### 4. ASCII Diagrams

```
 Instant vs Wall-clock vs Zone
   Instant (UTC) 2026-12-11T08:00:00Z
        │  + zone rules (Europe/Berlin: CET +01:00 in Dec)
        ▼
   ZonedDateTime  2026-12-11T09:00:00+01:00[Europe/Berlin]
        │  zone strip karo
        ▼
   PlainDateTime  2026-12-11T09:00      (ab ye kisi bhi zone me ho sakta hai: ambiguity!)
```
```
 Berlin, 2026: DST boundaries
 Mar 29 (spring forward):  01:59 ──► 03:00      02:xx EXIST NAHI KARTA (gap)
 Oct 25 (fall back)     :  02:59 CEST ──► 02:00 CET    02:xx DO BAAR aata hai (overlap)
 Oct 25 ka din = 25 ghante ka
```
```
 Meeting: "Oct 24 09:00 Berlin" + 1 din
   add({ days: 1 })   → Oct 25 09:00 CET  (same wall time, 25 ghante baad)
   add({ hours: 24 }) → Oct 25 08:00 CET  (exact 24 ghante, wall time khisak gaya)
```
```
 Kya store karein?
  log/audit/event time ─────────────► Instant (UTC, ISO 'Z' ya epoch)
  future local appointment ─────────► PlainDateTime + IANA zone ID (+ derive instant on read)
  birthday / due date ──────────────► PlainDate ('YYYY-MM-DD')
  elapsed time measure ─────────────► performance.now() (monotonic)
```

### 5. Production-Grade Code Examples

**(a) `Date` pitfalls (khud chalao)**

```js
// 1) date-only ISO = UTC midnight
const d1 = new Date('2026-12-11');           // 2026-12-11T00:00:00Z
// negative-offset zone (jaise America/New_York) me local date = Dec 10 ban jati hai
const d2 = new Date('2026-12-11T00:00:00');  // LOCAL midnight (alag instant!)

// 2) month overflow
const d = new Date(2026, 0, 31);             // Jan 31
d.setMonth(d.getMonth() + 1);                // Feb 31 → Mar 3 2026 (silently)

// 3) "ek din" = 24h ❌ (DST wale din galat)
const next = new Date(+new Date(2026, 9, 24, 9) + 24 * 3600 * 1000);   // Europe/Berlin me 09:00 nahi, 08:00 aayega

// 4) UTC date ko local date samajhna
new Date().toISOString().slice(0, 10);       // "aaj ki date"? UTC ki date hai, local nahi
```

**(b) Temporal: DST, overflow, disambiguation, comparison (assertions ke saath)**

```ts
const meeting = Temporal.ZonedDateTime.from('2026-10-24T09:00[Europe/Berlin]');

meeting.add({ days: 1 }).toString();      // '2026-10-25T09:00:00+01:00[Europe/Berlin]'
meeting.add({ hours: 24 }).toString();    // '2026-10-25T08:00:00+01:00[Europe/Berlin]'  (25-ghante ka din)

// Gap (spring forward): 02:30 exist nahi karta
Temporal.ZonedDateTime.from('2026-03-29T02:30[Europe/Berlin]').toString();
// default 'compatible' → '2026-03-29T03:30:00+02:00[Europe/Berlin]'
Temporal.ZonedDateTime.from('2026-03-29T02:30[Europe/Berlin]', { disambiguation: 'reject' });   // RangeError

// Overlap (fall back): 02:30 do baar
Temporal.ZonedDateTime.from('2026-10-25T02:30[Europe/Berlin]', { disambiguation: 'earlier' }).offset;  // '+02:00'
Temporal.ZonedDateTime.from('2026-10-25T02:30[Europe/Berlin]', { disambiguation: 'later' }).offset;    // '+01:00'

// Month-end overflow
const due = Temporal.PlainDate.from('2026-01-31');
due.add({ months: 1 }).toString();                              // '2026-02-28' (constrain)
due.add({ months: 1 }, { overflow: 'reject' });                 // RangeError

// Duration (calendar-aware)
Temporal.PlainDate.from('2026-12-11').until('2027-03-01', { largestUnit: 'months' }).toString();  // 'P2M18D'

// Comparison: operators nahi, compare()/equals()
Temporal.Instant.compare(a, b);                                 // -1 | 0 | 1
// a < b   → TypeError (valueOf throw): accidental bug band
```

**(c) Interop: `Date` ↔ Temporal, aur polyfill loading**

```ts
// time.ts: ek hi jagah se Temporal export karo (native ho to wahi, warna polyfill)
import { Temporal as PolyTemporal } from '@js-temporal/polyfill';
export const Temporal: typeof PolyTemporal =
  (globalThis as any).Temporal ?? PolyTemporal;               // native pehle: polyfill sirf fallback

// Date -> Temporal
export const fromDate = (d: Date) => Temporal.Instant.fromEpochMilliseconds(d.getTime());
// Temporal -> Date (legacy APIs ke liye, boundary par)
export const toDate = (i: Temporal.Instant) => new Date(i.epochMilliseconds);

const zdt = fromDate(new Date()).toZonedDateTimeISO('Asia/Kolkata');
console.log(zdt.toLocaleString('de-DE', { dateStyle: 'full', timeStyle: 'short' }));
```
Dhyan: polyfill bundle size kaafi bada hai. Modern browsers ke liye native path ko alag chunk/dynamic import me rakho (1.11), aur polyfill ko third-party CDN se mat load karo (3.11 ka supply-chain note).

**(d) API contract: instant vs local-intent**

```ts
// Event ko do tarah se store karna
type EventDTO =
  | { kind: 'instant'; at: string }                                       // '2026-12-11T08:00:00Z' (logs, receipts)
  | { kind: 'local'; localStart: string; timeZone: string };              // '2026-12-11T09:00', 'Europe/Berlin'

export function toInstant(e: EventDTO): Temporal.Instant {
  return e.kind === 'instant'
    ? Temporal.Instant.from(e.at)
    : Temporal.PlainDateTime.from(e.localStart)
        .toZonedDateTime(e.timeZone, { disambiguation: 'reject' })        // ambiguous input ko silently accept nahi
        .toInstant();
}
// DB: Postgres timestamptz instants ke liye; local-intent ke liye (timestamp without tz + zone text) alag columns
```

**(e) Intl: cached formatters aur relative time**

```ts
const cache = new Map<string, Intl.DateTimeFormat>();
export function dtf(locale: string, opts: Intl.DateTimeFormatOptions): Intl.DateTimeFormat {
  const key = `${locale}|${JSON.stringify(opts)}`;
  let f = cache.get(key);
  if (!f) cache.set(key, (f = new Intl.DateTimeFormat(locale, opts)));    // construction mehenga: reuse
  return f;
}
// Data grid me har row par naya DateTimeFormat banana ❌; epoch ms store karo, render par cached formatter

new Intl.RelativeTimeFormat('de', { numeric: 'auto' }).format(-1, 'day');   // 'gestern'
dtf('de-DE', { dateStyle: 'medium', timeStyle: 'short', timeZone: 'Europe/Berlin' }).format(Date.now());
```

**(f) Tests: DST boundaries explicit zone ke saath (Vitest)**

```ts
import { describe, it, expect } from 'vitest';
import { Temporal } from './time';

describe('scheduling across DST', () => {
  it('"+1 day" keeps wall time, "+24h" does not', () => {
    const z = Temporal.ZonedDateTime.from('2026-10-24T09:00[Europe/Berlin]');
    expect(z.add({ days: 1 }).hour).toBe(9);
    expect(z.add({ hours: 24 }).hour).toBe(8);
  });
  it('rejects nonexistent local times when asked', () => {
    expect(() =>
      Temporal.ZonedDateTime.from('2026-03-29T02:30[Europe/Berlin]', { disambiguation: 'reject' }),
    ).toThrow(RangeError);
  });
  it('month-end clamps', () => {
    expect(Temporal.PlainDate.from('2026-01-31').add({ months: 1 }).toString()).toBe('2026-02-28');
  });
});
// Zone hamesha explicit pass karo: process TZ env par depend mat karo
// (Windows par TZ env ka behaviour Node version par depend karta hai: test karke dekho)
```

**(g) Elapsed time aur countdown**

```ts
const t0 = performance.now();                         // monotonic: system clock change se unaffected
await work();
const elapsedMs = performance.now() - t0;

// Countdown: setInterval drift ka bharosa mat karo, har tick par target se compute karo
function countdown(target: Temporal.Instant, onTick: (ms: number) => void) {
  const id = setInterval(() => {
    const ms = target.epochMilliseconds - Date.now();
    onTick(Math.max(0, ms));
    if (ms <= 0) clearInterval(id);
  }, 250);
  return () => clearInterval(id);
}
```

### 6. Real Enterprise Production Scenarios

- **Global scheduling (meetings, shifts)**: recurring "har Monday 09:00 Berlin" ko wall-clock + zone ke roop me store karna padta hai. UTC me store karoge to DST ke baad ek ghanta khisak jayega.
- **Reports/dashboards "aaj"**: server UTC day boundary vs user ka local day = off-by-one-day bugs ("kal ke orders me aaj ke orders aa gaye"). Range queries user zone me compute karo, DB me UTC instants se filter karo.
- **Billing cycles / invoices**: month-end (`Jan 31 + 1 month`), leap years, "net 30" (exact days). Policy explicit likho (constrain vs end-of-month), Temporal `PlainDate` use karo.
- **Cron/scheduled jobs**: spring-forward par 02:30 ka job **chalega hi nahi**, fall-back par **do baar** chal sakta hai. Jobs ko UTC me schedule karo ya idempotent banao (3.3).
- **Date pickers/forms**: `<input type="date">` sirf `'YYYY-MM-DD'` string deta hai. Ise `new Date(str)` me daalna UTC shift ka classic bug hai. `PlainDate.from(str)` sahi hai.
- **Token expiry / clock skew**: JWT `exp` seconds me hota hai, client clock galat ho sakti hai. Server time ko authoritative maano, leeway rakho.
- **Legacy migration**: Moment.js / moment-timezone ko Temporal ya date-fns/Luxon se replace karna. Pehle boundaries (API/DB) fix karo, phir UI.
- **tzdata updates**: kisi country ne DST rules badle to browsers/Node/OS/ICU ke update lag alag hote hain. Critical systems me IANA zone ID store karna aur tzdata ko patch rakhna zaroori hai.
- **Logs correlation**: sab services UTC me log karein, display layer zone convert kare.

### 7. Common Implementation Mistakes

- `new Date('YYYY-MM-DD')` ko local date samajhna. `toISOString().slice(0,10)` ko local date maanna.
- "Ek din = 24×3600×1000 ms" jodna. "Ek month = 30 days".
- Offset ko zone samajhna (`+05:30` store karke future me sahi time nikaalna).
- Local time strings bina zone/offset ke DB me store karna.
- Future local-intent events ko UTC me convert karke store karna (rules badle to galat).
- `Date` objects ko `==`/`===` se compare karna (reference compare). `a - b` se kaam chalta hai par intent saaf nahi.
- Server (UTC) aur client (local) ke beech implicit conversion. Formatting ko hand-rolled string concat se karna (`MM/DD/YYYY` hardcode), locale ignore.
- `getMonth()` me +1 bhoolna. Invalid Date (`NaN`) check na karna.
- Client clock ko truth maanna. `setInterval` drift se countdown.
- Temporal ko Safari/older browsers par bina fallback ke ship karna.
- Tests me system TZ par depend karna (CI aur laptop alag zone me hote hain).

### 8. Performance Implications

- `Date` simple ms math ke liye sabse sasta hai. **Hot loops/data grids me epoch ms numbers store karo** aur sirf render par format karo.
- **`Intl.*` constructors mehenge** hain: formatter/collator cache karo (1.8). Har cell par naya `DateTimeFormat` = visible jank (2.8).
- Temporal objects allocation karte hain (immutability). Bahut bade batches me intermediate objects dhyan rakho, lekin correctness pehle.
- **Polyfill**: bundle size aur parse/compile cost (1.1). Native ho to load mat karo (feature-detect + dynamic import).
- Parsing: Temporal strict hone ki wajah se fast-fail karta hai, lekin ambiguous formats ko pehle normalize karna padta hai.
- Date libraries ka bundle size alag hota hai: date-fns tree-shakeable (native `Date` par kaam karta hai), Luxon Intl par based, Moment bada.

### 9. Security Implications

- **Clock trust**: authorization/expiry logic client clock par nahi. JWT `exp/nbf/iat` me **clock skew leeway** chhota rakho aur server time use karo. Replay windows (signed requests) me timestamp tolerance bounded rakho.
- **Time-of-check/time-of-use** (2.6, 3.2): expiry check aur use ke beech await ho to state badal sakti hai.
- **Fingerprinting**: `Intl.DateTimeFormat().resolvedOptions().timeZone` aur locale user ko identify karne me madad karte hain. Privacy-focused browsers (resist fingerprinting modes) zone ko UTC dikhate hain, to aise users ke liye zone ko server-side user setting se lo (auto-detect par fully rely mat karo).
- **Strict parsing = fewer parser differentials**: Temporal ki strict ISO parsing se "alag components alag interpretation" jaise attacks kam hote hain. `Date.parse` ke lenient/engine-specific formats risky hain.
- **Year 2038 / 32-bit time**: backend/DB me 32-bit epoch seconds use karne wale systems (`int` columns) 2038 par overflow karenge. JS numbers/Temporal safe hain, boundary schema check karo.
- **Certificate/HSTS/cookie expiry** time-based hain: sahi time source (NTP-synced servers) infra ka hissa hai.
- User-supplied date strings par regex-based parsing ReDoS ka surface ho sakta hai (3.1). Validated parser use karo.

### 10. Alternatives & Architectural Trade-Offs

| Option | Plus | Minus |
|---|---|---|
| `Date` + `Intl` | Zero deps, universal | Wall-clock/zone logic manual, bug-prone |
| **Temporal** (native/polyfill) | Correct types, zones, DST, immutable | Safari abhi nahi, polyfill size, library ecosystem catch-up |
| date-fns | Tree-shakeable, simple API on `Date` | Zone support alag package (`date-fns-tz`), `Date` ki limits |
| Luxon | Immutable, Intl-based zones | Bundle size, `Date`-style semantics ka kuch hissa |
| Day.js | Chhota, Moment-like API | Plugin-based zones, mutable-ish history |
| Moment.js | Familiar | Maintenance mode, bada, mutable |
| js-joda | Java-time port, mature | Alag API, size |
| Server-computed times | Single source of truth | Latency, offline issues |

Core trade-off: **correctness vs support/bundle**. Naye projects me Temporal (feature-detect + polyfill fallback) sahi direction hai. Safari audience ho to polyfill ya Luxon/date-fns plan rakho.

### 11. Best Practices & When NOT to Use Them

- **Instants UTC me, local-intent (wall-clock + IANA zone) alag**, date-only `PlainDate`. API contract me explicit types.
- Arithmetic ke liye calendar units vs exact units clear rakho. DST gap/overlap par `disambiguation` explicitly choose karo.
- Tests me explicit zones aur DST/month-end/leap-year cases. Time ko inject karo (clock abstraction / fake timers).
- Formatting sirf `Intl` se, formatter cache ke saath. Server time ko authoritative maano.
- **Kab NOT**: har chhote `Date.now()` ko Temporal me badalna (hot paths me ms numbers theek); polyfill ko modern browsers par ship karna; zone ID ki jagah offset store karna "simple" ke naam par.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I model time with distinct concepts rather than one type: an instant on the global timeline, wall-clock civil time, an IANA time zone that carries the rules, a UTC offset that is only a snapshot, and durations that can be calendar-based or exact. The legacy Date object conflates these: it's mutable, months are zero-based, date-only ISO strings parse as UTC while date-time strings parse as local, and it only knows the system zone and UTC. Temporal fixes this with separate immutable types such as Instant, ZonedDateTime, PlainDate and Duration, strict ISO and RFC 9557 parsing, and explicit control over daylight-saving edge cases, so adding one day keeps the wall-clock time while adding 24 hours doesn't, and a nonexistent local time can be rejected or resolved on purpose. It's in Chromium and Firefox and reached Stage 4 in 2026, but Safari hasn't shipped it, so I feature-detect and fall back to the polyfill or to a library. For storage I keep past events as UTC instants, store future local appointments as wall-clock time plus zone ID because zone rules change, and use plain dates for things like due dates. I format with cached Intl formatters, test DST boundaries and month-ends with explicit zones, measure durations with a monotonic clock, and treat the client clock as untrusted."

**Likely follow-ups**: *Why does `new Date('2026-12-11')` shift the day? Offset vs time zone? How would you store a recurring meeting? What happens at DST gaps/overlaps? `add({days:1})` vs `add({hours:24})`? How do you handle Temporal in Safari? How do you test time-dependent code?*

### 13. Official Documentation & Further Reading

- TC39 Temporal proposal docs (docs.tc39.es/proposal-temporal) and cookbook; MDN: `Temporal`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`
- RFC 9557 (zone annotations in date-time strings), ISO 8601; IANA Time Zone Database
- Chrome Developers / Mozilla release notes for Temporal shipping (Chrome 144, Firefox 139)
- `@js-temporal/polyfill` repository; Smashing Magazine: "Moving From Moment.js To The JS Temporal API"
- "Falsehoods programmers believe about time" (background)

---

## 3.11 Modern ECMAScript Tour: Iterator Helpers, Set Methods, `groupBy`, Explicit Resource Management & How to Adopt New Features Safely

### 1. Detailed Conceptual Explanation

Ye topic ek *feature atlas* hai, lekin interview-grade angle ke saath: **kaunsa feature kis problem ko solve karta hai, kitna safe hai use karna, aur adopt kaise karein.**

**TC39 process** (feature kitna "pakka" hai): Stage 0 (idea) → 1 (explored) → 2 (draft syntax) → 2.7 (final-ish, validation) → **3** (spec complete, implementations feedback) → **4** (finished, next edition me). **Stage 4 ≠ har browser me available.** Availability alag check karni hoti hai (caniuse / MDN / web-platform-dx "Baseline").

**Feature groups (problem-wise)**:

**A. Collections & data**
- **Set methods**: `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf`, `isDisjointFrom`. Chrome 122, Firefox 127, Safari 17 (sources ke mutabiq).
- **`Object.groupBy` / `Map.groupBy`** (ES2024). `Object.groupBy` **null-prototype object** return karta hai (prototype pollution se safer, 1.6).
- **Non-mutating arrays**: `toSorted/toReversed/toSpliced/with` (3.6), `findLast`, `at`. **`Object.hasOwn`**, **`Array.fromAsync`** (async iterable → array, 3.4).
- Recent/upsert-style `Map.prototype.getOrInsert*` ka status sources me conflict karta hai: use karne se pehle verify karo.

**B. Iterators**
- **Iterator helpers** (ES2025): `Iterator.from`, aur iterators par `map`, `filter`, `take`, `drop`, `flatMap`, `reduce`, `toArray`, `forEach`, `some`, `every`, `find`. **Lazy** hain: intermediate arrays nahi bante (3.6 ka chaining cost). `take(n)` upstream iterator ko `return()` karta hai (cleanup, 3.4). Async iterator helpers abhi standard nahi hain.

**C. Async**
- `Promise.withResolvers` (ES2024), **`Promise.try`** (ES2025: sync throw aur async rejection dono ek promise me), `Array.fromAsync`, `Atomics.waitAsync` (3.9), top-level await (ES2022).

**D. Resource management**
- **`using` / `await using`** + `Symbol.dispose` / `Symbol.asyncDispose` + `DisposableStack` / `AsyncDisposableStack`: scope exit par **deterministic cleanup** (LIFO order). Dispose me error ho to original error ke saath **`SuppressedError`**. **Status (verified)**: Chrome/Edge 134, Firefox 141, **Safari abhi supported nahi**. TypeScript 5.2+ downlevel kar sakta hai (transpile + helper), isliye **server-side (Node) me pehle adopt karna easy hai, browser code me transpile ya wait**.

**E. Strings, RegExp, binary**
- **`RegExp.escape`** (ES2025), **`v` flag** (set notation: `[\p{L}--[a-z]]`), regexp modifiers, duplicate named groups, `isWellFormed/toWellFormed`.
- **`Uint8Array.fromBase64/toBase64/fromHex/toHex`** (Chrome 140, Firefox 133, Safari 18.2 per sources), resizable `ArrayBuffer` + `transfer()`, **`Float16Array`** (3.12).

**F. Language/module**
- Import attributes (`import data from './x.json' with { type: 'json' }`), class static blocks, `#x in obj` (1.7), `Error.cause` (3.5), logical assignment (`??=`), `structuredClone` (web API).
- **Temporal** (3.10).

**G. Abhi in-progress (production dependency mat banao)**: Signals (3.8), Pipeline operator (Stage 2), **Records & Tuples (withdrawn, April 2025; ek continuation "Composites" naam se explore ho raha hai)**, Enums (Stage 1), Thenable curtailment (Stage 2, 3.2 ke thenable hijack se related), Decorators (TC39 par status sources me conflict karta hai; TypeScript 5+ apna implementation deta hai, native availability verify karo).

**Edition mapping ka note**: kaunsa feature ES2025 vs ES2026 vs ES2027 me hai, ye sources me conflict karta hai (ES2026 June 2026 me approve hua). Interview me feature names + status ("Stage 4, shipped in X") bolo, aur edition number tabhi jab `tc39/proposals` ka finished-proposals list dekha ho.

### 2. Why the Concept Exists

- Har feature ek **recurring workaround** hata raha hai: `Set` ops ke liye lodash/loops, `groupBy` ke liye `reduce`, `escapeRegExp` helpers, `try/finally` boilerplate, hand-rolled base64 helpers, `core-js` imports.
- Language ko **backward compatible** rehna hai ("don't break the web"), isliye naye features additive hote hain, aur syntax features ko transpile karna padta hai jab tak engines catch-up na karein.
- Stage process isliye hai ki implementors aur developers real-world feedback de sakein pehle ki cheez freeze ho.

### 3. Internal Working & Execution Flow

**Iterator helpers ka laziness**:
```
 gen() ──filter──► ──map──► ──take(5)──► toArray()
   pull-based: toArray next() maangta hai → take → map → filter → gen
   take(5) pura hote hi upstream.return() call → generator ka finally chalta hai
```
Array chain (`arr.filter().map()`): har step poora intermediate array banata hai. Iterator chain: ek-ek element pipeline se guzarta hai.

**`using` desugaring (concept)**:
```
 { using r = acquire();  body }
 ≈ { const r = acquire(); try { body } finally { r[Symbol.dispose]() } }   // + error suppression rules, LIFO for many
```
`await using` me `await r[Symbol.asyncDispose]()`.

**Feature adoption pipeline**: source code (new syntax/API) → **TypeScript/Babel** (syntax transform + type libs) → **bundler** (target browsers, `browserslist`) → **polyfills** (APIs: `core-js`, per-feature) → browser. **Syntax** ko runtime par detect nahi kar sakte (bina `eval`/`new Function` ke, jo CSP `unsafe-eval` maangta hai, 1.12/11.2), isliye **build-time targeting** hi tareeka hai. **APIs** ko feature-detect kar sakte ho.

### 4. ASCII Diagrams

```
 Adoption decision
 feature naya hai
   ├─ syntax? ─► build target (browserslist/TS target) + transpile  (runtime detect nahi)
   └─ API?    ─► feature-detect ─► native | polyfill (self-hosted, per-feature)
   status: Stage 4 + Baseline? ─► use freely
           Stage 4, Safari missing ─► transpile/polyfill ya server-only use
           Stage ≤ 3 ─► production dependency mat banao
```
```
 Array chain vs Iterator chain (1M items, take(5))
 array :  filter → [~N elements] → map → [~N elements] → slice(0,5)      (poora kaam)
 iterator: pull 1 → filter → map → pull 2 → ... 5 mile → stop             (sirf zarurat bhar)
```

### 5. Production-Grade Code Examples

**(a) Collections: `groupBy`, Set methods, non-mutating sort**

```js
const byStatus = Object.groupBy(orders, (o) => o.status);        // { PAID: [...], PENDING: [...] }, null-prototype
const byCustomer = Map.groupBy(orders, (o) => o.customerId);     // Map: keys kuch bhi ho sakti hain

const granted = new Set(['read', 'write']);
const requested = new Set(userPerms);
const escalation = requested.difference(granted);                // jo maanga par mila nahi
const unchanged = granted.isSupersetOf(requested);               // koi naya permission nahi maanga
const sorted = orders.toSorted((a, b) => a.total - b.total);     // original array unchanged (3.6)
```

**(b) Iterator helpers: lazy pipeline + cleanup**

```js
function* ids() {
  let i = 0;
  try { while (true) yield i++; }
  finally { console.log('ids cleanup'); }
}
const firstFiveOddSquares = ids().filter((n) => n % 2 === 1).map((n) => n * n).take(5).toArray();
// [1, 9, 25, 49, 81]  aur 'ids cleanup' print hota hai (take ne return() call kiya)

const activeNames = users.values().filter((u) => u.active).map((u) => u.name).toArray();   // Map/Set iterators par bhi
```

**(c) `using` / `await using` + `DisposableStack` (Node server-side pehle)**

```ts
// tsconfig: "lib": ["ES2023", "ESNext.Disposable", "DOM"], target ko engine ke hisaab se rakho
class TempFile implements Disposable {
  constructor(readonly path: string) {}
  [Symbol.dispose]() { try { fs.unlinkSync(this.path); } catch { /* already gone */ } }
}
function convert(input: Buffer) {
  using tmp = new TempFile(makeTmpPath());           // function exit par (return/throw) unlink: finally likhne ki zarurat nahi
  fs.writeFileSync(tmp.path, input);
  return runTool(tmp.path);
}

// 3.3 ke Mutex ka disposable avatar
export class Mutex {
  #tail: Promise<void> = Promise.resolve();
  async acquire(): Promise<AsyncDisposable> {
    const prev = this.#tail;
    let release!: () => void;
    this.#tail = new Promise<void>((r) => (release = r));
    await prev;
    return { async [Symbol.asyncDispose]() { release(); } };
  }
}
async function refresh(lock: Mutex) {
  await using _held = await lock.acquire();          // block khatam: lock auto-release, error par bhi
  await doRefresh();
}

// Kai cleanups ek saath (LIFO order me dispose hote hain)
function mount(el: HTMLElement) {
  const stack = new DisposableStack();
  const ac = new AbortController();
  el.addEventListener('click', onClick, { signal: ac.signal });
  stack.defer(() => ac.abort());                     // listeners hatao (2.10/3.3 pattern)
  stack.adopt(setInterval(poll, 1000), clearInterval);
  return stack;                                      // caller: using s = mount(el)  ya  stack.dispose()
}
```
Browser me Safari ke liye native nahi hai: TS/Babel transpile ya server-side adoption pehle. **Disposal me throw karoge to `SuppressedError`** aa sakta hai (original error `suppressed` me).

**(d) `Promise.try`, `Array.fromAsync`**

```js
const result = await Promise.try(() => maybeSyncMaybeAsync(input));   // sync throw bhi rejection ban jata hai
const allOrders = await Array.fromAsync(paginate(listOrders, { signal }));   // 3.4 ka async generator → array
```

**(e) `RegExp.escape` aur `v` flag**

```js
const re = new RegExp(`^${RegExp.escape(userInput)}`, 'iu');      // user input literal treat hota hai, metacharacters nahi
const nonAsciiLetters = /[\p{L}--[a-z]]/v;                         // set difference (v flag)
// Dhyan: RegExp.escape injection rokta hai; user-supplied PATTERN (ReDoS) ka problem alag hai (3.1)
```

**(f) Base64/hex (binary), safe fallback ke saath**

```ts
export const toBase64Url = (b: Uint8Array): string =>
  typeof (b as any).toBase64 === 'function'
    ? (b as any).toBase64({ alphabet: 'base64url', omitPadding: true })
    : btoa(bytesToBinary(b)).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

function bytesToBinary(b: Uint8Array): string {
  let s = '';
  for (let i = 0; i < b.length; i += 0x8000) s += String.fromCharCode(...b.subarray(i, i + 0x8000));  // chunk: spread stack limit (1.2)
  return s;
}
```

**(g) API feature-detect (syntax nahi) + build targets**

```ts
export const caps = {
  setMethods: typeof Set.prototype.union === 'function',
  groupBy: typeof (Object as any).groupBy === 'function',
  iteratorHelpers: typeof (globalThis as any).Iterator?.prototype?.map === 'function',
  promiseTry: typeof (Promise as any).try === 'function',
  temporal: typeof (globalThis as any).Temporal !== 'undefined',
};
// Syntax (using, decorators, ...) ko runtime detect karne ke liye new Function() mat chalao (CSP unsafe-eval).
// Uske bajaye build-time target:
```
```json
// package.json
{ "browserslist": ["defaults and fully supports es6-module", "not dead"] }
// tsconfig: "target": "ES2022", "lib": ["ES2023", "ESNext.Disposable", "DOM", "DOM.Iterable"]
```
Targets ko Baseline "widely available" ke aas-paas rakhna aksar balanced policy hai.

### 6. Real Enterprise Production Scenarios

- **Design-system/library teams**: consumers ke browsers/Node versions ke liye `engines`/`browserslist` contract. Naya syntax ship karne se downstream transpile requirement badal jati hai.
- **Polyfill strategy**: global `core-js` import poora bundle bada kar deta hai. Targeted, per-feature polyfills + modern/legacy differential serving.
- **Server-side early adoption**: Node me `using` (resource cleanup), `Promise.try`, `Object.groupBy`, iterator helpers ko jaldi adopt karna asaan hai, kyunki runtime controlled hota hai (Node version pinned).
- **Data-heavy UI code**: `Object.groupBy`/`Map.groupBy` aur iterator helpers se `reduce`-heavy code saaf hota hai, lekin O(n²) reduce-spread traps (3.6) hatane ka bhi mauka milta hai.
- **Permission/feature-flag diffing**: Set methods se readable logic (`requested.difference(granted)`).
- **Incident**: third-party polyfill URL compromise (neeche Security). Dependency upgrades me transpile output badalne se subtle behaviour changes.
- **Interview**: "naya feature use karne ka policy kya hai?" ka answer: status + Baseline + build target + fallback + lint (`eslint-plugin-compat`/`es-x`) + browser-support matrix.

### 7. Common Implementation Mistakes

- Stage 3 ya earlier proposals par production dependency (Signals, pipeline operator, decorators ke native semantics, R&T).
- "Stage 4 matlab sab browsers me chalega" maan lena.
- Safari/older targets ke liye `using`/Temporal ko bina transpile/polyfill ke ship karna.
- Global polyfill bundles (poora `core-js`) ya third-party polyfill CDN.
- Syntax ko runtime feature-detect karne ke liye `eval`/`new Function`.
- Iterator helpers ko `Array` methods ki jagah har jagah daalna (chhote arrays me koi fayda nahi) ya async iterators par unavailable helpers use karna.
- `using` me dispose ko async kaam karwana bina `await using` ke.
- `Object.groupBy` result ko `hasOwnProperty` jaise `Object.prototype` methods se use karna (null-prototype).
- Edition number (ES2026/ES2027) ko confidently quote karna bina source check ke.

### 8. Performance Implications

- **Iterator helpers** allocation bachate hain aur early termination karte hain, lekin **per-item function-call overhead** hota hai. Engines arrays ke liye heavily optimized hain, isliye chhote arrays par `arr.map().filter()` aksar barabar ya tez hota hai. Bade/lazy/infinite sources par iterators jeette hain. Measure karo (1.1 bench harness).
- **`Object.groupBy`** single pass, `reduce`-based O(n²) mistakes se bachata hai.
- **Set methods** O(size) hain aur manual loops se saaf. Native implementation optimized.
- **`using`** ka runtime cost chhota hai. Transpiled version helper functions ke saath thoda zyada bytes/CPU leta hai.
- **Polyfills** bytes + parse/compile cost (1.1, 2.9). Modern targets par transform/polyfill hatane se bundle chhota hota hai (class fields, optional chaining etc. native).
- `RegExp` `v` flag complex patterns par compile/match cost badha sakta hai: benchmark.

### 9. Security Implications

- **Polyfill supply chain**: 2024 me `polyfill.io` domain ka ownership badalne ke baad us par malicious code serve hone ka real incident hua (hazaron sites ne `<script src="https://polyfill.io/...">` embed kiya tha). **Polyfills ko self-host/bundle karo**, SRI use karo, third-party dynamic polyfill services par bharosa mat karo (→ 11.5).
- **Transpiler/polyfill packages** bhi dependencies hain: lockfile, provenance, audit.
- **`Object.groupBy` null-prototype** + `Map.groupBy`: user-controlled keys (`__proto__`) se pollution ka risk kam (1.6).
- **`RegExp.escape`** regex injection (user input ko pattern bana dena) rokta hai. ReDoS alag problem hai, user-supplied patterns par limits/timeouts.
- **`new Function`/`eval` se feature detection** CSP aur injection risk laata hai (1.12, 11.2).
- **Strict decoders** (`Uint8Array.fromBase64` options) lenient `atob` ke parser-differential issues kam karte hain (3.12).
- **`using` cleanup** secrets/handles ko deterministically release karne me madad karta hai (lekin memory zeroing guarantee nahi, 1.9).
- Naye features ke saath naye engine bugs: security patches ke liye runtime (Node/browser) updated rakho (1.1 JIT attack surface).

### 10. Alternatives & Architectural Trade-Offs

| Need | Native new feature | Alternative |
|---|---|---|
| Set algebra | Set methods | lodash/`core-js` / manual loops |
| Group by key | `Object/Map.groupBy` | lodash `groupBy`, `reduce` |
| Lazy pipelines | Iterator helpers | generators by hand, RxJS (push), arrays |
| Cleanup | `using` | `try/finally`, `AbortSignal` contracts (3.3), library helpers |
| Dates | Temporal | date-fns/Luxon (3.10) |
| Base64/hex | `Uint8Array.*Base64` | Node `Buffer`, small helpers |
| Regex escape | `RegExp.escape` | `escape-string-regexp` |
| Immutable values | (Records/Tuples withdrawn) | Immer, freeze, structural sharing (3.6) |

Trade-off: **native (zero bytes, standard) vs reach (older targets) vs team familiarity**. Library-first approach purane targets ko cover karti hai, native-first bundle chhota rakhta hai.

### 11. Best Practices & When NOT to Use Them

- **Adoption checklist**: status (Stage 4?) → Baseline/caniuse → apna browser/Node matrix → build target + polyfill plan → lint/CI check → rollback.
- Syntax ke liye **build targets**, APIs ke liye **feature-detect**. Polyfills self-hosted aur per-feature.
- Server-side (controlled runtime) me pehle adopt, browser me matrix ke baad.
- Interviews/docs me **status + support** bolo ("Stage 4, Chromium/Firefox shipped, Safari pending"), edition number sirf verified ho to.
- **Kab NOT**: feature sirf "naya hai" isliye; Stage ≤ 3 par production API surface banana; library code me aisi syntax ship karna jo consumers ke toolchain ko tod de bina major-version bump ke.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "I evaluate new ECMAScript features by what recurring workaround they remove, how standardized they are, and whether our support matrix lets us use them. TC39 Stage 4 means the spec is finished, not that every browser ships it, so I check actual availability and Baseline status. Syntax features, like using declarations, can't be reliably detected at runtime without eval, so I handle them through build targets and transpilation, while API features such as Set methods, groupBy, iterator helpers or Promise.try can be feature-detected and polyfilled selectively. Practically, iterator helpers give lazy, early-terminating pipelines without intermediate arrays; groupBy and Set methods replace common reduce and loop code; explicit resource management with using and await using gives deterministic, LIFO cleanup with suppressed-error semantics, which is great for locks, temp files and listeners, and I adopt it on the server first because Safari doesn't support it natively yet. I stay away from proposals that aren't stable, like signals or the pipeline operator, and I note that Records and Tuples were withdrawn, so immutability still means conventions and libraries like Immer. On supply chain, polyfills are third-party code: I bundle or self-host them, because the polyfill.io incident showed what a compromised polyfill CDN can do."

**Likely follow-ups**: *What does Stage 4 mean and does it imply browser support? How do iterator helpers differ from array methods in performance and laziness? How does `using` work and what is `SuppressedError`? Why can't you feature-detect syntax? What is the polyfill.io lesson? How do you decide your browser support policy?*

### 13. Official Documentation & Further Reading

- TC39: finished-proposals list and the ECMAScript spec (tc39.es/ecma262); TC39 process document
- MDN: Iterator helpers, Set methods, `Object.groupBy`, `using`, `Promise.try`, `RegExp.escape`, `Uint8Array.fromBase64`
- web-platform-dx "Baseline" / web-features explorer; caniuse
- TypeScript handbook: `using` declarations, `lib`/`target` options; Babel `preset-env` and `core-js` docs
- Public write-ups on the 2024 polyfill.io supply-chain incident; Chrome Developers/MDN on feature-detection practices

---

## 3.12 Binary Data & Serialization: `ArrayBuffer`, TypedArrays, `DataView`, `structuredClone`, JSON Cost, Compression

### 1. Detailed Conceptual Explanation

Text-only soch (strings/JSON) tab tootti hai jab data **bytes** ho (files, images, protocols), **bada** ho (MBs–GBs), ya **performance-critical** ho (charts, WebGL, workers). Ye topic JS me bytes ka model, serialization ke options aur unki costs batata hai.

**Core binary types**:
- **`ArrayBuffer`**: raw fixed-length bytes ka block. ES2024 se **resizable** (`new ArrayBuffer(8, { maxByteLength: 64 })`, `resize()`), aur `transfer()` (3.9). `SharedArrayBuffer` shared memory (3.9).
- **TypedArrays** (`Uint8Array`, `Int32Array`, `Float64Array`, `BigInt64Array`, `Float16Array`...): buffer par **views** (type + `byteOffset` + `length`). **Multiple views ek hi memory alias karte hain.** `byteOffset` element size ka multiple hona chahiye, warna `RangeError`.
- **`DataView`**: explicit **endianness** aur mixed layouts ke liye (`getUint32(offset, littleEndian)`). Wire formats/file headers ke liye. TypedArrays **platform endianness** (practically little-endian) use karte hain.
- **`subarray()` = view (no copy)**, **`slice()` = copy**. Ye farak performance aur aliasing bugs ka source hai.
- **Node `Buffer`**: `Uint8Array` ka subclass. **`Buffer.allocUnsafe(n)` uninitialized memory** (shared pool se) de sakta hai (data leak risk), `Buffer.alloc(n)` zero-filled hai.
- **Text ↔ bytes**: `TextEncoder`/`TextDecoder` (UTF-8). `TextDecoder` ko **stream mode** me use karo (multi-byte chars chunk boundary par), ya `TextDecoderStream` (3.4). Strings 3 level par naapi jati hain: UTF-16 code units (`.length`), code points, graphemes (1.8). **UTF-8 bytes alag number hota hai.**
- **`Blob`/`File`**: immutable byte containers (`slice`, `stream()`, `arrayBuffer()`, `text()`), `URL.createObjectURL` (revoke karna zaroori, 1.9). `atob/btoa` sirf Latin-1 binary strings ke liye hain (Unicode par throw). `crypto.getRandomValues(typedArray)`.

**Serialization options aur unke trade-offs**:

| Format | Plus | Minus |
|---|---|---|
| **JSON** | Universal, human-readable, native fast parse | Text bloat, no `BigInt/Date/Map/Set/undefined/NaN/binary`, big ints precision (1.8), main-thread blocking parse |
| **`structuredClone`/`postMessage`** | Map/Set/Date/RegExp/BigInt/ArrayBuffer/cycles | Functions/classes/DOM nahi, same-realm/browser-only, cost O(size) |
| **MessagePack / CBOR** | Compact binary JSON-like | Library, schema-less |
| **Protobuf / FlatBuffers / Avro** | Schema, compact, versioning (FlatBuffers zero-copy reads) | Schema tooling, codegen |
| **Apache Arrow** | **Columnar**, zero-copy, analytics/large tables | Learning curve, bundle |
| **Typed arrays raw (struct-of-arrays)** | Smallest, fastest, transferable, GPU-friendly | Manual layout |

**Compression**: `CompressionStream`/`DecompressionStream` (`gzip`, `deflate`, `deflate-raw`) browser me. Node `zlib` me brotli bhi. **Base64 ≈ 33% size overhead**, isliye binary ko base64 JSON me mat bhejo jab binary transport possible ho (`multipart/form-data`, raw body).

**JSON ke important details**:
- `JSON.stringify` me `toJSON` hook (`Date` string ban jata hai), `replacer`. `JSON.parse` me `reviver`.
- **`JSON.parse` ka reviver ab source text bhi access kar sakta hai** (`(key, value, { source })`), jisse **bade integers (64-bit IDs) BigInt me precisely** parse ho sakte hain (1.8 ki precision problem ka direct hal). Support abhi Chromium me confirm hai, baaki browsers ke liye verify karo; alternative: IDs ko API level par strings banao.
- **Parse cost + main thread**: bada JSON parse sync hai aur long task (2.8) ban sakta hai. Options: stream/NDJSON (3.4), Worker me parse (**lekin result ko wapas bhejna structured clone cost hai**, isliye sirf zaroori columns typed arrays me transfer karo, 3.9).

### 2. Why the Concept Exists

- JS originally strings-only thi. **Canvas/WebGL/audio/video** (2010+) ne efficient binary access maanga, to **Typed Arrays** aaye. `ArrayBuffer` views isliye hain ki ek memory ko alag interpretations se padh sako bina copy ke.
- **Workers/postMessage** ne structured clone aur transferables banwaye (3.9).
- JSON simplicity ke liye jeeta, lekin **scale par** (analytics tables, real-time feeds, large uploads) text format ka cost saamne aaya, jisse binary/columnar formats aur streaming aaye.
- **Compression Streams** isliye ki browser me gzip karne ke liye pehle WASM/library bhejni padti thi.

### 3. Internal Working & Execution Flow

- **Memory layout**: `ArrayBuffer` backing store heap ke bahar (off-heap) allocate hota hai (V8 me external memory). GC `ArrayBuffer` object ko track karta hai, lekin backing store ki memory pressure `process.memoryUsage().external`/`arrayBuffers` me dikhti hai (heap snapshot me poori nahi dikhti, 1.9).
- **TypedArray element access** optimizing tiers me tight machine loads ban jata hai (1.1/1.6: stable element kinds), isliye numeric kernels fast hain.
- **`structuredClone`/`postMessage`**: graph traverse karke serialize, receiver par deserialize (3.9). Transfer list me `ArrayBuffer` ho to **move** (detach), baaki sab copy.
- **JSON.parse**: V8 me native, fast path simple objects ke liye, lekin allocation heavy (har object/string heap par). Bahut bade arrays of small objects me memory ≈ payload size ka kai guna.
- **Compression stream**: browser ka native codec (off-main-thread implementation), JS ko chunks `Uint8Array` ke roop me milte hain, backpressure Streams ke rules se (3.4).

### 4. ASCII Diagrams

```
 ArrayBuffer + views (alias)
 ArrayBuffer  [ 04 | 03 | 02 | 01 | 00 | 00 | 00 | 00 ]   (8 bytes)
   Uint8Array(buf)         → [4,3,2,1,0,0,0,0]
   Uint32Array(buf)        → [0x01020304, 0]      (little-endian)
   u8.subarray(2,6)        → VIEW (same bytes, no copy)
   u8.slice(2,6)           → COPY (naya buffer)
```
```
 "Grüße 👋" ka size
   UTF-16 code units (.length) : 8
   Unicode code points         : 7
   UTF-8 bytes (TextEncoder)   : 12
   graphemes (Intl.Segmenter)  : 7
```
```
 Array-of-Structs vs Struct-of-Arrays (1M rows: time, price)
 AoS: [ {t,p} {t,p} {t,p} ... ]   → 1M objects (headers + pointers, GC pressure)
 SoA: t: Float64Array(1M)  p: Float64Array(1M)   → contiguous, 16 MB, transferable, GPU-friendly
```
```
 JSON in worker ka trap
 main ──postMessage(bigText)──► worker: JSON.parse ──► postMessage(bigObject)  ← result ka clone phir main thread block
 Better: worker parse → sirf zaroori columns typed arrays me → postMessage(cols, [buffers])  (transfer, O(1))
```

### 5. Production-Grade Code Examples

**(a) Views, aliasing, endianness**

```js
const buf = new ArrayBuffer(8);
const u8 = new Uint8Array(buf);
const u32 = new Uint32Array(buf);
u32[0] = 0x01020304;
console.log(u8[0]);                    // 4 (little-endian machine)

const view = u8.subarray(2, 6);        // same memory: view[0] = 9 → u8[2] bhi 9
const copy = u8.slice(2, 6);           // alag memory
view[0] = 9; console.log(u8[2], copy[0]);   // 9, (purani value)

// new Uint32Array(buf, 1, 1)  → RangeError (offset 4 ke multiple me nahi)
```

**(b) Binary header parse: `DataView`, bounds, untrusted length cap**

```ts
const MAGIC = 0x4d594631;              // 'MYF1'
const MAX_PAYLOAD = 16 * 1024 * 1024;

export function parseFrame(buf: ArrayBuffer) {
  if (buf.byteLength < 12) throw new RangeError('truncated header');
  const dv = new DataView(buf);
  if (dv.getUint32(0, false) !== MAGIC) throw new Error('bad magic');      // big-endian
  const version = dv.getUint16(4, true);                                    // little-endian
  const flags = dv.getUint16(6, true);
  const length = dv.getUint32(8, true);
  if (length > MAX_PAYLOAD || 12 + length > buf.byteLength) {
    throw new RangeError('invalid length');                                 // attacker-controlled length par allocation/oob nahi
  }
  return { version, flags, payload: new Uint8Array(buf, 12, length) };      // view: copy nahi
}
```
`DataView` out-of-range par `RangeError` deta hai (C jaisa silent overflow nahi).

**(c) Text/bytes aur base64 pitfalls**

```ts
const bytes = new TextEncoder().encode('Grüße 👋');
console.log('Grüße 👋'.length, bytes.length);       // 8 (UTF-16 units)  12 (UTF-8 bytes)

btoa('👋');                                          // ❌ InvalidCharacterError (Latin-1 only)
// ✅ bytes ke through
const b64 = bytes.toBase64?.() ?? btoa(bytesToBinary(bytes));    // bytesToBinary: 3.11 (f) ka chunked helper

// Streaming decode: multi-byte char chunk boundary par safe
const dec = new TextDecoder('utf-8');
let text = '';
for await (const chunk of stream) text += dec.decode(chunk, { stream: true });
text += dec.decode();                                // flush
```

**(d) JSON: BigInt/Map ke liye explicit codec + source-text reviver**

```ts
// 1) Boundary par explicit mapping (best): IDs strings, money integer minor units (1.8)
// 2) Agar JSON me special types chahiye: tagged codec, sirf allow-listed tags
const replacer = (_k: string, v: unknown) =>
  typeof v === 'bigint' ? { $bigint: v.toString() }
  : v instanceof Map ? { $map: [...v] }
  : v;
const reviver = (_k: string, v: any) =>
  v && typeof v === 'object' && typeof v.$bigint === 'string' ? BigInt(v.$bigint)
  : v && typeof v === 'object' && Array.isArray(v.$map) ? new Map(v.$map)
  : v;
const json = JSON.stringify({ id: 9007199254740993n, tags: new Map([['a', 1]]) }, replacer);
const back = JSON.parse(json, reviver);

// 3) Source-text access (Chromium; baaki browsers verify karo): bade ints precisely
JSON.parse('{"id":9007199254740993}', (k, v, ctx) => (k === 'id' ? BigInt(ctx.source) : v));   // 9007199254740993n
```
Untrusted JSON par tagged codec ka reviver sirf allow-listed tags handle kare (arbitrary revive = gadget risk).

**(e) Worker me parse: sirf zaroori columns transfer karo**

```ts
// worker.ts
self.onmessage = (e: MessageEvent<string>) => {
  const rows: { t: number; price: number }[] = JSON.parse(e.data);     // heavy parse worker me
  const t = new Float64Array(rows.length);
  const price = new Float64Array(rows.length);
  rows.forEach((r, i) => { t[i] = r.t; price[i] = r.price; });
  (self as DedicatedWorkerGlobalScope).postMessage({ t, price }, [t.buffer, price.buffer]);   // transfer: O(1), clone nahi
};
// main: chart ko typed arrays direct do. 1M-object array wapas main thread par clone nahi hota
```

**(f) Compression streams + decompression-bomb guard**

```ts
export async function gzip(data: Uint8Array): Promise<Uint8Array> {
  const stream = new Blob([data]).stream().pipeThrough(new CompressionStream('gzip'));
  return new Uint8Array(await new Response(stream).arrayBuffer());
}

function limitBytes(max: number) {
  let n = 0;
  return new TransformStream<Uint8Array, Uint8Array>({
    transform(chunk, controller) {
      n += chunk.byteLength;
      if (n > max) throw new RangeError('decompressed size limit exceeded');   // stream error: upstream cancel ho jata hai
      controller.enqueue(chunk);
    },
  });
}

export async function gunzipText(res: Response, maxBytes = 50 * 1024 * 1024): Promise<string> {
  const body = res.body!
    .pipeThrough(new DecompressionStream('gzip'))
    .pipeThrough(limitBytes(maxBytes));                 // zip bomb se bachao (3.4)
  return new Response(body).text();
}
```

**(g) Chunked, resumable-style upload (3.3 ke `mapLimit` + `retry` ke saath)**

```ts
const CHUNK = 5 * 1024 * 1024;

async function putChunk(url: string, blob: Blob, signal?: AbortSignal) {
  const res = await fetch(url, { method: 'PUT', body: blob, signal });
  if (!res.ok) throw new HttpError(res.status);
}

export async function uploadFile(file: File, urlFor: (part: number) => string, signal?: AbortSignal) {
  const parts = Math.ceil(file.size / CHUNK);
  await mapLimit([...Array(parts).keys()], 4, (i, _idx, s) =>
    retry((_attempt, sig) => putChunk(urlFor(i), file.slice(i * CHUNK, (i + 1) * CHUNK), sig ?? s), { signal: s }),
    { signal });                                       // 4 parallel, retry with jitter, fail-fast cancel
}
// file.slice() lazy Blob view hai (poori file memory me nahi aati). Server presigned URLs / multipart API ke saath.
// FormData me Blob bhejte waqt Content-Type manually mat set karo (boundary browser lagata hai)
```

**(h) Struct-of-arrays aur Node Buffer safety**

```js
// 1M rows: AoS vs SoA memory ka relative farak (heap snapshot/process.memoryUsage se dekho, 1.9)
const aos = Array.from({ length: 1_000_000 }, (_, i) => ({ t: i, price: i * 0.5 }));
const t = new Float64Array(1_000_000), price = new Float64Array(1_000_000);    // 16 MB flat

const unsafe = Buffer.allocUnsafe(16);   // ⚠ purana memory content ho sakta hai (secret leak risk)
const safe = Buffer.alloc(16);           // zero-filled
```

### 6. Real Enterprise Production Scenarios

- **Large exports/imports** (CSV, Excel, logs): streaming + compression (3.4), chunked uploads with retry (upar), backend presigned URLs.
- **Charts/dashboards with 100k–1M points**: SoA typed arrays + Worker + canvas/WebGL, JSON objects arrays nahi (→ Ch 6/8).
- **Image/video handling**: `createImageBitmap`, `OffscreenCanvas`, Blob URLs (revoke!), `data:` URL base64 se bachna. Client-side resize/compress before upload, EXIF stripping (privacy).
- **64-bit IDs/money**: JSON precision loss (1.8). API contract: IDs strings, ya source-text reviver / BigInt codec.
- **API payload bloat**: JSON → gzip/brotli at CDN, ya protobuf/MessagePack internal service-to-service. Browser-facing public APIs me JSON + compression aksar kaafi hai, aur debuggability milti hai.
- **WebSocket feeds**: binary frames (DataView/Arrow/Protobuf) vs JSON text, bandwidth aur parse cost.
- **File type validation**: extension/MIME se nahi, magic bytes (header `DataView`) se bhi check, aur server par authoritative.
- **Offline storage**: IndexedDB structured clone se Blobs/ArrayBuffers direct store (2.11), localStorage me base64 mat daalo (sync + quota).
- **Memory incidents**: ObjectURL/Blob leaks, `ArrayBuffer`s external memory me (heap snapshot me chhoti dikhti hain, RSS badhta hai).

### 7. Common Implementation Mistakes

- `btoa/atob` ko Unicode/binary ke liye use karna; `String.fromCharCode(...bigArray)` (stack overflow, 1.2).
- `slice` vs `subarray` mix-up (unexpected aliasing ya hidden copies). Typed array ko `Array` samajhna (`push` nahi hota, fixed length).
- Endianness assume karna (network byte order). Offset alignment ignore.
- Untrusted `length` field se `new Uint8Array(length)` allocate karna.
- `JSON.parse(JSON.stringify(x))` se deep clone (types toot-te hain, 3.6).
- Bade JSON ko main thread par sync parse; worker me parse karke poora object graph wapas clone.
- ArrayBuffer transfer ke baad use karna (detached).
- Blob/ObjectURL revoke na karna. Poori file `FileReader.readAsArrayBuffer` se memory me laana jab `slice`/stream chal sakti thi.
- Decompression par size limit na lagana. `Buffer.allocUnsafe`/`new Buffer(n)`.
- Binary ko base64-in-JSON me bhejna jab multipart/raw upload possible ho. `Content-Type` galat set karke `FormData` boundary todna.
- Compression ko "free" samajhna (CPU lagta hai; chhote payloads par fayda nahi).

### 8. Performance Implications

- **TypedArrays** numeric hot loops me objects se kai guna kam memory aur GC pressure dete hain, aur contiguous hone se CPU cache-friendly. Isliye large numeric datasets me SoA.
- **Copy vs view**: `slice` O(n) copy, `subarray` O(1). Transfer O(1), clone O(n).
- **JSON.parse/stringify**: native aur fast, lekin synchronous aur O(size). **Parse ke baad memory ≈ kai guna** (object headers, strings). 10 MB JSON → hazaron objects, young-gen survivors (1.9).
- **Binary formats**: parse/size me behtar (MessagePack/Protobuf/Arrow), lekin tooling, debuggability aur codegen ka cost. Browser-facing APIs me JSON+brotli aksar practical optimum hai. Measure karo.
- **`structuredClone`** kuch plain-data cases me JSON round-trip se tez ya slow ho sakta hai (engine-dependent): benchmark apne data par.
- **Base64** ≈ +33% size aur encode/decode CPU.
- **Compression**: ratio vs CPU; chhote payloads par overhead. Precompressed static assets (2.9) best.
- `TextEncoder.encodeInto` allocation bachata hai. `Intl.Segmenter` mehenga, hot loops me avoid (1.8).

### 9. Security Implications

- **Untrusted binary parsing**: length/offset fields par bounds aur max caps (upar `parseFrame`). Integer overflow/OOM DoS: attacker-controlled `new ArrayBuffer(n)`.
- **Decompression bombs / zip bombs**: output size cap, nested archive limits (3.4, upar `limitBytes`).
- **`Buffer.allocUnsafe` information disclosure**: uninitialized memory me purane secrets ho sakte hain (Heartbleed-jaisi class). Response me bhejne wale buffers `alloc` se ya fully overwrite karke.
- **Archive extraction (zip-slip)**: entry names me `../` se path traversal. Path normalize + base-dir check.
- **MIME sniffing / upload abuse**: server-side content-type validation, `X-Content-Type-Options: nosniff`, uploaded user content ko alag origin/domain se serve karo. **SVG uploads script chala sakte hain** (XSS). Image re-encode, EXIF/location metadata strip (privacy).
- **Parser differentials**: lenient `atob` vs strict decoders, JSON duplicate keys, different base64 variants. Security decisions me ek canonical, strict parser. `Uint8Array.fromBase64` ke strict options use karo.
- **JSON hazards**: `__proto__` key `JSON.parse` me own property banti hai (safe), lekin baad ki unsafe deep merge pollution karti hai (1.6, 3.6). Deeply nested JSON stack/CPU DoS (1.2).
- **Integrity**: digest compare constant-time (`crypto.subtle`/`timingSafeEqual`). WebCrypto `digest` **streaming nahi hai** (poora data memory me), badi files ke liye chunked/hash-tree ya WASM hasher.
- **ObjectURL/Blob lifetime**: `blob:` URLs same-origin scripts ko accessible hain. Sensitive blobs ko revoke karo. `postMessage` se untrusted data structured-clone hota hai (functions nahi), phir bhi validate karo (3.7).

### 10. Alternatives & Architectural Trade-Offs

| Need | Option | Trade-off |
|---|---|---|
| Public web API | JSON + gzip/brotli | Simple, debuggable; parse cost |
| Internal service-to-service | Protobuf/Avro/MessagePack | Schema/tooling, smaller, faster |
| Large tabular analytics | Apache Arrow / Parquet (server) | Columnar efficiency; learning curve |
| Real-time numeric feeds | Binary WebSocket frames + SoA | Manual protocol; debugging |
| Big uploads | Chunked/multipart with presigned URLs / resumable protocols (tus) | Server/storage coordination |
| Cross-thread data | Transfer / SAB (3.9) | Ownership/COI constraints |
| Client persistence | IndexedDB (structured clone, Blobs) / OPFS (2.11) | Quota/eviction |
| Precision-critical ints | strings, BigInt codec, source-text reviver | Contract discipline |

### 11. Best Practices & When NOT to Use Them

- **Boundary contracts explicit**: IDs strings, money minor units, timestamps ISO instants (3.10), binary as binary (multipart/raw), not base64-in-JSON.
- Untrusted input par size/depth/length caps aur streaming. Views/transfer se copies kam, lekin ownership clear rakho.
- Heavy parse/serialize ko main thread se hatao (Worker/stream) aur results compact (typed arrays) lautao.
- Compression stream/CDN-level, size-limits ke saath. Cleanup (revoke URLs, close handles, `using`, 3.11).
- **Kab NOT**: har cheez ko protobuf/Arrow banana jab JSON+gzip kaafi ho; SoA/typed arrays jab data chhota ho aur objects readability dete hon; `SharedArrayBuffer`/binary protocols bina profiling ke.

### 12. Senior / Lead / Staff-Level Interview Explanation

> "JavaScript's binary model is an ArrayBuffer for raw bytes plus typed-array and DataView views onto it. Views alias the same memory, so subarray is a zero-copy view while slice is a copy, and DataView is what I use for wire formats because it makes endianness and bounds explicit. The serialization choices come down to cost and fidelity: JSON is universal but text-heavy, loses types like BigInt, Date and Map, can't hold binary, and parsing a large payload is a synchronous main-thread task; structuredClone and postMessage preserve more types but copy, unless ArrayBuffers are transferred. In practice I fix precision at the contract, with IDs as strings and money as integer minor units, rely on JSON plus Brotli or gzip for public APIs because it's debuggable, consider Protobuf, MessagePack or Arrow for internal or analytics-heavy paths, and for big numeric datasets I use struct-of-arrays typed arrays, parsed or computed in a worker and transferred rather than cloned. For large files I stream, chunk and upload in parallel with retries, never reading everything into memory. Security-wise, I cap attacker-controlled lengths and decompressed sizes, avoid Buffer.allocUnsafe for anything that leaves the process, validate file types by content rather than extension, serve user uploads from a separate origin, and use strict decoders so parser differentials don't create vulnerabilities."

**Likely follow-ups**: *`slice` vs `subarray`? Why does `btoa` fail on emoji? How would you handle 64-bit IDs in JSON? How do you parse a 50 MB JSON without freezing the UI? Structured clone vs JSON? What's a decompression bomb and how do you defend? How do you upload a 5 GB file reliably?*

### 13. Official Documentation & Further Reading

- ECMA-262: ArrayBuffer (incl. resizable/transfer), TypedArray, DataView; MDN: `ArrayBuffer`, `TypedArray`, `DataView`, `TextEncoder/Decoder`, `Blob`, `CompressionStream`
- WHATWG: Streams, Encoding Standard; HTML Standard: structured clone
- TC39 `JSON.parse` source text access proposal; Node.js docs: `Buffer` (`allocUnsafe` notes), `zlib`, `stream`
- Apache Arrow JS docs; MessagePack/CBOR/Protobuf/FlatBuffers docs; tus resumable upload protocol
- OWASP: File Upload Cheat Sheet, Deserialization Cheat Sheet

---

# Chapter 3: Recap, Mental Models & Cross-References

**12 mental models jo aage ke chapters me kaam aayenge**:

1. **Node loop ≠ browser loop** (3.1): libuv phases, per-callback `nextTick` → microtask drains, 4-thread pool sirf fs/dns.lookup/crypto/zlib ke liye. Loop health = delay + ELU, load shed before saturation.
2. **Promises = state machine + microtask jobs** (3.2): resolved ≠ settled, promise se resolve = extra ticks, `return await` in try/catch, unhandled rejections fail-fast, thenable = security surface.
3. **Eager + non-cancellable promises ⇒ deadline + AbortSignal + bounded concurrency + safe retries** (3.3). Timeout ambiguity ⇒ idempotency.
4. **Pull > push for memory safety** (3.4): backpressure chain source tak, har stream ka cancel path, chunk boundaries/limits.
5. **Errors = taxonomy + boundary + one log + safe message** (3.5). Operational vs programmer errors, resilience = timeout/retry/fallback/breaker, metrics on fallbacks.
6. **Immutability = reference-equality economy** (3.6): structural sharing, boundaries immutable, local scratch mutable, reduce-spread O(n²).
7. **Event-driven = decoupling with a debugging bill** (3.7): har subscription ka owner + teardown, EventEmitter vs EventTarget failure semantics, typed/versioned events.
8. **Reactivity = who tracks dependencies, at what granularity** (3.8): dirty-check → VDOM → Proxy → signals, derived in computed, effects for external world, SSR per-request state.
9. **Parallelism = shared-nothing by default** (3.9): clone → transfer → SAB (COI), offload measured long tasks, pool + terminate, cooperative cancel.
10. **Time = instant / wall-clock / zone / offset / duration** (3.10): instants UTC, future local intent = wall-clock + zone ID, explicit DST disambiguation, test with explicit zones.
11. **New features = status + support + adoption path** (3.11): Stage 4 ≠ shipped, syntax = build targets, APIs = detect/polyfill, polyfills are supply chain.
12. **Bytes: views vs copies, caps on untrusted lengths, columnar for scale** (3.12): contract fixes (IDs strings), stream/transfer, strict decoders.

**Forward references (inhe wahan deep karunga, yahan repeat nahi)**:

| Concept (Ch 3) | Deep dive |
|---|---|
| Hooks, stale closures, effects cleanup, `useSyncExternalStore`, error boundaries, React Compiler | 5.x |
| `memo`/selectors/reference stability, virtualization, bundle/code-splitting | 6.2, 6.6, 6.15 |
| Streaming SSR, hydration, server capacity (event-loop-bound SSR) | 7.x |
| Data-intensive UI (WebSocket + Worker + canvas/WebGL, SoA) | 6.x / 8.x |
| Micro-frontend event contracts, shared deps | 9.x |
| State strategy (Redux/Zustand/signals), normalization, RTK Query/TanStack Query | 10.x |
| CSP, Trusted Types, `postMessage`, XSS, CSV injection, supply chain/polyfills | 11.2, 11.5, 11.6 |
| Performance budgets, INP/LCP/CLS RUM, tracing | Ch 12 |
| Deploy skew, chunk-load recovery, observability (ELU, trace IDs), alerting | 13.x |
| NestJS exception filters, domain events, worker pools, Node servers | Ch 14 |
| Runtime validation (Zod), branded types | 4.10 |
| Consolidated interview question bank | Ch 17 (17.9) |

**Note on "no practice yet"**: Ch 1–2 ki tarah, Ch 3 me bhi quiz/exercise nahi diye. Interview question banks Ch 17 (17.9) me consolidated aayenge.

---

# Verification notes (Chapter 3)

**Live sources se check hua (December 2026)**

| Claim | Verified result |
|---|---|
| Temporal browser support | Firefox 139, Chrome/Edge 144 (Jan 2026), Opera 128. **Safari: shipped nahi** (Technology Preview, `--use-temporal` flag). V8 me `temporal_rs` use hota hai |
| Temporal TC39 status | **Stage 4 (March 2026 meeting)**. **Edition conflict**: ek source "ES2026" bolta hai, do sources bolte hain ES2026 pehle cut ho chuka tha aur Temporal ES2027 ke liye planned hai. Is chapter me edition number assert nahi kiya |
| TypeScript Temporal types | TS 6.0 me (ek source ke mutabiq). Node support: "future release" (source ke mutabiq), apne Node version ka changelog check karo |
| `using` / `await using` | Chrome/Edge 134, Firefox 141, **Safari ❌** (web-features/caniuse). TS 5.2+ downlevel |
| Observable API / `EventTarget.when()` | Chrome/Edge 135+, Firefox ❌, Safari ❌ |
| React Compiler | **1.0 stable (Oct 7, 2025)** |
| React 19 root error callbacks | `createRoot`/`hydrateRoot` me `onCaughtError`, `onUncaughtError` (upgrade guide) |
| Node 22 stream default HWM | **64 KiB** (bytes), 16 objects (objectMode). Ek recent Node docs commit ke mutabiq byte-stream default **Windows par 16 KiB** hai (non-Windows 64 KiB). `stream.getDefaultHighWaterMark()` / `setDefaultHighWaterMark()` se check/set |
| Angular signals | `signal/computed` pehle stable; **`effect`, `linkedSignal`, `toSignal` v20 me stable**; **zoneless v20 me developer preview** (baad ki versions ka status check nahi kiya) |
| Records & Tuples | **Withdrawn, April 2025**; "Composites" naam se continue |
| Set methods | Chrome 122, Firefox 127, Safari 17 (W3Schools tables) |
| `Uint8Array` base64/hex | Chrome 140, Firefox 133, Safari 18.2 |
| ES2025 features | Set methods, iterator helpers, `Promise.try`, `RegExp.escape`, `Float16Array`, import attributes (secondary sources ke consistent lists). ES2026 ratified June 30, 2026 (sources consistent); **ES2026 ki exact feature list sources me conflict karti hai**, isliye edition tags avoid kiye |

**Abhi bhi verify karne baaki hain (background knowledge, re-fetch nahi kiye)**:
- Node 15+ default `unhandledRejection` = throw; libuv thread pool default 4 / max 1024; Node 11 per-callback microtask drain; `closeIdleConnections` (18.2+); `os.availableParallelism`.
- V8 7.2 await optimization; `AbortSignal.any`/`timeout`, `Promise.withResolvers` ke exact versions; iterator-helpers ke exact browser versions.
- Streams: `ReadableStream` async iteration support, `CompressionStream` versions, fetch upload streaming (`duplex: 'half'`), `captureRejections` stability.
- Workers/SAB: SharedWorker (Safari), module-worker versions, `Atomics.waitAsync`, WasmGC/SIMD/threads versions, Piscina option names, Immer auto-freeze behaviour.
- TC39 Signals proposal ka current stage (2024 me Stage 1 tha; 2026 ka status check nahi kiya), Decorators ka native status (sources conflict).
- JSON.parse source-text access ka non-Chromium support; `Intl.DurationFormat` support; `Map.prototype.getOrInsert*` status.
- RFC 9457 obsoleting 7807; Express 5 async error forwarding; `fp-ts`/Effect merge.

---

**End of Chapter 3 (3.1 – 3.12).**
