# Backlog

Known work, none of it scheduled. An entry carries its evidence — a path, a symbol, a command — or it does
not belong here, and an entry is deleted when it is done, never struck through.

## Decided, unscheduled

- **The generic `IntentCommand` posts nothing.** `IntentCommands.IntentCommand` is bound nowhere: no
  `CommandBinding` names it, and `RegisterCommandBindings` binds the five shell-state commands only.
  `PostIntent(control, intent)` is the static path a binding would call. Bind it or drop it.
- **`DialogShake.PlayBlockedSound` is a no-op off Windows.** The Avalonia body plays the system beep
  through `Win32Helper.MessageBeep` on Windows; Linux, macOS and the browser have no playback path.
- **Absorption at package level is untested.** The absorbed-revision flow, the transfer's two moving sides and
  the re-armed `IArriving` case run from HEAD source only, and the moving sides have never run on TerminalGui
  (`tests/Everlong.Nester.Tests/Routing/`).
- **Two absorption shapes have no consumer-facing page.** Layout args are generated and pinned
  (`GeneratesRouteWithParameterProjection`) but absent from `docs/guide/navigation.md`; a page that consumes
  `BackIntent` and re-engages itself is written down nowhere. The contract section of
  `docs/design/absorption.md` has both shapes.
- **Two threads were never written down**: the release-accounting numbers behind `PinChain` / `InstancePins`
  (the identity-and-retention section of `docs/design/routing.md` has the shape, and the drill that measured
  them was dropped); the RouteSync matcher audit and performance numbers (the section of
  `docs/design/routesync.md` on how a highlight is derived has the mechanism).
- **The template smoke test's cleanup is best-effort** — an IDE build host holds a freshly generated project
  open, so a run leaves it behind and the next one sweeps it (`min_age=900`).
- **Without an Android SDK the Android example host is skipped, silently.** MSBuild reports
  `Skipping Template.Avalonia.Android: no Android SDK found` and exits 0 — so neither the build nor `dotnet
  format` judges it, and a green run says nothing about that host. Closing it costs ~50s and ~800 MB:
  `dotnet build examples/Template.Avalonia.Android/Template.Avalonia.Android.csproj` with
  `-t:InstallAndroidDependencies -f net10.0-android`, `AndroidSdkDirectory` and `JavaSdkDirectory` set and
  `AcceptAndroidSDKLicenses=true`, then both paths exported so MSBuild reads them.
- **The template's layout views are compile-verified only.** The Avalonia test head links `UiShell.cs`,
  `MainViewModel.Avalonia.cs` and `Lang*.g.cs`
  (`tests/Everlong.Nester.Avalonia.Tests/Everlong.Nester.Avalonia.Tests.csproj`), not the layout views,
  so its `MainLayout` is a stub routing participant. `.agents/py/template_smoke.py` — CI's `templates` job —
  is what exercises the real ones.
- **The layer-focus broker carries two focus-election gaps.** `ShellBase.Broker.RequestFocus` calls
  `ApplyFocus` directly, outside the `_electing` loop, so a claim is not serialized with a running
  election and can steal focus from a modal. `Elect` always re-walks the stack from the top (`BottomUp`
  is z-descending), so a newcomer that declines can let a middle layer win the foreground.
- **`TestBrokerCore` duplicates the broker.** It re-implements `ResolveZ` and the focus election
  (`tests/Everlong.Nester.Tests/Layer/TestBrokerCore.cs`), so it drifts from `ShellBase.Broker.cs`
  silently.
- **The placement / anchor seam does not exist.** No `ILayerAnchor`, no flip/clamp/DPI, and one
  window-confined `ILayerStage` per shell (`ConnectLedger` in `ShellBase.Broker.cs`).
- **A derived router's close can return its lease off the main thread, or skip the return.** In
  `RouterBase.CloseCoreAsync` the bridge puts the close transaction on the main thread and nothing after
  it: `await context.Result.Task` and `await convergence.Completion` capture no main-thread context, so the
  `finally` — and `_handle.Release()` under it — resumes on whichever thread completed them, and the release
  unmounts the stage from there (`StagePanel.UnmountLease` → `RecomputeTabModes` → a `ZIndex` read). The
  bridge call sits outside the `try`, so a throw there — a dispatcher already shutting down — never reaches
  the `finally`: `_closed` is already 1, nothing retries, the lease is not returned and `Model.Settle` never
  runs. The release path also carries none of `DepartForTeardown`'s `VerifyAccess`, so the affinity
  violation surfaces three frames below the lease call instead of naming it. Three parts, one shape: the
  bridge inside the `try`, the `finally` marshalled when a dispatcher is bound, and the same `VerifyAccess`
  gate on `LayerHandleBase.Release` / `ILayerLedger.Drop` — a host with no bound dispatcher stays inline,
  which is the documented degradation. The lease section of `docs/design/layer.md` gains the sentence it
  lacks, that returning a lease is main-thread work, in the change that makes it true.
- **The nav chrome discards the landing task its contract faults.** `RouteLink.HandleClickLogic` and
  `RouteTreeControl.OnChildItemClicked` both issue `_ = router.RouteAsync(...)`, so the task is unreachable
  from the click that caused it: a pre-commit throw — which the lifecycle section of
  `docs/design/routing.md` promises faults the caller's await — arrives only as an `UnobservedTaskException`
  once the task is finalized, with no location, page type or stack. `RouterBase.RunToLandingAsync` awaits
  the same landing, its remark saying an unobserved one would swallow the fault. Observing is one half; the
  other is that the chrome has nowhere to report — `IRouter` publishes no error channel, `RouterBase`'s is
  `internal`, and the chrome lives in `Extensions.*`. The cheaper sink is `IErrorReporter` on `IRouter`: no
  new dependency, since `RouterBase` already holds one, `IShell` already implements it and DI already maps
  the interface to the shell; the alternative, walking the visual tree to an `IShell` ancestor, is closed to
  a bare control and to a headless host.

## Open verdicts

- **`dialog.md`'s chrome contract** — the theme-key table (`Nester.DialogChrome.*`, `Nester.Dialog.Width.*`,
  `Nester.ImagePreview.*`) went when the spec was reduced. Consumer contract, or platform chrome restating the
  code?
- **Who owns the platform packages' chrome.** `Extensions.*` took the animation kit; the platform packages
  still ship `TreeControl` / `TreeItem`, their themes and three palette keys nothing consumes. Measure
  consumer impact first: WPF resolves a control's default template from its own assembly, and the palette is
  shared.
- **Whether to make the test tiers explicit** — parallelization is off in three heads, 27
  `[Collection("RealShell")]`, no `Trait`. Three options with their costs; landing it means a HARD RULE.
- **What `AGENTS.md` still owes.** Reviewed once: the `.agents/` pointer and a rule that documentation follows
  the change are the two genuine gaps — the CPM and "readme is the package page" candidates are already
  expressed by `Directory.Packages.props` and `AGENTS.md` itself. The bar for a line there, given once: no
  description nobody would ask for, and where code already expresses the intent, one mechanism sentence and a
  pointer.
- **macOS has never built this tree.** `ci.yml` verifies Linux on every push and the Windows gate runs locally,
  so what remains unrun is a Mac. `build.sh` and the workloads are the parts that could differ.
  *Decided by: someone running it, or dropping the claim.*
- **`HostState` names one thing three ways.** Its doc says "Window state for the shell"
  (`src/Everlong.Nester/Primitives/HostState.cs`), its dispatch site is `MutateShellStateIntent`, and the
  snapshot that carries it is `HostPropertyBase` — whose own members say "shell-state" and "shell title".
  The honest name is out of reach at the moment: `src/Everlong.Nester.Wpf/Shell/ShellExtensions.cs`
  imports both `System.Windows` and `Everlong.Nester.Primitives`, so a Nester `WindowState` would be
  ambiguous there — the `PWindowState` alias adds a name and removes none.
  *Decided by: moving the platform alias out of the way, or accepting a third name.*

## Considering

Undecided. An entry states what would decide it; one that cannot is dropped rather than parked.

- **Warm pool — do not raise it unless the user does.** Preheating part of a page's first frame during a
  splash: the stages already exist (resolve / ensure-views / present / reveal), so it is one extra state plus
  a promote. If picked up: never touch the history stack or fire navigation lifecycle, a real navigation
  always wins, reclaim under memory pressure. Levels: resolve-only → ensure-views → attach-hidden.
  *Decided by: the user asking for it.*
- **xunit v4.** Tried against `xunit.v3 4.0.1`: three suites pass, and `Everlong.Nester.Avalonia.Tests` loses
  all 189 `[AvaloniaFact]` / `[AvaloniaTheory]` cases because `Avalonia.Headless.XUnit` 12.1.2 binds
  `xunit.v3.extensibility.core 3.2.2`. `Verify` stays at 32.x.
  *Decided by: `Avalonia.Headless.XUnit` moving to `4.x`.*

## Not doing

Decided against, recorded so the question is not opened twice.

- **Wording drift in `IShell.cs` / `ShellBase.Startup.cs`** — "presentation anchor", "chain".
- **Tests for `Primitives` / `Helpers`** — deliberately uncovered for now.
- **Package dependencies in `ThirdPartyNotices.txt`** — it records incorporated source alone.
- **A clickable link in the readme** — a package page resolves no relative path, and the documentation gate
  reads an inline link as a reference without a definition.
- **A WPF view-resolution test head** — WPF has no headless host in this repository, so the order the WPF
  chain walks is fixed by the remark on `…/Controls/DataTemplatePrecedenceTests.cs`, not by an assertion;
  the platform rule itself is the constraints section of `docs/design/view-resolution.md`.
- **Runtime test heads for the Android and Browser example hosts** — either needs a device or a browser
  runner, and what the repository owes an example host is that it compiles, which is what the two workloads
  in `ci.yml` check.
- **`docs/design/session-ending.md` fixes the domain, not the reasoning behind its shape.** The spec carries
  what the arbitration is, why its prompt is synchronous and the rules that follow; it does not carry the
  placement argument — why `IModalPrompt` sits beside the arbitration rather than in `Everlong.Nester.Dialog`,
  whose spec calls the dialog domain presentation sugar over the routing stack, while the prompt's
  precondition is that no routing stack is at hand — nor the rejected unification of `IRouter.AlertAsync`
  and `IModalPrompt.Alert` into one shape. Write it when the domain is next touched.
- **A test head for `Everlong.Nester.TerminalGui`** — the surface is experimental and unpackable, so a head
  would pin behaviour the API is explicitly free to change before 1.0.
- **A post-publish consumption check in `release.yml`** — the job already installs and builds the packed
  template before it pushes, so a step that ran after the push could only report what had already shipped.
- **A `windows-latest` job for the WPF template case** — `template_smoke.py` skips it off Windows, and this
  machine runs it; a runner would re-prove a case that is not the one that breaks.
- **Caching NuGet packages in CI** — the restore is not where the minutes are; the workload install is.
- **Restating the design-document ruler in `AGENTS.md`** — the rule states its scope and the fourteen specs
  are the shape samples a fifteenth is written from; the mechanical half has never been the thing that broke.
- **A compile-time check that a layout model's view implements `IBodyHolder`.** The rule reads as mechanical —
  a model referenced by `[Layout<T>]` is refused a locator
  (`src/Everlong.Nester.Generators/Routes/RouteGenerator.cs`, `Plan`), so its view always needs the contract —
  and both halves already exist (`Analyzers/MappingAnalyzer.cs` pairs `[ViewFor]` / `[Mapping]`;
  `RouteGenerator.cs` collects the `[Layout<T>]` targets). Not built: a `[Layout<T>]`-referenced model can
  also carry `[Routable]`, and the reference is compilation-local, so the premise holds only inside one
  assembly. The runtime reports a blank page instead (`RoutingView.Body.cs`, `BodyOf`).
- **A shell-owned `UnobservedTaskException` subscription.** The event is process-wide and carries no owner,
  so binding it per shell subscribes once per window to the same event and leaves each subscriber guessing
  which window a failure belongs to. The host owns it: the error-reporting section of
  `docs/design/hosting.md` assigns process-level failures to the app's handler, and the hook binds with the
  lifetime. What the framework owes is the other half — that a navigation fault never becomes unobserved.
