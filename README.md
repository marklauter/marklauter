# [Mark Lauter](https://www.linkedin.com/in/marklauter/)

Software Architect II at [Insight](https://www.insight.com/), with a focus on distributed systems engineering and security.

## [Dzong Labs](https://github.com/dzong-labs)

Access control services and the pieces they depend on, written in Rust.

- [Sungma](https://github.com/dzong-labs/Sungma) is a relationship-based access control (ReBAC) service modeled on Google's Zanzibar. You give it relationships, such as "Alice is in engineering" and "engineering can view this folder", and it works out whether Alice can open a file inside. When the answer is yes, it shows the chain of relationships behind it. Each decision is recorded with the point in time it was made at, so you can replay it later and see why access was granted, even if the permissions have changed since.
- [Tsong](https://github.com/dzong-labs/tsong) is an API gateway and RFC 8693 token exchange issuer. It validates tokens from many identity providers and replaces each with one it signs, so services trust a single issuer.
- [Bounded-clock](https://github.com/dzong-labs/bounded-clock) is a clock whose readings bound the actual time. Sungma uses it to order writes.
- [Shinje](https://github.com/dzong-labs/Shinje) is a risk-adaptive access control (RAdAC) system, in design. It will use behavior analytics to score each request's risk.

### Recent work, December 2026

- **Splitting up Sungma.** Its [Check service](https://github.com/dzong-labs/sungma-check), [Write service](https://github.com/dzong-labs/sungma-write) and [namespace language](https://github.com/dzong-labs/sungma-lang) are moving into their own repositories. The language now compiles rewrite rules to bytecode, which Check's new evaluator reads.
- **Proving what tests can't cover.** We state each component's guarantees and assumptions, then prove them in [Lean](https://lean-lang.org/). So far that includes the clock's bounds, the rewrite compiler and a reference evaluator that the Rust one is tested against.
- **Ordering concurrent writes.** Sungma's writes all compete for one head revision, which limits how many writers it can carry. We're working out how to order them by the clock instead.
- **Trusting the clock.** Bounded-clock had its first release. It asks NTP servers directly, and accounts for drift, leap seconds and suspended machines.

## [MSL Armory](https://github.com/msl-armory)

.NET packages, published on [NuGet](https://www.nuget.org/profiles/mlauter), and a bash test runner.

- [Plumber](https://github.com/msl-armory/plumber): middleware pipelines for projects that run without a host, such as console apps, AWS Lambdas and queue consumers.
- [DynamoDbLite](https://github.com/msl-armory/DynamoDbLite): an in-process DynamoDB client backed by SQLite, for development and tests without AWS.
- [Lexi](https://github.com/msl-armory/lexi): a zero-allocation lexer.
- [Pool](https://github.com/msl-armory/pool): a thread-safe object pool for connections, clients and other expensive instances.
- [Results](https://github.com/msl-armory/result): a `Result<T>` type that models domain failure as a value.
- [ValueTypes](https://github.com/msl-armory/value-type): contracts for strongly typed wrappers around primitives.
- [Crucible](https://github.com/msl-armory/crucible): a single-file bash test runner.

### Recent work, December 2026

- **Matching DynamoDB's behavior.** DynamoDbLite 3.0 validates items and requests more like the real service does, so tests that pass locally are less likely to fail on AWS. The open issues track the remaining differences.
- **A faster way to match tokens.** Lexi 5.0 adds `DfaLexer`, which compiles a whole vocabulary into one minimized state machine.
- **Securing the supply chain.** The packages now publish to NuGet through trusted publishing, with locked dependencies and weekly releases when a shipped dependency updates.

---

Fun fact: I first interacted with a computer via a [Teletype Model 37](https://www.youtube.com/watch?v=MikoF6KZjm0). I have no idea where the actual computer was located. We played [Star Trek](https://makinggamesbyyear.itch.io/star-trek-1971). The Model 37 laboriously printed every screen refresh. Bang, shake, rumble, shake, rumble, pop, beep! It shook the whole room. It was the most amazing thing I had ever seen.
