# Claude Terminal (andjhay)

A trimmed fork of [heytcass/home-assistant-addons](https://github.com/heytcass/home-assistant-addons): Anthropic's Claude Code CLI in a web terminal inside Home Assistant, with the narrowest access that still lets Claude manage the configuration.

## Installation

1. In Home Assistant go to **Settings** → **Apps** → **Install app**
2. Open the three dots menu in the top-right corner and select **Repositories**
3. Add `https://github.com/andjhay/ha-claude-terminal` and select **Add**
4. Install **Claude Terminal (andjhay)**. The image is built on your device, which takes several minutes the first time.

## What is different from upstream

- Built locally from this repository instead of pulling a prebuilt image
- Only `/config` is mounted (no `/addon_configs`, `/share`, `/media`, `/backup` or `/ssl`)
- No bundled ha-mcp server and no uv
- Supervisor API role `homeassistant` instead of `manager`
- Personal rules installed as `~/.claude/CLAUDE.md` on first start

See [claude-terminal/DOCS.md](claude-terminal/DOCS.md) for options and security notes.

## Keeping up with upstream

```bash
git remote add upstream https://github.com/heytcass/home-assistant-addons
git fetch upstream
git merge upstream/main
```

Review the merge before pushing: upstream changes to `config.yaml`, `Dockerfile` and `run.sh` may bring back what this fork removes.

## License

MIT. Original work © Tom Cassady (heytcass); see [LICENSE](LICENSE).
