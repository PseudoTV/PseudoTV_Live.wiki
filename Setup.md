# Channels

## Autotune

## Custom

### Youtube
Supported Plugins: `plugin.video.youtube, plugin.video.tubed, plugin.video.invidious`

Methods (Channel Manager):

1. "Add Path", "Video Sources", Select one of the supported plugins, navigate until you find a path with content you'd like to use.

1. Place one or more of the paths below into a strm file, then select "Add Path", "Import from Strm", then select one of the paths.

   * Channel - `plugin://plugin.video.youtube/play/?channel_id=UCcKfSNBlSTsfT-WgPmCVyXQ&action=list`
   * Playlist - `plugin://plugin.video.youtube/play/?playlist_id=PL4mjwxcyyfPhjYqacwB0aUnu-In_NWMyP&action=list`

   Random shuffle the above by adding "&order=random" to the end of the path. 

   Ex. `plugin://plugin.video.youtube/play/?playlist_id=PL4mjwxcyyfPhjYqacwB0aUnu-In_NWMyP&action=list&order=random`

1. Place one or more video url below into a standard playlist `.cue,.m3u,.m3u8,.strm,.pls,.wpl`, then select "Add Path", "Basic Playlist" and select the playlist.

   * Video - `plugin://plugin.video.youtube/play/?video_id=qDBGsUhyZc8`

### Sources

# Multi-Room

There are two methods for setting up multi-room, manual configuration and Bonjour (Hassle-Free) configuration.

* Bonjour service

* Manual configuration. 