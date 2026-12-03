---
name: explain-run
description: Explain why a TimeTick test run failed, with the OCPP evidence and a concrete fix.
argument-hint: "[run id | portal link | my last run]"
disable-model-invocation: true
---

Explain a test run to the user. Follow the `timetick-testing` skill for the details of each tool. Don't change or rerun anything until the user agrees.

1. The TimeTick tools come from the `timetick` MCP server. If your client loads tools on demand, search for them by name, such as `whoami` or `list_simulators`, before you decide a tool is missing. If they are still missing, ask the user to sign in to TimeTick from the client: `/mcp` in Claude Code, `/mcp login timetick` in Codex, `/mcp auth timetick` in Gemini CLI. Then call `whoami`.
2. Find the run from the text after the command:
   - A run id: use it.
   - A portal link to a test run, `https://app.timetick.io/projects/<project id>/test-executions/<run id>`: take the run id, and pass the project id as `project` to each tool.
   - A portal link to a Stress Test, `.../stress-test-executions/<id>`: that id is the Stress Test id for `get_stress_test`.
   - "My last run" or nothing: take the newest failed entry from `list_latest_test_runs`, or the newest entry if none failed. An entry with `totalCount` above 1 is a Stress Test: use its `stressTestId`.
3. For a single run:
   - Call `get_test_run` for the status and fail reason.
   - Call `get_test_run_details`. Note the failed step, its expected and actual result, and when it failed.
   - Call `get_simulator_logs` for that simulator or hardware, a few minutes either side of the failure.
4. For a Stress Test:
   - Call `get_stress_test` for the counts of completed, failed and skipped runs.
   - Call `list_test_runs` with that `stressTestId` and `status: ["FAILED"]`.
   - Call `get_test_run_details` on three of the failed runs, and `get_simulator_logs` for their simulators around each failure. Group the failures by cause.
5. Check whether the failures share one cause before you explain them.
6. For a simulator, call `get_simulator_config` to check its behavior and OCPP keys. Pass `keys` with the component or key the failure points to, such as "TxCtrlr" or "Heartbeat", to see them in full.
7. Explain in plain words:
   - what the test expected,
   - what happened instead, quoting the OCPP messages that show it,
   - the cause, and whether it sits in the user's CSMS, the charger, or the test or simulator setup,
   - one concrete fix, and how to check it with a rerun.
8. If the run passed, say so and summarize what it covered.
9. Offer to apply the fix or rerun the test. Do either only after the user agrees.
