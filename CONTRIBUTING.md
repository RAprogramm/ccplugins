# Contributing

This repository is a Claude Code plugin marketplace catalog. Changes should keep the catalog valid, predictable, and easy for users to install from.

## Before You Add a Plugin

Check that the plugin:

- Has a valid Claude Code plugin structure.
- Is reachable by the intended users.
- Has a clear `name` and description.
- Uses the same `name` in the marketplace entry and the plugin manifest when applicable.

## Adding a Plugin

Edit `.claude-plugin/marketplace.json` and add an entry to the `plugins` array.

### GitHub Repository

```json
{
  "name": "plugin-name",
  "source": {
    "source": "github",
    "repo": "owner/repo"
  },
  "description": "Short description of the plugin",
  "category": "developer-tools",
  "tags": ["tag1", "tag2"]
}
```

### Git Subdirectory

```json
{
  "name": "plugin-name",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/owner/repo.git",
    "path": "path/to/plugin"
  },
  "description": "Short description of the plugin",
  "category": "developer-tools",
  "tags": ["tag1", "tag2"]
}
```

### Git URL

```json
{
  "name": "plugin-name",
  "source": {
    "source": "url",
    "url": "https://gitlab.com/owner/repo.git"
  },
  "description": "Short description of the plugin",
  "category": "developer-tools",
  "tags": ["tag1", "tag2"]
}
```

## Validation

Run validation before opening a pull request:

```bash
claude plugin validate . --strict
```

The GitHub Actions workflow also validates the marketplace manifest on pushes and pull requests.

## Pull Requests

Include in the pull request:

- The plugin name.
- The source repository or URL.
- Why the source type was chosen.
- Whether the source is pinned with `ref` or `sha`.
- Validation result.

## Naming and Quality

- Keep marketplace entry names stable.
- Avoid breaking renames; if a rename is required, handle it carefully with marketplace rename support.
- Prefer pinned `ref` or `sha` for third-party or security-sensitive sources.
- Keep descriptions short and factual.
