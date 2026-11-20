<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" alt="Fontego" width="300">
  </picture>
</p>

<h3 align="center">Shared folders for teams that work with agents.</h3>

Fontego keeps your team's files on your own server. Everyone works on a synced copy with their own tools and their own
agent, and every agent reads the same, current version.

- **Permissions per workspace.** Readers, editors and admins. People outside a workspace don't even see that it exists.
- **Every version kept.** Git underneath: every change is a commit with who made it, and which agent. Nobody has to
  know Git.
- **Merges, not overwrites.** Edits to different lines merge by themselves. A real clash leaves a conflict copy next to
  the file, never a lost edit.
- **Protected instructions.** AGENTS.md, skills and rules can only be changed by a workspace's admins.
- **Everything from the terminal.** The CLI can do anything the web app can, and every command speaks `--json`.

Open source and self-hosted: the server under AGPL v3, the CLI under Apache 2.0.

**[fontego.ai](https://fontego.ai)** · **[Docs](https://docs.fontego.ai)**
