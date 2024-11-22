All Global Settings apply to all channels as their default, Use Advanced Channel Rules to apply rules to individual channels.

# General

# AutoTune

# Options

# Globals

## Player

* **"Playback Method"**

    1. "PVR Callback" - Playback is initiated as a PVR channel. Kodi PVR UI and all its features are available.
                        Pros: Kodi PVR UI, Channel Surfing...
                        Cons: Locked into linear playback, unlessed media selected via EPG.

    1. "Playlist" - Playback is queued as a standard Kodi playlist. Standard Kodi UI is provided. 
                    Pros: Player Seeking, not locked into linear playback.
                    Cons: Lose PVR UI and its features.

* **"Playback Seek Tolerance (Seconds)"**

* **""Adjust Seek Threshold (Percentage)"**

## Parser

* **"Sort Method"**

* **"Pagination Size"**

* **"Parse for Accurate Duration Meta"**

     1. "Prefer Kodi Metadata" - Use less accurate generalized runtimes parsed from meta providers.

     1. "Prefer File Metadata" - Parse runtimes directly from individual files, slower however accurate.
                                 - Supported formats: `avi, mp4, m4v, 3gp, 3gp2, f4v, mov, mkv, flv, ts, m2ts, strm`
                                   *NFO - Adjacent NFO Parsing as a fallback to all supported formats.
                                   *Youtube - `plugin.video.youtube, plugin.video.tubed, plugin.video.invidious`

                                 - Supported third-party python modules (not provided): `FFProbe, MoviePY, Hachoir, OpenCV, MediaInfo`
                                   *MediaInfo - Direct file parsing or adjacent `-mediainfo.xml` file.
           
                                 

* **"Save Accurate Duration to Kodi's Library"** - Replace Kodi's database duration values with those parsed and deemed accurate either by sourcing the meta directly from the media file or by Kodi's player using ffmpeg.

* **"Interleave set value"** - Interleave content from each path before finalizing the channel. Applies to multiple path configurations where each path is parsed individually. See example below, FYI not to be confused with Even Show Distribution. 

    `# In 
     [[1,2,3,4,5],['a','b','c','d'],['A','B','C','D','E']]`

    `# Out sets=0 
     [1, 2, 3, 4, 5, 'a', 'b', 'c', 'd', 'A', 'B', 'C', 'D', 'E'] `

    `# Out sets=1 
     [1, 'a', 'A', 2, 'b', 'B', 3, 'c', 'C', 4, 'd', 'D', 5, 'E'] `

    `# Out sets=2 
     [1, 2, 'a', 'b', 'A', 'B', 3, 4, 'c', 'd', 'C', 'D', 5, 'E'] `

* **"Even Show Distribution"** - After finalizing channel content ie. "Interleaving". Group available content by TV Show Title with the option of putting available content in episode order and movies by year. Non TV content will be append at the end of each block. See example below. Any remaining content will be append to the end of the block.

    `# In 
     [TVShow-1 (01x04), Movie5, TVShow-1 (01x02), TVShow-1 (01x03), Movie3, Movie2, TVShow-1 (01x01), TVShow-2 (01x04), Movie1, TVShow-2 (01x02), TVShow-2 (01x03), TVShow-2 (01x01), Movie4]`

    `# Out even=2 by episode false 
     [TVShow-1 (01x03), TVShow-1 (01x01), Movie5, TVShow-2 (01x04), TVShow-2 (01x03), Movie3, TVShow-1 (01x02), Movie1, TVShow-2 (01x02), TVShow-2 (01x01), Movie2, Movie4]`

    `# Out even=2 by episode true
     [TVShow-1 (01x01), TVShow-1 (01x02), Movie1, TVShow-2 (01x01), TVShow-2 (01x02), Movie2, TVShow-1 (01x03), Movie3, TVShow-2 (01x03), TVShow-2 (01x04), Movie4, Movie5]`


# Fillers

# Multi-Room

# Miscellaneous

