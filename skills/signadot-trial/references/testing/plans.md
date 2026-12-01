# Run the suite as a Plan, and catch a regression

`<cluster>` and `<suffix>` as in SKILL.md. Uses the driver sandbox `driver-plates<suffix>` from the two-service scenario
(create it as in `references/testing/jobs.md` if it's missing); the last step also needs local-development's
`local-route<suffix>`.

## What it shows

The page's four sections come from these (`references/finish/report.md`, "Writing a scenario page"):

- **The demo app:** HotROD; route (the broken sandbox) and driver are the changed services.
- **The change:** a deliberate bug in route: `broken-route<suffix>` points route at a Redis address that doesn't
  exist, a simulated regression. The driver change from the two-service scenario is the good one.
- **The sandbox:** `broken-route<suffix>`, a copy of route with that address, and `driver-plates<suffix>`. Also
  created: a Plan, tagged `hotrod-e2e<suffix>`, that runs HotROD's Playwright suite on Signadot's managed runner in
  the cluster.
- **Routing:** the plan runner sets the key of the sandbox passed as `sandbox`; then the sidecars route as in the
  first scenario.

## Costs

About 4 minutes. No extra memory beyond a short-lived runner pod. Changes two org settings (below).

Disk: the plan runner keeps the Playwright image it pulled (about 3 GB) and an unpacked copy of it for every run
(about 3 GB each) until its pod restarts. The three runs need about 12 GB free on the kind node, and each retry
about 3 GB more. On a kind cluster, check before the first run: `docker exec signadot-trial-control-plane df -h /`
(the `Avail` column; on an existing kind cluster, `<its name>-control-plane`). On another local cluster, skip the
check and watch for "no space left on device". With too little, restart the runner pod between runs
(troubleshooting.md, "no space left on device"), or ask the user to free space in Docker.

## Before you start

Plans need two org settings that only an org admin can change, in the dashboard. The message before more scenarios
lists them, and its OK is the yes; if no OK covered them, ask first. Where they are in the dashboard is in the Plans
guide's "Before you start" section: https://www.signadot.com/docs/guides/use-cases/run-tests-with-plans.md. Read it
for the current path, then change them in a browser you drive (signed in to the trial org), or give the user its
steps with the trial's values:

1. **A plan runner on the trial cluster:** Plan Runners at 1 for `<cluster>` on the Managed Runners page. Done when
   the cluster's row shows "1/1 runner ready", usually within a minute.
2. **The Playwright image in `run-container`'s allowed images:** `mcr.microsoft.com/playwright:*`; change nothing if
   it's already listed. If the dashboard rejects the wildcard, add the exact image the Plan uses,
   `mcr.microsoft.com/playwright:v1.45.1-jammy`.

On Linux, if preflight shows `apparmor_userns: restricted` (Ubuntu 23.10 or newer), plan steps fail at start with
"operation not permitted" until the user changes a kernel setting that needs sudo (troubleshooting.md, Testing).
Say so before they choose Plans. Requirements: https://www.signadot.com/docs/reference/plans/cluster-requirements.md.

Record what you changed as `org_setting plan-runner <cluster>` and, only if you added it,
`org_setting allowed-image mcr.microsoft.com/playwright:*` under Resources, so teardown lists them for the user to
revert. Done when `plan create` (below) succeeds: it's the first command that checks the image, and fails with
"not in this org's allowed-images list" until setting 2 is saved. A run then fails with "no plan runner group on
cluster" until setting 1 is ready.

## Set up

Plan specs reference an action by its ID, which differs per org. First check the tag: if the trial log already lists
`plan_tag hotrod-e2e<suffix>` (a resumed trial), skip `plan create` and reuse the tagged Plan. Otherwise the tag
should not exist yet; if it does, ask before moving it.

```bash
"$T/bin/sd" plan tag get hotrod-e2e<suffix> -o json    # expect "not found" on a first run
"$T/bin/sd" plan action get run-container -o json | sed -n 's/^  "id": *"\([^"]*\)".*/\1/p' | head -1
"$T/bin/sd" plan create -f "$S/assets/specs/testing/hotrod-e2e-plan.yaml" --set actionID=<action id> -o json
"$T/bin/sd" plan tag apply hotrod-e2e<suffix> --plan <plan id>
```

The plan ID is the first `"id"` in the create output. Record `plan <plan id>` and `plan_tag hotrod-e2e<suffix>` under
Resources.

## Run

Against the driver sandbox:

```bash
"$T/bin/sd" plan run --tag hotrod-e2e<suffix> --param sandbox=driver-plates<suffix> --timeout 10m -o json > "$T/logs/plan-driver.json" 2>&1
```

Then against a sandbox with a deliberate bug (`route` pointed at a Redis that doesn't exist). This run is meant to
fail, so `plan run` exits non-zero; that's the regression being caught, not a problem with the trial:

```bash
"$T/bin/sd" sandbox apply -f "$S/assets/specs/testing/broken-route.yaml" --set cluster=<cluster> --set suffix=<suffix>
"$T/bin/sd" plan run --tag hotrod-e2e<suffix> --param sandbox=broken-route<suffix> --timeout 10m -o json > "$T/logs/plan-broken.json" 2>&1
```

Record `sandbox broken-route<suffix>` under Resources. If local-development ran, also run it against the service on this computer:

```bash
"$T/bin/sd" plan run --tag hotrod-e2e<suffix> --param sandbox=local-route<suffix> --timeout 10m -o json > "$T/logs/plan-local.json" 2>&1
```

## Prove it

Each run's execution ID is the first `"id"` in its JSON (`sed -n 's/^  "id": *"\([^"]*\)".*/\1/p' <file> | head -1`).
Capture both streams (`2>&1`, as above): CLI 1.9.1 prints a failing run's JSON on stderr, so with stdout alone the
broken-route run's file is empty.
For each one:

```bash
"$T/bin/sd" plan execution get <execution id> | grep '^Phase'
"$T/bin/sd" plan execution get-output <execution id> exit_code     # the test step's exit code
"$T/bin/sd" plan execution logs <execution id> e2e | grep -E 'passed|failed|✘'
```

Done when:
- the run against `driver-plates<suffix>` is `completed` with exit code `0`;
- the run against `broken-route<suffix>` is `failed`, and its log shows the test "check route resolve routes"
  failing: the ride never gets past "Resolving routes". "check driver series" may fail too, since driver waits for
  route;
- the run against `local-route<suffix>` is `completed` with exit code `0`, and `$T/logs/route-local.log` shows the
  in-cluster test's requests (`Finding route`) reaching the process on this computer.

A failed run may have no `exit_code` output (`get-output` says "output not found"); its Phase and the test log carry
the proof. If a run is `failed` but its exit code is `0`, run it again
(https://www.signadot.com/docs/guides/troubleshooting#failed-with-exit-code-0).

For the page's diagram: `plan(runner) → frontend → … → route(broken-route<suffix>) ✗` next to `plan(runner) → frontend →
… → driver(driver-plates<suffix>) ✓`.

## Record

```markdown
## Scenario plans
status: passed
seconds: <first run to last proof>
baseline: Plan hotrod-e2e<suffix> passed against driver-plates<suffix> (exit 0)
sandbox: the same Plan failed against broken-route<suffix> (regression caught)[; passed against local-route<suffix>]
hops-baseline: plan(runner) → frontend(baseline) → driver(driver-plates<suffix>) → route(baseline)
hops-sandbox: plan(runner) → frontend(baseline) → driver(baseline) → route(broken-route<suffix>)
proof: one tagged Plan, three sandboxes: passed on the good change, failed on the broken one[, passed on this computer]
commands: sd plan create -f assets/specs/testing/hotrod-e2e-plan.yaml --set actionID=…; sd plan tag apply …; sd plan run --tag … --param sandbox=…
specs: assets/specs/testing/hotrod-e2e-plan.yaml, assets/specs/testing/broken-route.yaml
links: https://www.signadot.com/docs/tutorials/quickstart/plan-based-validation
try: run the tagged plan against any sandbox: sd plan run --tag hotrod-e2e<suffix> --param sandbox=<name>
```

In the report, add a short Jobs-vs-Plans note: Jobs run your own script on your own runner group (good for CI); Plans
are reusable, parameterized runs on a managed runner that people and coding agents can call by tag.

## Try it yourself

Jobs and Plans test with runs, not links: the steps are runs against different sandboxes.

- **Sandbox:** run the tagged Plan against the driver sandbox:
  `<T>/bin/sd plan run --tag hotrod-e2e<suffix> --param sandbox=driver-plates<suffix>`: completed, exit code `0`.
- **Broken sandbox:** run it against `broken-route<suffix>`: failed; "check route resolve routes" fails, and the ride
  never gets past "Resolving routes".
- **Check:** `<T>/bin/sd plan execution get <execution id>` and `… plan execution logs <execution id> e2e`, or the
  runs in the dashboard.
- **More:** install the agent skills that author and run Plans for your own services:
  `npx skills add signadot/agent-skills --skill signadot-plan` and `--skill signadot-validate`.

## Tear down

```bash
"$T/bin/sd" sandbox delete broken-route<suffix>
"$T/bin/sd" plan tag delete hotrod-e2e<suffix>
```

Don't try `plan delete`: Signadot keeps a plan that has run, as the record of its executions, and refuses to delete it
("cannot delete a plan that has been executed"). With its tag gone, nothing points at it. The recorded `plan <id>`
stays in the trial log for reference.

The two org settings stay; teardown lists them for the user to revert.

## Docs

https://www.signadot.com/docs/tutorials/quickstart/plan-based-validation.md, where a coding agent authors the Plan
with the `signadot-plan` skill. The trial ships a ready-made spec and only looks up the org's action ID.
