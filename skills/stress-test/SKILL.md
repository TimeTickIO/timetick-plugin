---
name: stress-test
description: Run a Stress Test against your CSMS, with the same test on many TimeTick simulators at once.
argument-hint: "[CSMS URL] [number of simulators]"
disable-model-invocation: true
---

Run a Stress Test against the user's CSMS. Follow the `timetick-testing` skill for each step. Use anything the user already said, including text after the command.

1. The TimeTick tools come from the `timetick` MCP server. If your client loads tools on demand, search for them by name, such as `whoami` or `list_simulators`, before you decide a tool is missing. If they are still missing, ask the user to sign in to TimeTick from the client: `/mcp` in Claude Code, `/mcp login timetick` in Codex, `/mcp auth timetick` in Gemini CLI. Then call `whoami`.
2. Ask only for what is still missing:
   - the public `ws://` or `wss://` URL of the CSMS, without the charge point identity. Each simulator appends its name to the URL.
   - the protocol: OCPP 1.6, 2.0.1 or 2.1.
   - whether the CSMS uses Basic Auth. If it does, ask for the password the CSMS expects. It is the user's CSMS password, not a TimeTick secret.
   - how many simulators.
   - what each simulator should do. With no preference, propose a full charging session.
3. Before creating anything, confirm the number of simulators and the target CSMS URL with the user. Use an EXTERNAL endpoint with that URL and protocol. Reuse simulators already on it (`list_simulators`). If it has more than the user asked for, run on exactly that many with `simulatorIds`, or tell the user the real count before using them all. Create the missing ones with `create_simulators_bulk` and one base name. If simulators with that base name exist, pass `startNumber` one above the highest existing suffix. Tell the user the identities their CSMS must accept: `<baseName>_<startNumber>` to `<baseName>_<startNumber + amount - 1>`. For Basic Auth, first call `create_ocpp_config` with `copyFrom` set to the model's OCPP config and items for `SecurityProfile` and the password (`AuthorizationKey` on 1.6, `BasicAuthPassword` in `SecurityCtrlr` on 2.0.1 and 2.1), and pass the new config as `ocppConfigId` to `create_simulators_bulk`. Set the keys on reused simulators with `update_simulator_ocpp_key`.
4. Build a test with one slot that starts with Power On Charger and ends with Power Off Charger. Avoid `Remote:` steps unless the CSMS sends that command by itself, because each one waits for the CSMS on every simulator.
5. Run the test on one simulator with `run_test` first, after the user agrees to a trial run against their CSMS. Fix any failure before going further.
6. Tell the user the number of simulators and the target, and start only after they confirm. Start it with `run_stress_test`: with `simulatorIds` when only some of the endpoint's simulators should run, otherwise with `allSimulators` and `endpointId`, so only simulators on this CSMS endpoint join. Then find it with `list_stress_tests` and follow it with `get_stress_test`.
7. Report the counts of completed, failed and skipped runs. To find causes, call `list_test_runs` with this `stressTestId` and `status: ["FAILED"]`, then call `get_test_run_details` on three of the runs. Group the failures by cause, with the OCPP messages that show each cause and the fix.
