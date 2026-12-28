###2026.12.28
- New command `update`: apply image updates like *apply update* on the Docker page, with a way back – the new image is pulled first, the old image is kept until the recreated container is healthy (Docker health check, otherwise 15 s without restart) and restored automatically if it is not (`UPDATE_ROLLED_BACK`); `--backup` archives a directory, e.g. the appdata folder while the container is stopped; `--notify` sends the result as Unraid notification; `--detach` runs the update via `at` for callers that are stopped by it (an agent updating its own container); `update --check` lists available updates (the Docker page's update check); also as MCP tool `update`

###2026.12.08
- New: `--dockerhub` for `search`, `options` and `install` – install Docker Hub images without a CA template like *Search Docker Hub* on the Apps page (CA's own search_dockerhub/convert_docker; the "test install" option is not offered)

###2026.11.16d
- New: MCP mode `appctl mcp` – the same commands as MCP tools for AI agents and chat apps, started over SSH (no daemon, no port)

###2026.11.16c
- New command `edit`: change an existing container like Edit -> Apply on the Docker page (same options as install, rename, --template-only); `options --edit` shows the form and the pending changes
- Shell syntax check of the generated docker command before install/edit (raw labels in Extra Parameters would break the next update)
- Fix: port conflict check ignored the port bindings of existing containers (container IDs were passed to docker inspect as one argument)

###2026.11.16
- First plugin release
- Downloads the CA app feed automatically when missing (e.g. after a reboot); `update-feed` command
- Commands: search, info, options, install (--dry-run / --yes), version
- Install via original CA createXML() and dockerMan postToXML()/xmlToCommand()
- Covers the whole "Add Container" form except Tailscale (--container, --set, --set KEY.prop, --add, --remove, --autostart)
- Host port conflict check with suggested free ports
- Unraid 7.4 support: MAC address (7.2.5+), memory limit and additional networks (7.4); additional networks are connected after the start like the WebUI
- Tested on Unraid 7.1.2, 7.1.4 and 7.4.0 with Community Applications 2026.07.21
