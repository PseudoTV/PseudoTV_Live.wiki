[0m
> build · mimo-v2.6-flash-free
[0m
# Prerequisites

* [Kodi v.20+](https://kodi.tv/download/)

# Recommend
   * [Centralized Kodi database](https://kodi.wiki/view/MySQL)
   * [Sources.xml, Playlists and Library Folder ie. SmartPlaylists and Nodes Path Substitution](https://kodi.wiki/view/Path_Substitution) 
   * [NAS, NFS or SMB shared media w/ Scraped media](https://kodi.wiki/view/Scrapers)
   * [Apple's Bonjour service (Windows)](https://support.apple.com/en-us/106380)

# Required
   * [Install Repository](https://kodi.wiki/view/Archive:Install_add-ons_from_zip_files)
     1. Method 1: [Lunatixz Beta repository](https://github.com/Lunatixz/KODI_Addons/raw/master/zips/repository.lunatixz)
     1. Method 2: [PseudoTV Live repository](https://github.com/PseudoTV/PseudoTV_Live/tree/master/zips/repository.pseudotv)
     1. Method 3: Add the following link [\\\\\\\\\"https://tinyurl.com/Lunatixz-Repo\\\\\\\\\"](https://tinyurl.com/Lunatixz-Repo) to Kodi's File Manager.
   * PseudoTV Live Video-Plugin from the repository above.
   * [IPTV-Simple](https://kodi.wiki/view/Add-on:PVR_IPTV_Simple_Client) *PseudoTV Live will self configure the PVR backend by default.

# Supported Playlists

  * [SmartPlaylists](https://kodi.wiki/view/Smart_playlists)
    1. Movie -
    1. Episode -
    1. TV Show - [FAQ #2](https://github.com/PseudoTV/PseudoTV_Live/wiki/FAQ)
    1. Mixed - [FAQ #3](https://github.com/PseudoTV/PseudoTV_Live/wiki/FAQ)
  * [Dynamic SmartPlaylists](https://forum.kodi.tv/showthread.php?tid=341640)
  * [Nodes](https://kodi.wiki/view/Video_nodes)
  * [Basic Playlists](https://kodi.wiki/view/Basic_playlists)

# Supported Formats
  
  * [Kodi Supported Formats](https://kodi.wiki/view/Features_and_supported_formats#Format_support)
  * [[PseudoTV Supported Duration Parsers|Settings#parser]]

# Features
  1. Predefined Channels based on Kodi's library content categorized by; TV Shows, TV Networks, TV Genre, Movie Genre, Movie Studios, Mixed Genre, Music Genre.
  1. Automatic Channel logos, sourced from Kodi resource packs.
  1. Optional video overlay to display channel bug and other pending features.
  1. IPTV-Simple VOD support. Watch any EPG event (Past/Present/Future) directly via \\\\\\\\\"Play Programme\\\\\" context item.
  1. \\\\\\\\\"Play from here\\\\\" context menu option queue's channel as a playlist from any starting position.
  1. \\\\\\\\\"More Info\\\\\" context menu option, displays detailed content information.
  1. Custom Channel grouping & Genre colors.
  1. Efficient meta parsing & pagination. 
  1. Media meta parsing for \\\\\\\\\"accurate\\\\\\\" duration data.
  1. Option to save \\\\\\\\\"accurate\\\\\\\" (Parsed) duration meta to Kodi's database.
  1. \\\\\\\\\"on the fly\\\\\" channel creation, with automated background building.
  1. Ease of use; UI provided by Kodi's PVR interface.
  1. Music Genre PVR \\\\\\\\\"Radio\\\\\" Channels
  1. Multi-Room channel configurations w/Automatic client detection.
  1. \\\\\\\\\"Auto Tuning\\\\\" Automatic \\\\\\\\\"Pre-Defined\\\\\" channel creation when no channels are configured.
  1. Your choice of \\\\\\\\\"Playback Methods\\\\\". See post [#3](https://forum.kodi.tv/showthread.php?tid=355549&pid=2962876#pid2962876) for details.
  1. Smart Seeking. See post #3 for details.
  1. \\\\\\\\\"User-Defined\\\\\" Channel Manager, create custom channels from any source available to Kodi. ie. Plugins, UPNP, Nodes, Smart playlists.
  1. Seasonal Holiday Channel, See Changelog for details.
  1. \\\\\\\\\"Recommended Channels\\\\\" & \\\\\\\\\"Recommended Services\\\\\" Plugins preconfigured for easy import into PseudoTV Live.
  1. Advanced Channel rules.
  1. Fillers (Bumpers,Trailers,Adverts,Ratings).
  1. Automatic translation generation for multiple languages (Japanese, Spanish, German, French, Portuguese) using AI.
  1. EPG expiration check and automatic rebuild for channels with missing or expired guide data.
  1. PVR event tracking for channel, EPG, timer, recording, and connection events.
  1. Clean Start utility that purges M3U/XMLTV/Genre/Settings/Cache for a fresh setup (preserves user files, excludes YouTube Cookies, Fillers, and Logo folders).
  1. Internal database for Library, Channels, and Server JSON files.
  1. Post-roll options include Extras and Specials (Movie extras and TV specials).
  1. Network hosted channel manager (Work in Progress).
  1. Support for YouTube cookies for YouTube duration parsing.
  1. Improved A.I. Integration.
  1. \\\\\\\\\"Recently Added Music\\\\\" channel support.
  1. Todo scanning feature to track pending work items.
  1. ZIP filtering to exclude test files, dev artifacts, and documentation from release packages.
  1. IPTV Simple Client settings descriptions for easier configuration.
  1. Channel build time budget (10 min limit) to prevent runaway builds on low-power devices.
  1. Incremental EPG updates via XMLTV version bumps after each channel build.
  1. AI image generation with timeout and error throttling to prevent repeated failure dialogs.
  1. Thread exception hook for Python 3.8+ daemon threads to prevent Kodi crashes.
  1. Cache memory budget optimization across render, JSON, and TV show caches.
  1. Parallel trailer duration probing for faster channel builds.
  1. Fallback to premiered/aired date for movie tagline.
  1. Deferred trailer saves until batch completion for improved build performance.
  1. Shared probe pool across builder instances prevents thread stacking on rapid re-queues.
  1. Build state recovery after channel build exceptions, restoring throttle and web point status.
  1. Corrupt cache.db is renamed to .bak and recreated instead of running cache-less silently.
  1. Expired cache entry cleanup to prevent cache.db bloat (up to 300+MB on low-RAM devices).
  1. Low-memory (SoC) devices use fewer worker threads to avoid lockups.
  1. Memoized default channel template loading to avoid repeated disk reads.
  1. Translation workflow skips already-translated strings to avoid redundant API calls.
  1. Queued tasks fall back to synchronous execution when the executor pool shuts down during a restart.
  1. Durable durations.db store so parsed durations survive cache wipes, with one-time migration from legacy cache.db rows.
  1. Cache purge and WAL checkpoint run correctly to prevent unbounded cache.db growth.
  1. Cache clearing properly deletes entries set to None, removing stale cached data from memory and database layers.
  1. Improved build logging with timestamped output and file persistence.
  1. Refined AI cache retry logic with empty cache detection.
  1. Inline smart playlist channels (videodb://…?xsp=) detect definition changes and trigger a rebuild instead of being skipped.
  1. Failed JSON-RPC responses are cached for 5 minutes, preventing erroring queries from re-running per channel during builds.
  1. Channel builds pause and re-queue remaining channels when memory is low, preventing OOM crashes that take Kodi down.
  1. Channel builds use a single shared cache database connection, eliminating \\\\\\\\\"database is locked\\\\\" errors mid-build.
  1. Shared probe pool is reset after shutdown so subsequent builds recreate it instead of reusing a dead pool.
  1. Add-on release zips respect .gitignore, keeping ignored files out of packaged builds.
  1. Enhanced OpenCode integration with automatic PATH detection and timeout handling for translation generation.
  1. Background queue tasks and JSON-RPC calls yield while video is playing, reducing playback jank and CPU contention with the decoder.
  1. Trailer pre-probe no longer aborts on unhashable dict items, restoring parallel duration probing instead of falling back to slow serial probes.
  1. 3D detection no longer crashes when file path is None.
  1. Translation parsing handles # prefixed string IDs correctly.
  1. Build process runs tests before generating changelog and translations.
  1. Interactive build prompts with skip capability for developer workflow.
  1. PseudoTV Live Web Interface add-on removed.
