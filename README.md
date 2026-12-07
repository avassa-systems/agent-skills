# agent-skills

Claude Code skills for generating Avassa payloads: application specs, application deployments, and Strongbox vaults/secrets.

## Contents

| Plugin   | Skill             | Description                                                                     |
|----------|-------------------|---------------------------------------------------------------------------------|
| `avassa` | `avassa-app-spec` | Writes Avassa application specs, deployments and Strongbox vaults/secrets (YAML) |

## Output

The skill writes payloads in `supctl patch` format (each document carries `x-path` and `x-operation` headers). By default all payloads (TLS CA, vault, secrets, application, and an application deployment only when asked for) go in a single multi-document YAML file, applied with:

```sh
supctl patch < myapp.yaml
```

To get one numbered file per payload instead (as in the [Avassa application examples](https://gitlab.com/avassa-public/application-examples)), ask for it, e.g. "put each resource in a separate file". You can also ask Claude to split or merge existing output.

## Installation

This repository is a Claude Code plugin marketplace (`avassa-skills`) containing the `avassa` plugin. The marketplace manifest is `.claude-plugin/marketplace.json`, the plugin manifest is `.claude-plugin/plugin.json`, and the skill lives in `skills/avassa-app-spec/`.

From inside Claude Code (2.1.275 or later):

```
/plugin install avassa --marketplace avassa-systems/agent-skills
```

Or in two steps, on any version:

```
/plugin marketplace add avassa-systems/agent-skills
/plugin install avassa@avassa-skills
```

Or from the shell:

```sh
claude plugin marketplace add avassa-systems/agent-skills
claude plugin install avassa@avassa-skills
```

Restart Claude Code (or run `/reload-plugins` if available) after installing. The skill then loads automatically when you ask Claude to write Avassa application specs, deployments or secrets.

### From a local clone

```sh
git clone git@github.com:avassa-systems/agent-skills.git
```

```
/plugin marketplace add /path/to/agent-skills
/plugin install avassa@avassa-skills
```

To try the plugin without installing it, start Claude Code with `claude --plugin-dir /path/to/agent-skills`.

### Manual install (without the plugin system)

Copy the skill directory into your personal skills folder:

```sh
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/avassa-app-spec ~/.claude/skills/
```

## Updating

Refresh the marketplace to pull the latest version from GitHub, then update the plugin:

```
/plugin marketplace update avassa-skills
```

```sh
claude plugin update avassa@avassa-skills
```

Restart Claude Code afterwards to load the new version.

If you installed manually, pull the repository and copy the skill directory again:

```sh
cd /path/to/agent-skills
git pull
cp -r skills/avassa-app-spec ~/.claude/skills/
```

### For maintainers

Bump `version` in `.claude-plugin/plugin.json` when releasing changes, so installed copies detect the new version.

## Uninstalling

```
/plugin uninstall avassa@avassa-skills
/plugin marketplace remove avassa-skills
```

If you installed manually:

```sh
rm -rf ~/.claude/skills/avassa-app-spec
```

## License

See [LICENSE](LICENSE).
