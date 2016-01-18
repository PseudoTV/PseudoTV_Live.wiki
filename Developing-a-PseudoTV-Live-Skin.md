# Required XMLs:

`script.pseudotv.TVOverlay.xml`

`script.pseudotv.EPG.xml`

`script.pseudotv.live.Ondemand.xml`

`script.pseudotv.live.Apps.xml`

`script.pseudotv.live.DVR`


# Required PNGs:

`TIME_BAR = 'pstvlTimeBar.png'`

`TIME_BUTTON = 'pstvlTimeButton.png'`

`BUTTON_FOCUS = 'pstvlButtonFocus.png'`

`BUTTON_NO_FOCUS = 'pstvlButtonNoFocus.png'`

`BUTTON_BACKGROUND_CONTEXT = 'pstvlContextBackground.png'`

`BUTTON_GAUSS_CONTEXT = 'pstvlBackground_gauss.png'`

`BUTTON_FOCUS_ALT = 'pstvlButtonFocusAlt.png'`

`BUTTON_NO_FOCUS_ALT = 'pstvlButtonNoFocusAlt.png'`


## EPG Controls & Properties

 script.pseudotv.live.epg.xml

`5001: Current Date`

`5002: Left Arrow`

`5003: Right Arrow`

`5004: Show Listing Fade (past)`

`5005: Show Listing Fade (future)`

`5006: Current Time Button`

`5007: Timebar position`

`5008: Seekbar group`

`101-103, Show Listing Time +=30min inc.`

`111+=rowcount: Show Listing position.`

`301+=rowcount: Show Listing Channel Names`

`311+=rowcount: Show Listing Channel Numbers`

`321+=rowcount: Show Listing Channel Logos`

`$INFO[Window(10000)].Property(EPG.DYNAMIC_LABEL)]: Position Label ie 'Now Watching/ON Now/Coming Up`


## Overlay Controls & Properties

script.pseudotv.live.TVOverlay.xml

### Set Variables:

**Artwork:**

Set artwork for each window, a max of 4 artwork types per xml. Use duplicates to fill in unused artwork types. It's recommend you limit the artwork to two unique types, performance can be impacted when loading to many.

% = poster,fanart, banner,landscape,clearlogo,clearart

`<onload>SetProperty(OVERLAY.type1,%,10000)</onload>`

`<onload>SetProperty(OVERLAY.type2,%,10000)</onload>`

`<onload>SetProperty(OVERLAY.type3,%,10000)</onload>`

`<onload>SetProperty(OVERLAY.type4,%,10000)</onload>`

`<onload>SetProperty(EPG.type1,%,10000)</onload>`

`<onload>SetProperty(EPG.type2,%,10000)</onload>`

`<onload>SetProperty(EPG.type3,%,10000)</onload>`

`<onload>SetProperty(EPG.type4,%,10000)</onload>`

Artwork for OnNow Menu

`<onload>SetProperty(OVERLAY.ONNOW_TYPE,%,10000)</onload>`


**Other:**

Change Row Count, recommend 3min, 6max. Performance can be greatly impacted when using more than 6 rows.

`<onload>SetProperty(EPG.rowCount,6,10000)</onload>`

`<onload>SetProperty(EPG.shadowColor,0xFF000000,10000)</onload>`

`<onload>SetProperty(EPG.focused_textColor,0xFF0297eb,10000)</onload>`

`<onload>SetProperty(EPG.textColor,0xFFFFFFFF,10000)</onload>`

`<onload>SetProperty(EPG.textFont,font14,10000,10000)</onload>`


`321+=rowcount: Show Listing Channel Logos`

`101: Loading Background Group`
`101: Loading Background Group`
`101: Loading Background Group`
`101: Loading Background Group`
`101: Loading Background Group`
:background
102:main overlay
103:corner bug
222:Moreinfo group/control (secondary overlay triggered by context button)
OVERLAY.DYNAMIC_LABEL
5007:seekbar group
120: coming up popup control
119: sidebar menu
104:startover
1012-1015:context options
516-518: time controls
130:sidebar alt control
132:sidebar pos controls
1000-1011: sidebar controls












##########################################
### Info Properties:

**Labels:**

Replace % with one of the below:

`OVERLAY`      = Currently Playing Info

`OVERLAY.NEXT` = Next Show details for Currently Playing channel

`EPG`          = EPG focus Info


`$INFO[Window(10000)].Property(%.Chtype)]`

`$INFO[Window(10000)].Property(%.Chnum)]`

`$INFO[Window(10000)].Property(%.TimeStamp)]`

`$INFO[Window(10000)].Property(%.Year)]`

`$INFO[Window(10000)].Property(%.ID)]`

`$INFO[Window(10000)].Property(%.Genre)]`

`$INFO[Window(10000)].Property(%.Rating)]`

`$INFO[Window(10000)].Property(%.Tagline)]`

`$INFO[Window(10000)].Property(%.Title)]`

`$INFO[Window(10000)].Property(%.Showtitle)]`

`$INFO[Window(10000)].Property(%.Cleantitle)]`

`$INFO[Window(10000)].Property(%.Chtype)]`

`$INFO[Window(10000)].Property(%.Mpath)]`

`$INFO[Window(10000)].Property(%.Mediapath)]`

`$INFO[Window(10000)].Property(%.Chname)]`

`$INFO[Window(10000)].Property(%.SEtitle)]`

`$INFO[Window(10000)].Property(%.Type)]`

`$INFO[Window(10000)].Property(%.DBID)]`

`$INFO[Window(10000)].Property(%.EPID)]`

`$INFO[Window(10000)].Property(%.Description)]`

`$INFO[Window(10000)].Property(%.Playcount)]`

`$INFO[Window(10000)].Property(%.Season)]`

`$INFO[Window(10000)].Property(%.Episode)]`

`$INFO[Window(10000)].Property(%.Stars)]`

**Bool:**

`$INFO[Window(10000)].Property(%.isNEW)]`

`$INFO[Window(10000)].Property(%.isManaged)]`

`$INFO[Window(10000)].Property(%.isHD)]`

`$INFO[Window(10000)].Property(%.hasCC)]`

`$INFO[Window(10000)].Property(%.Stars)]`

**Art:**

Artwork type needs to match what was set

`$INFO[Window(10000)].Property(%.poster)]`

`$INFO[Window(10000)].Property(%.fanart)]`

`$INFO[Window(10000)].Property(%.banner)]`

`$INFO[Window(10000)].Property(%.landscape)]`   

`$INFO[Window(10000)].Property(%.clearlogo)]`

`$INFO[Window(10000)].Property(%.clearart)]`

`$INFO[Window(10000)].Property(%.LOGOART)]`

`$INFO[Window(10000)].Property(%.ONNOW_ART)]`