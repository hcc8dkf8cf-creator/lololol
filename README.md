# lololol

A Roblox project synced into Studio with [Rojo](https://rojo.space).

## Layout

| Folder        | Shows up in Studio as                              | Runs on |
|---------------|----------------------------------------------------|---------|
| `src/server`  | `ServerScriptService.Server`                       | Server  |
| `src/client`  | `StarterPlayer.StarterPlayerScripts.Client`        | Client  |
| `src/shared`  | `ReplicatedStorage.Shared`                         | Both    |

File names decide the script type:

- `*.server.luau` → Script
- `*.client.luau` → LocalScript
- `*.luau` → ModuleScript

## Syncing into Studio

1. Install the Rojo plugin in Studio.
2. Install VS Code and its **Rojo** extension (or install the `rojo` CLI).
3. Clone this repo and open the folder in VS Code.
4. Start Rojo: in VS Code, open the Rojo panel and start `default.project.json`
   (CLI: `rojo serve`).
5. In Studio, open the Rojo plugin and click **Connect**.

To get the latest changes later, run `git pull`. Rojo updates Studio automatically.
