# appctl for Unraid

`appctl` installs Docker apps from the **Community Applications** store on an Unraid server from
the command line – with the same result as clicking **Install → Apply** in the WebUI – and changes
existing containers like **Edit → Apply**. Built for AI agents and scripts, usable by humans.

*Independent community project – not affiliated with or endorsed by Lime Technology or the
Community Applications project.*

**[Install](docs/INSTALL.md) · [Usage](docs/USAGE.md) · [For AI agents](AGENTS.md) · [Development](docs/DEVELOPMENT.md)**

```
$ appctl search example                                  # find the app's exact name
$ appctl options example-app --set 80=8080              # all settings + problems
$ appctl install example-app --set 80=8080 --dry-run    # preview
$ appctl install example-app --set 80=8080 --yes        # install
```

Apps are addressed by their name as shown by `search` (or by repository if two apps share a name).

## Why

Unraid has no API for "install this app from Community Applications". The GraphQL API can
start/stop/update containers but not create them from a CA template; remote-controlling the WebUI
is fragile; hand-written templates and `docker run` commands miss the CA metadata, so icon,
update check and *Installed Apps* don't work properly.

`appctl` instead runs the **original** CA and dockerMan code path:

1. CA's `createXML()` adapts the template to the server (network, disks/pools, appdata path),
2. the dockerMan *Add Container* form logic turns it into the form data the browser would send,
3. dockerMan's `postToXML()` / `xmlToCommand()` write `my-<name>.xml` and build the `docker run`
   command, then image pull, container start, optional autostart.

The result is a normal Unraid container: icon, update status, *Edit*, *Installed Apps* – exactly
like a click in the WebUI. Details: [DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Features

- `search`, `info`, `options`, `install --dry-run`, `install --yes`, `update-feed`
- **`edit`**: change an existing container like *Edit → Apply* on the Docker page (labels, ports,
  paths, rename, …), with a list of changes before anything happens and `--template-only`
- **`update`**: apply image updates like *apply update* on the Docker page – pull first, health
  check after the restart, automatic rollback to the old image if the new one does not come up,
  optional backup of the appdata folder, result as Unraid notification, `--detach` for agents that
  update the container they run in; `update --check` lists available updates
- **Docker Hub images** without a CA template (`--dockerhub`), like *Search Docker Hub* on the
  Apps page
- Works right after a reboot: the Community Applications app feed is downloaded automatically
  (no need to open the *Apps* tab)
- **`options`** returns the whole form as data – every setting already adapted to the server, with
  required/secret/advanced flags, choice lists and problems (missing values, port conflicts with a
  free-port suggestion, name conflicts). An agent can ask the user exactly what needs deciding.
- Everything the *Add Container* form can do (except Tailscale): container fields, field values,
  field properties (*Edit*), add/remove fields, autostart
- `--json` output with stable error codes and exit codes
- **MCP mode** (`appctl mcp`): the same commands as MCP tools for AI agents and chat apps, started
  over SSH – no daemon, no open port
- Safe by default: nothing is installed without `--yes`; ambiguous apps, name conflicts, missing
  required values, host port conflicts and broken *Extra Parameters* (shell syntax check) stop
  before anything is changed

## Documentation

Where to go next:

| You want to … | Read |
|---|---|
| install, update or remove the plugin, or build it yourself | [docs/INSTALL.md](docs/INSTALL.md) |
| use the command: all options, JSON output, error codes, examples | [docs/USAGE.md](docs/USAGE.md) |
| let an AI agent install or change apps, or let an agent work on this code | [AGENTS.md](AGENTS.md) |
| understand how it works or check it against a new Unraid version | [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) |

Suggested order for a new user: this README → [Install](docs/INSTALL.md) →
[Usage](docs/USAGE.md#typical-workflow) (typical workflow first).

## Quick install

On the Unraid server (WebUI → *Plugins → Install Plugin*, or the terminal):

```
plugin install https://github.com/tommibembel/appctl-for-unraid/releases/latest/download/appctl.plg
```

Requires Unraid 7.x with the Community Applications plugin. See [INSTALL.md](docs/INSTALL.md).

## Limitations

- **Tested with Unraid 7.1.2, 7.1.4 and 7.4.0** (`edit`: 7.4.0) and Community Applications
  2026.07.21 and 2026.11.22 (`--dockerhub`: Unraid 7.4.0 with CA 2026.11.22). It uses internal,
  non-public Unraid and CA functions, which can change with any update. Other versions are not
  checked or blocked – using them is up to you. Preview with `--dry-run` first.
- The dockerMan form runs in the browser; that part is replicated in PHP and is the piece most
  likely to need an update after an Unraid release.
- `update` is new and was tested on Unraid 7.4.0 only.
- `edit` and `update` only work for containers that have a dockerMan template (created with the Docker page or
  Community Applications), not for containers created with `docker run` or compose.
- No Tailscale integration yet ([issue #1](https://github.com/tommibembel/appctl-for-unraid/issues/1)).
- Docker containers only (no plugins from CA).
- Docker Hub images (`--dockerhub`) get CA's bare template: ports, paths and variables have to be
  added by hand; CA's "test install" to detect them is not offered.
- Run as root on the server (like the WebUI).

## Credits

Unraid is a trademark of Lime Technology, Inc. Community Applications by Andrew Zawadzki (Squid) and Lime Technology; dockerMan by Lime
Technology, Bergware and contributors. `appctl` only calls and mirrors their code.

## License

GPL-2.0-only – see [LICENSE](LICENSE). The install logic mirrors parts of dockerMan (Unraid
webGUI, "GNU General Public License version 2") and Community Applications ("GPLv2"), so this
project uses the same license.
