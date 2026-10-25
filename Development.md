[0m
> build · mimo-v2.6-flash-free
[0m
# Development

## Overview
PseudoTV Live is a Kodi addon for creating and managing live TV-style channels from personal media libraries. This page documents development guidelines, rules integration, and plugin support.

## Important Notices
- The **nightly branch is in alpha**; things will break. Use stable releases for production environments.
- Minimum Python version: **3.8+** (thread exception hooks are required for daemon threads to prevent Kodi crashes).

## Build System
- Build time budget: **10-minute hard limit** per channel build to prevent runaway processes on low‑power devices.
- Release zips respect `.gitignore`; test files, dev artifacts, and documentation are excluded from packaged builds.
- Builds run tests before generating changelog and translations.
- Build logging includes timestamped output with file persistence.
- Interactive build prompts with skip capability are available for developer workflows.

## Core Subsystems
### Caching
- `cache.db` corruption is auto‑recovered: renamed to `.bak` and recreated.
- Cache purge and WAL checkpoint now execute correctly (invalid PRAGMA fixed; purge marker reset).
- `durations.db` is a durable store that survives cache wipes; one‑time migration from legacy `cache.db` rows.
- Shared cache database connection is used during builds to eliminate “database is locked” errors.
- Failed JSON‑RPC responses are cached for **5 minutes** to prevent erroring queries from re‑running per channel.

### Channel Building
- Build state no longer gets stuck “running” after an exception; throttle and webpoint status are restored.
- Builds pause and re‑queue remaining channels when memory is low, preventing OOM crashes that take Kodi down.
- Shared probe pool across Builder instances prevents thread stacking on rapid re‑queues; pool is reset after shutdown.
- Incremental EPG updates via XMLTV version bumps after each channel.
- Inline smart playlist channels (`videodb://…?xsp=`) detect definition changes and trigger rebuilds.

### Probing & Metadata
- Parallel trailer duration probing; saves are deferred until batch completion.
- Trailer pre‑probe no longer aborts on unhashable dict items.
- AI cache retry logic with empty‑cache detection.
- Thread exception hook installed for Python 3.8+ daemon threads.
- Fallback to premiered/aired date for movie tagline when primary metadata is missing.
- 3D detection crash fixed when file path is `None`.

### Playback & Performance
- Background queue tasks and JSON‑RPC calls yield while video is playing, reducing playback jank and CPU contention with the decoder.

## Removed Components
- **PseudoTV Live Web Interface addon** has been removed.

## Rules Integration
All channel rules use the `RULES_ACTION_*` constant pattern defined in `plugin.video.pseudotv.live/resources/lib/globals.py`.  
The existing rules list remains accurate; no new `RULES_ACTION_*` instances were introduced in this changelog.

### Current Rules
| Constant | Description |
|----------|-------------|
| `RULES_ACTION_DEBUG` | Enable debug logging |
| `RULES_ACTION_CHANNEL` | Generic channel rule |
| `RULES_ACTION_IS_LOCKED` | Lock channel from editing |
| `RULES_ACTION_TYPE` | Channel type selector |
| `RULES_ACTION_IS_UNKNOWN` | Unknown channel marker |
| `RULES_ACTION_IS_EXCLUSIVE` | Exclusive scheduling |
| `RULES_ACTION_IS_MIXED` | Mixed content flag |
| `RULES_ACTION_IS_DUP` | Duplicate channel marker |
| `RULES_ACTION_STATION` | Station metadata |
| `RULES_ACTION_MOOD` | Mood‑based grouping |
| `RULES_ACTION_GENRE` | Genre grouping |
| `RULES_ACTION_TITLE` | Title filter |
| `RULES_ACTION_KODI_FILTER` | Kodi filter string |
| `RULES_ACTION_FILEPATH` | File path filter |
| `RULES_ACTION_YEAR` | Year filter |
| `RULES_ACTION_TAG` | Tag filter |
| `RULES_ACTION_DIRECTOR` | Director filter |
| `RULES_ACTION_STARRING` | Cast filter |
| `RULES_ACTION_EPISODE` | Episode filter |
| `RULES_ACTION_SEASON` | Season filter |
| `RULES_ACTION_CHANNEL_STRING` | Custom string |
| `RULES_ACTION_CUSTOM_NAME` | Custom channel name |
| `RULES_ACTION_IS_MINI` | Mini guide mode |
| `RULES_ACTION_SORT_BY` | Sort method |
| `RULES_ACTION_LIMIT_BY` | Item limit |
| `RULES_ACTION_LIMIT_HOURS` | Hour limit |
| `RULES_ACTION_CREDITS` | Credits filter |
| `RULES_ACTION_STUDIO` | Studio filter |
| `RULES_ACTION_COUNTRY` | Country filter |
| `RULES_ACTION_LANGUAGE` | Language filter |
| `RULES_ACTION_ARTWORK` | Artwork selector |
| `RULES_ACTION_GROUP` | Group channels |
| `RULES_ACTION_PRESET_CHANNEL_TYPE` | Preset channel type |

## Plugin Support
Third‑party plugins can extend PseudoTV Live via JSON endpoints. The following URLs remain current:

| Resource | URL | Description |
|----------|-----|-------------|
| Rule definition | `plugin://plugin.video.pseudotv.live/resources/json/rule.json` | Returns available rules schema |
| Channel definition | `plugin://plugin.video.pseudotv.live/resources/json/channels.json` | Returns channel list schema |
| Asset definition | `plugin://plugin.video.pseudotv.live/resources/json/asset.json` | Returns asset metadata schema |

Plugins should implement these endpoints to allow PseudoTV Live to discover and apply custom rules, channels, and assets.

## Translation
- Automatic translation generation for Spanish, German, French, Portuguese, and Japanese using AI.
- Translation workflow skips already‑translated strings to avoid redundant API calls.
- Japanese (Japan) language translation support is included.
- Translation parsing correctly handles `#`‑prefixed string IDs.

## Development Workflow
1. Clone the nightly branch for latest features (alpha quality).
2. Install dependencies via `pip install -r requirements.txt`.
3. Run tests before committing: `python -m pytest`.
4. Use the interactive build script to generate releases with changelog and translations.
5. Ensure any new rules follow the `RULES_ACTION_*` naming convention and are added to both `globals.py` and the rules list above.
6. Plugin authors: update the JSON endpoint schemas if adding new fields; maintain backward compatibility.

## Debugging
- Enable debug logging via the `RULES_ACTION_DEBUG` rule or Kodi’s advancedsettings.xml.
- Channel build logs are timestamped and persisted to the addon’s userdata folder.
- Use the OpenCode integration (automatic PATH detection, timeout handling) for AI‑assisted translation and code review tasks.

## Support
For issues, feature requests, or plugin integration questions, open a ticket on the project’s GitHub repository.
