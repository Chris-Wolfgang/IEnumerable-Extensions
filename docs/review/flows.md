# Review flow map — IEnumerable-Extensions

The thorough code review (`claude-sessions/standards/code-review.md`) uses this map. A **file pass** reads every file. A **flow pass** traces each flow below end to end, through every file it crosses, and checks the invariants listed against it. When a reviewer finds a flow that is missing, they add it here in the ledger PR.

IEnumerable-Extensions is one library, `Wolfgang.Extensions.IEnumerable`: a single static class, `IEnumerableExtensions`, with helpers over `IEnumerable<T>`. They fall into three kinds: eager terminal calls (`ForEach`, `IsEmpty`, `IsNullOrEmpty`, `None`), lazy pass-through iterators (`Do`, `ToEnumerable`), and buffering calls that return iterators (`Shuffle`, `Partition`). `Shuffle` and `ToEnumerable` return opaque compiler-generated iterators by design (ADR 0002). The map describes `main` as it is now. Skipped as binary: `assets/icon.ico`, `assets/icon.png`, `docfx_project/apple-touch-icon.png`, `docfx_project/favicon.ico` (image files, counted in area 1 with 0 lines).

## Areas

A file belongs to the first area whose pattern it matches.

| # | Area | Paths | Files | Lines (approx.) |
|---|---|---|---|---|
| 1 | src-docs | `src/`, `examples/`, `samples/`, `benchmarks/`, `docs/`, `docfx_project/`, `changelog/`, `assets/`, root `*.md`, `LICENSE` | 76 | 5.1k |
| 2 | tests | `tests/` (unit, `Tests.Aot`, `Tests.DocExamples`) | 20 | 2.8k |
| 3 | ci-build | `.github/`, `scripts/`, `.githooks/`, `.config/`, and the root build and config files (`Directory.Build.*`, `.editorconfig`, `.globalconfig`, `BannedSymbols.txt`, `global.json`, `*.slnx`, `coverlet.runsettings`, `.gitleaks*`, `.semgrepignore`, `.gitattributes`, `.gitignore`, `.template-version`) | 70 | 15.3k (about 1.2k of it is the uv-compiled lock files in `.github/requirements/`) |

## Invariants

| Id | Name | Meaning |
|---|---|---|
| I1 | arg-validation | Every method except `IsNullOrEmpty` throws `ArgumentNullException` with the right parameter name for a null `source`, `action` or `predicate`; `Partition` throws `ArgumentOutOfRangeException` for `partitionCount < 1`. For the lazy methods (`Do`, `ToEnumerable`) the checks run eagerly at the call, not on first `MoveNext`. `IsNullOrEmpty(null)` returns `true`. |
| I2 | deferred-execution | `Do` and `ToEnumerable` do not touch the source until enumerated, enumerate it once per enumeration of the result, and run `action` once per yielded item, in order. Re-enumerating the result re-enumerates the source. |
| I3 | single-enumeration | Eager and buffering methods (`ForEach`, `IsEmpty`, `None`, `Shuffle`, `Partition`) enumerate the source at most once. `IsEmpty` / `IsNullOrEmpty` / `None()` read `ICollection<T>.Count` when available and otherwise pull at most one element; `None(predicate)` stops at the first match. |
| I4 | fast-path-parity | Each type fast path (`List<T>.ForEach`, `ICollection<T>.Count`, `Array.Copy` / `CopyTo` in `Shuffle`) gives exactly the result of the generic path, including exception behaviour when the collection is mutated during `ForEach`. |
| I5 | opaque-results | `Shuffle`, `ToEnumerable`, `Do` and each `Partition` element return a `yield` iterator, never the source or the internal buffer, so a caller cannot cast back and mutate (ADR 0002 records this for `Shuffle` and `ToEnumerable`). `Partition` returns a read-only list. |
| I6 | shuffle-quality | `Shuffle` is an unbiased Fisher-Yates over a copy of the source; the source is never reordered. The random source is `Random.Shared` on net6.0+ and a per-thread, crypto-seeded `Random` below, so concurrent calls are safe. |
| I7 | partition-shape | `Partition(n)` returns exactly `n` partitions; items are dealt round-robin, so partition sizes differ by at most one and order within a partition follows the source. |
| I8 | api-stability | Every public-surface change is tracked in `PublicAPI.Shipped.txt` / `PublicAPI.Unshipped.txt`, stays compatible with the package-validation baseline (`PackageValidationBaselineVersion`), and keeps `AssemblyVersion` at 1.0.0.0 (ADR 0001). The namespace mirrors the BCL type (ADR 0003). |
| I9 | tfm-aot-parity | Behaviour is the same on every target framework (net462 through net11.0), including the `#if NET6_0_OR_GREATER` random source split. The package is `IsAotCompatible` / `IsTrimmable` and `Tests.Aot` proves it. Banned symbols hold. |
| I10 | docs-match | XML doc examples, README, docfx pages, `benchmarks/README.md` and the per-method `examples/` projects describe current behaviour (`Tests.DocExamples` checks the doc examples). |
| I11 | fail-closed | A CI or release gate that cannot evaluate fails instead of passing. Floors (coverage, mutation, benchmark baselines) read real results. |

## Flows

| Id | Flow | Path | Invariants |
|---|---|---|---|
| F1 | Eager iteration | `IEnumerableExtensions.ForEach` → null checks → `List<T>.ForEach` fast path / `foreach` + `action` | I1 I3 I4 |
| F2 | Emptiness and predicates | `IsEmpty` / `IsNullOrEmpty` → `ICollection<T>.Count` fast path / `Any()`; `None()` → `IsEmpty`; `None(predicate)` → `!Any(predicate)` | I1 I3 I4 |
| F3 | Lazy pass-through | `Do` / `ToEnumerable` → eager null checks → local `Iterator` (`yield return`, `action` per item for `Do`) chained into the caller's LINQ query | I1 I2 I5 |
| F4 | Shuffle | `Shuffle` → null check → copy to `T[]` (`Array.Copy` / `ICollection<T>.CopyTo` / `ToArray`) → `RandomSource` (`Random.Shared` or `ThreadLocalRandom` + `CreateRandom`) → Fisher-Yates → `Iterator(buffer)` | I1 I3 I4 I5 I6 I9 |
| F5 | Partition | `Partition` → null and range checks → round-robin into `List<T>[]` buffers → `Iterator` per buffer → `ReadOnlyCollection<IEnumerable<T>>` | I1 I3 I5 I7 |
| F6 | Docs and examples | XML docs in `IEnumerableExtensions.cs` → `Tests.DocExamples` → README / `docs/` / `docfx_project/` / `examples/*.Example` projects → `docfx.yaml` | I10 |
| F7 | Packaging and release | `Directory.Build.*` → `Wolfgang.Extensions.IEnumerable.csproj` (TFMs, PublicAPI analyzers, package validation baseline, AOT/trim flags) → SourceLink / reproducible build (`REPRODUCIBLE-BUILD.md`) → `changelog/unreleased` fragments (`scripts/changelog.ps1`) → `release.yaml`, `sbom.yaml`, `sourcelink.yaml`, `published-symbols.yaml`, `reproducible-build.yaml` | I8 I9 I11 |
| F8 | CI gates | `pr.yaml` stages and `scripts/build-pr.ps1` (incl. `tfm-parity.ps1`, `normalize-trx.py`), coverage (`coverlet.runsettings`), `stryker.yaml`, `fuzz.yaml` (`fuzz-replay/seeds.txt`), `aot-smoke.yaml`, `cross-platform-differential.yaml`, `build-all-versions.yaml`, `benchmarks.yaml` / `pr-benchmarks.yaml`, security scans (CodeQL, semgrep, scorecard, gitleaks, license audit, actions audit with `actionlint.yaml` / `zizmor.yml`, `security-alerts.yml`), `protected-files.yaml` | I11 I9 |
