# TimeTick

The `timetick` MCP server tests a CSMS with TimeTick simulators, or a real charger against TimeTick's CSMS, over OCPP 1.6, 2.0.1 and 2.1. For anything beyond a single lookup, follow the `timetick-testing` skill.

- Call `whoami` first. If the user isn't signed in, call `login`. It opens TimeTick in the browser, where the user signs in and clicks Allow.
- Never ask for a TimeTick password or API key in chat.
- Confirm before deleting anything, and before stopping a run you didn't start.
- Commands: `/timetick:demo`, `/timetick:test-csms`, `/timetick:test-charger`, `/timetick:stress-test`, `/timetick:explain-run`. Run each of them only when the user calls it.
