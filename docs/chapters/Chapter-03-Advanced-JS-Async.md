# Lead / Staff Frontend Engineering Handbook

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
