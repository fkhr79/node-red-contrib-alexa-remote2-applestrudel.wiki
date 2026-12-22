[Support overview](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Welcome-to-Applestrudels-Wiki) · [Logs by installation](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs) · [Logging settings](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Logging-Settings)

**For a bug report, start with Applestrudel, Node-RED and Node.js.** Use the installation that runs the affected flow. If you cannot find a version, write `unknown` and continue.

## The three main versions

| Component | Where to find it |
| --- | --- |
| **Applestrudel** | In the Node-RED editor, open **Menu → Manage palette → Nodes**. Search for `node-red-contrib-alexa-remote2-applestrudel` and note the version beside that exact name. The **Install** tab is not the list of installed modules.[1] |
| **Node-RED** | In the [log for your installation](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs), find the most recent startup and look for `Node-RED version`.[2] |
| **Node.js** | In the same startup block, look for `Node.js` followed by `version`. The spacing can vary. This is the runtime that actually started Node-RED.[2] |

**No startup messages left?** In the editor, try **Menu → View → Action list** and search for `System Info`. If available, read `version` inside `runtime` for Node-RED and `version` inside `nodejs` for Node.js. This feature can be disabled or require permission. You do not need to enable it or restart a working instance just to fill in a ticket.[3][4]

## Browser and installation

For an editor or sign-in problem, give the browser name and full version on the device where it happened. If the editor and Amazon sign-in page used different browsers, say which one did what.

- **Firefox:** open `about:support` and read **Version** under **Application Basics**.[5]
- **Google Chrome:** open **Menu → Help → About Google Chrome** and read the version number. This page can also check for updates.[6]
- **Other browsers:** check the browser’s **About** screen. On a phone or tablet, also give the device OS and version.

Describe how Node-RED is installed. For Docker, include the image and tag; for the Home Assistant app, include the app version. Neither is a substitute for the Node-RED or Node.js version.

## Operating system

Use the system running Node-RED. If you also report a browser problem, list the device running the browser separately.

- **Windows:** select **Start → Settings → System → About**. Note the Windows edition and version.[10]
- **macOS:** choose **Apple menu → About This Mac**. Note the macOS name and version.[11]
- **Linux or Raspberry Pi:** open `/etc/os-release` on the system running Node-RED and look for `PRETTY_NAME`. If that file is missing, check `/usr/lib/os-release`.[12]
- **Docker:** report the host OS separately from the container image. Use the `IMAGE` column in the [container list](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs#docker) to identify the image. A tag such as `latest` does not identify a specific Node-RED version.
- **Home Assistant OS:** open **Settings → System → Repairs**. From the three-dot menu, select **System information** and note the operating system and version.[13]

## Library versions

These are useful when sign-in, session renewal or a device request behaves differently between installations. Report the **installed** versions of `alexa-remote2`, `alexa-cookie2` and `tough-cookie`, not the allowed ranges in a source file.

1. Find `User directory` in the same Node-RED startup block. If you installed the nodes in a Node-RED project, use its package directory instead.[2][7]
2. Open a terminal in the directory from step 1. On Windows, you can use Command Prompt. For a service, use the directory from its startup log, not your personal Node-RED directory. For containers, use the instructions below.
3. In that directory, list the installed dependencies. The result should show package names followed by `@` and their version numbers; the command does not install or update packages.[8]

```sh
npm ls --all node-red-contrib-alexa-remote2-applestrudel alexa-remote2 alexa-cookie2 tough-cookie
```

If a library appears more than once, follow the branch under `node-red-contrib-alexa-remote2-applestrudel`. A line marked `deduped` uses a shared copy. If the tree is empty, check the directory and installation first. Do not install a missing package to obtain its version.

- **Docker:** use the [Docker commands](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs#docker) to run the check inside the running container. The standard Node-RED image stores user data in `/data`.[9]
- **Docker Desktop:** open the [container shell](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki/Node-RED-Logs#docker-desktop), then run the check in the user or project directory from step 1.
- **Home Assistant:** use the app log and palette first. A terminal in a different app is not the Node-RED runtime. If the library versions are not accessible, leave them unknown.

## What to report

Copy the lines you need into your [issue](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/issues) and fill in the values.

```text
Applestrudel:
Node-RED:
Node.js:
Installation method:
Operating system and version:
Docker image or Home Assistant app version (if applicable):
Browser and version (editor or sign-in):
alexa-remote2:
alexa-cookie2:
tough-cookie:
Time and time zone:
First relevant warning or error:
```

## Sources

[1] https://nodered.org/docs/user-guide/editor/palette/manager

[2] https://nodered.org/docs/getting-started/local

[3] https://nodered.org/docs/user-guide/editor/workspace/actions

[4] https://nodered.org/docs/api/admin/methods/get/diagnostics

[5] https://support.mozilla.org/en-US/kb/find-what-version-firefox-you-are-using

[6] https://support.google.com/chrome/answer/95414?hl=en

[7] https://nodered.org/docs/user-guide/runtime/adding-nodes

[8] https://docs.npmjs.com/cli/v11/commands/npm-ls

[9] https://nodered.org/docs/getting-started/docker

[10] https://learn.microsoft.com/en-us/windows/client-management/client-tools/windows-version-search

[11] https://support.apple.com/en-us/109033

[12] https://www.freedesktop.org/software/systemd/man/latest/os-release.html

[13] https://www.home-assistant.io/integrations/system_health
