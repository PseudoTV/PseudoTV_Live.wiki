[0m
> build · mimo-v2.5-free
[0m
[0m→ [0mRead .
[0m✱ [0mGlob "**/*Getting*Started*"[90m in . · 1 match[0m
[0m→ [0mRead wiki/Getting-Started.md
Looking at the changelog vs the existing Features section, I need to identify new features not already listed.

**Analysis of changelog unique items vs existing features:**

Already covered:
- Automatic translation generation (feature 24)
- EPG expiration check/rebuild (feature 25)
- PVR event tracking (feature 26)
- Clean Start utility (feature 27)

**Missing from Features list:**
1. Todo scanning feature to track pending work items
2. ZIP filtering to exclude test files, dev artifacts, and documentation from release packages
3. IPTV Simple Client settings descriptions

Here's the full updated page:

---

# Prerequisites

* [Kodi v.20+](https://kodi.tv/download/)

# Recommend
   * [Centralized Kodi database](https://kodi.wiki/view/MySQL)
   * [Sources.xml, Playlists and Library Folder ie. SmartPlaylists and Nodes Path Substitution](https://kodi.wiki/view/Path_substitution) 
   * [NAS, NFS or SMB shared media w/ Scraped media](https://kodi.wiki/view/Scrapers)
   * [Apple's Bonjour service (Windows)](https://support.apple.com/en-us/106380)

# Required
   * [Install Repository](https://kodi.wiki/view/Archive:Install_add-ons_from_zip_files)
     1. Method 1: [Lunatixz Beta repository](https://github.com/Lunatixz/KODI_Addons/raw/master/zips/repository.lunatixz)
     1. Method 2: [PseudoTV Live repository](https://github.com/PseudoTV/PseudoTV_Live/tree/master/zips/repository.pseudotv)
     1. Method 3: Add the following link ["https://tinyurl.com/Lunatixz-Repo"](https://tinyurl.com/Lunatixz-Repo) to Kodi's File Manager.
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
  1. IPTV-Simple VOD support. Watch any EPG event (Past/Present/Future) directly via "Play Programme" context item.
  1. "Play from here" context menu option queue's channel as a playlist from any starting position.
  1. "More Info" context menu option, displays detailed content information.
  1. Custom Channel grouping & Genre colors.
  1. Efficient meta parsing & pagination. 
  1. Media meta parsing for "accurate" duration data.
  1. Option to save "accurate" (Parsed) duration meta to Kodi's database.
  1. "on the fly" channel creation, with automated background building.
  1. Ease of use; UI provided by Kodi's PVR interface.
  1. Music Genre PVR "Radio" Channels
  1. Multi-Room channel configurations w/Automatic client detection.
  1. "Auto Tuning" Automatic "Pre-Defined" channel creation when no channels are configured.
  1. Your choice of "Playback Methods". See post [#3](https://forum.kodi.tv/showthread.php?tid=355549&pid=2962876#pid2962876) for details.
  1. Smart Seeking. See post #3 for details.
  1. "User-Defined" Channel Manager, create custom channels from any source available to Kodi. ie. Plugins, UPNP, Nodes, Smart playlists.
  1. Seasonal Holiday Channel, See Changelog for details.
  1. "Recommended Channels" & "Recommended Services" Plugins preconfigured for easy import into PseudoTV Live.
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
  1. "Recently Added Music" channel support.
  1. Todo scanning feature to track pending work items.
  1. ZIP filtering to exclude test files, dev artifacts, and documentation from release packages.
  1. IPTV Simple Client settings descriptions for easier configuration.
