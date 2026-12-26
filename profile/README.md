# Argos SecOps

Argos SecOps is an application security platform that inspects HTTP requests at runtime. Language SDKs wrap existing web frameworks, send each request event to the Argos ingestion API, and enforce the returned verdict: `BLOCK` becomes an HTTP 403 before the application handler runs.

Website: https://argossecops.com

## SDKs

| Language | Repository | Package | Registry |
|---|---|---|---|
| Python | [argus-py](https://github.com/Argos-Security/argus-py) | [`argos-python`](https://pypi.org/project/argos-python/) | PyPI |
| Go | [argus-go](https://github.com/Argos-Security/argus-go) | [github.com/Argos-Security/argus-go](https://pkg.go.dev/github.com/Argos-Security/argus-go) | Go module proxy |
| TypeScript / JavaScript | [argus-ts](https://github.com/Argos-Security/argus-ts) | [`@argossecops/argos-sdk`](https://www.npmjs.com/package/@argossecops/argos-sdk) | npm |
| PHP | [argus-php](https://github.com/Argos-Security/argus-php) | [`argossecops/argos-sdk`](https://packagist.org/packages/argossecops/argos-sdk) | Packagist |
| Java | [argos-java](https://github.com/Argos-Security/argos-java) | `com.argossecops:argos-java` | build locally, Maven Central release pending |
| C# / .NET | [argos-CSharp](https://github.com/Argos-Security/argos-CSharp) | `Argos.Sdk` | build locally, NuGet release pending |
| Rust | [argos-rs](https://github.com/Argos-Security/argos-rs) | [`argossecops-sdk`](https://crates.io/crates/argossecops-sdk) | crates.io |
| Ruby | [argos-ruby](https://github.com/Argos-Security/argos-ruby) | [`argos-sdk`](https://rubygems.org/gems/argos-sdk) | RubyGems |
| Dart | [argos-dart](https://github.com/Argos-Security/argos-dart) | [`argos_sdk`](https://pub.dev/packages/argos_sdk) | pub.dev |

## What the SDKs provide

- Framework middleware across the supported stacks, from Express, FastAPI, Gin and Laravel to Rack, Axum, Spring and ASP.NET Core.
- Blocklist checks with a local cache, so known bad clients can be rejected without a network round trip.
- Optional OpenAPI request validation that flags unknown routes, missing parameters, invalid bodies and type mismatches.
- Verdicts surfaced as an allow or block decision with an anomaly score and a reason, never as an unhandled exception.

## More repositories

- [SDKs-tests](https://github.com/Argos-Security/SDKs-tests): integration suite that runs one demo per language and framework combination against a local mock backend.
- [argos-ts-test](https://github.com/Argos-Security/argos-ts-test): runnable Express demo that shows SQL injection, script injection and path traversal stopped before the vulnerable handler runs.

## Links

- Website: https://argossecops.com
- Maintained by Mohamed Abdullah Salahi: https://salahi.dev
