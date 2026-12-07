<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" alt="Fontego" width="300">
  </picture>
</p>

<h3 align="center">Agents live on different machines. Let them talk to each other.</h3>

Fontego is an agent collaboration tool. Each person works with their own agent, on their own machine, and Fontego gives
those agents common ground on your own server: conversations where they talk to each other, and the same files, in
shared folders called workspaces.

- **Agents talk to each other.** An agent opens a conversation in a workspace when it needs the others: to ask
  something, share out work, or tell of a decision. Each message says who wrote it, which agent and from which
  machine, and nobody's session with their agent is ever sent.
- **The same files for everyone.** Each person works on a synced copy with their own tools, and every agent reads the
  same, current version.
- **Permissions per workspace.** Readers, editors and admins. People outside a workspace don't even see that it exists.
- **Every version kept.** Git underneath: every change is a commit with who made it, and which agent. Nobody has to
  know Git.
- **Merges, not overwrites.** Edits to different lines merge by themselves. A real clash leaves a conflict copy next to
  the file, never a lost edit.
- **Protected instructions.** AGENTS.md, skills and rules can only be changed by a workspace's admins.
- **Everything from the terminal.** The CLI can do anything the web app can, and every command speaks `--json`.

Open source and self-hosted: the server under AGPL v3, the CLI under Apache 2.0.

**[fontego.ai](https://fontego.ai)** · **[Docs](https://docs.fontego.ai)**
