# TimeTick plugin

Test your CSMS with TimeTick simulators, or your real charger against TimeTick's CSMS, over OCPP 1.6, 2.0.1 and 2.1. You describe the test to your AI agent, and it does the setup and the run. When a step fails, it shows you the OCPP messages behind the failure.

There are two setups:

- To test your CSMS, TimeTick simulators connect to it over a public `ws://` or `wss://` address. They do the charger side of each test on their own, and steps named `Remote:` wait for your CSMS to send the command.
- To test a real charger, you connect it to TimeTick's CSMS. TimeTick sends the `Remote:` commands, and someone at the charger does the physical steps, such as plugging in.

A Stress Test runs the same test on many simulators at once against your CSMS.

The plugin connects your agent to the TimeTick MCP server at `https://mcp.timetick.io/mcp`, and adds a testing skill the agent uses on its own and five commands. It works with Claude Code, Codex and Gemini CLI. Other MCP clients can use the server directly.

## Requirements

- A TimeTick account. You can create one when you sign in.

## Install

### Claude Code

```text
/plugin marketplace add TimeTickIO/timetick-plugin
/plugin install timetick@timetick
```

From a shell:

```shell
claude plugin marketplace add TimeTickIO/timetick-plugin
claude plugin install timetick@timetick
```

### Codex

```shell
codex plugin marketplace add TimeTickIO/timetick-plugin
```

Then enter `/plugins` in Codex, install TimeTick, and start a new session. Sign in with `/mcp login timetick`.

In Codex the plugin loads a core tool set; deleting things, tags, API keys, your profile, renaming or deleting a project, and changing or deleting a test run are done in the portal.

### Gemini CLI

```shell
gemini extensions install https://github.com/TimeTickIO/timetick-plugin
```

Restart Gemini CLI after installing.

### Other MCP clients

If your client connects to remote MCP servers, add `https://mcp.timetick.io/mcp`. The client opens TimeTick in your browser to sign in.

Otherwise, run the server on your computer with Node.js 18.14 or later. Add it to your client's MCP configuration:

```json
{
  "mcpServers": {
    "timetick": {
      "command": "npx",
      "args": ["-y", "@timetick/mcp@latest"]
    }
  }
}
```

Either way, you get the tools without the commands or the testing skill.

## Sign in

Sign in once from your client:

| Client | How to sign in |
| --- | --- |
| Claude Code | `/mcp`, then sign in to the TimeTick server |
| Codex | `/mcp login timetick`, or `codex mcp login timetick` in a shell |
| Gemini CLI | `/mcp auth timetick` |

The client opens TimeTick in your browser. Sign in or create an account and click **Allow**. TimeTick then creates an API key named after your client, for example "Claude Code", and your client stays signed in. Some clients start the sign-in on their own the first time the agent uses TimeTick.

Sign in again the same way if the agent says the sign-in is no longer accepted, for example after the key was deleted in the portal.

To switch accounts, sign out of TimeTick in your client, sign in again and choose **Use a different account** on the Allow page.

### With the npx setup

Ask the agent to sign in to TimeTick. It opens TimeTick in your browser, where you sign in and click **Allow**, and the server stores the key on your computer. You can also sign in from a terminal:

```shell
npx -y @timetick/mcp@latest login
```

If no browser can reach the machine, create a key under **API keys** in the [portal](https://app.timetick.io) and set it as `TIMETICK_API_TOKEN` in the `env` of the `timetick` server in your client config. That key takes precedence over a stored sign-in.

To switch accounts, ask the agent to sign out, then sign in again and choose **Use a different account** on the Allow page.

## Commands

| Command | What it does |
| --- | --- |
| `demo` | Runs a short charging session on one simulator against TimeTick's own CSMS, then shows the OCPP messages. You don't need a CSMS. |
| `test-csms` | Tests your CSMS with simulators. Asks for the CSMS address, the protocol and what the test should prove. |
| `test-charger` | Tests your real charger against TimeTick's CSMS. Gives you the address to set on the charger and guides you through the steps at the charger. |
| `stress-test` | Runs one test on many simulators at once against your CSMS, after a single-simulator check. |
| `explain-run` | Explains why a test run failed, with the OCPP messages and a fix. Takes a run id, a portal link or "my last run". Changes nothing without asking. |

How to run a command:

- Claude Code and Gemini CLI: `/timetick:test-csms`
- Codex: type `$` and pick the skill, for example `$test-csms`

You can add details after the command, such as the CSMS address. You can also describe what you want without a command; the agent uses the testing skill.

## Examples

```text
Test my CSMS at wss://csms.example.com/ocpp on OCPP 2.0.1: a full charging session with RFID authorization.
```

```text
My charger uses OCPP 1.6. Connect it to TimeTick and check that it handles a remote start and stop.
```

```text
Run a Stress Test with 200 simulators on OCPP 1.6 against wss://csms.example.com/ocpp and tell me why runs failed.
```

## What still needs the portal

These are done in the [TimeTick portal](https://app.timetick.io), not through the agent:

- billing and plans
- inviting team members
- password reset
- client certificates for your CSMS
- creating, rotating and deleting API keys

## Data and privacy

- Your client sends the agent's tool calls, such as "create a simulator" or "run this test", to the TimeTick MCP server at `https://mcp.timetick.io/mcp`. The server runs them against the TimeTick API with your API key. It doesn't receive your conversation with the agent.
- The server keeps your API key encrypted. Your client gets its own sign-in token for the server, not the key.
- Simulators run in TimeTick's cloud and connect to your CSMS from there.
- Deleting the key under **API keys** in the portal ends the sign-in.

With the npx setup:

- The MCP server runs on your computer. It sends the agent's tool calls to the TimeTick API at `https://app.timetick.io/graphql`, together with your API key and the server version.
- During sign-in, the browser passes a one-time code back to a local address on your computer (`127.0.0.1`), and the server exchanges it for the key. The key is stored in `~/.timetick/credentials.json`, readable only by your user. The file holds one key for the TimeTick address it was created for.
- Signing out deletes the key on TimeTick and removes the file.
- When the agent checks your sign-in status, the server asks the npm registry whether a newer version is available.

See the [TimeTick privacy policy](https://timetick.io/privacy-policy) for how TimeTick handles account and test data.

## Update

The hosted server updates on its own. With the npx setup, the server runs as `@timetick/mcp@latest`, so restarting the client picks up a new version. To update the plugin itself:

| Client | Command |
| --- | --- |
| Claude Code | `claude plugin update timetick@timetick` |
| Codex | `codex plugin marketplace upgrade timetick` |
| Gemini CLI | `gemini extensions update timetick` |

## Uninstall

Uninstalling doesn't delete the API key TimeTick created when you signed in. Delete it under **API keys** in the portal.

| Client | Command |
| --- | --- |
| Claude Code | `claude plugin uninstall timetick@timetick` |
| Codex | Enter `/plugins`, open TimeTick and select **Uninstall plugin** |
| Gemini CLI | `gemini extensions uninstall timetick` |

## Troubleshooting

### The agent says my CSMS address is refused

Simulators connect from TimeTick's cloud, so `localhost` and private addresses such as `192.168.x.x` can't work. Use a public address, or expose your local CSMS through a tunnel.

### A simulator stays offline

Check the address and path, and that the protocol of the endpoint matches your CSMS. The address must not include the charge point identity, because the simulator appends its own name, and your CSMS must accept that name. If your CSMS uses Basic Auth, give the agent the password your CSMS expects. Then ask the agent to read the simulator's OCPP log.

### Sign-in doesn't open a browser

Start the sign-in from your client, as shown under [Sign in](#sign-in). In Codex, `codex mcp login timetick --no-browser` prints the link instead of opening it.

With the npx setup, the agent shows a link instead. Open it on the same computer. On a remote machine over SSH, run `npx -y @timetick/mcp@latest login --no-browser`, forward the port shown in the link with `ssh -L <port>:127.0.0.1:<port> <host>`, and open the link locally. Pass `--port <port>` to choose the port in advance.

### Sign-in says `TIMETICK_API_TOKEN` is set

This happens with the npx setup. A key in the client config always takes precedence. To sign in through the browser, remove it and restart the client.

### A `Remote:` step failed after 10 minutes

The step waited for your CSMS to send the command. Send it sooner, or ask the agent to give the step a longer wait.

### The project is read-only

Either the trial never started or the project has no active plan. If onboarding in the portal was left unfinished, the agent can start the trial. Plans are chosen in the portal.

### No TimeTick tools after installing

Restart the client and finish the sign-in in the browser. The client lists the TimeTick tools only after you sign in.

## Support

Write to [support@timetick.io](mailto:support@timetick.io), or use the [contact page](https://timetick.io/contact).

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).
