[Support overview](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Welcome-to-Applestrudels-Wiki) · [Logs by installation](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs) · [Find versions](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Versions-and-Logs)

**Start with the existing log.** The standard Node-RED console level is `info`. It already includes warnings and errors. You do not need to add a Debug node or enable `debug` for an ordinary bug report.[1][2]

## Choose a level

| What you need | Node-RED level |
| --- | --- |
| Routine troubleshooting and startup information | `info` |
| Only warnings and more severe messages | `warn` |
| More detail for a specific problem | `debug`, temporarily |
| Restore console output if it was disabled | Change `off` to `info` |

A log level filters messages. It cannot recover old entries or make a node emit information it never logged.[1]

## Before changing anything

Check the [right log for your installation](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs). If new messages appear but startup is missing, look further back first. If you see warnings but no startup information, check the active level.

A restart interrupts running flows and may trigger startup actions. Only change the level if you manage this instance and can safely interrupt it. Record the previous value before you start.

## Standard Node-RED installation

This includes installations on Windows, Linux and Raspberry Pi, and Docker images using a persistent Node-RED settings file. For the Home Assistant app, use the [app settings](#home-assistant-app) instead.

1. In the startup log, find **Settings file**. Use that exact file, not a similarly named example. If the startup log is unavailable, confirm the active file with the person managing the installation before editing it. In Docker, edit the persistent copy mounted into the container.[3]
2. Back up the file. Find `logging`, then `console`, then `level`. Change only that value. Keep the existing options and commas. If the console logger is not configured, compare your file with the [Node-RED example](https://nodered.org/docs/user-guide/runtime/logging#console-logger) rather than adding a second `logging` block.[1]
3. For normal output, the `level` entry inside `logging.console` should read `level: "info"`. For a short diagnostic run, use `level: "debug"`. These are settings, not shell commands.
4. Save and restart the **same instance** using its normal service, container or terminal controls. Reopen its log. At `info` or `debug`, check for the new startup time and `Node-RED version`.
5. Reproduce the issue once if safe. After a temporary change, restore the previous level, restart and verify that the flows are running again. If the settings file prevents startup, restore the backup before restarting.

## Home Assistant app

1. Open **Settings → Apps → Node-RED → Configuration**. Look for `log_level` in the app options. The community app uses this option to set the Node-RED console level.[4][5]
2. Use `info` for normal operation or `debug` briefly for troubleshooting. The app calls the warning level `warning`, not `warn`.[4][5]
3. Save and restart the **Node-RED app** when it is safe to interrupt its flows. Open its **Logs** view and check for the new startup time. You do not need to restart all of Home Assistant.
4. After the test, restore the previous setting and restart the app again if you changed the level temporarily.

If the option is not available in your installation, ask the person managing the app to check its settings. Do not change the Home Assistant Core logger to diagnose a separate Node-RED app.

## Sources

[1] https://nodered.org/docs/user-guide/runtime/logging

[2] https://raw.githubusercontent.com/node-red/node-red/master/packages/node_modules/node-red/settings.js

[3] https://nodered.org/docs/user-guide/runtime/settings-file

[4] https://github.com/hassio-addons/addon-node-red/blob/main/node-red/DOCS.md

[5] https://raw.githubusercontent.com/hassio-addons/app-node-red/main/node-red/rootfs/etc/node-red/config.js
