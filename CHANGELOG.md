# Changelog

## 0.4.0 (2026-12-01)

- The plugin connects to the hosted TimeTick server at `https://mcp.timetick.io/mcp` and no longer needs Node.js. Your client opens TimeTick in the browser to sign in.
- The npm server `@timetick/mcp` signs in through the browser: the agent opens TimeTick, you sign in and click Allow. You can also run `npx -y @timetick/mcp@latest login` in a terminal.
- Five commands: `demo`, `test-csms`, `test-charger`, `stress-test` and `explain-run`. `test-charger` now tests a real charger only. Use `test-csms` to test a CSMS.
- OCPP 2.1, as a protocol of its own next to 1.6 and 2.0.1.
- `search_docs` and `read_docs` tools: the agent searches and reads the TimeTick docs before it guesses how a test, step or status works. They need no sign-in.
- TimeTick in Claude and ChatGPT with nothing to install: add it from the Claude connectors directory or the ChatGPT Plugins directory and sign in. Other clients can connect to `https://mcp.timetick.io/mcp`.
- In Codex the plugin loads a core tool set; deleting things, tags, API keys, your profile, renaming or deleting a project, and changing or deleting a test run are done in the portal.
- API keys are now created, rotated and deleted only in the portal. The `create_api_key`, `rotate_api_key` and `delete_api_key` tools are removed. The agent can still list keys, and signing out deletes the key it got at sign-in.
- Renamed tool inputs, so they match the names in tool output: `runId` is now `testRunId`, `planId` is now `testPlanId`, and `update_project` and `delete_project` take `project` (a name or id) instead of `projectId`. Clients that pass the old names get an error.
- `create_endpoint` and `update_endpoint` no longer take `config`. The platform stored it without using it.
- `create_simulators_bulk` now names every simulator `<baseName>_<n>`, also when it creates one.
- `get_simulator_config` and `get_ocpp_config` show one line per OCPP key. Pass `keys`, such as "SecurityCtrlr", to see the matching keys in full.
- `create_ocpp_config` takes `copyFrom`: it starts from all keys of another OCPP config of the same protocol in your project, and the keys you pass change or add to them.
