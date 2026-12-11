# Contributing to Awesome NAKs

Thanks for adding to the NAK ecosystem directory! Please follow these guidelines before opening a pull request.

## Rules

1. **One PR per entry:** Add a single link per pull request so reviews stay fast and clean.
2. **One entry per repository:** If a repository ships several `.nak` applications, list the repository once and summarize what it includes.
3. **Links only (no binaries):** Do not commit `.nak` files or other binary artifacts into this repository. Link to your GitHub repository. If you also host a live `nakd` server, you can include a clickable HTTPS launcher link via `https://open.nak-labs.org/<your-host>/<app>` (a stateless page that hands `nak://<your-host>/<app>` to the local `nak` client without hosting or proxying your app, since web platforms do not linkify `nak://` URLs).
4. **Public and usable:** Your repository must be public and include a `README` and an open-source license. Applications should publish a `.nak` binary in Releases, document how to build it, or point to a working `nak://` server. Libraries, SDKs, and tools should be documented and usable with current `nak`.
5. **Alphabetical order:** Insert your entry in alphabetical order inside the matching section of [README.md](README.md).
6. **Neutral description:** Keep descriptions to one concise sentence describing what the project does.

## Entry Format

```markdown
- **[owner/repo](https://github.com/owner/repo)** ![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square): Concise one-sentence description.
```

If your app is also live on a public `nakd` server, append an Open in NAK link:

```markdown
- **[owner/repo](https://github.com/owner/repo)** ![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square): Concise one-sentence description. ([Open in NAK](https://open.nak-labs.org/example.org/app))
```

## Updating or Removing Entries

- Open an issue or PR if a listed repository is archived, moved, or no longer works on current `nak`.
- Authors can request removal of their own listing at any time by opening an issue or PR.
