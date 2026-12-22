[Support overview](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Welcome-to-Applestrudels-Wiki) · [Find versions](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Versions-and-Logs) · [Logging settings](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Logging-Settings)

**Node-RED normally writes to the console.** There is no single log file location for every installation. A terminal, service manager, container or app can collect this output. The editor’s Debug sidebar shows only some runtime messages.[1][2]

Choose where Node-RED runs: [Windows or terminal](#windows-and-terminal-sessions) · [Linux service](#linux-service) · [Raspberry Pi](#raspberry-pi) · [Docker](#docker) · [Docker Desktop](#docker-desktop) · [Home Assistant](#home-assistant).

## What to look for

1. For versions, look back to the latest startup. Find `Node-RED version`, `Node.js`, `Settings file` and `User directory`. Increase the number of older lines shown if startup is missing.[3]
2. For a problem, note the time and time zone, then reproduce it once if safe. Look for the affected node name or `alexa-remote-` near that time.
3. Start with the **first** relevant warning or error. For example, `Account initialisation failed.` describes the outcome, while an earlier `EISDIR` points to a folder where a file was expected. See [Troubleshooting](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel#troubleshooting).

## Windows and terminal sessions

If you started Node-RED from Command Prompt, PowerShell, Terminal or a Linux shell, look in that same window. Scroll up for startup messages. Do not launch a second instance to see its log.[3][4]

If Node-RED runs as a Windows service or scheduled task, check the service or task configuration for its output destination. If output was not retained, use [System Info or the palette](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Versions-and-Logs#the-three-main-versions) for versions. Use the same approach for other service managers that do not use the system journal.

## Linux service

For a virtual machine (VM) or Linux container (LXC), use the console or connect via SSH **inside the guest** that runs Node-RED. If you use Docker instead, follow [Docker](#docker).

For the standard `nodered.service` unit, this shows up to 200 recent journal entries and follows new ones. **Ctrl+C** closes this viewer without stopping the service.[5][6]

```sh
journalctl -u nodered.service -n 200 -f
```

If the service name is different, list installed service units on that system. Find the Node-RED unit in the first column and use its exact name after `-u` above.[7]

```sh
systemctl list-unit-files --type=service --no-pager
```

If you cannot read the journal, ask the service administrator for the relevant time range. An empty view does not necessarily mean logging is disabled.

## Raspberry Pi

If you used the official Raspberry Pi installer on Raspberry Pi OS, Debian or Ubuntu, run this in a terminal on that system to follow the service log. You should see the service messages. Press **Ctrl+C** to leave the viewer.[5]

```sh
node-red-log
```

If the helper is not installed, use the [Linux service](#linux-service) instructions, or [Docker](#docker) if the Pi runs a container.

## Docker

On the Docker host, list running containers. Identify Node-RED by its **IMAGE** and **NAMES** columns. This also works for containers started with Compose.[8]

```sh
docker ps
```

In the same terminal, use **one** of these lines to store the exact container name from **NAMES**. The prompt waits for the name and then returns to the shell.

**Linux or macOS shell:**

```sh
printf 'Node-RED container name: '; read -r nr
```

**Windows PowerShell:**

```powershell
$nr = Read-Host 'Node-RED container name'
```

On the host, follow up to 200 existing lines and then new messages from that container. Press **Ctrl+C** to stop following the log, not the container.[9]

```sh
docker logs --tail 200 --follow "$nr"
```

For the [library check](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Versions-and-Logs#library-versions), choose the directory **inside the container** where you installed Applestrudel. If you installed it in a Node-RED project, use the project directory containing `package.json`. Otherwise, use the `User directory` from the startup log, normally `/data` in the standard image.[14][15]

Run this in the same host terminal, replacing `/data` after `--workdir` if needed. You should see the package names and installed versions from that directory.[10]

```sh
docker exec --workdir /data "$nr" npm ls --all node-red-contrib-alexa-remote2-applestrudel alexa-remote2 alexa-cookie2 tough-cookie
```

## Docker Desktop

Open **Containers**, expand the application if needed and choose the Node-RED container. Select **Logs**, then search for the startup block or the time of the failure. To check installed libraries, open **Shell** (**Exec** in the classic interface) if available.[11]

In the container shell, use `cd /data` for the standard user directory. If you installed Applestrudel in a project or a different user directory, use that path instead. Check that `pwd` shows the directory you chose, then run the [library check](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Versions-and-Logs#library-versions).[14][15]

## Home Assistant

Open **Settings → Apps → Node-RED** and select the app’s **Logs** view. Older versions call apps **Add-ons**. Use the Node-RED app log, not the Home Assistant Core log.[12][13]

Look for the runtime versions in the latest startup block. Open the Node-RED web interface to check [Applestrudel in the palette](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Versions-and-Logs#the-three-main-versions). If Node-RED runs separately and only connects to Home Assistant, follow the instructions for that separate installation.

**Still missing the expected entries?** Check [logging settings](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Logging-Settings) before changing any flows.

## Sources

[1] https://nodered.org/docs/user-guide/runtime/logging

[2] https://nodered.org/docs/user-guide/editor/sidebar/debug

[3] https://nodered.org/docs/getting-started/local

[4] https://nodered.org/docs/getting-started/windows

[5] https://nodered.org/docs/getting-started/raspberrypi

[6] https://www.freedesktop.org/software/systemd/man/latest/journalctl.html

[7] https://www.freedesktop.org/software/systemd/man/latest/systemctl.html

[8] https://docs.docker.com/reference/cli/docker/container/ls

[9] https://docs.docker.com/reference/cli/docker/container/logs

[10] https://docs.docker.com/reference/cli/docker/container/exec

[11] https://docs.docker.com/desktop/use-desktop/container

[12] https://www.home-assistant.io/apps

[13] https://github.com/hassio-addons/addon-node-red/blob/main/node-red/DOCS.md

[14] https://nodered.org/docs/getting-started/docker

[15] https://nodered.org/docs/user-guide/runtime/adding-nodes
