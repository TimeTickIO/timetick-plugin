---
name: timetick-testing
description: Test an OCPP CSMS with TimeTick simulators, test a real EV charger against TimeTick's CSMS, or run a Stress Test, over OCPP 1.6, 2.0.1 or 2.1. Use when the user wants to test their CSMS or their charger, load-test a CSMS, or understand a TimeTick test run. Covers sign-in, setup, building tests, running them and reading the results.
---

# Testing with TimeTick

TimeTick has two setups. Pick one before creating anything, because it decides the endpoint, who sends `Remote:` steps and who does charger-side steps.

| Under test | Connection | Endpoint type | Charger-side steps (plug in, RFID, charging) | `Remote:` steps (commands from the CSMS) |
| --- | --- | --- | --- | --- |
| The user's CSMS | TimeTick simulators connect to the user's CSMS | EXTERNAL | The simulator does them | They wait for the user's CSMS to send the command |
| The user's real charger | The charger connects to TimeTick's CSMS | TIMETICK | A person does them at the charger | TimeTick sends them |

A Stress Test runs one test on many simulators at once against the user's CSMS.

Protocols: OCPP 1.6, 2.0.1 and 2.1. Treat 2.1 as its own protocol (`OCPP_2_1`), not as a variant of 2.0.1.

Portal names, for when you send the user to https://app.timetick.io: an endpoint is a "System", test slots are "Requirements", a parallel step column is a "Stream", and test plans are under "Compliance".

Talk to the user in these terms: test, test plan, test run, simulator, hardware, Stress Test, model, manufacturer, endpoint. Tool output may use other internal names; don't repeat them.

## 1. Sign in and pick a project

1. The TimeTick tools come from the `timetick` MCP server. If your client loads tools on demand, search for them by name, such as `whoami` or `list_simulators`, before you decide a tool is missing.
2. The user signs in to TimeTick from the client, which opens TimeTick in the browser, where the user signs in or signs up and clicks Allow. Until then the client lists no TimeTick tools. If they are missing, or a tool says the sign-in is no longer accepted, ask the user to sign in: `/mcp` in Claude Code, `/mcp login timetick` in Codex (or `codex mcp login timetick` in a shell), `/mcp auth timetick` in Gemini CLI. Then call `whoami`.
3. Never ask for a TimeTick password or API key in chat. API keys are created, rotated and deleted only in the portal.
4. To switch accounts, the user signs out of TimeTick in the client, connects again and chooses "Use a different account" on the Allow page.
5. Call `get_context`. An account with no project gets one from `create_project`, which also starts the free trial. Ask the user for the project's timezone. With several projects, ask the user which one, then pass its name or id as `project` to each tool. More projects need payment details in the portal.
6. If `get_context` says the project is read-only, do what it says. If the trial never started because onboarding in the portal was left unfinished, the owner starts it with `start_trial`. A project without an active plan needs one in the portal.

## 2. Ask only what you can't look up

- What is under test: the user's CSMS or a real charger.
- The protocol.
- For a CSMS: its public `ws://` or `wss://` URL without the charge point identity, the identity the CSMS accepts, and whether it uses Basic Auth. The simulator appends its name to the URL, so the identity becomes the simulator name. If any identity works, pick one and tell the user.
- For a charger: the charge point identity configured on the charger (TimeTick stores it as the serial number), manufacturer, model, firmware version and connectors.
- What the test should prove. With no preference, propose a full charging session: power on, plug in, RFID authorization, charging, plug out, power off.
- For a Stress Test: how many simulators.

Find everything else with `list_*` tools. Never ask for ids.

## 3. Set up a CSMS test

Check what exists before creating anything.

1. Endpoint: find it with `list_endpoints`, or `create_endpoint` with type EXTERNAL, the protocol and the public URL. Simulators connect from TimeTick's cloud, so localhost and private addresses are refused. Ask for a public host or a tunnel.
2. Model: find one with `list_models`, or `create_model`. It needs a manufacturer (`list_manufacturers`, `create_manufacturer`), a simulator config (`list_simulator_configs`; new projects have a default per protocol) and an OCPP config (`list_ocpp_configs`) on every protocol. Without `ocppConfigId`, `create_model` uses the project's default OCPP config for the protocol.
3. Simulators: `create_simulator` named after the identity the CSMS accepts, or `create_simulators_bulk` for many, named `<baseName>_1`, `<baseName>_2` and so on. Both finish in the background. The simulator name is the charge point identity, so the user's CSMS must accept it.
4. Basic Auth: ask the user for the password their CSMS expects. It is their CSMS password, not a TimeTick secret. It must be 16 to 40 characters, and the username is the simulator name. The simulator sends Basic Auth only when `SecurityProfile` is 1 (`ws://`) or 2 (`wss://`). Set the keys with `update_simulator_ocpp_key`:
   - OCPP 1.6: `SecurityProfile` and `AuthorizationKey` (the password). The default 1.6 config has profile 0 and no key. The tool adds both keys if the simulator doesn't have them yet.
   - OCPP 2.0.1 and 2.1: `SecurityProfile` and `BasicAuthPassword`, both in component `SecurityCtrlr`. The default config has profile 1 with a placeholder password, so always set the real one.

   Check the current values with `get_simulator_config` and `keys: "Security"` (on 1.6, `keys: "Security,AuthorizationKey"`). For many simulators, create an OCPP config with `create_ocpp_config`, `copyFrom` set to the model's config and these keys, and create the simulators with its `ocppConfigId`. Client certificates are set in the portal.
5. Call `power_on_simulator`, then `get_simulator` until `networkStatus` is online. If it stays offline, check the URL, the identity and Basic Auth, then read `get_simulator_logs`.

## 4. Set up a real charger test

1. Endpoint: a TIMETICK endpoint for the charger's protocol from `list_endpoints`. New projects have one for 1.6 and one for 2.0.1. For 2.1, create one with `create_endpoint`, type TIMETICK and protocol `OCPP_2_1`.
2. Model: `list_models` or `create_model`, with the charger's connectors.
3. Check `list_hardware` for the charger. If it isn't there, `create_hardware` with the endpoint and the model. Pass the charge point identity configured on the charger as the serial number.
4. Call `get_hardware` and give the user `endpoint.uri` to configure on the charger. Check again until `networkStatus` is online.

## 5. Build the test

Start from a template where one fits: `list_test_templates` with the protocol and a target, then `create_test_from_template`. Target `CSMS` gives tests of a CSMS with a simulator, such as `TC_G_06_CSMS`. Target `HARDWARE` gives tests of a real charger. If no template fits, call `list_actions` for the protocol, then `create_test`:

- `list_actions` shows each step's arguments with type, required flag and default. `get_action` shows nested fields such as `chargingProfile`. Step names differ between protocols.
- Steps address a connector on 1.6, and an EVSE and connector on 2.0.1 and 2.1. EVSE ids are required on 2.0.1 and 2.1 and not allowed on 1.6.
- `expectedResults` make a step pass or fail on its own, for example `{ command: "Authorize", response: { status: "Accepted" } }`. `list_expected_result_commands` lists the fields. `strict` fails the step on any message that isn't listed.
- On 2.0.1 and 2.1 a transaction starts at the first point listed in `TxStartPoint`. The default, `EVConnected,Authorized`, starts it at plugging in (`TransactionEvent` Started, `CablePluggedIn`), and authorizing then sends `TransactionEvent` Updated (`Authorized`). Check it with `get_simulator_config` and `keys: "TxCtrlr"` before you expect Started on a step.
- A `Remote:` step on a simulator waits 10 minutes by default. Its `interval` argument changes the wait.
- `stream` puts steps in parallel columns. Keep Power On and Power Off in the first column, and give each parallel session its own connector (1.6) or EVSE (2.0.1, 2.1).
- `stopTestOnFailure` ends the test when that step fails.
- If the simulator config has `useRemoteTemplates: true`, a remote start plays a full transaction by itself, so don't add `Charge a Vehicle`. With `false`, add it.
- `slots` are for tests where several simulators interact, such as load sharing on one site.

## 6. Run

- One simulator or one charger: `run_test` with `simulator` or `hardware`.
- A test with several slots: `run_test` with `assignments`.
- A Stress Test: `run_stress_test` with `simulatorIds`, or `allSimulators` with filters, for a test with one slot. With `allSimulators`, pass `endpointId` so only simulators on the user's CSMS endpoint join. It starts in the background. Find it with `list_stress_tests` (pass `testId`), follow it with `get_stress_test` and stop it with `stop_stress_test`. Don't start it twice.
- Several tests in a row on one simulator or charger: `create_test_plan`, then `launch_test_plan`. Stop it with `stop_test_plan`.
- `run_step` runs one step right away. Use it to check a setup before a full test.

A simulator or charger runs one test at a time. If `run_test` reports it busy, tell the user which run holds it and ask before calling `stop_test_run` or passing `onConflict: FORCE_RUN`.

## 7. Follow the run

Poll `get_test_run`. `get_test_run_details` shows the steps.

- `Remote:` step on a simulator: tell the user which command to send from their CSMS, to which simulator, and how long the step waits.
- Charger-side step on hardware: tell the user what to do at the charger.

A waiting step with expected results finishes on its own. Without them, ask the user what happened, then call `complete_test_step` or `fail_test_step` with the step id.

## 8. Find the cause and report

On a failure, find the cause before rerunning:

1. If the user doesn't give a run, take the newest failed entry from `list_latest_test_runs`. An entry with `totalCount` above 1 is a Stress Test: use its `stressTestId`.
2. For a Stress Test, `get_stress_test` gives only counts. Call `list_test_runs` with that `stressTestId` and `status: ["FAILED"]`, then read three of the runs with `get_test_run_details`.
3. `failReason` from `get_test_run`.
4. The failed step's expected and actual result in `get_test_run_details`.
5. `get_simulator_logs` around the time of the failure. Use `action` to narrow it to one OCPP message.
6. `get_simulator_config` for the simulator's behavior and OCPP keys. It lists every key on one line; pass `keys`, such as "SecurityCtrlr" or "Heartbeat", to see the matching ones in full.

Propose one concrete fix, such as a key change with `update_simulator_ocpp_key` or a fix on the user's CSMS. Rerun only after the fix.

Report what ran, pass or fail, the duration, each failed step with its reason, the OCPP messages that show it, and the next step. For a Stress Test, give the counts from `get_stress_test` and the most common failure reasons.

## Rules

- Confirm before deleting anything, and before stopping a run you didn't start.
- With several projects, pass the project name or id as `project` to each tool.
- `simulator` arguments accept a name, an id or a portal link.
- When unsure how something in TimeTick works, search the docs with `search_docs` and read the page with `read_docs` instead of guessing.
- When a tool you need isn't available, the user does it in the portal. Some clients, such as Codex, load only the core tools: deleting things, tags, API keys, your profile, renaming or deleting a project, and changing or deleting a test run are then done in the portal.
- The portal is still needed for billing and plans, inviting team members, password reset, client certificates, and creating, rotating or deleting API keys.
