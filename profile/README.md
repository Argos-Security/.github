# Argos Security

Backend security middleware: client SDKs send events to `POST /api/v1/ingest` under the v2 event contract and return an `ALLOW` or `BLOCK` verdict. BLOCK is enforced as HTTP 403 before the application handler runs.

9 client SDKs across 11 public MIT repositories (the 9 SDKs, the integration suite, and a runnable Express demonstration). Packages: 20 published packages across 7 registries. The integration matrix has 43 rows: 31 verified and 33 CI-executed.

## How a request flows

```mermaid
flowchart LR
  A["Client request"] --> B["Argos Middleware<br/>TTL blocklist cache · OpenAPI /api/v1/spec validator · circuit breaker"]
  B --> C["POST /api/v1/ingest<br/>v2 event contract · X-API-Key · X-Environment-ID"]
  C --> D{"Verdict"}
  D -->|"ALLOW"| E["Handler runs"]
  D -->|"BLOCK · HTTP 403"| F["Handler does not run"]
```

Notes:

- Every ingest call carries the API key and environment id. The contract uses no `Authorization` header.
- The verdict returns an anomaly score and a reason, and is surfaced by each SDK as a verdict, not an exception.
- The blocklist has a bounded per-process TTL cache in front of it, with immediate invalidation on block and unblock, and an optional automatic block on a BLOCK verdict.
- Each SDK fetches the OpenAPI document at startup (`/api/v1/spec`) and stamps each event with an advisory validation result: unknown route, missing parameter, invalid body, or type mismatch, each with a severity.

## SDKs

| Language | Repo | Package / Registry | Frameworks | CI | MIT |
|---|---|---|---|---|---|
| Python | `argus-py` | [`argos-python`](https://pypi.org/project/argos-python/) · PyPI | FastAPI, Starlette, Flask, Django | Part of 43-row suite † | MIT |
| Go | `argus-go` | `argus-go` · Go module proxy | Gin, Echo, Fiber, Chi, net/http | Part of 43-row suite † | MIT |
| TypeScript / JS | `argus-ts` | [`@argossecops/argos-sdk`](https://www.npmjs.com/package/@argossecops/argos-sdk) · npm | Express, Fastify, Koa, Next.js, Supabase | Part of 43-row suite † | MIT |
| PHP | `argus-php` | [`argossecops/argos-sdk`](https://packagist.org/packages/argossecops/argos-sdk) · Packagist | Laravel, WordPress, plain PHP | Part of 43-row suite † | MIT |
| Java | `argos-java` | `com.argossecops:argos-java` · GitHub Packages | Servlet, Spring WebMVC | Part of 43-row suite † | MIT |
| C# / .NET | `argos-CSharp` | `Argos.Sdk` (4 packages) | ASP.NET Core, Azure Functions, Web API | Part of 43-row suite † | MIT |
| Rust | `argos-rs` | [`argossecops-sdk`](https://crates.io/crates/argossecops-sdk) · crates.io | Actix-web, Axum, Rocket, Warp, Tide, Loco, Poem, Salvo | Part of 43-row suite † | MIT |
| Ruby | `argos-ruby` | [`argos-sdk`](https://rubygems.org/gems/argos-sdk) · RubyGems | Rack middleware for Rails, Sinatra, Hanami, Roda, Cuba, Grape; Railtie for zero-config Rails | Part of 43-row suite † | MIT |
| Dart | `argos-dart` | [`argos_sdk`](https://pub.dev/packages/argos_sdk) · pub.dev | Shelf, Dart Frog, Conduit, Alfred, Serverpod, Appwrite, Firebase Functions | Part of 43-row suite † | MIT |

† The 43-row matrix is one shared suite, not a per-row count to be summed: 31 rows are verified and 33 rows are CI-executed (31 verified, plus one build-only row and one approximation row); the remaining 10 rows are reference-only. Repo names are the integration matrix `sdk_repo` values: `argus-go`, `argus-ts`, `argus-py`, `argus-php`, `argos-ruby`, `argos-rs`, `argos-CSharp`, `argos-dart`, `argos-java`.

## Hermetic CI — 43 rows, 31 verified, 33 CI-executed

The integration suite holds one runnable demo per language/framework combination behind a hermetic mock backend. One runner asserts three routes, sends the same cross-site scripting payload to each, and requires a 403 with the SDK's verdict header. It then asks the mock backend how many ingest calls it saw.

That count is the check that matters: a demo cannot pass by bypassing the SDK, because the pass condition includes ingest calls recorded by the mock, not only the 403 seen by the client. Of the 43 matrix rows, 31 are verified and 33 are CI-executed end to end (the 31 verified rows, plus one build-only row and one approximation row); the other 10 rows are reference-only. The coverage matrix is generated from the harness manifest, and a check fails the build if any listed row did not execute.

## Express demo

A runnable Express demonstration is one of the 11 public repositories. It shows a SQL injection attempt, a script payload, and a path traversal stopped before the vulnerable handler.

Run it with:

```bash
npm install && npm run demo
```

## Links

- Site: https://argossecops.com
- Organization: https://github.com/argos-security
- Portfolio: https://sifr.is-a.dev
- Contact: Mohamedabdullahsalahi@gmail.com
