# Usage

[README](../README.md) · [Install](INSTALL.md) · **Usage** · [Agents](../AGENTS.md) · [Development](DEVELOPMENT.md)

`appctl` installs Docker apps from the Unraid **Community Applications** (CA) store from the
command line. The result is the same as clicking **Install → Apply** in the WebUI: a
`my-<name>.xml` user template with the original CA metadata, icon, update check, *Edit* support
and an entry under *Apps → Installed Apps*. `appctl edit` changes existing containers like
**Edit → Apply** on the Docker page; `appctl update` applies image updates like **apply update**
there, with a health check and an automatic rollback.

- [Commands](#commands)
- [Typical workflow](#typical-workflow)
- [Changing an existing container (`edit`)](#changing-an-existing-container-edit)
- [Updating containers (`update`)](#updating-containers-update)
- [Options for `options`, `install` and `edit`](#options-for-options-install-and-edit)
- [Output and `--json`](#output-and---json)
- [Exit codes and error codes](#exit-codes-and-error-codes)
- [Behaviour you should know](#behaviour-you-should-know)
- [Examples](#examples)
- [MCP mode](#mcp-mode)

For AI agents there is a short rule set in [AGENTS.md](../AGENTS.md). Installation: [INSTALL.md](INSTALL.md).

## Commands

| Command | What it does | Changes the server? |
|---|---|---|
| `appctl search <term> [--limit N]` | Search the CA feed (name, author, repository, description). Plugins, language packs and blacklisted apps are excluded. | no |
| `appctl search <term> --dockerhub [--limit N]` | Search Docker Hub instead, with CA's own function (*Search Docker Hub* on the Apps page). First result page only (max 25). See [Docker Hub images](#docker-hub-images). | CA's cache in RAM |
| `appctl info <app>` | Raw template from the CA feed (fields with defaults, as published). | no |
| `appctl options <app> [options]` | The *Add Container* form as data: every setting **already adapted to this server** (appdata path, network, …) plus problems (missing values, port conflicts, name conflicts) and `ready: true/false`. | no ¹ |
| `appctl install <app> [options] --dry-run` | Shows the resulting `my-*.xml` and the `docker run` command. | no ¹ |
| `appctl install <app> [options] --yes` | Really installs: pull image, write template, start container, optional autostart. | **yes** |
| `appctl options\|install <repository> --dockerhub [options] …` | The same for a Docker Hub image without CA template, see [Docker Hub images](#docker-hub-images). | like above |
| `appctl options --edit <container> [options]` | The *Edit* form of an existing container as data, plus `changes` (what the options would change). | no |
| `appctl edit <container> [options] --dry-run` | Shows the changes, the new `my-*.xml` and the `docker run` command. | no |
| `appctl edit <container> [options] --yes` | *Edit → Apply*: write the template, recreate the container (pull image if missing, stop, remove, run). | **yes** |
| `appctl edit <container> [options] --yes --template-only` | Only rewrite the template; the container is not touched. | **yes** (template) |
| `appctl update --check [<container> …]` | Which containers have a newer image – the Docker page's update check. | WebUI's update status cache |
| `appctl update <container> [options] --dry-run` | Shows what an update would do. | WebUI's update status cache |
| `appctl update <container> [options] --yes` | *Apply update* with health check and rollback, see [Updating containers](#updating-containers-update). | **yes** |
| `appctl mcp` | [MCP](#mcp-mode) server on stdin/stdout for AI agents and chat apps. | like the tools called |
| `appctl update-feed` | Download / refresh the CA app feed with CA's own function (what opening the *Apps* tab does). Done automatically when the feed is missing, e.g. after a reboot. | CA's feed cache in RAM |
| `appctl version` | Tool, Unraid and CA versions. | no |
| `appctl --help` | Short help. | no |

¹ Like the WebUI's *Install* button, CA's `createXML()` writes its adapted template into CA's
cache in RAM (`/tmp/community.applications/tempFiles/…`). Nothing else is written.

**`<app>`** is one of:
- the exact **app name** as shown by `search` (e.g. `example-app`) – the normal case,
- the exact **repository**, written exactly as in the template including the tag
  (e.g. `ghcr.io/example/example-app` or `example/app:latest`) – when two apps share a name,
- the **app ID** shown by `search` – only as a last resort: IDs are numbers CA assigns per feed
  download and **change whenever the feed is downloaded again** (e.g. after a reboot or
  `update-feed`). Use an ID right after `search`, never store it.

If more than one template matches, nothing is guessed: the command fails with `AMBIGUOUS` and
lists the candidates (name, repository, author, ID).

`install`, `edit` and `update` without `--dry-run` or `--yes` do nothing and exit with `CONFIRMATION_REQUIRED`.

## Typical workflow

```
appctl search example                          # find the app, note its exact name
appctl options example-app                     # look at all settings and problems
appctl options example-app --set 80=8080       # fix problems, repeat until "READY"
appctl install example-app --set 80=8080 --dry-run   # final preview
appctl install example-app --set 80=8080 --yes       # install
```

`options`, `install --dry-run` and `install --yes` take **the same arguments** and run through the
same code, so whatever `options` reports as ready also installs. The same holds for
`options --edit`, `edit --dry-run` and `edit --yes`.

## Changing an existing container (`edit`)

`edit` is the Docker page's **Edit → Apply** for a container that has a template
(`my-*.xml`, i.e. created with the Docker page or Community Applications). It loads the template
like the *Edit* form, applies your options and writes the result like *Apply*:

```
appctl options --edit example-app                           # current settings as data
appctl edit example-app --add Label:com.example.backup=true \
    --dry-run                                               # shows the changes, XML and command
appctl edit example-app --add Label:com.example.backup=true \
    --yes                                                   # apply: recreates the container
```

- The options are the same as for `install`, but they change the **current** settings of the
  container instead of the CA template. `--set`, `--set KEY.prop`, `--add` and `--remove` address
  the fields of the existing template.
- `--name <new name>` renames the container: the old container and its template are removed and a
  new one is created (same as the WebUI). If the old container was stopped, the new one is created
  but not started. Autostart is **not** carried over by the WebUI; add `--autostart` to keep it.
- `--template-only` only rewrites the template and leaves the container alone – for when the running
  container is already right and only the template needs fixing. The next update or *Apply* uses
  the new template. Cannot be combined with a rename.
- Without changes nothing is done (the template is compared as dockerMan reads it, so a newer XML
  layout alone is no change). Loading and saving can still normalise a few things exactly like the
  WebUI does (e.g. square brackets in the overview, device fields); `--dry-run` lists them under
  `changes`.
- Before anything is changed, the generated command is checked with `/bin/sh -n`. dockerMan passes
  *Extra Parameters* and *Post Arguments* unquoted to the shell, so a raw ``--label key=Host(`…`)`` there
  would make the next update remove the container and fail to create it again. Such commands are
  refused with `INVALID_COMMAND` (also by `install`); put labels into Label fields
  (`--add Label:KEY=VALUE`) instead.
- Containers without a template (e.g. created with `docker run` or compose) cannot be edited:
  `NO_TEMPLATE`.

## Updating containers (`update`)

`update` is the Docker page's **apply update** (`update_container`) for a container that has a
template, with a way back:

```
appctl update --check                                       # which containers have a newer image
appctl update example-app --dry-run                         # the plan, changes nothing
appctl update example-app --yes                             # update
appctl update example-app --yes --backup /mnt/user/appdata/example-app --notify
```

What `--yes` does:

1. Pulls the new image first (no downtime yet; a failed pull changes nothing: `PULL_FAILED`).
   If the image did not change, the container is left alone.
2. Keeps the old image under the tag `appctl-rollback/<name>:<time>`.
3. Stops the container (if it runs), optionally backs up a directory (`--backup`), recreates the
   container from its template exactly like the WebUI and starts it again if it was running before.
   A stopped container is recreated but not started (as in the WebUI).
4. Waits until the new version is healthy: with a Docker `HEALTHCHECK` until it reports *healthy*,
   otherwise until it has been running for 15 seconds without a restart (`--wait`, default 120 s).
5. Healthy: the old image is removed like the WebUI does (`--keep-old` keeps it under the rollback
   tag). Not healthy: the old image gets its original tag back, the container is recreated from it
   and the command fails with `UPDATE_ROLLED_BACK` (exit 8) – the old version runs again. The last
   log lines of the failed version are in `error.logs`.

Options:

| Option | Meaning |
|---|---|
| `--check` | Only report available updates (all containers, or the ones named). |
| `--backup <dir>` | Absolute host directory (e.g. the appdata folder) to back up as `<dir>.appctl-backup-<time>.tar.gz` next to it while the container is stopped. The newest 3 archives are kept. A failed backup aborts the update and starts the old container again (`BACKUP_FAILED`). |
| `--wait <sec>` | How long the new version may take to become healthy (default 120, at least 10). |
| `--notify` | Send the result as Unraid notification: the bell in the WebUI and every agent enabled under *Settings → Notifications* (ntfy, Telegram, Discord, …). Success has importance *normal*, failure *alert*. |
| `--detach` | With `--yes`: run the update via `at` on the server and return at once with `at_job` and `log_file` (`/var/log/appctl/update-<name>-<time>.json`, the JSON result). For callers that are stopped by the update themselves, e.g. an AI agent running in the container it updates – combine with `--notify`. |
| `--keep-old` | Keep the old image after a successful update. |
| `--force` | Update even if the image is reported as up to date. |

Only one update runs at a time (`UPDATE_RUNNING`). Containers with Tailscale enabled are refused
(`UNSUPPORTED`), like `install`.

## Docker Hub images

For images that have no CA template, the Apps page offers *Search Docker Hub*. `appctl` does the same
with CA's own function:

```
appctl search example --dockerhub         # Docker Hub results: repository, stars, official
```

Docker Hub results have no ID you can use: address them by their exact `repository`.
`options` and `install` take it with `--dockerhub`, the rest works as for CA apps:

```
appctl options example/app --dockerhub --name example-app \
  --add Port:8080=8080 --add Path:/data=/mnt/user/appdata/example-app \
  --container 'WebUI=http://[IP]:[PORT:8080]/'
appctl install example/app --dockerhub <same options> --dry-run
appctl install example/app --dockerhub <same options> --yes
```

- What happens is CA's *Install* on a Docker Hub result with *No* to "Determine configuration?":
  CA's `convert_docker` writes a **bare template** – repository, Docker Hub link as *Registry* and
  *Support*, description, network `bridge`. **No ports, paths or variables** are predefined, so
  `options` is `ready: true` right away; that does not mean the container is configured. Take the
  ports, paths and variables from the image's documentation and add them with `--add`.
- CA's other choice, "Yes" (a test install that pulls the image and creates a temporary container to
  read its ports, paths and variables), is not offered.
- The repository may carry a tag (`traefik/whoami:v1.10`): the image is looked up without it and the
  *Repository* field is set to the full value, as if you had edited it in the form. Another registry
  (e.g. the project's `ghcr.io/…` image) is set with `--container Repository=…`.
  `library/nginx` and `nginx` are the same.
- The image must be on CA's first Docker Hub result page for its repository name; otherwise you get
  `NOT_FOUND` with the closest results as `candidates`.
- The template has no icon and no WebUI link; set them with `--container Icon=<url>` and
  `--container 'WebUI=http://[IP]:[PORT:<port>]/'`. It has no *TemplateURL*, so CA never updates the
  template; the image update check on the Docker page works as for any container (also with a pinned
  tag), and the container is listed under *Installed Apps* like one installed from the WebUI.
- `data.app` of `options`/`install` is the Docker Hub summary plus `"source": "dockerhub"`.
- After the install the container is edited with `edit` like any other.

## Options for `options`, `install` and `edit`

These cover everything the WebUI *Add Container* form can do, except the Tailscale section
(see [issue #1](https://github.com/tommibembel/appctl-for-unraid/issues/1)).

### Container

| Option | Meaning |
|---|---|
| `--name <name>` | Container name. Default: template name (spaces → `-`). Allowed: letters, digits, `_ . -`. |
| `--network <net>` | `bridge`, `host`, `none`, `container:<other container>` or a custom network (e.g. `br0`). `options` lists the available ones. |
| `--ip <address>` | Fixed IP; only for custom networks (e.g. `br0`). |
| `--container KEY=VALUE` | Any other container field (repeatable): `Repository`, `Registry`, `Shell` (`sh`/`bash`), `Privileged` (`true`/`false`), `WebUI`, `Icon`, `ExtraParams`, `PostArgs`, `CPUset` (e.g. `2,3`), `Category`, `Overview`, `Requires`, `Support`, `Project`, `TemplateURL`, `DonateText`, `DonateLink`, `ReadMe`. Unraid **7.2.5+**: `MyMAC` (fixed MAC address, custom networks and bridge). Unraid **7.4+**: `Memory` (e.g. `512m`, `2g`), `ExtraNetworks` (additional custom networks, comma separated; connected after the start). On older versions these fail with `UNSUPPORTED`, like the field is missing in the WebUI. `Name`, `Network`, `MyIP` are aliases of the options above. |
| `--autostart` | Enable autostart (the toggle on the Docker page). |
| `--autostart-wait <sec>` | Autostart wait period (implies `--autostart`). |
| `--replace` | Allow replacing an existing container and/or `my-<name>.xml` with the same name. Without it, a name in use is an error. With `edit` only needed when renaming onto a name that is in use. |
| `--edit` | `options` only: show the *Edit* form of the existing container `<container>` instead of a CA app. |
| `--template-only` | `edit` only: write the template, do not recreate the container. |

### Template fields (ports, paths, variables, labels, devices)

Fields are addressed by a **KEY**: the field's *Target* (container port, container path,
variable name, label name) or, if that is not unique, its *Name*. `options` shows the right key
for each field as `set_key`.

| Option | WebUI equivalent | Example |
|---|---|---|
| `--set KEY=VALUE` | typing a value | `--set PUID=99`, `--set 80=8080`, `--set /config=/mnt/user/appdata/x` |
| `--set KEY.PROP=VALUE` | *Edit* button of the field | `--set /data.mode=ro`, `--set 8080.display=advanced` |
| `--add TYPE:TARGET=VALUE` | *Add another Path, Port, Variable, Label or Device* | `--add Path:/backup=/mnt/user/backup`, `--add Variable:LOG_LEVEL=info`, `--add Label:com.example.backup=true`, `--add Device:/dev/dri` |
| `--remove KEY` | *Remove* button of the field | `--remove EXAMPLE_API_TOKEN` |

`PROP` is one of `name`, `target`, `default`, `description`, `mode`, `display`, `required`, `mask`:
- `mode`: Path `rw`, `rw,slave`, `rw,shared`, `ro`, `ro,slave`, `ro,shared`; Port `tcp`, `udp`
- `display`: `always`, `always-hide`, `advanced`, `advanced-hide`
- `required`, `mask`: `true`, `false`

New fields get the same defaults as in the WebUI (name `Host Path 1`, `Host Port 2`,
`Host Key 3`, …; mode `rw`/`tcp`; display `always`). Rename them with `--set TARGET.name=...`.

The operations are applied in this order: `--remove`, then `--add`, then `--set`.
Variables with a choice list (default like `true|false`) only accept one of the listed values.

### Other

| Option | Meaning |
|---|---|
| `--json` | Machine-readable output (see below). |
| `--limit N` | Number of `search` results (default 20). |

## Output and `--json`

Without `--json` the output is meant for humans; warnings go to stderr.
With `--json` every command prints exactly one JSON object on stdout:

```json
{ "ok": true,  "command": "options", "data": { ... }, "warnings": ["..."] }
{ "ok": false, "error": { "code": "PORT_CONFLICT", "message": "...", ...details }, "warnings": [] }
```

### `options` data

Example output (illustrative, shortened) for `appctl options example-app --json`.
Host port 80 is taken by the Unraid WebUI, so the template's default port conflicts:

```json
{
  "mode": "install",
  "app": { "id": 1234, "name": "example-app", "author": "example",
           "repository": "ghcr.io/example/example-app", "deprecated": false, "compatible": true, "...": "..." },
  "ready": false,
  "problems": [
    { "code": "PORT_CONFLICT", "message": "host port tcp/80 used by listening socket on host",
      "suggested_value": "8080", "field": "80" }
  ],
  "container": { "name": "example-app", "network": "bridge", "fixed_ip": "",
                 "autostart": false, "autostart_wait": null },
  "container_fields": { "Repository": "ghcr.io/example/example-app", "Shell": "sh", "Privileged": "false",
                        "WebUI": "http://[IP]:[PORT:80]", "ExtraParams": "", "PostArgs": "", "...": "..." },
  "networks": [
    { "name": "bridge", "driver": "bridge",  "subnet": "",               "fixed_ip_possible": false },
    { "name": "br0",    "driver": "macvlan", "subnet": "192.168.1.0/24", "fixed_ip_possible": true }
  ],
  "fields": [
    { "set_key": "80", "name": "WebUI", "type": "Port", "target": "80", "value": "80", "default": "80",
      "choices": null, "mode": "tcp", "required": true, "secret": false, "advanced": false, "hidden": false,
      "description": "Web interface",
      "problems": [ { "code": "PORT_CONFLICT", "message": "host port tcp/80 used by listening socket on host",
                      "suggested_value": "8080" } ] }
  ],
  "requires": "",
  "overview": "Example App does ...",
  "support": "https://github.com/example/example-app/issues",
  "how_to_change": "Re-run with --name, --network, ... until ready=true; then: install <same arguments> --dry-run, and finally --yes."
}
```

Field attributes:

| Key | Meaning |
|---|---|
| `set_key` | KEY to use with `--set`/`--remove` (`null` if the field cannot be addressed uniquely – rare). |
| `value` | Value that will be used, already adapted to this server. |
| `default` | Template default. An empty value falls back to it (see below). |
| `choices` | Allowed values for select fields, otherwise `null`. |
| `required` | Must not be empty. |
| `secret` | Password-type field (*Mask*). The value is included in JSON; never echo it to a user or log. |
| `advanced` | Shown under *Show more settings* in the WebUI – usually fine to keep. |
| `hidden` | Not shown in the WebUI at all. |
| `description` | Field description, cleaned for display (HTML tags removed, whitespace and line breaks collapsed); the template keeps the original. |
| `problems` | `MISSING_REQUIRED` or `PORT_CONFLICT` (with `suggested_value`). |

Top-level `problems` additionally contains `NAME_CONFLICT` (unless `--replace` is given).

### `install` data

`name`, `repository`, `template_file`, `xml` (the complete `my-*.xml`), `command` (the `docker run`
command), `replaces` (what `--replace` will replace), `autostart`, `dry_run`, `installed`; after a
real install also `container_id` and `steps` (e.g. `pulled …`, `wrote …`, `started container`,
`autostart enabled`).

### `edit` data

Like `install` data, plus `old_name`, `changes` (list of `{field, change: added|removed|changed, old,
new}`; template fields also have `type`, `target` and `props` – which properties changed; values of
secret fields are shown as `****`), `unchanged` (nothing to do), `template_only`, and `applied`
instead of `installed`. `options --edit` also returns `mode: "edit"`, `changes` and `unchanged`.

### `update` data

`--check`: `containers` (list of `{name, image, running, update_available: true|false|null,
has_template}` – `null` when the registry could not be asked) and `updates` (names with an update).
Otherwise: `name`, `repository`, `template_file`, `running`, `update_available`, `backup`,
`dry_run`, `updated`; with `--dry-run` a `plan`, after a real update `steps` and `backup_file`; with
`--detach` `detached`, `at_job`, `log_file`. Failed updates return the error with `steps`, `logs`
and `rolled_back`.

### `search` / `info` data

`search`: `{ "source": "ca", "total": 7, "results": [ { "id", "name", "author", "repository", "repo", "deprecated", "compatible", "overview" } ] }`.
`search --dockerhub`: `{ "source": "dockerhub", "total": 25, "results": [ { "name", "author", "repository", "official", "stars", "url", "overview" } ], "note" }` –
no IDs: address a Docker Hub image by its exact `repository`.
`info`: the same summary plus `network`, `webui`, `template_url`, `support`, `project`, `requires`
and `config` (raw template fields).

## Exit codes and error codes

| Exit | Meaning | Error codes |
|---|---|---|
| 0 | ok (`options` also returns 0 when `ready` is false) | – |
| 1 | internal error | `INTERNAL`, `TEMPLATE_PATH` |
| 2 | usage / invalid input | `USAGE`, `INVALID_NAME`, `INVALID_NETWORK`, `INVALID_VALUE`, `UNKNOWN_FIELD`, `INVALID_COMMAND` (generated command is not valid shell syntax, see [`edit`](#changing-an-existing-container-edit)) |
| 3 | app / container not found | `NOT_FOUND`, `NO_TEMPLATE` (container exists but has no template, cannot be edited or updated) |
| 4 | ambiguous | `AMBIGUOUS` (app, with `candidates`), `AMBIGUOUS_FIELD` (field, with `fields`) |
| 5 | required field without value | `MISSING_REQUIRED` (with `missing`) |
| 6 | name in use / busy | `NAME_CONFLICT` (with `conflicts`), `UPDATE_RUNNING` (another update is running) |
| 7 | environment / version | `CA_NOT_INSTALLED`, `FEED_DOWNLOAD_FAILED` (no internet / DNS), `FEED_INVALID`, `DOCKERMAN_CHANGED` (a dockerMan function the tool calls is missing), `DOCKER_NOT_RUNNING`, `DOCKERHUB_FAILED` (Docker Hub search failed: no internet / DNS, Docker Hub unavailable), `DETACH_FAILED` (`at` could not schedule the update) |
| 8 | install / apply / update failed | `CREATEXML_FAILED`, `UNSUPPORTED`, `PULL_FAILED`, `WRITE_FAILED`, `RUN_FAILED`, `AUTOSTART_FAILED`; `update`: `UPDATE_ROLLED_BACK` (new version not healthy, old version running again), `ROLLBACK_FAILED` (rollback failed too – `rollback_image` holds the old image), `UPDATE_FAILED`, `BACKUP_FAILED` |
| 9 | confirmation required | `CONFIRMATION_REQUIRED` |
| 10 | host port in use | `PORT_CONFLICT` (with `conflicts`, each with `suggested_port`) |

Error details: `UNKNOWN_FIELD` lists all `fields` (or `available` container fields),
`INVALID_NETWORK` lists `available` networks, `RUN_FAILED` contains the docker `output` and a `hint`.

## Behaviour you should know

**Same as the WebUI (on purpose):**
- *Empty value → default.* dockerMan uses a field's default when its value is empty. You cannot
  "empty" a field that has a default; use `--remove KEY` instead. `appctl` warns about this.
- Template quirks are reproduced byte for byte, e.g. `Mode="{3}"` on variables without a mode,
  CRLF line breaks in the description, or `&amp;amp;` for a `&` in the overview (dockerMan escapes it
  twice) – so the result is identical to a WebUI install.
- On `bridge`/`host` networks port fields are published host ports; on custom networks like
  `br0` (macvlan/ipvlan) the container has its own IP and the port fields are only passed as
  `TCP_PORT_<n>` variables.
- `--replace` stops and removes an existing container with that name, then creates the new one.
- A fixed MAC address is dropped on `host`, `none` and `container:` networks (the WebUI hides and clears the field there).

**Different from the WebUI (on purpose):**
- *Appdata path follows the container name.* In the WebUI the `/config` appdata path keeps the
  template name even if you rename the container – a second instance would share data with the
  first one. `appctl` uses the final name (`/mnt/user/appdata/<name>`).
- *Port conflict check.* A human sees conflicts in the form, an agent doesn't. Before installing or
  editing, host ports on `bridge`/`host` networks are checked against listening sockets and the port
  bindings of all existing containers (also stopped ones, as warning); the edited container's own
  ports don't count. Conflicts stop the install and come with a free port suggestion (port + 8000,
  e.g. 80 → 8080).
- *Name conflicts stop the install.* CA would silently append `-1`; `appctl` refuses unless
  `--replace` or a different `--name` is given. The same for renaming with `edit` onto a name another
  container uses – the WebUI would silently replace that container.
- *Shell syntax check.* The generated command is checked with `/bin/sh -n` before anything is
  changed (`INVALID_COMMAND`); the WebUI runs it and fails halfway.
- *Image first.* The image is pulled before the template is written, so a failed pull leaves
  nothing behind.
- *Stale Docker page cache.* If the Docker page still has cached info for a name without a
  container (e.g. after a container was renamed outside dockerMan), it is cleared, so update
  status and links are correct.

**Not supported yet:** the Tailscale section of the form ([issue #1](https://github.com/tommibembel/appctl-for-unraid/issues/1)).
Templates that enable Tailscale are refused with `UNSUPPORTED`.

**What a real install or edit writes:**
- `/boot/config/plugins/dockerMan/templates-user/my-<name>.xml` (the template; a rename with `edit`
  deletes the old one)
- host directories of path fields that do not exist yet (owner `nobody:users`, like the WebUI)
- the image, the container (`edit` removes and recreates it), and with `--autostart` an entry in
  `/var/lib/docker/unraid-autostart`

## Examples

Search and inspect:
```
appctl search example --limit 5
appctl info example-app
```

Install on a custom network with a fixed IP, drop a placeholder field, load secrets from an env
file instead of the template, enable autostart:
```
appctl install example-app --network br0 --ip 192.168.1.20 \
    --remove EXAMPLE_API_TOKEN \
    --container ExtraParams="--env-file /mnt/user/appdata/example-app/secrets.env" \
    --autostart --dry-run
```

Replace a hand-made container/template with the proper CA template (same name):
```
appctl install example-app --replace ... --yes
```

Add a read-only path and a label, change a field's display:
```
appctl install <app> --add Path:/media=/mnt/user/media --set /media.mode=ro \
    --add Label:com.example.backup=true --set 8080.display=advanced --dry-run
```

Change an existing container: publish another port, rename it, or only fix its template:
```
appctl edit example-app --set 8080=8081 --dry-run
appctl edit example-app --name example-app-old --autostart --yes
appctl edit example-app --remove EXAMPLE_API_TOKEN --template-only --yes
```

Agent-style JSON:
```
appctl options example-app --json | jq '.data.problems'
appctl install example-app --set 80=8080 --yes --json | jq '.data.steps'
```

## MCP mode

`appctl mcp` serves the same commands as [MCP](https://modelcontextprotocol.io) tools over
stdin/stdout. There is no daemon and no network port: the MCP client starts it over SSH and it ends
with the session. Values travel as JSON, so nothing has to be quoted for a shell.

Requirements: SSH login with a key (no password prompt) from the machine that runs the MCP client.

Claude Code:
```
claude mcp add appctl -- ssh -o BatchMode=yes <unraid-host> appctl mcp
```

Clients with a JSON configuration (e.g. Claude Desktop):
```json
{
  "mcpServers": {
    "appctl": { "command": "ssh", "args": ["-o", "BatchMode=yes", "<unraid-host>", "appctl", "mcp"] }
  }
}
```

| Tool | Same as | Changes the server? |
|---|---|---|
| `search` | `appctl search` (`term`, `limit`, `dockerhub`) | no |
| `info` | `appctl info` (`app`) | no |
| `options` | `appctl options` (`app`, `dockerhub`) or `options --edit` (`container`) | no ¹ |
| `install` | `appctl install` (`app`, `dockerhub`, `dry_run` – default `true`) | only with `dry_run: false` |
| `edit` | `appctl edit` (`container`, `template_only`, `dry_run` – default `true`) | only with `dry_run: false` |
| `update` | `appctl update` (`container`, `check`, `backup`, `wait`, `detach`, `notify`, `keep_old`, `force`, `dry_run` – default `true`) | only with `dry_run: false` |
| `update_feed` | `appctl update-feed` | CA's feed cache in RAM |
| `version` | `appctl version` | no |

The options of the CLI become structured arguments:

| CLI | MCP argument |
|---|---|
| `--name`, `--network`, `--ip` | `name`, `network`, `ip` |
| `--container KEY=VALUE` | `container_fields: {"KEY": "VALUE"}` |
| `--set KEY=VALUE`, `--set KEY.prop=VALUE` | `set: {"KEY": "VALUE", "KEY.prop": "VALUE"}` |
| `--add TYPE:TARGET=VALUE` | `add: [{"type": "TYPE", "target": "TARGET", "value": "VALUE"}]` |
| `--dockerhub` | `dockerhub: true` |
| `--remove KEY` | `remove: ["KEY"]` |
| `--autostart`, `--autostart-wait N`, `--replace`, `--template-only` | `autostart: true`, `autostart_wait: N`, `replace: true`, `template_only: true` |
| `--dry-run` / `--yes` | `dry_run: true` (default) / `dry_run: false` |

Every tool result is one text block with exactly the JSON of `appctl <command> --json`
([Output](#output-and---json)); errors are additionally flagged with `isError`. The server sends the
agent rules from [AGENTS.md](../AGENTS.md) as instructions at startup. MCP clients usually ask before
each tool call; `install`, `edit` and `update` are marked as destructive.

Anyone who can use this MCP server can install and change containers on the server – add it only to
clients you trust, like an SSH key.
