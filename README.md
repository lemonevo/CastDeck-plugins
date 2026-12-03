# CastDeck Plugins

Plugin distribution for [CastDeck](https://github.com/lemonevo/CastDeck).

This repository hosts **only** plugin distribution artifacts — the catalog
([`index.json`](./index.json)) and the compiled plugin packages attached to
[Releases](../../releases). Plugin **source code lives in the main repo**
(`lemonevo/CastDeck`, under `cmd/plugins/` and `internal/`).

## How it works

- CastDeck reads the catalog from
  `https://raw.githubusercontent.com/lemonevo/CastDeck-plugins/main/index.json`.
- Each `assets.<os/arch>.url` points at a `.tar.gz` in this repo's
  `releases/latest/download/` (or a pinned tag).
- When you change plugin code in the main repo, publish a new plugin release
  here (see below). The workflow builds the plugins from the main repo source,
  uploads the archives, and updates `index.json` with fresh checksums.

## Publishing a new plugin build

Either push a tag `vX.Y.Z` to this repo, or run the **Release Plugins** workflow
manually (Actions → Release Plugins → Run workflow) and pass:

- `version`: e.g. `0.1.0`
- `source_ref`: the main-repo branch/tag/commit to build from (default `main`)

The macOS runner builds UxPlay (bundled into the AirPlay plugin), then
`scripts/build_plugins.sh` from the main repo produces every platform archive and
a checksummed `index.json`.

## Plugins

| id | title | type | platforms |
| --- | --- | --- | --- |
| bilibili | 哔哩哔哩投屏（Bilibili 投屏） | protocol | darwin, win, linux |
| airplay | AirPlay 投屏（镜像与视频） | protocol | darwin, win, linux |
| iina | IINA 播放器 | renderer | darwin |
| live | 直播播放器 | renderer | darwin, win, linux |
| web | 网页播放器 | renderer | darwin, win, linux |
| potplayer | PotPlayer 播放器 | renderer | win |
| pifm | 树莓派 FM 发射 | renderer | linux |
