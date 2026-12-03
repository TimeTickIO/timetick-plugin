---
name: demo
description: Run one simulator through a charging session against TimeTick's own CSMS. You don't need a CSMS.
argument-hint: "[OCPP 1.6 | 2.0.1 | 2.1]"
disable-model-invocation: true
---

Run one simulator through a short charging session against TimeTick's own CSMS. Follow the `timetick-testing` skill for the details of each tool. Use anything the user already said, including text after the command.

1. If the user didn't ask for the demo by name, confirm before creating anything or running a test.
2. The TimeTick tools come from the `timetick` MCP server. If your client loads tools on demand, search for them by name, such as `whoami` or `list_simulators`, before you decide a tool is missing. If they are still missing, ask the user to sign in to TimeTick from the client: `/mcp` in Claude Code, `/mcp login timetick` in Codex, `/mcp auth timetick` in Gemini CLI. Then call `whoami`.
3. Call `get_context`. If the account has no project, create one with `create_project`, named "My project", with the user's timezone. Ask for it if you don't know it. Tell the user that this starts their free trial.
4. Use the protocol the user asked for. If they didn't name one, use OCPP 2.0.1 and say so.
5. Tell the user that demo runs count toward their plan's usage, like any other test run.
6. Reuse what an earlier demo created, and create only what is missing:
   - Endpoint: the project's TIMETICK endpoint for the protocol. For 2.1, create one with type TIMETICK and protocol `OCPP_2_1`.
   - Model: any model of that protocol that has an OCPP config. If there is none, create a manufacturer and a model with one connector, the protocol's simulator config (`list_simulator_configs`) and its OCPP config (`list_ocpp_configs`).
   - Simulator: reuse only a simulator named exactly `demo-ocpp16`, `demo-ocpp201` or `demo-ocpp21` for the protocol, on that endpoint. Simulator names are unique per endpoint only. Otherwise `create_simulator` with that name, the model and the endpoint.
   - Test: reuse only a test named exactly `Demo: charging session (OCPP <version>)` for that protocol.
7. Don't power the simulator on separately. The test starts with Power On Charger, so the log shows the boot.
8. If there is no demo test yet, build it from `list_actions`, named `Demo: charging session (OCPP <version>)`, with these steps, after checking their names for the protocol: Power On Charger, Plug In Connector, Use RFID Card, Charge a Vehicle with `min` and `max` of 60 seconds, Plug Out Connector, Power Off Charger.
9. Run it with `run_test` and follow it with `get_test_run` until it ends.
10. Show the result, then the OCPP messages from `get_simulator_logs` for the run. Explain each message in one line, for example what `Authorize` asked and what the CSMS answered.
11. Finish with the next step. To test their own CSMS, the user runs the `test-csms` command (`/timetick:test-csms` in Claude Code and Gemini CLI, `$test-csms` in Codex). To test a real charger, the `test-charger` command.
