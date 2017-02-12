# Resources:
`http://www.colorhexa.com/`

# Required files:

`script.pseudotv.live.TVOverlay.xml`

`script.pseudotv.live.EPG.xml`

`script.pseudotv.live.VOD.xml`

`script.pseudotv.live.APP.xml`

`script.pseudotv.live.DVR.xml`

`script.pseudotv.live.OnNow.xml`

`script.pseudotv.live.fonts.xml`


# Required images:

`TIME_BAR = 'pstvlTimeBar.png'`

`TIME_BUTTON = 'pstvlTimeButton.png'`

`BUTTON_FOCUS = 'pstvlButtonFocus.png'`

`BUTTON_NO_FOCUS = 'pstvlButtonNoFocus.png'`

`BUTTON_BACKGROUND_CONTEXT = 'pstvlContextBackground.png'`

`BUTTON_GAUSS_CONTEXT = 'pstvlBackground_gauss.png'`

`BUTTON_FOCUS_ALT = 'pstvlButtonFocusAlt.png'`

`BUTTON_NO_FOCUS_ALT = 'pstvlButtonNoFocusAlt.png'`

`Primary Skin Background = 'pstvlBackground.png'`


## Overlay Control IDs & Properties - script.pseudotv.live.TVOverlay.xml *Primary window handle with care

`<onload>SetProperty(EPG.rowCount,6,10000)</onload>`                   = EPG Rows, recommend 3min, 6max. Performance greatly impacted when using more than 6 rows.

`<onload>SetProperty(EPG.time_rowCount,3,10000)</onload>`              = EPG Time Increments. 

`<onload>SetProperty(EPG.shadowColor,0xFF000000,10000)</onload>`       = Label shadow color

`<onload>SetProperty(EPG.focused_textColor,0xFF0297eb,10000)</onload>` = Label focused color

`<onload>SetProperty(EPG.textColor,0xFFFFFFFF,10000)</onload>`         = Label color

`<onload>SetProperty(EPG.textFont,font14,10000,10000)</onload>`        = Label font

**IDs:**

`101: Loading Background Group`

`102: Infobar Overlay Group`

`103: Corner Channel Bug`

`104: Startover Overlay Group`

`105: PTVLnews RSS Feed`

`119: Sidebar Menu Group`

`1000-1011: Sidebar Menu Buttons`

`120: Coming Up Popup Group`

`130: Sidebar Alt "OnNow" menu group`

`132:  Sidebar Alt "OnNow" menu position`

`222:  MoreInfo Overlay Group (secondary overlay triggered by context button)`

`5005,5006: Progress-bar Time Button (5005 MoreInfo, 5006 Info)`

`5004,5007: Progress-bar Group (5004 MoreInfo, 5007 Info)`

`1012-1015: MoreInfo Overlay Context menu`

`516-518: Infobar/MoreInfo seekbar time labels`

`7000-7002: Sleep/Idle/Reminder Prompt Background & Buttons`


## EPG Control IDs & Properties - script.pseudotv.live.epg.xml

`<onload>SetProperty(PTVL.EPG_Opened,true,10000)</onload>`

`<onunload>SetProperty(PTVL.EPG_Opened,false,10000)</onunload>`

**IDs:**

`5002: Left Arrow`

`5003: Right Arrow`

`5004: Show Listing Fade (past)`

`5005: Show Listing Fade (future)`

`5006: Current Time Button`

`5007: Timebar position`

`5008: Seekbar group`

`5009: Channel Listing Focused texture`

`5010: Channel Listing Playing texture`

`6000-6004: EPG Button ID's`

`101+=time_rowcount, Show Listing Time +=30min inc.`

`111+=rowcount: Show Listing position.`

`9000: Video window condition`

**Optional:**

`301+=rowcount: Channel Listing Channel Names`   or `$INFO[Window(10000).Property(EPG.NAME_ROW%)]`

`311+=rowcount: Channel Listing Channel Numbers` or `$INFO[Window(10000).Property(EPG.NUMB_ROW%)]`

`321+=rowcount: Channel Listing Channel Logos`   or `$INFO[Window(10000).Property(EPG.LOGO_ROW%)]`

`%` = Rowcount


# Info Properties:

Example: `$INFO[Window(10000).Property(OVERLAY.PLAYING.Title)]` = Current Playing Title

**Available Types:**

`OVERLAY`         = OVERLAY focus Info

`OVERLAY.PLAYING` = PLAYING Show details for Currently Playing channel

`OVERLAY.NEXT`    = Next Show details for Currently Playing channel

`EPG`             = EPG Window

`DVR`             = DVR Window

`APP`             = APP Window

`VOD`             = VOD Window

`ONNOW`           = ONNOW Window

`ONNOW.NEXT`      = Next Show details for OnNow Window


**Available Labels:**

http://kodi.wiki/view/JSON-RPC_API/v6#List.Fields.Files

`"title","artist","albumartist","genre","year","rating","album","track","duration","comment","lyrics","musicbrainztrackid","musicbrainzartistid","musicbrainzalbumid","musicbrainzalbumartistid","playcount","fanart","director","trailer","tagline","plot","plotoutline","originaltitle","lastplayed","writer","studio","mpaa","cast","country","imdbnumber","premiered","productioncode","runtime","set","showlink","streamdetails","top250","votes","firstaired","season","episode","showtitle","thumbnail","file","resume","artistid","albumid","tvshowid","setid","watchedepisodes","disc","tag","art","genreid","displayartist","albumartistid","description","theme","mood","style","albumlabel","sorttitle","episodeguide","uniqueid","dateadded","size","lastmodified","mimetype","specialsortseason","specialsortepisode"`

**Additional Labels:**

`$INFO[Window(10000).Property(%.DYNAMIC_LABEL)]: Position Label ie 'VOD/Already Seen/Now Watching/On Now/Coming Up`

`$INFO[Window(10000).Property(%.Chnum)]`

`$INFO[Window(10000).Property(%.Chname)]`

`$INFO[Window(10000).Property(%.Chtype)]`

`$INFO[Window(10000).Property(%.ChtypeLabel)]`

`$INFO[Window(10000).Property(%.Duration)]`

`$INFO[Window(10000).Property(%.Label)]`

`$INFO[Window(10000).Property(%.Title)]`

`$INFO[Window(10000).Property(%.Genre)]`

`$INFO[Window(10000).Property(%.Description)]`

`$INFO[Window(10000).Property(%.Subtitle)]`

`$INFO[Window(10000).Property(%.TimeStamp)]`

`$INFO[Window(10000).Property(%.Mediapath)]`

`$INFO[Window(10000).Property(OVERLAY.PLAYING.Time)]`

`$INFO[Window(10000).Property(OVERLAY.PLAYING.TimeRemaining)]`

`$INFO[Window(10000).Property(EPG.DATETIME)]` EPG Guidedate

`$INFO[Window(10000).Property(EPG.NAME_ROW%d)]` EPG Displaying Row Channel Name %d = row number

`$INFO[Window(10000).Property(EPG.NUMB_ROW)]` EPG Displaying Row Channel Number %d = row number

`$INFO[Window(10000).Property(EPG.LOGO_ROW)]` EPG Displaying Row Channel Logo %d = row number


**Bool:**

`$INFO[Window(10000).Property(%.isNEW)]`

`$INFO[Window(10000).Property(%.isManaged)]`

`$INFO[Window(10000).Property(%.isHD)]`

`$INFO[Window(10000).Property(%.isFav)]`

`$INFO[Window(10000).Property(%.isPin)]`

`$INFO[Window(10000).Property(%.hasCC)]`

`$INFO[Window(10000).Property(ONNOW.Show_Plot)]` = Open plot panel

**Textures:**

`"thumb","poster","fanart","banner","landscape","clearart","clearlogo","season.poster","discart","animatedposter"`
$ = All Available Kodi art types, Exclude ('tvshow.') ex. 'tvshow.poster' becomes 'poster'.

`$INFO[Window(10000).Property(%.$)]`

`$INFO[Window(10000).Property(%.Chlogo)]` = Channel Logo

`$INFO[Window(10000).Property(PTVL.LOGO)]` = PseudoTV Live Logo

`$INFO[Window(10000).Property(PTVL.ANILOGO)]` = Animated PseudoTV Live Logo

`$INFO[Window(10000).Property(PTVL.SEASONAL_ART)]` = Background based on date (Holiday art).


**Misc Properties:**


# ListItems / Containers:


# Fonts:
No font limit, Only include open source fonts *.ttf (must include font license.txt). Files located in '/fonts'.

**script.pseudotv.live.fonts.xml**
No limit to names (use unique naming schemes) and size combinations. It's required you provide two sets for each entry. For 720p and 1080i users.

`<fonts>
    <font res="720p"  name="PTVL10" filename="Poppins-Medium.ttf" size="14" />
    <font res="1080i" name="PTVL10" filename="Poppins-Medium.ttf" size="24" />
</fonts>`
