# Roblox Game Development

Collaborative Roblox project set up for **Rojo** and GitHub.

## Project Structure

| Path | Maps to in Roblox Studio | Purpose |
|---|---|---|
| `src/server/` | `ServerScriptService.Server` | Authoritative server scripts and modules (never replicated to clients) |
| `src/client/` | `StarterPlayer.StarterPlayerScripts.Client` | Client-side scripts that persist across respawns |
| `src/shared/` | `ReplicatedStorage.Shared` | Shared modules, types, and config (no secrets) |
| `default.project.json` | Studio `DataModel` | Rojo project mapping |

## Invite Your Friend

1. Open **Settings → Collaborators** in this repository (`https://github.com/shubham-mssu/Roblox-Game-Development/settings/access`).
2. Click **Add people** and enter your friend's GitHub username.
3. Have your friend accept the email or GitHub notification invite.

## How to Sync with Roblox Studio (Optional: Rojo)

1. Install [Rojo](https://rojo.space/) CLI and the Rojo Roblox Studio plugin.
2. Run `rojo serve default.project.json` inside this project folder.
3. Connect from the Rojo plugin inside Roblox Studio.

> **Tip:** Edit files in `src/` as the source of truth when using Rojo so Studio syncs don't overwrite your changes.

## Collaborating Safely

- Work on a branch (`git checkout -b feature/my-change`) and open a Pull Request before merging to `main`.
- Keep secrets/keys out of `src/shared/` (`ReplicatedStorage` is visible to clients).
