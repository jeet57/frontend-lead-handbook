# Lead Frontend Engineer – Topic-wise Resource Map

**Target:** Senior / Lead Frontend Engineer (10+ years)  
**Primary stack:** JavaScript, TypeScript, React, Next.js  
**Additional focus:** Frontend System Design, Production Engineering, AI/LLM/RAG  
**Learning language:** Prefer Hindi/Hinglish videos; use official documentation for authoritative details and topics where no reliable Hindi playlist is listed.

> **How to use this document**
> - `YOUTUBE – PRIMARY`: watch the listed playlist/videos for the concepts it actually covers.
> - `DOCS – PRIMARY`: documentation is the main source; YouTube is optional.
> - `PRACTICE – REQUIRED`: the topic cannot be mastered by watching. Implement and test it yourself.
> - The playlist/video catalog below is based on the resource list supplied for this preparation. Playlists can change; check the current playlist contents before following it.
> - Avoid watching duplicate explanations end-to-end. Learn once, then use other videos for interview examples or a different explanation.

## 1. Resource status at a glance

| Topic area | Existing Hindi/Hinglish YouTube coverage | What to do |
|---|---|---|
| JavaScript core & async | Strong | Use Namaste JS + selected Piyush Garg videos; fill advanced runtime gaps with docs/practice |
| Advanced JavaScript interview coding | Good, but incomplete | Add polyfills, memory, iterators and concurrency practice |
| TypeScript | Partial in Chai aur Code; stronger supplement available | Chai aur TypeScript + Mohit Decodes advanced sections + TypeScript Handbook |
| React fundamentals | Good | Chai aur React; skip beginner repeats where already comfortable |
| React internals/concurrency | Partial | Chai aur React internals + React official docs |
| State management | Partial | Chai aur React + practice Redux Toolkit/Zustand/TanStack Query |
| Next.js | Good starting coverage | Piyush Garg playlist + current Next.js docs, especially App Router/RSC/caching |
| HTML/CSS | No dedicated advanced resource in supplied list | MDN + practical component builds |
| Browser internals | Partial | Docs-first; connect Namaste JS event-loop/V8 with browser rendering docs |
| Performance | Partial | Chakde 3 videos + Chrome DevTools/web.dev docs + profile a real app |
| Frontend system design | Strong starting point | Chakde System Design + HLD/LLD; use case studies and whiteboarding |
| Testing | Partial | Bruno Antunes playlist + current testing docs + add E2E practice |
| Accessibility | Good dedicated playlist | Skills Singh playlist + WCAG/ARIA docs + manual testing |
| Security | No dedicated playlist in supplied list | OWASP + MDN Security; implement secure examples |
| DSA in JavaScript | Partial | Chai aur Leetcode + Mohit Decodes JS DSA + targeted Graph/DP/Heap practice |
| Machine coding | Partial | Chakde mock rounds + build the full problem bank independently |
| Tooling/DevOps/observability | Partial | Official docs + own CI/deployment/monitoring exercise |
| Leadership/behavioral | Not covered by technical playlists | Prepare real work stories, STAR answers and mock interviews |
| OpenAI/LLM/RAG/Agents | Not covered by supplied core playlists | OpenAI docs + Vercel AI SDK + RAG project; use Hindi concept videos selectively |

---

# 2. JavaScript – Core & Advanced

**Coverage:** Strong foundation from the supplied playlists; not complete mastery by itself.

### YouTube – Primary

1. [Namaste JavaScript S01 + S02 – Akshay Saini](https://www.youtube.com/playlist?list=PLxnjbfm5MCHFbRlyVCAqpJFdIzPN_IPID)
   - Best for: execution context, call stack, hoisting, scope, closures, callbacks, event loop, V8 overview, HOFs, map/filter/reduce, Promises and async/await.
2. [Piyush Garg – JavaScript Interview Questions and Preparation](https://www.youtube.com/playlist?list=PLinedj3B30sDi0keEOQU3n5p3Op28eN2e)
   - Best for: execution context revision, constructors/classes, prototypes, custom Promise, Proxy/Reflect, task scheduler, Event Emitter, debounce/throttle.
3. [Piyush Garg – Advance JavaScript Concepts](https://www.youtube.com/playlist?list=PLinedj3B30sCZRV74kZrnOXU9zVdKY68w)
   - Best for: closures, currying, composition, IIFE, generators and promisification.

### Exact videos from the supplied list

- [Execution Context – Namaste JS Ep. 1](https://www.youtube.com/watch?v=ZvbzSrg0afE)
- [Call Stack – Namaste JS Ep. 2](https://www.youtube.com/watch?v=iLWTnMzWtj4)
- [Hoisting – Namaste JS Ep. 3](https://www.youtube.com/watch?v=Fnlnw8uY6jo)
- [Scope Chain and Lexical Environment – Ep. 7](https://www.youtube.com/watch?v=uH-tVP8MUs8)
- [Closures – Ep. 10](https://www.youtube.com/watch?v=qikxEIxsXco)
- [Event Loop – Ep. 15](https://www.youtube.com/watch?v=8zKuNo4ay8E)
- [V8 Architecture – Ep. 16](https://www.youtube.com/watch?v=2WJL19wDH68)
- [map, filter and reduce – Ep. 19](https://www.youtube.com/watch?v=zdp0zrpKzIE)
- [Promises – S02 Ep. 2](https://www.youtube.com/watch?v=ap-6PPAuK1Y)
- [Promise APIs – S02 Ep. 5](https://www.youtube.com/watch?v=DlTVt1rZjIo)
- [Build Your Own Promise – Piyush Garg](https://www.youtube.com/watch?v=IxOJgcvlHHc)
- [Proxy and Reflect – Piyush Garg](https://www.youtube.com/watch?v=TGGoiJBuv-Y)
- [Task Scheduler – Piyush Garg](https://www.youtube.com/watch?v=-ZnBEWFkDOk)
- [Event Emitter – Piyush Garg](https://www.youtube.com/watch?v=Gz8NVkPxOiM)
- [Debounce and Throttle – Piyush Garg](https://www.youtube.com/watch?v=3o47TTtF2u0)
- [Currying – Piyush Garg](https://www.youtube.com/watch?v=VK36OsyPeUw)
- [Composition – Piyush Garg](https://www.youtube.com/watch?v=DKce5yj2ADM)
- [Generators – Piyush Garg](https://www.youtube.com/watch?v=xC6-kXz8D8I)
- [Promisification – Piyush Garg](https://www.youtube.com/watch?v=rg2CwRwM13A)

### Gaps – Docs and practice

- Memory, garbage collection, WeakMap/WeakSet: [MDN Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_management)
- Iterators, generators and symbols: [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- Modules: [MDN JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- PRACTICE: implement debounce, throttle, memoize, deep clone, deep equality, `bind`, `Promise.all`, Event Emitter, LRU cache and concurrency limiter.

**Do not rewatch all three playlists for the same topic.** Namaste JS should be the concept foundation; Piyush Garg should be used for advanced interview-style coding and additional topics.

---

# 3. TypeScript – Core, Advanced and Production

**Coverage:** Chai aur TypeScript gives a useful base, but it does not by itself cover the full advanced type system and production architecture.

### YouTube – Primary

1. [Chai aur TypeScript – Hitesh Choudhary](https://www.youtube.com/playlist?list=PLu71SKxNbfoBkkr8lblqtsJvxrw3j1tWC)
   - Use for: types, interfaces, functions, generics, narrowing, type guards, Axios and React basics.
2. [TypeScript Full Course in Hindi 2026 – Mohit Decodes](https://www.youtube.com/watch?v=luxJgUVwAIM)
   - Use selectively for: index signatures, type narrowing, mapped types, conditional types, `infer`, utility types, generics, typed Promises, API calls and best practices.
3. [Piyush Garg – Master ReactJS playlist](https://www.youtube.com/playlist?list=PLinedj3B30sBm5wu3ixPRQ0gDqHJUlxQf)
   - Select the React Components with TypeScript, React TypeScript Tic Tac Toe and API Calling with React/TypeScript lessons.

### Docs – Primary for advanced types

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
- [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig)
- [Zod Documentation](https://zod.dev/)

### Required practice

- [ ] Generic table, select and form components
- [ ] `keyof`, `typeof`, indexed access and `infer` exercises
- [ ] Conditional and mapped type transformations
- [ ] Discriminated-union component APIs
- [ ] Strictly typed API client and error model
- [ ] Zod validation of untrusted API responses
- [ ] Migrate one JavaScript module/feature to strict TypeScript

---

# 4. React – Fundamentals, Internals and Advanced Patterns

**Coverage:** Chai aur React has useful fundamentals and selected internals; advanced concurrent rendering and modern API details need official docs.

### YouTube – Primary

1. [Chai aur React – Hitesh Choudhary](https://www.youtube.com/playlist?list=PLu71SKxNbfoDqgPchmvIsL4hTnJIrtige)
   - Prioritize React flow, create your own React/JSX, Virtual DOM/Fiber/reconciliation, Hooks, custom Hooks, Router, Context, Redux Toolkit, production components and API handling.
2. [Piyush Garg – Master ReactJS](https://www.youtube.com/playlist?list=PLinedj3B30sBm5wu3ixPRQ0gDqHJUlxQf)
   - Select React with TypeScript, Hooks, Redux Toolkit and React performance videos.

### Exact videos from the supplied list

- [Understand React Flow and Structure](https://www.youtube.com/watch?v=yNbnA5pryMg)
- [Create Your Own React Library and JSX](https://www.youtube.com/watch?v=kAOuj6o7Kxs)
- [Virtual DOM, Fiber and Reconciliation](https://www.youtube.com/watch?v=MPCVGFvgVEQ)
- [useEffect, useRef and useCallback](https://www.youtube.com/watch?v=Lt4vy8hfc-s)
- [Custom Hooks](https://www.youtube.com/watch?v=AFDYnd-XPa8)
- [Context API](https://www.youtube.com/watch?v=JQVBGtZMqgU)
- [Redux Toolkit](https://www.youtube.com/watch?v=1i04-A7kfFI)
- [React Query / Axios / Race Conditions](https://www.youtube.com/watch?v=NxAwOjb_NlA)
- [Production-grade React Components](https://www.youtube.com/watch?v=BSaYsHVpaK0)

### Docs – Primary

- [React Learn](https://react.dev/learn)
- [Render and Commit](https://react.dev/learn/render-and-commit)
- [React Hooks Reference](https://react.dev/reference/react/hooks)
- [useTransition](https://react.dev/reference/react/useTransition)
- [React Suspense](https://react.dev/reference/react/Suspense)

### Required practice

- [ ] Explain render vs commit, reconciliation and state preservation
- [ ] Build custom Hooks with cleanup and race-condition handling
- [ ] Implement Error Boundary and Suspense-based loading UX
- [ ] Build Compound Components and reusable headless components
- [ ] Profile an unnecessary re-render using React Profiler
- [ ] Compare Context, Redux Toolkit, Zustand and TanStack Query using actual use cases

---

# 5. React Ecosystem and State Management

**Coverage:** Partial in Chai aur React and Piyush Garg. Practice and docs are essential.

### YouTube

- [Chai aur React](https://www.youtube.com/playlist?list=PLu71SKxNbfoDqgPchmvIsL4hTnJIrtige) – Context, Redux Toolkit, custom hooks, API handling.
- [Piyush Garg – Master ReactJS](https://www.youtube.com/playlist?list=PLinedj3B30sBm5wu3ixPRQ0gDqHJUlxQf) – Redux Toolkit and API calling with TypeScript.

### Docs

- [Redux Toolkit](https://redux-toolkit.js.org/introduction/getting-started)
- [Zustand](https://zustand.docs.pmnd.rs/getting-started/introduction)
- [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview)
- [React Router](https://reactrouter.com/start/framework/installation)
- [React Hook Form](https://react-hook-form.com/get-started)

### Required practice

- [ ] Model server state vs client state
- [ ] Implement cache invalidation and optimistic updates
- [ ] Compare Redux Toolkit and Zustand for shared client state
- [ ] Use TanStack Query for server state, retries and pagination
- [ ] Design a feature-level state architecture for a large application

---

# 6. Next.js – App Router and Modern React Applications

**Coverage:** Piyush Garg playlist is a good Hindi starting point; current App Router behaviour must be checked in official docs.

### YouTube – Primary

1. [NextJS Master Course – Piyush Garg](https://www.youtube.com/playlist?list=PLinedj3B30sDP2CHN5P0lDD64yYZ0Nn4J)
2. [Piyush Garg – Master ReactJS playlist](https://www.youtube.com/playlist?list=PLinedj3B30sBm5wu3ixPRQ0gDqHJUlxQf) – choose App Router, data fetching, RSC and performance lessons.
3. Optional alternative: [Thapa Technical – Next.js 15 Hindi Course](https://sabaq.danixsoft.com/courses/nextjs-full-course-hindi-thapa-technical) – use as a Hindi supplementary course, not as the only source for current version details.

### Docs – Primary

- [Next.js Documentation](https://nextjs.org/docs)
- [Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Caching](https://nextjs.org/docs/app/getting-started/caching)

### Required practice

- [ ] Build an App Router application using Server and Client Components
- [ ] Implement loading, error and not-found states
- [ ] Implement data fetching, caching and revalidation
- [ ] Add authentication and protected routes
- [ ] Explain hydration, streaming and RSC boundaries
- [ ] Deploy and debug a production build

---

# 7. HTML and CSS – Advanced Frontend

**Coverage:** No dedicated advanced HTML/CSS playlist is included in the supplied core list. Use docs and implementation.

### Docs – Primary

- [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
- [MDN Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)

### Required practice

- [ ] Build responsive dashboard layouts using Grid and Flexbox
- [ ] Build modal, dropdown, table, tabs and form layouts without a UI library
- [ ] Implement design tokens, themes and responsive typography
- [ ] Debug stacking context, overflow, scroll and positioning issues
- [ ] Check semantic HTML and keyboard accessibility

---

# 8. Browser Internals and Web Platform

**Coverage:** Partial. Namaste JS helps with JS runtime/event loop; it is not a full browser architecture course.

### YouTube – Relevant existing videos

- [Event Loop – Namaste JS Ep. 15](https://www.youtube.com/watch?v=8zKuNo4ay8E)
- [V8 Architecture – Namaste JS Ep. 16](https://www.youtube.com/watch?v=2WJL19wDH68)
- [Network Performance – Chakde](https://www.youtube.com/watch?v=XSVkWiW-t4k)

### Docs – Primary

- [MDN Web Performance](https://developer.mozilla.org/en-US/docs/Web/Performance)
- [Chrome DevTools Performance Overview](https://developer.chrome.com/docs/devtools/performance/overview)
- [web.dev Learn Performance](https://web.dev/learn/performance)
- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)

### Required practice

- [ ] Inspect DOM, CSSOM and rendering behaviour
- [ ] Identify layout, paint and compositing work in DevTools
- [ ] Explain browser main thread vs Web Workers
- [ ] Inspect HTTP requests, caching and CORS failures
- [ ] Compare localStorage, sessionStorage, cookies and IndexedDB use cases

---

# 9. Frontend Performance Engineering

**Coverage:** Partial but useful starting videos in Chakde's performance playlist.

### YouTube – Primary

- [Frontend Performance Optimization – 3-video playlist](https://www.youtube.com/playlist?list=PL4CFloQ4GGWJvm26wp-G8tZPH8ftc3XqV)
- [Network Performance – Chakde](https://www.youtube.com/watch?v=XSVkWiW-t4k)
- [Asset Performance – Chakde](https://www.youtube.com/watch?v=9JDlZxR8gVw)
- [JavaScript Performance Optimization – Chakde](https://www.youtube.com/watch?v=I1b2XF8UJBs)

### Docs – Primary

- [web.dev – Web Vitals](https://web.dev/articles/vitals)
- [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/overview)
- [web.dev – Learn Performance](https://web.dev/learn/performance)

### Required practice

- [ ] Measure LCP, INP and CLS on a real app
- [ ] Analyse bundle size and remove unnecessary dependencies
- [ ] Implement code splitting and lazy loading
- [ ] Optimise images, fonts and network loading
- [ ] Use React Profiler to find avoidable renders
- [ ] Create a performance budget and verify it in CI

---

# 10. Frontend System Design and Architecture

**Coverage:** Strong starting coverage. Some videos overlap across Chakde playlists; avoid duplicate full viewing.

### YouTube – Primary

1. [Chakde System Design – 22-video playlist](https://www.youtube.com/playlist?list=PL4CFloQ4GGWICE0Tz6iXKfN3XWkXRlboU)
2. [Frontend HLD / LLD Interviews – 15-video playlist](https://www.youtube.com/playlist?list=PL4CFloQ4GGWJKu24kuizRUj9KiSO216Bj)
3. [Chakde Mock Interviews – 6-video playlist](https://www.youtube.com/playlist?list=PL4CFloQ4GGWIN7zbfV4BafKUS1JylFsVn)
4. [Chai aur System Design – 13-video playlist](https://www.youtube.com/playlist?list=PLu71SKxNbfoAUp_BWxZMAft2n81WDMIID)

### Exact videos to prioritise

- [Frontend System Design Interview](https://www.youtube.com/watch?v=QemIfzcEeMM)
- [Frontend System Design Components](https://www.youtube.com/watch?v=44mOnnt5pic)
- [Netflix Frontend System Design](https://www.youtube.com/watch?v=-Sn48geZruk)
- [Autocomplete / Typeahead Design](https://www.youtube.com/watch?v=IKRbWT6LqIY)
- [Configurable / Dynamic UI](https://www.youtube.com/watch?v=6z7ZXb4ntbE)
- [CodeSandbox System Design Part 1](https://www.youtube.com/watch?v=HnYduOVY470)
- [CodeSandbox System Design Part 2](https://www.youtube.com/watch?v=o5aoJlcS8Rc)
- [WhatsApp Frontend System Design](https://www.youtube.com/watch?v=3mi-Cah2PtM)
- [BookMyShow LLD / Machine Coding](https://www.youtube.com/watch?v=pBG3BAsWCug)
- [Frontend System Design Roadmap](https://www.youtube.com/watch?v=NVXM94zJ8Tk)
- [System Design Trade-offs](https://www.youtube.com/watch?v=EyzbgZdibNw)
- [Back-of-the-envelope Calculations](https://www.youtube.com/watch?v=Dc8uJTrGK9w)

### Required practice

- [ ] Design autocomplete/typeahead
- [ ] Design Netflix/YouTube-style frontend
- [ ] Design chat/messaging UI
- [ ] Design configurable/dynamic UI
- [ ] Design a whiteboard/collaboration application
- [ ] Design file upload and document processing
- [ ] Design frontend architecture for multiple teams
- [ ] Explain trade-offs, scale, caching, failure handling and accessibility

---

# 11. Testing and Code Quality

**Coverage:** Partial. The supplied Bruno Antunes playlist is the starting point; supplement it with official docs and E2E practice.

### YouTube – Primary

- [React.js Unit Testing and Integration Testing – Bruno Antunes](https://www.youtube.com/playlist?list=PLYSZyzpwBEWTBdbfStjqJSGaulqcHoNkT)

### Docs – Primary

- [Vitest](https://vitest.dev/guide/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Mock Service Worker](https://mswjs.io/docs/)
- [Playwright](https://playwright.dev/docs/intro)

### Required practice

- [ ] Unit-test utility functions and custom Hooks
- [ ] Test loading, success, error and empty UI states
- [ ] Mock API calls using MSW
- [ ] Test keyboard and accessibility behaviour
- [ ] Write E2E tests for core user journeys
- [ ] Run tests in GitHub Actions CI

---

# 12. Accessibility – A11y / WCAG

**Coverage:** Good dedicated playlist coverage; still perform manual testing.

### YouTube – Primary

- [Web Accessibility Testing from Zero to PRO – Skills Singh](https://www.youtube.com/playlist?list=PLsvet3tE97XcMTCT6U_tZKkGYIn0qeRuD)
- Optional shorter resource: [Web Accessibility Training for Beginners – Silktide](https://www.youtube.com/playlist?list=PLWSYD-KxdDxsgf16rlLlotPHo2LLo0EGr)

### Docs – Primary

- [W3C WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [WAI Tutorials](https://www.w3.org/WAI/tutorials/)
- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)

### Required practice

- [ ] Keyboard-only test a complete application
- [ ] Test focus trap and focus restoration in dialogs
- [ ] Test forms with accessible labels and errors
- [ ] Run axe and Lighthouse
- [ ] Test at least one workflow with a screen reader

---

# 13. Frontend Security

**Coverage:** No dedicated reliable security playlist is included in the supplied list. Make this docs-first.

### Docs – Primary

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [MDN Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)
- [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

### Required practice

- [ ] Demonstrate and prevent XSS in a safe local example
- [ ] Explain CSRF and secure cookie attributes
- [ ] Configure and understand CSP
- [ ] Explain OAuth/OIDC at frontend integration level
- [ ] Secure file upload and user-provided URLs
- [ ] Audit dependencies and secrets handling
- [ ] Review a React app for unsafe HTML and token storage risks

---

# 14. DSA – JavaScript

**Coverage:** Existing array/string/tree playlists are partial; add a broad JavaScript DSA course and focused advanced patterns.

### YouTube – Primary

- [Chai aur Leetcode – Arrays](https://www.youtube.com/playlist?list=PLWQxOn2Nap14)
- [Chai aur Leetcode – Strings](https://www.youtube.com/playlist?list=PLXRa5AWZNtlg)
- [Chai aur Leetcode – Trees](https://www.youtube.com/playlist?list=PLFMaHJfgGG1A)
- [Abdul Bari – Algorithms](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O) – use selectively for algorithm theory.
- [Mohit Decodes – Complete DSA Course in JavaScript (10 hours, Hindi)](https://www.youtube.com/watch?v=_Jgqu0JHrDM)
  - The video description lists complexity, arrays, strings, two pointers, sliding window, prefix sum, stack, queue, linked list, binary search, sorting, trees, graphs, BFS/DFS, greedy, backtracking and DP.

### Focused advanced playlists

- [Striver – Graph Series](https://www.youtube.com/playlist?list=PLgUwDviBIf0oE3gA41TKO2H5bHpPd7fzn)
- [Striver – Dynamic Programming](https://www.youtube.com/playlist?list=PLgUwDviBIf0qUlt5H_kiKYaNSqJ81PMMY)
- [Aditya Verma – Heap](https://www.youtube.com/playlist?list=PL_z_8CaSLPWdtY9W22VjnPxG30CXNZpI9)
- [Aditya Verma – Sliding Window](https://www.youtube.com/playlist?list=PL_z_8CaSLPWeM8BDJmIYDaoQ5zuwyxnfj)

### Required practice

Solve problems in JavaScript, not only watch solutions. Cover arrays, strings, hash maps, stack/queue, linked lists, trees, graphs, heaps, binary search, sliding window, recursion/backtracking and basic DP.

---

# 15. Machine Coding – Frontend

**Coverage:** Mock videos help with approach, but they do not replace independent implementation.

### YouTube – Primary

- [Chakde Mock Interviews](https://www.youtube.com/playlist?list=PL4CFloQ4GGWIN7zbfV4BafKUS1JylFsVn)
- [Chakde Frontend Interviews – Season 2](https://www.youtube.com/playlist?list=PL4CFloQ4GGWIXCJJHwT6FPb5yVZcybuQW)
- [Chakde Frontend Interviews – Season 1](https://www.youtube.com/playlist?list=PL4CFloQ4GGWI15pvWkG8F5hM5iBX7ZM5U)

### Technology mapping

| Problem | Implementation stack |
|---|---|
| Debounce, throttle, Promise, polyfills | Plain JavaScript / TypeScript |
| Event Emitter, LRU Cache, concurrency limiter | Plain JavaScript / TypeScript |
| DSA problems | JavaScript |
| Autocomplete / Typeahead | React + TypeScript |
| Data Table / Data Grid | React + TypeScript |
| Infinite Scroll / Virtualized List | React + TypeScript |
| Nested Comments / File Explorer | React + TypeScript |
| Modal / Tabs / Accordion | React + TypeScript |
| Multi-step Form / Form Builder | React + TypeScript |
| File Upload / Drag and Drop | React + TypeScript |
| Toast / Notification System | React + TypeScript |
| Calendar / Date Picker | React + TypeScript |
| Kanban Board | React + TypeScript |
| Undo / Redo | React + TypeScript |
| AI Chat UI | React + TypeScript + AI SDK |

### Required practice standard

For each UI problem, implement requirements clarification, component design, state model, API integration, loading/error/empty states, edge cases, accessibility, responsive behaviour, tests and performance considerations. Do at least one timed 45–60 minute implementation for interview readiness.

---

# 16. Tooling, Build and DevOps

**Coverage:** Partial in current playlists. Use official docs and a small project pipeline.

### Docs – Primary

- [Vite Guide](https://vite.dev/guide/)
- [Webpack Concepts](https://webpack.js.org/concepts/)
- [Babel Documentation](https://babeljs.io/docs/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [npm Documentation](https://docs.npmjs.com/)

### Required practice

- [ ] Configure lint, typecheck, unit tests and build in CI
- [ ] Create development/staging/production environment configuration
- [ ] Build and deploy a Dockerized frontend or frontend-serving setup
- [ ] Analyse bundle and configure code splitting
- [ ] Demonstrate rollback and feature-flag strategy

---

# 17. Observability and Production Engineering

**Coverage:** No full playlist in the supplied library. Docs and a working integration are required.

### Docs – Primary

- [web.dev Web Vitals](https://web.dev/articles/vitals)
- [Sentry Documentation](https://docs.sentry.io/)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/)

### Required practice

- [ ] Integrate frontend error tracking in a sample app
- [ ] Capture release/environment information
- [ ] Monitor Core Web Vitals
- [ ] Create a basic dashboard and alert
- [ ] Reproduce and debug a production-style error
- [ ] Write a root-cause analysis (RCA)

---

# 18. Engineering Leadership and Interview Communication

**Coverage:** Technical mock interviews are useful, but leadership capability mainly comes from your real project examples. There is no single playlist that can substitute for this.

### YouTube – Supporting

- [Chakde Mock Interviews](https://www.youtube.com/playlist?list=PL4CFloQ4GGWIN7zbfV4BafKUS1JylFsVn)
- [Chakde Frontend Interviews – Season 1](https://www.youtube.com/playlist?list=PL4CFloQ4GGWI15pvWkG8F5hM5iBX7ZM5U)
- [Chakde Frontend Interviews – Season 2](https://www.youtube.com/playlist?list=PL4CFloQ4GGWIXCJJHwT6FPb5yVZcybuQW)

### Required preparation

- [ ] Prepare a story about an architecture decision and its trade-offs
- [ ] Prepare a story about a production incident and RCA
- [ ] Prepare a story about performance improvement with measurable impact
- [ ] Prepare a story about mentoring/delegation
- [ ] Prepare a story about technical disagreement and resolution
- [ ] Prepare a story about legacy migration/technical debt
- [ ] Prepare estimation, prioritization and stakeholder communication examples
- [ ] Practise STAR answers in clear spoken English

---

# 19. AI Engineering, OpenAI, LLM and RAG

**Coverage:** Not covered by the supplied core frontend playlists. Treat this as a separate learning track. Prefer official docs for APIs; use Hindi videos for conceptual explanation.

## 19.1 LLM and AI Fundamentals

### Docs – Primary

- [OpenAI API Documentation](https://developers.openai.com/api/docs)
- [OpenAI Responses Overview](https://developers.openai.com/api/reference/responses/overview)

### YouTube – Hindi supplementary

- [OpenAI Academy – How to Build AI Agents (Hindi/India learning content)](https://academy.openai.com/public/clubs/india-gkubq/content?category=video)

### Required practice

- [ ] Understand tokens, context window, embeddings, hallucination and model trade-offs
- [ ] Compare latency, quality and cost for two model options
- [ ] Write prompts with clear output requirements and test cases

## 19.2 OpenAI API Integration

### Docs – Primary

- [Responses API](https://developers.openai.com/api/reference/responses/overview)
- [Migrate to Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses)
- [Using Tools](https://developers.openai.com/api/docs/guides/tools)
- [File Search](https://developers.openai.com/api/docs/guides/tools-file-search)

### Required practice

- [ ] Create a server-side endpoint that calls the Responses API
- [ ] Stream a response to a React UI
- [ ] Validate structured output using Zod
- [ ] Implement tool/function calling with server-side validation
- [ ] Handle rate limits, timeouts, retries and request cancellation
- [ ] Keep API keys out of browser/client bundles

## 19.3 RAG – Retrieval Augmented Generation

### YouTube – Hindi concept course

- [Complete RAG Course in Hindi – TechSimPlus Learnings](https://www.youtube.com/watch?v=Td8CndphDOY)
  - Covers ingestion, chunking, embeddings, cosine similarity, Qdrant, hybrid search, reranking, query transformation and agentic RAG.
  - **Important:** This course uses Python/Streamlit. Use it to understand RAG concepts, not as a direct React/TypeScript implementation template.

- [RAG Ingestion Pipeline in Hindi – Console Flare](https://www.youtube.com/watch?v=3pT9sOBwV1U)
  - Covers document loading, parsing, chunking, embeddings and Pinecone. Also Python/LangChain oriented.

### Docs – Primary

- [OpenAI File Search](https://developers.openai.com/api/docs/guides/tools-file-search)
- [Vercel AI SDK](https://ai-sdk.dev/docs)
- [Vercel AI Gateway Embeddings / RAG overview](https://vercel.com/docs/ai-gateway/modalities/embeddings)
- [Pinecone Documentation](https://docs.pinecone.io/)
- [pgvector](https://github.com/pgvector/pgvector)

### Required practice

- [ ] Build document ingestion for PDF/text files
- [ ] Implement chunking and metadata storage
- [ ] Generate embeddings and store vectors
- [ ] Implement semantic retrieval and top-K search
- [ ] Add metadata filtering and source references
- [ ] Generate grounded answers with citations
- [ ] Test retrieval relevance and answer faithfulness
- [ ] Handle document updates, access control and deletion

## 19.4 AI Agents, Tool Calling and MCP

### Docs – Primary

- [OpenAI Tools Guide](https://developers.openai.com/api/docs/guides/tools)
- [OpenAI Agents SDK – JavaScript/TypeScript](https://github.com/openai/openai-agents-js)
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/docs)
- [Vercel AI SDK](https://ai-sdk.dev/docs)

### Required practice

- [ ] Create a small agent with one read-only tool
- [ ] Validate tool arguments on the server
- [ ] Add human approval before a sensitive action
- [ ] Implement tool timeout and failure handling
- [ ] Build a simple MCP server and connect a client
- [ ] Log tool calls and evaluate success/failure

## 19.5 React + AI SDK

### Docs – Primary

- [Vercel AI SDK Introduction](https://ai-sdk.dev/docs/introduction)
- [Vercel AI SDK Documentation](https://ai-sdk.dev/docs)

### Required practice

- [ ] Build streaming AI chat with React and TypeScript
- [ ] Add conversation history and message retry
- [ ] Add stop/cancel generation
- [ ] Render Markdown and code safely
- [ ] Add file upload and document Q&A
- [ ] Add structured UI output validated with Zod
- [ ] Add tool-call status and human approval UI
- [ ] Add cost, latency and error instrumentation

## 19.6 AI Security and Evaluation

- [ ] Prompt injection and indirect prompt injection
- [ ] Untrusted document handling
- [ ] PII and sensitive-data handling
- [ ] Secure tool permission boundaries
- [ ] Output validation and safe rendering
- [ ] Hallucination mitigation and grounded citations
- [ ] Token/cost limits and rate limiting
- [ ] Prompt versioning and regression tests
- [ ] LLM and RAG evaluation datasets
- [ ] Human feedback and quality monitoring

---

# 20. AI Practical Projects

Build these progressively with React + TypeScript + Next.js and an LLM API.

| Project | Main concepts |
|---|---|
| [ ] Streaming AI Chatbot | Responses API, streaming, React UI |
| [ ] ChatGPT-like Chat Interface | conversation state, cancel/retry, message UX |
| [ ] PDF Chat Application | ingestion, embeddings, retrieval, citations |
| [ ] Enterprise Knowledge Base Chat | RAG, vector DB, access control |
| [ ] AI-powered Search | embeddings, semantic search |
| [ ] AI Resume Analyzer | structured outputs, schema validation |
| [ ] AI Support Assistant | tool calling, human approval |
| [ ] AI Dashboard | function calling and charts |
| [ ] AI Form Generator | structured output and React forms |
| [ ] AI Code Explainer | LLM, streaming, safe code rendering |
| [ ] Multi-document Q&A | RAG, metadata filtering, citations |
| [ ] AI Agent with Approval | agent loop, tool permissions, human-in-the-loop |

---

# 21. Recommended Study Order

1. JavaScript – Namaste JS first; Piyush Garg for advanced interview coding.
2. TypeScript – Chai aur Code for the base; Mohit Decodes advanced sections; TypeScript Handbook for gaps.
3. React – Chai aur React selected internals; React docs for modern rendering and Hooks.
4. State Management – Redux Toolkit, Zustand and TanStack Query through docs and implementation.
5. Browser, HTML/CSS and Performance – docs-first plus DevTools exercises.
6. Next.js – Piyush Garg playlist plus current official App Router docs.
7. System Design – Chakde playlist, HLD/LLD and whiteboarding practice.
8. Testing, Security and Accessibility – focused playlists plus official references.
9. DSA – JavaScript DSA course plus focused Graph/Heap/DP practice.
10. Machine Coding – timed React + TypeScript implementations.
11. Tooling, DevOps and Observability – build a CI/CD and monitoring pipeline.
12. AI Engineering – OpenAI API, AI SDK, RAG and one tool-using agent.
13. Leadership and Mock Interviews – real project stories and repeated mocks.

# 22. Mastery Criteria

For every P0 topic:

1. **Explain:** explain it without notes.
2. **Implement:** write working code independently.
3. **Debug:** identify edge cases and failure scenarios.
4. **Design:** choose an appropriate enterprise-level solution.
5. **Defend:** explain decisions, trade-offs and alternatives in an interview.

For P1 topics, aim for practical implementation and architecture-level understanding. For P2 topics, understand the purpose, major concepts and integration points.

---

# 23. Important Rules – Avoid Wasting Study Time

- Do not watch every playlist from beginning to end if you already know the topic.
- Do not count a topic as complete just because a video was watched.
- Use one primary explanation per concept; use a second resource only for a difficult concept or a different interview perspective.
- Prefer official documentation for API behaviour, current framework features, security and production configuration.
- For every major topic, build something, test it and explain the trade-offs aloud.
- Review YouTube playlist contents before starting because creators can add, remove or reorder videos.
- Maintain a separate list of weak topics discovered during mock interviews.

**Final goal:** Become a Lead Frontend Engineer who can design scalable frontend systems, make architecture decisions, own performance and quality, solve production problems, lead engineers and build AI-enabled product features responsibly.

**Document type:** Master Syllabus + Resource Map  
**Last reviewed:** December 31, 2026
