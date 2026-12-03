---
name: test-charger
description: Test a real EV charger against TimeTick's CSMS over OCPP 1.6, 2.0.1 or 2.1.
argument-hint: "[charge point identity] [what the test should prove]"
disable-model-invocation: true
---

Test the user's real charger against TimeTick's CSMS. Follow the `timetick-testing` skill for each step. Use anything the user already said, including text after the command.

1. The TimeTick tools come from the `timetick` MCP server. If your client loads tools on demand, search for them by name, such as `whoami` or `list_simulators`, before you decide a tool is missing. If they are still missing, ask the user to sign in to TimeTick from the client: `/mcp` in Claude Code, `/mcp login timetick` in Codex, `/mcp auth timetick` in Gemini CLI. Then call `whoami`.
2. Check `list_hardware` for the charger. If it isn't registered, ask only for what is still missing:
   - the charge point identity configured on the charger (TimeTick stores it as the serial number),
   - the protocol: OCPP 1.6, 2.0.1 or 2.1,
   - manufacturer, model, firmware version and connectors.
3. Ask what the test should prove. With no preference, propose a full charging session.
4. Use the project's TIMETICK endpoint for that protocol. For 2.1, create one. Register the charger with `create_hardware` if needed.
5. Give the user the URL from `get_hardware` to set on the charger, and wait until it is online.
6. Build the test. Look for a template with `list_test_templates`, target `HARDWARE` and the protocol. If none fits, build it from `list_actions`.
7. Confirm that someone is at the charger, then run the test with `run_test` and `hardware`. TimeTick sends the `Remote:` steps. Before each charger-side step, tell the user what to do at the charger.
8. Report the result. For a failure, give the cause with the OCPP messages that show it, and the fix.
