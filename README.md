![RAprogramm Claude Code plugin marketplace](assets/social-preview.png)

Personal Claude Code plugin marketplace. Add once, install plugins by name.

[![Marketplace](https://img.shields.io/badge/Claude_Code-Marketplace-111111?style=flat-square)](https://code.claude.com/docs/en/plugins/create-marketplace)
[![GitHub Pages](https://img.shields.io/badge/site-GitHub_Pages-24292f?style=flat-square&logo=github)](https://raprogramm.github.io/ccplugins/)
[![Validate Marketplace](https://github.com/RAprogramm/ccplugins/actions/workflows/validate.yml/badge.svg)](https://github.com/RAprogramm/ccplugins/actions/workflows/validate.yml)
[![Plugins](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FRAprogramm%2Fccplugins%2Fmain%2F.claude-plugin%2Fmarketplace.json&query=%24.plugins.length&label=plugins&color=2ea44f&style=flat-square&cacheSeconds=300)](#available-plugins)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

## Quick Start

Add the marketplace:

```text
/plugin marketplace add RAprogramm/ccplugins
```

Install a plugin:

```text
/plugin install <plugin>@ra
```

> [!NOTE]
> `ra` is the marketplace name defined in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json). The repository name and marketplace name are intentionally different to keep install commands short.

## Available Plugins

| Plugin | Description | Source |
| --- | --- | --- |
| `halogen` | Run and manage the Halogen Flash server from Claude Code: status, start, stop, restart, switch, download, delete | [`RAprogramm/fork-Qwen3.8-Halogen-Flash-Strix-Halo`](https://github.com/RAprogramm/fork-Qwen3.8-Halogen-Flash-Strix-Halo) |
| `rustmanifest-review` | Fact-based Rust code review with the RustManifest engine | [`RAprogramm/RustManifest`](https://github.com/RAprogramm/RustManifest) |

## Install Halogen

```text
/plugin marketplace add RAprogramm/ccplugins
/plugin install halogen@ra
```

## Marketplace Structure

```text
ccplugins/
├── .claude-plugin/
│   └── marketplace.json
└── README.md
```

The marketplace catalog is intentionally lightweight. Plugins can live in this repository or in external repositories, including forks and third-party repos.

## Adding a Plugin Entry

Each entry in `.claude-plugin/marketplace.json` needs at least `name` and `source`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full submission checklist.

External GitHub repository:

```json
{
  "name": "plugin-name",
  "source": {
    "source": "github",
    "repo": "owner/repo"
  },
  "description": "What this plugin does"
}
```

Subdirectory inside another repository:

```json
{
  "name": "plugin-name",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/owner/repo.git",
    "path": "path/to/plugin"
  },
  "description": "What this plugin does"
}
```

> [!TIP]
> Keep the marketplace entry `name` aligned with the plugin's own `plugin.json` name.

## Validation

Validate the catalog before publishing changes:

```bash
claude plugin validate . --strict
```

## References

- [Create a marketplace](https://code.claude.com/docs/en/plugins/create-marketplace)
- [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)
- [Install and manage plugins](https://code.claude.com/docs/en/plugins/install)
- [Host and maintain a marketplace](https://code.claude.com/docs/en/plugins/host-marketplace)

## License

[MIT](LICENSE)
