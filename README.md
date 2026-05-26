# codex-plugins

A Codex plugin marketplace for Fingerskier plugins, adapted from the Claude marketplace reference at `fingerskier/claude-plugins`.

## Marketplace file

Codex marketplace metadata lives at:

- `.agents/plugins/marketplace.json`

## Included plugins

- build123d
- remote-access
- dex
- dude
- fleet
- micropython
- mozart
- openscad
- skidl
- spotify
- tail
- song2html
- terse
- theology

Each plugin has a Codex manifest at:

- `plugins/<plugin-name>/.codex-plugin/plugin.json`

These manifests are codex wrappers that point to the original Fingerskier repositories via `homepage`/`repository.url`.

## Notes

- This repo currently stores **local plugin wrappers** and a marketplace index for Codex.
- Installation/authentication policy defaults are set to:
  - `installation: AVAILABLE`
  - `authentication: ON_INSTALL`
