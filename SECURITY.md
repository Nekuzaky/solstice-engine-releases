# Security policy

Only the [latest version](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest) gets fixes.

## Report a vulnerability

Please do not open a public issue. Use
[Report a vulnerability](https://github.com/Nekuzaky/solstice-engine-releases/security/advisories/new) on this repository: only the maintainer
sees it. Say which version it is, what can happen, and how to reproduce it.

## What to know

- Download the engine from this repository only. Each update is checked against the SHA-256 listed
  in `latest.json` of the release, over HTTPS. The programs are not signed yet.
- Scripts run in a sandbox without access to files or to the network. Rust code has no sandbox: since version 0.4.1, the
  editor asks before it runs the one of a project that comes from someone else. Still, only open projects and packages
  from people you trust.
- A multiplayer game accepts connections from the network while it is hosting, and is meant for
  players who trust each other. Opening its port to the internet is at your own risk.
