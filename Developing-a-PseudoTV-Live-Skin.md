Required files and media:

`script.pseudotv.TVOverlay.xml`

`script.pseudotv.EPG.xml`

`script.pseudotv.live.Ondemand.xml`

`script.pseudotv.live.Apps.xml`

`script.pseudotv.live.DVR`

# Available Properties

## script.pseudotv.live.TVOverlay.xml

### Setting Properties :

**Artwork:**

Set artwork for each window, a max of 4 artwork types per window (ie. poster,fanart, banner,landscape,clearlogo,clearart). Use duplicates to fill in unused artwork types. It's recommend you limit the artwork to two unique types, performance can be impacted when loading to many.

`<onload>SetProperty(OVERLAY.type1,landscape,10000)</onload>`

`<onload>SetProperty(OVERLAY.type2,poster,10000)</onload>`

`<onload>SetProperty(OVERLAY.type3,landscape,10000)</onload>`

`<onload>SetProperty(OVERLAY.type4,poster,10000)</onload>`

`<onload>SetProperty(EPG.type1,landscape,10000)</onload>`

`<onload>SetProperty(EPG.type2,poster,10000)</onload>`

`<onload>SetProperty(EPG.type3,landscape,10000)</onload>`

`<onload>SetProperty(EPG.type4,poster,10000)</onload>`

Artwork for OnNow Menu

`<onload>SetProperty(OVERLAY.ONNOW_TYPE,landscape,10000)</onload>`


**Other:**

Change Row Count, recommend 3min, 6max. Performance can be greatly impacted when using more than 6 rows.

`<onload>SetProperty(EPG.rowCount,6,10000)</onload>`

### Info Properties:

**Labels:**

`Replace % with one of the below:`
`'OVERLAY'      = Currently Playing Info`
`'OVERLAY.NEXT' = Next Show details for Currently Playing channel`
`'EPG'          = EPG focus Info`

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