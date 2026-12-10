# Infinity Authoring for Devin CLI

Devin installs this plugin from its Git repository. The plugin bundles the `pega-setup` and `pega-assistant` skills and registers the `pega-infinity-authoring` MCP server, which starts through the pinned `@pega/infinity-authoring-plugin` npm package. On first use the package downloads the MCP server and skills from the [GitHub releases](https://github.com/pegasystems/infinity-ai-plugins/releases) of this repository, verifies their SHA-256 hashes, and caches them in `~/.infinity-rules-mcp/`.

## Prerequisites

- Node.js 22.14 or later, with `npx` available on the PATH where Devin runs the MCP server.
- Java 17 or later, available as `java` in the same environment.
- Access to npm and GitHub on first use, and to your Pega Infinity environment.

## 1. Install the plugin

Authenticate with `devin auth login`, then install the plugin from the repository subfolder:

```bash
devin plugins install pegasystems/infinity-ai-plugins#plugins/pega/infinity-ai-plugins/devin
```

Devin shows the skills and MCP server the plugin adds before installing; pass `-y` to skip the prompt. Use `--local` to install on this machine only.

Confirm the install with `devin plugins list` and `devin plugins info infinity-authoring`.

## 2. Configure the Pega connection

Ask Devin to run the `pega-setup` skill, or create or update the MCP run-time configuration file yourself:

- macOS and Linux: `~/.infinity-rules-mcp/config.json`
- Windows: `%USERPROFILE%\.infinity-rules-mcp\config.json`

```json
{
  "pega_base_url": "https://your-pega-environment.example.com",
  "pega_oauth_client_id": "34233104330833666523",
  "pega_infinity_version": "26-1"
}
```

Set `pega_infinity_version` to the directory name that matches the target environment:

- Pega Infinity 24.2: `24-2`
- Pega Infinity 25.1: `25-1`
- Pega Infinity 26.1: `26-1`

Set `pega_base_url` to the Pega environment root URL only; do not include `/prweb` or another path segment. Use a different `pega_oauth_client_id` only when the Pega environment requires a custom client ID.

## 3. Verify the setup

Start a new Devin session after installing or updating the plugin. Confirm that the `pega-infinity-authoring` MCP server is enabled, then ask Devin to use the `pega-setup` skill. Verify the local run time and remote Pega connection separately:

1. Use `list-skills` to confirm the bundled Pega skills are available.
2. Use `list-available-applications` or `get-application` to confirm that Devin can connect to the configured Pega environment.

If the server does not start, run `node -v` to confirm Node.js 22.14 or later, `npx --version` to confirm `npx` is available, and `java -version` to confirm Java 17 or later. Confirm that `pega_base_url` and `pega_infinity_version` are set in `~/.infinity-rules-mcp/config.json`.

## Updating

Run `devin plugins update infinity-authoring` to refresh the plugin's skills and MCP launcher pin, then restart the Devin session. The MCP server release is chosen by the launcher version pinned in the plugin, so a new server release arrives with a new plugin version.

## Notes

- Devin plugin MCP servers start with the session. This plugin does not use hooks or rules.
- This plugin ships its own `.devin-plugin/plugin.json` and skills, so it does not depend on the Claude plugin layout or on Claude-only `${user_config.*}` placeholders.

For Devin plugin format details, see the [Devin CLI plugins documentation](https://docs.devin.ai/cli/extensibility/plugins/overview.md).
