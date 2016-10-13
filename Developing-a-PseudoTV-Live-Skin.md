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

### Set Variables:

**Artwork:**

Set artwork for each window, a max of 4 artwork types per xml. It's recommend you limit the artwork to two unique types, performance impacted when loading too many unique types.

% = poster,fanart, banner,landscape,clearlogo,clearart

`<onload>SetProperty(OVERLAY.type1,%,10000)</onload>`

`<onload>SetProperty(OVERLAY.type2,%,10000)</onload>`

`<onload>SetProperty(OVERLAY.type3,%,10000)</onload>`

`<onload>SetProperty(OVERLAY.type4,%,10000)</onload>`

`<onload>SetProperty(EPG.type1,%,10000)</onload>`

`<onload>SetProperty(EPG.type2,%,10000)</onload>`

`<onload>SetProperty(EPG.type3,%,10000)</onload>`

`<onload>SetProperty(EPG.type4,%,10000)</onload>`

`<onload>SetProperty(ONNOW.type1,%,10000)</onload>`

`<onload>SetProperty(ONNOW.type2,%,10000)</onload>`

`<onload>SetProperty(ONNOW.type3,%,10000)</onload>`

`<onload>SetProperty(ONNOW.type4,%,10000)</onload>`

**Other:**

Change Rowcount, recommend 3min, 6max. Performance greatly impacted when using more than 6 rows.

`<onload>SetProperty(EPG.rowCount,6,10000)</onload>`                   = Guidedata rows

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

`101-104, Show Listing Time +=30min inc.`

`111+=rowcount: Show Listing position.`

`9000: Video window condition`

**Optional:**

`301+=rowcount: Channel Listing Channel Names`   or `$INFO[Window(10000).Property(EPG.NAME_ROW%)]`

`311+=rowcount: Channel Listing Channel Numbers` or `$INFO[Window(10000).Property(EPG.NUMB_ROW%)]`

`321+=rowcount: Channel Listing Channel Logos`   or `$INFO[Window(10000).Property(EPG.LOGO_ROW%)]`

`%` = Rowcount


# Info Properties:

Replace % with one of the below:

`OVERLAY`         = OVERLAY focus Info

`OVERLAY.PLAYING` = PLAYING Show details for Currently Playing channel

`OVERLAY.NEXT`    = Next Show details for Currently Playing channel

`EPG`             = EPG Window

`DVR`             = DVR Window *

`APP`             = APP Window *

`VOD`             = VOD Window *

`ONNOW`           = ONNOW Window *

`ONNOW.NEXT`      = Next Show details for OnNow Window *

`*` ONLY AVAILABLE WHEN WINDOW IS OPEN


**Labels:**

`$INFO[Window(10000).Property(%.DYNAMIC_LABEL)]: Position Label ie 'VOD/Already Seen/Now Watching/On Now/Coming Up`

`$INFO[Window(10000).Property(%.Chtype)]`

`$INFO[Window(10000).Property(%.Chnum)]`

`$INFO[Window(10000).Property(%.ChtypeLabel)]`

`$INFO[Window(10000).Property(%.TimeStamp)]`

`$INFO[Window(10000).Property(%.Duration)]`

`$INFO[Window(10000).Property(%.Time)]`

`$INFO[Window(10000).Property(%.Year)]`

`$INFO[Window(10000).Property(%.ID)]`

`$INFO[Window(10000).Property(%.Genre)]`

`$INFO[Window(10000).Property(%.Rating)]`

`$INFO[Window(10000).Property(%.Tagline)]`

`$INFO[Window(10000).Property(%.Title)]`

`$INFO[Window(10000)].Property(%.Showtitle)]`

`$INFO[Window(10000).Property(%.Cleantitle)]`

`$INFO[Window(10000).Property(%.Mpath)]`

`$INFO[Window(10000).Property(%.Mediapath)]`

`$INFO[Window(10000).Property(%.Chname)]`

`$INFO[Window(10000).Property(%.SEtitle)]`

`$INFO[Window(10000).Property(%.Type)]`

`$INFO[Window(10000).Property(%.DBID)]`

`$INFO[Window(10000).Property(%.EPID)]`

`$INFO[Window(10000).Property(%.Description)]`

`$INFO[Window(10000).Property(%.Playcount)]`

`$INFO[Window(10000).Property(%.Season)]`

`$INFO[Window(10000).Property(%.Episode)]`

`$INFO[Window(10000).Property(%.Stars)]`

`$INFO[Window(10000).Property(EPG.DATETIME)]` EPG Guidedate

**Bool:**

`$INFO[Window(10000).Property(%.isNEW)]`

`$INFO[Window(10000).Property(%.isManaged)]`

`$INFO[Window(10000).Property(%.isHD)]`

`$INFO[Window(10000).Property(%.hasCC)]`

`$INFO[Window(10000).Property(ONNOW.Show_Plot)]` = Open plot panel window

**Textures:**

Artwork type needs to match what was set

$ = poster,fanart, banner,landscape,clearlogo,clearart

`$INFO[Window(10000).Property(%.$)]`

`$INFO[Window(10000).Property(%.LOGOART)]` = Channel Logo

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
