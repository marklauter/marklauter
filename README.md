# [Mark Lauter](https://www.linkedin.com/in/marklauter/)

Software Architect II at [Insight](https://www.insight.com/), with a focus on distributed systems engineering and security.

## [Dzong Labs](https://github.com/dzong-labs)

Access control services and the pieces they depend on, written in Rust.

- [Sungma](https://github.com/dzong-labs/Sungma) is a relationship-based access control (ReBAC) system. Multi-version storage allows point in time playback, access verdict expansion, and full-trace auditing.
- [Shinje](https://github.com/dzong-labs/Shinje) is a risk-adaptive access control (RAdAC) system that pairs with Sungma. UEBA consumes Sungma's access and change events to build realtime risk profiles.
- [Tsong](https://github.com/dzong-labs/tsong) is an RFC 8693 token exchange API gateway for centralizing access-token validation: services trust a single issuer, best practices enforced in one place, and impossible to bypass when properly installed.
- [Bounded-clock](https://github.com/dzong-labs/bounded-clock) is a clock whose readings bound the actual time. Sungma uses it to order writes.

### Recent work in the last quarter of 2026

- Lean proofs of the NTP-based bounded clock
- Lean proofs of the ACL check service
- Lean proofs of the Sungma theory description language (TDL)
- Bytecode compiler and interpreter for TDL
- Refactor of the multi-version data store

## [MSL Armory](https://github.com/msl-armory)

.NET packages, published on [NuGet](https://www.nuget.org/profiles/mlauter), and a bash test runner.

- [Plumber](https://github.com/msl-armory/plumber) is a middleware pipeline library for projects that run without a host, such as console apps, AWS Lambdas and queue consumers.
- [DynamoDbLite](https://github.com/msl-armory/DynamoDbLite) is an in-process DynamoDB client backed by SQLite, for development and tests without AWS.
- [Lexi](https://github.com/msl-armory/lexi) is a zero-allocation lexer.
- [Pool](https://github.com/msl-armory/pool) is a thread-safe object pool for connections, clients and other expensive instances.
- [Results](https://github.com/msl-armory/result) is a `Result<T>` type that models domain failure as a value.
- [ValueTypes](https://github.com/msl-armory/value-type) is a set of contracts for strongly typed wrappers around primitives.
- [Crucible](https://github.com/msl-armory/crucible) is a single-file bash test runner.

### Recent work in the last quarter of 2026

- DFA lexer with Hopcroft minimization in Lexi 5.0
- DynamoDB validation parity in DynamoDbLite 3.0
- NuGet trusted publishing and locked dependencies across all packages

---

Fun fact: I first interacted with a computer via a [Teletype Model 37](https://www.youtube.com/watch?v=MikoF6KZjm0). I have no idea where the actual computer was located. We played [Star Trek](https://makinggamesbyyear.itch.io/star-trek-1971). The Model 37 laboriously printed every screen refresh. Bang, shake, rumble, shake, rumble, pop, beep! It shook the whole room. It was the most amazing thing I had ever seen.
