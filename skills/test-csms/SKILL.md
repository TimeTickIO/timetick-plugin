---
name: test-csms
description: Test your CSMS with TimeTick simulators over OCPP 1.6, 2.0.1 or 2.1.
argument-hint: "[CSMS URL] [what the test should prove]"
disable-model-invocation: true
---

Test the user's CSMS with TimeTick simulators. Follow the `timetick-testing` skill for each step. Use anything the user already said, including text after the command.

1. The TimeTick tools come from the `timetick` MCP server. If your client loads tools on demand, search for them by name, such as `whoami` or `list_simulators`, before you decide a tool is missing. If they are still missing, ask the user to sign in to TimeTick from the client: `/mcp` in Claude Code, `/mcp login timetick` in Codex, `/mcp auth timetick` in Gemini CLI. Then call `whoami`.
2. Ask only for what is still missing:
   - the public `ws://` or `wss://` URL of the CSMS, without the charge point identity. The simulator appends its name to the URL.
   - the charge point identity the CSMS accepts. It becomes the simulator name. If any identity works, pick one and tell the user.
   - the protocol: OCPP 1.6, 2.0.1 or 2.1.
   - whether the CSMS uses Basic Auth. If it does, ask for the password the CSMS expects. It is the user's CSMS password, not a TimeTick secret.
   - what the test should prove. With no preference, propose a full charging session.
3. Use an EXTERNAL endpoint with that URL and protocol. Reuse a simulator on it with that name. Otherwise create one. Set Basic Auth on the simulator if needed.
4. Power the simulator on and wait until it is online. If it stays offline, find out why before going further.
5. Build the test. Look for a template with `list_test_templates`, target `CSMS` and the protocol. If none fits, build it from `list_actions`.
6. Run it with `run_test`. Before each `Remote:` step, tell the user which command to send from their CSMS.
7. Report the result. For a failure, give the cause with the OCPP messages that show it, and the fix.
