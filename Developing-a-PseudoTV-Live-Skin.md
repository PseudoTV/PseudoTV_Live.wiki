# Resources:
`http://www.colorhexa.com/`

# Required files:

`script.pseudotv.live.AdvancedConfig` - *Channel Manager Advanced Rules Menu

`script.pseudotv.live.APP.xml` - APP Kodi Addon Browser

`script.pseudotv.live.Background.xml` - *Main Overlay Blackout layer

`script.pseudotv.live.ChannelConfig` - *Channel Manager Menu

`script.pseudotv.live.DVR.xml` - DVR Recorded TV

`script.pseudotv.live.EPG.xml` - EPG Guide

`script.pseudotv.live.EPG_Mini.xml` - EPG (Mini) Guide

`script.pseudotv.live.EPG_Guide.xml` - Customizable Listitem Guide (Optional).

`script.pseudotv.live.Fonts.xml` - Custom Fonts (Optional).

`script.pseudotv.live.VOD.xml` - VOD Kodi Library Browser

* Individual skin modification not required, ignore to user default.


# Required images:

`TIME_BAR = 'pstvlTimeBar.png'`

`TIME_BUTTON = 'pstvlTimeButton.png'`

`BUTTON_FOCUS = 'pstvlButtonFocus.png'`

`BUTTON_NO_FOCUS = 'pstvlButtonNoFocus.png'`

`BUTTON_BACKGROUND_CONTEXT = 'pstvlContextBackground.png'`

`BUTTON_FOCUS_ALT = 'pstvlButtonFocusAlt.png'`

`BUTTON_NO_FOCUS_ALT = 'pstvlButtonNoFocusAlt.png'`

`Primary Skin Background = 'pstvlBackground.png'`

`EPG Background = 'pstvlEPGbackground.png'`

`EPG Mini Background = 'pstvlEPGbackground.mini.png'`


## Overlay Control IDs & Properties - script.pseudotv.live.TVOverlay.xml *Primary window handle with care

`<onload>SetProperty(%s.rowCount,6,10000)</onload>`  = %s(EPG,Guide) Guide row count, recommend 3min, 6max. Performance greatly impacted when using more than 6 rows.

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


`<onload>SetProperty(EPG.time_colCount,3,10000)</onload>`              = EPG Time Increments. 

`<onload>SetProperty(EPG.shadowColor,0xFF000000,10000)</onload>`       = Label shadow color

`<onload>SetProperty(EPG.focused_textColor,0xFF0297eb,10000)</onload>` = Label focused color

`<onload>SetProperty(EPG.textColor,0xFFFFFFFF,10000)</onload>`         = Label color

`<onload>SetProperty(EPG.textFont,font14,10000,10000)</onload>`        = Label font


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

`5011: Channel Input Bar`

`6000-6004: EPG Button ID's`

`100, Current Time Info ('%A, %B %d')`

`101+=time_colCount, Show Listing Time +=30min inc.`

`111+=rowcount: Show Listing position.`

`301+=rowcount: Channel Name standalone`

`331+=rowcount: Channel Name paired with Channel Logo`

`321+=rowcount: Channel Logo standalone`

`341+=rowcount: Channel Logo paired with Channel Name`

`9000: Video window condition`


# Info Properties:

Example: `$INFO[Window(10000).Property(OVERLAY.PLAYING.Title)]` = Current Playing Title

**Available Types:**

`OVERLAY`         = OVERLAY focus Info

`OVERLAY.PLAYING` = PLAYING Show details for currently Playing channel

`OVERLAY.NEXT`    = Next Show details forcurrently Playing channel

`EPG`             = EPG Window

`DVR`             = DVR Window

`APP`             = APP Window

`VOD`             = VOD Window

`ONNOW`           = ONNOW Window

`ONNOW.NEXT`      = Next Show details for OnNow Window


**Labels:**

`$INFO[Window(10000).Property(%.$)]`

$ = "Chnum","Chname","Chtype","ChtypeLabel","Type","Duration","Label","Title","Description","Genre","MPAA","Rating","Subtitle","TimeStamp","Mediapath","ChColor"

`$INFO[Window(10000).Property(OVERLAY.PLAYING.Time)]`

`$INFO[Window(10000).Property(OVERLAY.PLAYING.TimeRemaining)]`

`$INFO[Window(10000).Property(%.DYNAMIC_LABEL)]: Position Label ie 'VOD/Already Seen/Now Watching/On Now/Coming Up`

ex. $INFO[Window(10000).Property(EPG.Label)]  - Focused EPG Show Title with Episode details


**Bool:**

`$INFO[Window(10000).Property(%.Record)]`

`$INFO[Window(10000).Property(%.Remind)]`

`$INFO[Window(10000).Property(%.isNEW)]`

`$INFO[Window(10000).Property(%.isManaged)]`

`$INFO[Window(10000).Property(%.isHD)]`

`$INFO[Window(10000).Property(%.isFav)]`

`$INFO[Window(10000).Property(%.isPin)]`

`$INFO[Window(10000).Property(%.hasCC)]`

`$INFO[Window(10000).Property(ONNOW.Show_Plot)]` - Open plot panel

ex. StringCompare($INFO[Window(10000).Property(EPG.hasCC)],True)]



**Textures:**

`$INFO[Window(10000).Property(%.$)]`

$ = `"thumb","poster","fanart","banner","landscape","clearart","clearlogo","Chlogo"`

`$INFO[Window(10000).Property(%.managedLogo)]` - Managed Logo, ie. Sonarr, Radarr

`$INFO[Window(10000).Property(%.newLogo)]`     - New Logo

`$INFO[Window(10000).Property(%.Sourcelogo)]`  - Selected Source Icon, ie. Plugin Icon, HDHomerun Icon

`$INFO[Window(10000).Property(PTVL.LOGO)]`     - PseudoTV Live Logo

`$INFO[Window(10000).Property(PTVL.ANILOGO)]`  - Animated PseudoTV Live Logo

ex. $INFO[Window(10000).Property(EPG.poster)]  - Focused EPG Poster


**Panel:**
`$INFO[Window(10000).Property(%s.listitem)]`        - Listitem Container for focused item.
`$INFO[Window(10000).Property(EPG_ROW#.listitem)]`  - Listitem Container for EPG Row #.
`http://kodi.wiki/view/Container_Item_Layout`


**Misc:**


# ListItems / Containers:


# Fonts:
No font limit, Only include open source fonts *.ttf (must include font license.txt). Files located in '/fonts'.

**script.pseudotv.live.fonts.xml**
No limit to names (use unique naming schemes) and size combinations. It's required you provide two sets for each entry. For 720p and 1080i users.

`<fonts>
    <font res="720p"  name="PTVL10" filename="Poppins-Medium.ttf" size="14" />
    <font res="1080i" name="PTVL10" filename="Poppins-Medium.ttf" size="24" />
</fonts>`