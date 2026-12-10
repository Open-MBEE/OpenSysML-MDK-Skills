---
name: opensysml-java
description: Use the Java client `org.openmbee:opensysml` (JDK 17+) to drive OpenSysML from Java, Kotlin or Scala — build it from the OpenSysML checkout, open a private `sysml-grpc` or connect to a shared one, load models, read diagnostics, evaluate typed values, verify, execute, model-check, run Monte Carlo samples, self-check, record runs, import data, compare tool results, render, convert and edit, with unchecked exceptions and capability negotiation. Use when integrating OpenSysML into JVM tooling (Maven/Gradle builds, Cameo/Papyrus plugins, servers).
license: Apache-2.0
metadata:
  project: OpenSysML
  upstream: https://github.com/Open-MBEE/OpenSysML
---

# OpenSysML from Java

```xml
<dependency>
  <groupId>org.openmbee</groupId>
  <artifactId>opensysml</artifactId>
  <version>0.10.1</version>
</dependency>
```

The artifact is built from the checkout, not fetched from Maven Central:

```bash
git clone https://github.com/Open-MBEE/OpenSysML && cd OpenSysML
make build-grpc                      # bin/sysml-grpc the tests and private connections use
mvn -f client/java/pom.xml install   # installs org.openmbee:opensysml (+ sources, javadoc) into ~/.m2
```

`maven.compiler.release` is 17; the client uses protobuf bodies over Connect by default and
has a small dependency footprint (no gRPC-java runtime). The build needs Maven 3.9.6+
(`protobuf-maven-plugin` refuses older ones).

Verified against the 0.13.0 release (`sysml v0.13.0`, commit `df402e904b`) with the client at `client/java` of the same checkout (`mvn -pl
opensysml-client -am test` green with Maven 3.9.14). Anything marked *nightly* arrived after
0.10.1 and is in the `0.12.0` artifact on Maven Central; an artifact built from the `v0.10.1` tag
has no `checkAction` (compile error), and Maven Central gets no snapshot — for an unreleased
commit build and `mvn install` from a `develop` checkout (the artifact keeps the last release's
version string and replaces a release build in `~/.m2`). A newer client against a

**0.13.0 in this client.** `model.elementProperties("Demo::Vehicle", "inheritedFeature")` reads an
element's metamodel properties by their specification names (the `GetElementProperties` RPC);
`model.instancePaths(instance)` lists every root-relative path reaching an object;
`ConversionOptions`' `inheritedMembers` also writes the derived member lists in API JSON; a failed
`runDocumentQuery`, `query` or `queryOslc` throws a `QueryOutcomeException` whose `outcome()` is the
decoded `QueryOutcome` detail; inline queries and `QVTS::QueryResult` views are described below
(capabilities `element_properties`, `instance_paths`, `convert_inherited_members`,
`inline_document_query`, `query_result_view`; each call is refused before it is sent when the
service does not advertise its capability).

**0.12.0 in this client.** A service that requires a bearer token takes it as `ConnectionOptions.builder().token(…)` (a call
without it fails `unauthenticated`); `convert` takes `compact`, `omit_derived`/`keep_derived`,
`include_check_diagnostics`, `id_form` and `include_library_stubs` in the client's spelling
(capabilities `convert_compact`, `convert_check_diagnostics`, `convert_library_stubs`);
`render_document` takes the `asciidoc` form (`render_document_asciidoc`); an action run carries
its trace (`action_trace`); a verdict carries its notes (`verdict_notes`). QVTS: the document-query
call `runDocumentQuery` runs a `calc def … :> DocumentQueries::Query` and answers typed rows, and since 0.13.0 a failed query throws a `QueryOutcomeException` carrying the decoded `QueryOutcome` (in 0.12.0 only the message) — a query the model cannot answer is the service's
`failed_precondition` error whose message holds the outcome lines (`query X reads feature mass of
…, which has no such feature`); run `sysml -run-query … -json` for the structured record
(`opensysml-qvts`).
Since v0.13.0, `query` / `queryOslc` compiles the structured `Query` or OSLC text into the same document-query plans the QVTS evaluator runs: values compare typed, every property the metamodel declares is queryable by name and nests by `.` (`owner.qualifiedName`), an unknown property is the service's `invalid_argument` carrying the `QueryOutcome` detail (read the message; the client does not decode it), and `@type` naming an element IRI (`<urn:sysmlv2:element:Garage__Wheel>`, OSLC `rdf:type=elmt:Garage__Wheel`) selects the held objects of that element, each answered as its declaring usage (the wire's additive `QueryResultElement.path` is not surfaced by this client yet). OSLC `or` stays refused (`OSLC Query has no "or"`); scoped terms, nested `oslc.select`, `oslc.select=*`, `oslc.searchTerms` and `sysx:multiplicityLower`/`sysx:multiplicityUpper` are accepted (`docs/reference/oslc-query.md`).

Since v0.13.0, `runDocumentQueryAsView`, `runInlineDocumentQueryAsView`, `queryAsView(Query)` and `queryOslcAsView(String)` also answer the result as a `QVTS::QueryResult` view — `DocumentQueryResult.resultView()` and `QuerySelection.resultView()` hold its SysML text — and a failed query's view (`Outcome::pathError`/`modelError`) is `QueryOutcomeException.resultView()`. `renderView(name, DocumentForm.MARKDOWN)` (`HTML`, `ASCIIDOC`) writes such a view as a document of its header and rows into `RenderedView.text()` (capability `render_view_form` too), its four attributes in `RenderedView.header()`. Check `Capabilities.QUERY_RESULT_VIEW` (`query_result_view`) first (`opensysml-qvts`).

v0.13.0 and later also run a query body written inline, with no
`calc def` in the model: `model.runInlineDocumentQuery("Project(…)")`. The client checks the server's
`inline_document_query` capability first (`GetServerInfo`); the named and inline forms are
exclusive, an inline text takes no bindings, and a fault in the text is the service's
INVALID_ARGUMENT positioned `inline query <line>:<col>` (`opensysml-qvts`).

v0.10.1 service throws `CapabilityException`.

```java
import org.openmbee.opensysml.*;

try (Connection connection = Connection.open()) {          // private sysml-grpc child
  Model model = connection.load(Path.of("vehicle.sysml"));
  if (!model.ok()) {
    model.diagnostics().forEach(System.err::println);
    throw new IllegalStateException("The model has errors.");
  }
  Value value = model.evalWithSubject("mass", "Vehicles::myCar");
  System.out.printf("%.1f%n", ((Value.RealValue) value).value());   // 1300.0
}
```

## Connections

- `Connection.open()` starts a **private child** (`sysml-grpc -port 0 -exit-with-parent`)
  and stops it on `close()`; no orphans survive a parent crash.
- `Connection.open(ConnectionOptions.builder().service("host", 50051).build())`,
  `OPENSYSML_SERVICE=host:port`, or `.autoStart(false)` connect to a service someone else
  runs and never stop it.
- `ConnectionOptions.Builder`: `service(host, port)`, `autoStart`, `binaryPath(Path)`,
  `downloadVersion(tag)` (default the client's own, else `OPENSYSML_GRPC_VERSION`),
  `requireCapabilities(...)` (refused at open, not at first use), `requestTimeout`,
  `startupTimeout`, `encoding(Encoding)` (protobuf default, JSON for debugging),
  `isolatedService(true)` for a child this connection alone owns, `githubRepo`,
  `allowUnpinnedDownload`.
- Binary resolution for the private child: `binaryPath`, `OPENSYSML_GRPC_BINARY`,
  `~/.opensysml/bin/`, a SHA-256-verified download of the pinned release (15 s request
  timeout; `OPENSYSML_GITHUB_REPO` to mirror), then `PATH`. An unpinned (snapshot) client
  refuses to download unless `OPENSYSML_ALLOW_UNPINNED_DOWNLOAD=1` (`opensysml-install`).
- `Connection` is thread-safe; `Model`s belong to their connection.

## `Model` operations

Same surface as the other clients, in Java naming: `ok`, `errors`, `diagnostics()` /
`diagnostics(DiagnosticsOptions)`, `requireNoErrors`, `root`/`roots`, `get`, `find`,
`lookup`, `symbol`, `contains`, `eval`/`evalWithSubject`/`evalInContext`, `evaluateCalc`,
`instantiate`, `verifyConstraint`, `verifyRequirement`, `verifySatisfaction`,
`validateInstance`, `runAnalysis(id, AnalysisOptions)`, `runSweep`,
`executeAction(id, inputs, ExecutionOptions)`, `executeState`,
`exploreAction`/`exploreState`/`exploreAnalysis`, `query`, `queryOslc`, `runDocumentQuery`,
`documents`, `renderDocument(id[, DocumentForm])` → `RenderedDocument`,
`renderView(name[, RenderViewPorts[, show[, depth]]])` → `RenderedView`, `exportGraphs`,
`convert`/`save`, `withEngine(name)` (a model view that routes verification to one engine),
`edit()` → `Editor` collecting operations for one `applyEdits`, plus
`connection.migrate(...)`/`migrateFile(...)`, `connection.convert(...)`/`convertFile(...)`,
`connection.capabilities()`, `connection.listEngines()` / `listEngines(boolean probe)`,
`connection.address()`, `connection.ownsService()`.

Options are records with `defaults()` and `with…` copies:

| Need | Call |
|---|---|
| Lint selection (*nightly*) | `model.diagnostics(DiagnosticsOptions.defaults().disabling("rounded-real-literal").enabling(...))`; names are `undeclared-signal`, `deferred-keeper-unmarked`, `rounded-real-literal`, and in nightly builds and the release after v0.13.0 the opt-in `unused-definition`, `missing-doc`, `naming-convention`, `empty-enum` |
| Run options (*nightly*) | `ExecutionOptions.defaults().withSchedule(s).withPerformer(p).withTrace().withAdvance(seconds).withSeed(n).withDraws("min" / "max" / "average").withClockStep(seconds)` on `executeAction`/`executeState` |
| Tool dry run (*nightly*) | `AnalysisOptions.defaults().withToolDryRun()` → `Analysis.toolDryRun()` is `Optional<ToolDryRun>` (`action()`, `tool()`, `version()`, `manifest()`, `executable()`, `protocol()`, `args()`, `env()`, `cwd()`, `lines()`) |
| Engines (*probe nightly*) | `connection.listEngines(true)` starts each external engine once; `EngineInfo` answers `ready()`/`unavailable()` |
| Model checking (*nightly*, `Capabilities.CHECK`) | `model.checkAction(id, inputs, CheckOptions.defaults().withProperties(...).withDiverge(...).withFreeInputs(...).withAssume(...).withWitness().withBounds(depth, states, unroll, timeout).withEngine(e).withPerformer(p))`, `model.checkStateMachine(id, options)` → `CheckResult` (`verdict()` `holds`/`fails`/`undecided`, `lines()`, `search()`, `violations()`, `divergences()`, `finals()`, `standing()`) |
| Repeated runs (*nightly*, `Capabilities.RUNS`) | `model.runRuns(RunsOptions.action(id, runs)` or `RunsOptions.analysis(id, runs)` `.withSeed(n).withDraws(d).withClockStep(s).withObserve(...).withInputs(map).withPerformer(p).withSubject(id).withArguments(list).withNamedArguments(map))` → `Runs` (`rows()`, `observables()`, `distributions()`, `outputs()`, `verdicts()`, `unconcluded()`, `seed()`, `standing()`) |
| Self-check (*nightly*, `Capabilities.SELF_CHECK`) | `model.selfCheck(List.of())` or `selfCheck(List.of("SysMLValidation"))` → `SelfCheck` (`status()`, `findings()`, `elements()`, `checks()`, `violations()`, `unevaluated()`, `applications()`, `summary()`) |
| Record a run (*nightly*, `Capabilities.RECORD_RUN`) | `model.recordRun(caseId, RecordOptions.defaults().withSubject(id).withArguments(list).withNamedArguments(map).into(pkg).withRanges(list).withRuns(runs, seed))` → `Recording` (`run()`/`sweep()`/`sample()`, `packageName()`, `definition()`, `records()`, `source()`, `documents()`, `modelHash()`) |
| Data import (*nightly*, `Capabilities.IMPORT_DATA`) | `model.importData(List.of(new DataImport(name, content, Optional.empty(), Optional.empty())), dryRun, acceptDocuments)` → `ImportResult` (`files()`, `content()`, `documents()`, `modelHash()`) |
| Compare tool results (*nightly*, `Capabilities.COMPARE_RESULTS`) | `model.compareResults(resultsJson, CompareOptions.defaults())` or `new CompareOptions(actions, runs, seed, draws, clockStep, observe, engine)` (`observe` pairs are `CompareOptions.ObservablePair(stored, feature)`) → `Comparison` (`source()`, `configurations()`, `standing()`) |
| Rendering | `RenderedDocument` is `record (DocumentForm form, String content, String fileName)` — `fileName()` is the file a rendered set writes the document to, populated under `Capabilities.RENDER_DOCUMENT_FILE_NAME` (*nightly*), empty before; `renderView(name, RenderViewPorts.MINIMAL, List.of("edge-labels", "typings"), 2)` → `RenderedView` whose `shown()` lists what was drawn and `notices()` says why a rendering is empty (`show`/`depth`/`shown` *nightly*; `show` names are `parameter-symbols`, `port-symbols`, `compartments`, `edge-labels`, `keywords`, `multiplicities`, `typings`, `qualifiers`, `all`) |
| Verdict subject (*nightly*) | `VerificationVerdict.instanceId()` (`Optional<Long>`) and `instanceTypeId()` name the object a per-object case verdict ran on |

`Value` is a sealed interface of records — `RealValue`, `IntegerValue`, `BigIntegerValue`,
`RationalValue`, `ComplexValue`, `BooleanValue`, `StringValue`, `EnumerationValue`,
`QuantityValue`, `MeasurementRefValue`, `ArrayValue`, `Sequence`, `InstanceReference`,
`MetaobjectValue`, `FunctionValue`, `InfinityValue`, `NullValue`, `UnsetValue`,
`UndeterminedValue` — so pattern-match in a `switch`; `unset`/`undetermined` are answers,
not exceptions. `Verdict` exposes `holds()`, `decided()`, `violated()` and a `Standing`;
`verifySatisfaction()` returns a `Satisfaction` (`holds()`, `violated()`, `undecided()`,
`verificationsOf(...)`).

## Exceptions

All unchecked, rooted at `OpenSysMLException`. The distinction that matters: a model with
diagnostics, a false verdict or a failed run is a **result** (`model.ok()`, `verdict.holds()`,
`Outcome`/`FailureReason` objects); an exception means the call itself could not be made or
was refused — `TransportException`, `ServiceException`, `ServiceStartException`,
`StaleServiceException` (version mismatch), `CapabilityException`,
`ChecksumMismatchException`, `ManifestSignatureException`, `UnsignedReleaseException`,
`UnpinnedReleaseException`, `ModelException`, `ModelFileNotFoundException`,
`ModelNotFoundException`, `SymbolNotFoundException`, `AnalysisException`,
`ConversionException`, `MigrationException`, `EditException`. Catch the root to log,
specific types to recover.

## Patterns

```java
// JUnit gate, one service per class
static Connection connection;
@BeforeAll static void open() { connection = Connection.open(); }
@AfterAll  static void close() { connection.close(); }
@Test void requirementsHold() {
  Model model = connection.load(Path.of("model/vehicle.sysml"));
  model.requireNoErrors();
  assertTrue(model.verifySatisfaction().holds());   // Satisfaction: holds(), violated(), undecided()
}
```

Gradle: add `mavenLocal()` after `mvn install`, or publish the artifact to your own
repository. Budgets/solver variables (`OPENSYSML_MAX_*`, `OPENSYSML_SMT`) go in the JVM's
environment for a private child or in the shared service's (`opensysml-troubleshooting`).
`client/java/README.md` documents conformance tests, publishing and limitations (no
in-process engine; FMI runner is a separate program).
