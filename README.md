![Project Narwhal: a Mac app where coding agents do work for you, each in its own Docker Sandbox](.github/banner.png)

Narwhal is a Mac app where coding agents such as Claude Code and Codex do work for you. Each agent runs in a sandbox of
its own, closed off from the rest of your Mac, and its work comes back to one window: you chat with it, answer what it
asks, review its changes and pull requests, and read the files it hands back.

Narwhal is an alpha in private testing. This repository holds its releases and its issues; the source isn't public.

## What you need

- A Mac with Apple silicon, on macOS 14 or newer
- A Docker account
- For Claude Code, a Claude account or an Anthropic API key; for Codex, an OpenAI account or key

Narwhal makes its sandboxes with Docker Sandboxes. If your Mac doesn't have it, Narwhal offers to install it the first
time you open the app.

## Install

1. Download `narwhal-<version>-arm64.dmg` from [Releases](https://github.com/docker-studio/narwhal/releases). The zip
   beside it holds the same app.
2. Open the disk image and drag Narwhal to Applications. Docker signs and notarizes the app, so macOS opens it without
   a warning.
3. Open Narwhal and sign in to Docker when it asks.

To check a download, compare its checksum with the line for it in the release's `SHA256SUMS`:

```sh
shasum -a 256 narwhal-<version>-arm64.dmg
```

Narwhal doesn't install updates. Releases after 0.12.0 tell you when a newer one is out. To update, download it and
replace the app in Applications.

## Docs and feedback

The docs are at [dockerstud.io/narwhal](https://dockerstud.io/narwhal/). Tell us what works and what doesn't on
[Discord](https://discord.gg/DmjQp39TUK), or [open an issue](https://github.com/docker-studio/narwhal/issues). In the
app, Help > Report a Problem collects the version and diagnostics an issue needs.

Report security problems privately to [security@docker.com](mailto:security@docker.com), not in an issue. See
[SECURITY.md](SECURITY.md).

## Status

Narwhal is an experiment from Docker Studio and isn't an official Docker product. It comes with no SLA, no support
commitment and no roadmap, and Docker's SOC 2 and ISO certifications don't cover it. Features can change or go away
between releases, and the project can stop at any time.

## License

Proprietary, © Docker Inc. See [LICENSE](LICENSE). Narwhal includes open-source software under its own licences, listed
in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
