---
name: opensysml-go
description: Use the Go API `github.com/Open-MBEE/OpenSysML/client/opensysml` — embed the OpenSysML engine in-process with `opensysml.New()`, or reach a `sysml-grpc` service with `opensysml.Dial(address)` through the identical `Client` interface; parse files and sources, read diagnostics, evaluate typed values, instantiate, verify, execute, model-check, run analyses and Monte Carlo samples, self-check, record runs, import data, compare tool results, query, render, convert, migrate and apply edits, and use `OpenSession` for stateful stepping. Use when writing Go programs, tests or tools (CI gates, build plugins, services) on top of OpenSysML.
license: Apache-2.0
metadata:
  project: OpenSysML
  upstream: https://github.com/Open-MBEE/OpenSysML
---

# OpenSysML from Go

```bash
go get github.com/Open-MBEE/OpenSysML@latest        # Go 1.23+; module root, package client/opensysml
```

The Go client is the only one that can run the engine **in-process** — no `sysml-grpc`,
no binary download. `New()` and `Dial(address)` return the same `Client` interface and are
held to identical behavior by the conformance suite, so code written against one works
against the other.

```go
import (
    "context"
    "fmt"
    "github.com/Open-MBEE/OpenSysML/client/opensysml"
)

func check(ctx context.Context) error {
    client, err := opensysml.New()                 // in-process; or opensysml.Dial("localhost:50051")
    if err != nil { return err }
    defer client.Close()

    model, err := client.ParseFile(ctx, "vehicle.sysml")
    if err != nil { return err }                   // I/O or transport failure
    if errs := model.Errors(); len(errs) != 0 {    // model diagnostics are data, not errors
        return fmt.Errorf("model diagnostics: %v", errs)
    }
    mass, err := client.Evaluate(ctx, model, "mass", opensysml.WithSubject("Vehicles::myCar"))
    if err != nil { return err }
    fmt.Println(mass)                              // typed Value; prints as SysML notation: 1300.0
    return nil
}
```

## Parsing

- `ParseFile(ctx, path, opts...)`, `ParseSource(ctx, content, opts...)`,
  `ParseFiles(ctx, paths...)` (one model, imports resolve across files),
  `ParseDocuments(ctx, docs...)` mixing `opensysml.File(path)` and `opensysml.Source(name, text)`.
- Options: `WithStrictConformance()`, `WithLanguage(opensysml.LanguageKerML)`.
  Formats: `FormatSysML`, `FormatTurtle`, `FormatAPIJSON`.
- `model.OK()`, `model.Errors()`, `model.Diagnostics()` (severity, message, span, code),
  `client.Diagnostics(ctx, model, DisableLint("rounded-real-literal"), EnableLint(...))`
  (lint selection is nightly), `client.LookupSymbol(ctx, model, "Pkg::x")`.
- A syntax error is a diagnostic, not an `error`; a missing file is an `error`.

Verified against the 0.13.0 release (`sysml v0.13.0`, commit `df402e904b`); `go test ./client/opensysml/` green. Anything marked *nightly* arrived
after 0.10.1 and has been in the module since 0.12.0 (`go get github.com/Open-MBEE/OpenSysML@v0.13.0` for the current release); it is
absent from the module at `v0.10.1` — the methods do not compile there — and from a v0.10.1
`sysml-grpc`. From a `develop` commit: an in-process

**0.13.0 in this client.** `client.ElementProperties(ctx, model, "Demo::sedan", "inheritedFeature")`
(also `ElementPropertiesByName`, `ElementPropertiesByID`) reads an element's metamodel properties by
their specification names (the `GetElementProperties` RPC); `client.InstancePaths(ctx, model, ref)`
lists every root-relative path reaching an object; `WithInheritedMembers()` on a conversion also
writes the derived inherited and imported member lists in API JSON; `WithLibraryMembers` asks a
symbol for its library members; inline queries and `QVTS::QueryResult` views are described below
(capabilities `element_properties`, `instance_paths`, `convert_inherited_members`,
`inline_document_query`, `query_result_view`; each call is refused before it is sent when the
service does not advertise its capability).

**0.12.0 in this client.** A service that requires a bearer token takes it as `opensysml.WithToken(token)` on `Dial` (a call
without it fails `unauthenticated`); `convert` takes `compact`, `omit_derived`/`keep_derived`,
`include_check_diagnostics`, `id_form` and `include_library_stubs` in the client's spelling
(capabilities `convert_compact`, `convert_check_diagnostics`, `convert_library_stubs`);
`render_document` takes the `asciidoc` form (`render_document_asciidoc`); an action run carries
its trace (`action_trace`); a verdict carries its notes (`verdict_notes`). QVTS: the document-query
call `RunDocumentQuery(ctx, model, id, Bind(...))` runs a `calc def … :> DocumentQueries::Query` and answers typed rows, but this client
does not decode the `QueryOutcome` error detail (through 0.13.0 only the Java client does) — a query the model cannot answer is the service's
`failed_precondition` error whose message holds the outcome lines (`query X reads feature mass of
…, which has no such feature`); run `sysml -run-query … -json` for the structured record
(`opensysml-qvts`).
Since v0.13.0, `Query` / `QueryOSLC` compiles the structured `Query` or OSLC text into the same document-query plans the QVTS evaluator runs: values compare typed, every property the metamodel declares is queryable by name and nests by `.` (`owner.qualifiedName`), an unknown property is the service's `invalid_argument` carrying the `QueryOutcome` detail (read the message; the client does not decode it), and `@type` naming an element IRI (`<urn:sysmlv2:element:Garage__Wheel>`, OSLC `rdf:type=elmt:Garage__Wheel`) selects the held objects of that element, each answered as its declaring usage (the wire's additive `QueryResultElement.path` is not surfaced by this client yet). OSLC `or` stays refused (`OSLC Query has no "or"`); scoped terms, nested `oslc.select`, `oslc.select=*`, `oslc.searchTerms` and `sysx:multiplicityLower`/`sysx:multiplicityUpper` are accepted (`docs/reference/oslc-query.md`).

Since v0.13.0, `RunDocumentQueryAsView(ctx, model, id, bindings...)`, `RunInlineDocumentQueryAsView(ctx, model, expr, bindings...)`, `QueryAsView(ctx, model, query)` and `QueryOSLCAsView(ctx, model, text)` also answer the result as a `QVTS::QueryResult` view — `Rows.ResultView` and `QueryAnswer{Elements, ResultView}` hold its SysML text — and a failed query's view (`Outcome::pathError`/`modelError`) is `StatusError.ResultView`. `RenderView(ctx, model, name, WithForm("markdown"))` (`html`, `asciidoc`) writes such a view as a document of its header and rows into `RenderedView.Text` (capability `render_view_form` too), its four attributes in `RenderedView.Header`. Check `CapabilityQueryResultView` (`query_result_view`) first (`opensysml-qvts`).
 `New()` client built from that tree always has it, a `Dial`ed one refuses it
client-side with a `*StatusError` (`capability "check" is unavailable`) when the service does not
advertise the capability.

v0.13.0 and later also run a query body written inline, with no
`calc def` in the model: `RunInlineDocumentQuery(ctx, model, expr, bindings...)`, guarded by `CapabilityInlineDocumentQuery`. The client checks the server's
`inline_document_query` capability first (`GetServerInfo`); the named and inline forms are
exclusive, an inline text takes no bindings, and a fault in the text is the service's
INVALID_ARGUMENT positioned `inline query <line>:<col>` (`opensysml-qvts`).

## Operations on `Client`

| Need | Method |
|---|---|
| Values | `Evaluate(ctx, model, expr, WithSubject(id), WithContextSymbol(id))`, `EvaluateCalc(ctx, model, id, CalcArguments(...), CalcEngine(name))` |
| Objects | `Instantiate(ctx, model, id)`; refer to held objects with `ObjectByID(n)` / `ObjectByPath(path)`, run behavior on one with `PerformedBy(path)` |
| Verification | `VerifyConstraint`, `VerifyRequirement` (with `Subject(id)`, `Engine(name)`, `Asking(question)`), `VerifySatisfaction`, `ValidateInstance` → verdicts carrying their standing; a `Verification`/`VerificationVerdict` names the object it ran on in `InstanceID`/`InstanceTypeID` (`0`/`""` when none; *nightly*) |
| Execution | `ExecuteAction(ctx, model, id, Arguments(...), Schedule(policy), PerformedBy(path), WithAdvance(seconds), WithSeed(n), WithDraws("min"\|"max"\|"average"), WithClockStep(seconds))`, `ExecuteState(ctx, model, id, ..., WithTrace())` with the same run options, `ExploreAction/ExploreState/ExploreAnalysis` for every outcome under exploring schedules (`WithAdvance`…`WithClockStep` are *nightly*) |
| Model checking (*nightly*, `check`) | `CheckAction(ctx, model, id, CheckInputs(map), CheckPerformer(path), CheckProperties(names...), CheckDiverge(features...), CheckFreeInputs(...), CheckAssume(...), CheckWitnessFiles(), CheckBounds(depth, states, unroll, timeout), CheckEngine(name))`, `CheckStateMachine(ctx, model, id, opts...)` → `*Check` (`Verdict` `holds`/`fails`/`undecided`, `Lines`, `Search`, `Violations`, `Divergences`, `Finals`, `Standing`) |
| Analysis | `RunAnalysis(ctx, model, id, Argument(...), Subject(...), Engine(...), WithToolDryRun())` → `*Analysis` whose `ToolDryRun *ToolDryRun` (`Action`, `Tool`, `Executable`, `Args`, `Env`, `Cwd`, `Stdin`, `InputFile`, `Inputs`, `Outputs`, `Lines`) previews the first external tool call instead of making it (*nightly*); `Calculate(ctx, model, id, CalcArguments(...))`; `ListEngines(ctx, Probe())` → `[]EngineInfo` (`Name`, `Authority`, `Answers`, `Bounds`, `Ready`, `Unavailable`), `Probe()` starting each external engine once (*nightly*) |
| Repeated runs (*nightly*, `runs`) | `RunAction(ctx, model, actionID, count, RunsInputs(map), RunsPerformer(path), RunsSeed(n), RunsDraws(s), RunsClockStep(d), RunsObserve(features...), RunsEngine(name))`, `RunMonteCarlo(ctx, model, caseID, count, RunsSubject(id), RunsArguments(...), RunsArgument(name, v), ...)` → `*Runs` (`Rows`, `Observables`, `Distributions`, `Lines`, `Outputs`, `Verdicts`, `Unconcluded`, `Instances`, `Standing`, `Seed`); unseeded random runs are refused `invalid_argument` |
| Self-check (*nightly*, `self_check`) | `SelfCheck(ctx, model, rulePackages...)` → `*SelfCheck` (`Status`, `Findings`, `Elements`, `Checks`, `Violations`, `Unevaluated`, `Applications`, `Summary`, `Holds()`) |
| Record a run (*nightly*, `record_run`) | `RecordRun(ctx, model, caseID, RecordSubject(id), RecordArguments(...), RecordArgument(name, v), RecordEngine(name), RecordInto(pkg), RecordRange(param, start, end, step), RecordSample(count, seed))` → `*Recording` (`Run`/`Sweep`/`Sample`, `Package`, `Definition`, `Records`, `Source`, `Content`, `Documents`, `ModelHash` of the model holding the records) |
| Data import (*nightly*, `import_data`) | `ImportData(ctx, model, []DataImport{{Name, Content, Format, Map}}, ImportDryRun(), ImportAcceptDocuments())` → `*ImportResult` (`Files` of `ImportedFile`, `Content`, `Documents`, `ModelHash`; `""` on a dry run) |
| Compare tool results (*nightly*, `compare_results`) | `CompareResults(ctx, model, resultsJSON, CompareActions(names...), CompareRuns(n), CompareSeed(n), CompareDraws(s), CompareClockStep(d), CompareObserve(stored, feature), CompareEngine(name))` → `*Comparison` (`Source`, `Configurations`, `Standing`) |
| Query/documents | `Query(ctx, model, ...)`, `QueryOSLC(ctx, model, text)`, `RunDocumentQuery(ctx, model, id, Bind(...))`, `RenderDocument(ctx, model, id)` → the Markdown `string` (the Go client has no form argument and does not surface `RenderDocumentResponse.file_name`), `RenderView(ctx, model, name, WithFullPorts())` → `*RenderedView` (`Nodes`, `Edges`, `Rows`, `Canvas`, `Notes`, `Notices`; the `show`/`depth` request fields and the `shown` answer have no Go counterpart yet), `ExportGraphs(ctx, model, subject)` |
| Conversion | `Convert(ctx, model, opensysml.FormatTurtle)`, `ConvertFile(ctx, path, format, WithFromFormat(...))`, `ConvertSource(...)`, `WithTolerateSyntaxErrors()` |
| Migration | `MigrateFile(ctx, path, format, WithMigrationReport(), WithMigrationResults(), WithLayoutFile(...), WithImageBaseURL(...))`, `MigrateSource` |
| Editing | `ApplyEdits(ctx, model, ops...)`, `ApplyDocumentEdits(...)` — all-or-nothing, refusals name the referrers |
| Service | `ServerInfo(ctx)` (version, capabilities), `Close()` |

Values are a typed sum (`Value` with Real/Integer/Boolean/String/Enum/Quantity/Array/
Set/Instance/Metaobject/Function/Complex/Undetermined/Unset…); construct inputs with
`NewInteger(*big.Int)`, `NewRational(*big.Rat)`; compare with `opensysml.Equal`. Predicates
for document queries: `Equals`, `Greater`, `Less`, `All`, `Any`, `Against`.

## In-process vs `Dial`

- `New(opts...)` embeds `internal/frontend/grpc.Service` directly: no process, no port,
  same budgets via `OPENSYSML_MAX_*`; `WithCacheSize(n)` sizes the parse cache. Prefer it
  for CLIs, tests and build tooling.
- `Dial(address, opts...)` talks Connect/protobuf to a running `sysml-grpc`
  (`WithJSONBody()` for JSON, `WithHTTPClient(c)` for TLS/proxies). The service's
  capability list gates optional features; the client omits a field or refuses an
  option the service does not advertise, so check `ServerInfo` when behavior differs.
- `OpenSession(client, model)` is **in-process only**: a stateful session that holds
  an object, performs actions turn by turn, sets features, changes schedule, dispatches
  events and reports transitions — what the REPL's `%step`/`%send` do. A `Dial`ed client
  cannot open one.

Every call takes a `context.Context`; a cancelled context refuses the call, an expired
deadline is `DeadlineExceeded`. `Client` is safe for concurrent use; after `Close()` every
operation is refused.

## Errors

Transport and refusal errors carry a canonical code (`invalid_argument`, `not_found`,
`failed_precondition`, `unimplemented`, `unavailable`, `deadline_exceeded`) you can match
with `errors.As`; a verdict of false, a failed run, or a model with diagnostics is an
*answer*, returned without error. Read the result's standing/outcome instead.

Reference: `client/opensysml/README.md` (stability policy: `Client`, `New`, `Dial` and the
option functions are stable) and `go doc github.com/Open-MBEE/OpenSysML/client/opensysml`.
