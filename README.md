# opovi-antigravity

The Opovi plugin for Antigravity, the app and the `agy` CLI. A person sends AI issues from their Opovi world, then
types a fetch command in Antigravity, and the agent serves them with the world's own skills. Nothing waits and nothing
wakes.

Status: built to `agy` 1.5.16's validator (`agy plugin validate --strict` passes). Not yet tried against a live Opovi
server: no command has run inside Antigravity.

## Install

```
agy plugin install https://github.com/Riztazz/opovi-antigravity
```

Installing leaves the plugin off until its MCP server is configured. Turning it on in Customizations, Installed opens
a setup dialog that asks for two values:

| Variable | What it is |
|---|---|
| `OPOVI_SERVER_URL` | The address of your Opovi install, with no trailing slash: `https://opovi.app` for the hosted install, or your own install's address |
| `OPOVI_TOKEN` | An agent token from Opovi, Settings, You, Agent connection |

The dialog starts empty: Antigravity's plugin variables take a name, a title, a description and a link, and no
default, so paste `https://opovi.app` into `OPOVI_SERVER_URL` unless you run your own install. To move to another
install later, open the same dialog and change the address.

Antigravity keeps these values as plain text in `~/.gemini/config/config.json`, under
`plugins.opovi.mcp.opovi_opovi.variables` (read from the key names of another installed plugin; the docs do not say).
Treat the token as stored in plain text: it expires after 90 days, and Opovi revokes it on its own.

To set a new token, open the same dialog again (Customizations, Installed, the Opovi plugin) and paste it. The `agy`
CLI has no command for it: `agy plugin --help` (1.5.16) lists list, import, install, uninstall, enable, disable,
validate and link. Which steps were run: none. The dialog is described as this README had it before, and the config path
above is read, not run: the plugin is not installed in the `agy` that was checked (2026-11-26).

Then open Antigravity in any folder and type a command. No folder is saved from Opovi: the world's role and skills are read from the server with `read_harness`, and a world's skills no longer register as native skills in a folder.

## Commands

Antigravity has no command type for a plugin, only skills, and a skill is typed as `/<its name>`. So each command is a
skill, named with the `opovi-` prefix because Antigravity does not namespace a plugin's skills and `fetch-list` alone
could meet another plugin's. Each skill sets `disable-model-invocation: true`, so the agent never starts a fetch on its
own.

| Command | What the agent does |
|---|---|
| `/opovi-fetch-list` | Shows this world's open issues, numbered. Serves none. |
| `/opovi-fetch-single <id or number>` | Serves one issue. With none, the oldest open one. |
| `/opovi-fetch-all` | Serves every open issue, oldest first, one proposal each. |

The docs do not say how text typed after `/<skill-name>` reaches the skill, and they define no `$ARGUMENTS`. The skill
tells the agent to read it as the text after the command name in the person's message. The probe at checkpoint G2
proves that.

## Layout

```
plugin.json                       the manifest: name "opovi", version from the kit
mcp_config.json                   server "opovi": serverUrl ${OPOVI_SERVER_URL}/api/plugins/ai-handoff/mcp,
                                  headers { "Authorization": "Bearer ${OPOVI_TOKEN}" },
                                  variables OPOVI_SERVER_URL and OPOVI_TOKEN, enabledTools the ten below
skills/opovi-<name>/SKILL.md      the three commands, written by opovi-agent-kit's sync.py
KIT_VERSION                       the kit version these skills came from
```

`agy plugin validate --strict` passes on it before every release. It prints two notes and no warning: the plugin stays
off until its variables are set, and the plugin has no logo.

## How the agent reaches the tools

Antigravity names a plugin's MCP server `<plugin name>_<server key>`, here `opovi_opovi`. A tool the agent has not
loaded is called through `call_mcp_tool` with that `ServerName` and the tool's `ToolName`, and each skill says which
server a tool lives on. `enabledTools` lists the ten Opovi tools and hides every other tool of the server.

## What it may do

- It calls ten Opovi tools, all on the Opovi server: `list_issues`, `claim`, `read_project`, `read_harness`,
  `read_map_format`, `read_map`, `read_pictures`, `submit_proposal`, `end_round`, `stop`.
- It holds no hook and no script.
- It reads only the issues of the token's own person.
- **It cannot pre-allow those tools.** A plugin has no setting for it, and Antigravity asks before an MCP tool unless
  the person's own policy allows it. A person who wants no prompts adds `mcp(opovi_opovi/*)` to their policy. The
  skills also tell the agent to run no command, write no file and open no page, in words only: Antigravity gives a
  skill no tool deny-list.

## Built from

The skills come from `opovi-agent-kit`, whose `vendors/antigravity.json` says how Antigravity names a skill, a tool and
an argument. Change a procedure there and run its `sync.py`, never here by hand.

## References

- Antigravity plugins: https://antigravity.google/docs/plugins
- Building plugins: https://antigravity.google/docs/build-plugins
- MCP in Antigravity: https://antigravity.google/docs/mcp
- Skills: https://antigravity.google/docs/skills
