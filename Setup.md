# Channel Manager

# Paths

* [["Pagination Size & Interleave"|Settings#Parser]] influence channel configurations.

* It's recommend [[Smart-Playlists & Nodes|Getting-Started#supported-playlists]] paths are used when applicable.

* In order to use external paths first add the path to [Kodi video sources](https://kodi.wiki/view/Adding_video_sources#Adding_Sources)

* 



## Advanced Channel Rules

* Advanced Channel rules are channel specific, they override global rules which are the default rules for all channels. However, Smart-Playlists contain their own set of rules that superseded all others. Hierarchy example: `Smart-Playlist Rules ─> Advanced Channel Rules -> Global Channel Rules`.

* When assigning channel rules keep in mind the "ID" number associated with the rule is in sequential order with rule order. Lowest rule ids run first then to highest. This may come into play when stacking multiple rules.

# Autotuning

# Custom Content

# Youtube
Supported Plugins: `plugin.video.youtube, plugin.video.tubed, plugin.video.invidious`

It is recommend users follow the directions below to assure Youtube compatibility with PseudoTV.
1. Install a cookie saving utility to your PC browser. Ex. https://chromewebstore.google.com/detail/get-cookiestxt-locally
1. Log In to Youtube, then export the cookie file to '[./](https://kodi.wiki/view/Special_protocol#Default_OS_mappings)userdata/addon_data/plugin.video.pseudotv.live/www.youtube.com_cookies.txt'.


Adding Content:


* Method 1. Open the PseudoTV Channel Manager, configure a channel than "Add Path", "Video Sources", Select one of the supported plugins, navigate until you find a path with content you'd like to use.

* Method 2. Place one or more of the paths below into a strm file, then select "Add Path", "Import from Strm", then select one of the paths.

   * Channel - `plugin://plugin.video.youtube/play/?channel_id=UCcKfSNBlSTsfT-WgPmCVyXQ&action=list`
   * Playlist - `plugin://plugin.video.youtube/play/?playlist_id=PL4mjwxcyyfPhjYqacwB0aUnu-In_NWMyP&action=list`

   Random shuffle the above by adding "&order=random" to the end of the path. 

   Ex. `plugin://plugin.video.youtube/play/?playlist_id=PL4mjwxcyyfPhjYqacwB0aUnu-In_NWMyP&action=list&order=random`

* Method 3. Place one or more video url below into a standard playlist `.cue,.m3u,.m3u8,.strm,.pls,.wpl`, then select "Add Path", "Basic Playlist" and select the playlist.

   * Video - `plugin://plugin.video.youtube/play/?video_id=qDBGsUhyZc8`

### Sources

# Multi-Room

PseudoTV Live must be installed on all instances of Kodi.

* Bonjour (ZeroConf) - When enabled and while running PseudoTV, other instances of PseudoTV will be detected over your local network. Enable them via [["Select Servers"|Settings#Multi-Room]]. PseudoTV Live will configure Kodi's PVR backend (IPTV Simple) automatically. This method allows each instance its own channel lineup which are then share between all instances and is the recommended method for multi-room.

* Manual - Manually configure each instance of Kodi/PseudoTV for multi-room.

  1. Multi-Lineups - Manually configure each instance of Kodi's PVR backend (IPTV Simple) with the [["Server Status"|Settings#Multi-Room]] 
     information of the instance you want to share.

  1. Single-Lineup - Designate a "Server" instance of PseudoTV Live that will contain your channel configurations and be responsible for 
     building lineups. Configure with a [["Centralized file location"|Settings#Options ]] then in each "Client" instance configure Kodi's PVR 
     backend (IPTV Simple) with the files found in your centralized file location.
