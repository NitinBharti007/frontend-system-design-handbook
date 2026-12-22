# Common mistakes and corrections

| Mistake | Better answer |
| --- | --- |
| FR, NFR and constraints mixed together | User capability vs quality objective vs external limit; record assumptions explicitly |
| Questions presented as assumptions | Clarify first; record a qualified answer for estimation |
| SLI rounded to an incorrect value | Compute eligible successes / total and keep exact precision; 19,970 / 20,000 = 99.85% |
| 50 × 2 KB called 0.01 MB | Correct decimal value: 100 KB = 0.1 MB |
| Percentage given without absolute budget excess | Report both excess KB and percentage using the original budget |
| Increasing a non-bottleneck layer first | Evaluate end-to-end flow and measured limiting resource |
| Virtualization will reduce all data memory | It reduces mounted rendering; data must also be bounded or evicted to reduce retention |
| TypeScript annotation validates JSON | Decode unknown and runtime-validate external payloads and domain rules |
| Shared UI depends on feature stores | Generic shared layer must not depend on business module internals |
| Public index.ts makes other file imports impossible | Enforce cross-feature imports with static rules/review; TypeScript alone does not |
| Deep clone everything | Prefer targeted immutable updates and structural sharing; updates can still be O(n) |
| Global store contains everything | Assign ownership, lifecycle and appropriate state tool; derive totals instead of copying |
| Quantity increase always appends product | Merge same identity, enforce limits on client and server |
| Timeout means the server rejected write | Outcome unknown; reconcile or safe idempotent retry |
| Payment success shown optimistically | Confirm from authoritative backend; prevent double charge |
| UI checks guarantee authorization | Server checks every protected operation; scope private caches |
| Highest arrival time means newest entity | Prefer authoritative version or ordering; define conflict policy |
| Renaming DTO field is harmless | Expand–migrate–contract; tests for old/new shape |
| All advanced features must be built by deadline | Build critical slice and separate labs; honestly record unverified topics |

Other pending areas will be added after hands-on learning: cache headers, rendering strategy, realtime resume, offline conflict, media upload, security, accessibility and production diagnostics.
