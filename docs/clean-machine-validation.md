# Clean-machine beta validation

Use a disposable project and a fresh OS user or isolated test machine to confirm what a new 5thDev Fabric MCP user receives.

## 1. Record your environment

```bash
node --version
npm view @cognisos/fabric-mcp@beta version dist.integrity
```

Use Node.js 20.18.1 or newer, a supported macOS or Linux environment, a supported coding agent and a 5thDev account. Linux requires an unlocked system keyring. See the [Quickstart](https://docs.5thdev.ai/start/quickstart) for platform details.

## 2. Set up and verify

```bash
cd /path/to/test-project
npx -y @cognisos/fabric-mcp@beta setup
npx -y @cognisos/fabric-mcp@beta doctor
```

Complete the browser sign-in if requested, wait for setup to report success, and check doctor in the same project. If setup fails, preserve the output before retrying. Keep existing Fabric data and credentials intact while diagnosing the problem.

Fully restart your client and open a fresh conversation. Ask the agent to report Fabric and Fractal status for the test project.

## 3. Exercise real workflows

1. Ask the agent to find a real symbol and explain its callers or dependencies. Verify the source locations against the checkout.
2. Ask for the potential impact of a change and the affected tests.
3. Tell the agent to remember a non-sensitive test fact. Confirm the save succeeded.
4. Close the conversation and open a fresh one in the same project. Ask for the fact and its supporting reference.
5. If a second compatible agent is connected to the same Fabric, repeat the recall check in that agent.
6. Ask the agent to leave a handoff and check that a fresh conversation can retrieve it.

Record the actual results and any unsupported or unavailable operation. A passing connection check establishes readiness. The separate memory and code exercises establish whether the workflows worked.

## Optional plugin check

Follow the [Fabric Agent plugin guide](https://docs.5thdev.ai/integrations/fabric-agent-plugin). For Cursor's repository candidate, use **Customize → From GitHub Repository** with the official 5thDev repository. Record the client and plugin versions and confirm the plugin appears in the client. Open a new conversation and repeat the Fabric status and code lookup checks. Client support for native lifecycle observation must be verified separately.

## Report a failure

Open a [GitHub issue](https://github.com/cognisos-ai/5thDev/issues) with your package version, operating system, architecture, Node.js version, coding client, failing step, sanitized output and whether you used a fresh conversation.

Keep credentials, tokens, private source, environment dumps and private project details out of public issue reports. See [Support](../SUPPORT.md) or [Security](../SECURITY.md) for sensitive reports.
