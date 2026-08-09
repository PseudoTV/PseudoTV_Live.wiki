[0m
> build · mimo-v2.5-free
[0m
Based on my review of the changelog and existing Development wiki page, **no updates are needed**.

The changelog contains:
- Bug fixes (progress dialog, chkChannels autotune, parsePVRLog, _host() refactor)
- Build system improvements (logging, ZIP filtering, OpenCode integration)
- PVR/EPG enhancements (expiration checks, event tracking, missing_epg)
- Translation improvements (Japanese support, AI generation)
- CustomQueue optimizations (dedup_keys)

**None of these introduce new RULES_ACTION_* instances or plugin changes.** The existing rules list remains accurate, and the Plugin Support URLs (rule.json, channels.json, asset.json) are still current.
