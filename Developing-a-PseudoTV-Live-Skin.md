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

Currently Playing Info

`$INFO[Window(10000)].Property(OVERLAY.Chtype)]`

`$INFO[Window(10000)].Property(OVERLAY.Chnum)]`

`$INFO[Window(10000)].Property(OVERLAY.TimeStamp)]`

`$INFO[Window(10000)].Property(OVERLAY.Year)]`

`$INFO[Window(10000)].Property(OVERLAY.ID)]`

`$INFO[Window(10000)].Property(OVERLAY.Genre)]`

`$INFO[Window(10000)].Property(OVERLAY.Rating)]`

`$INFO[Window(10000)].Property(OVERLAY.Tagline)]`

`$INFO[Window(10000)].Property(OVERLAY.Title)]`

`$INFO[Window(10000)].Property(OVERLAY.Showtitle)]`

`$INFO[Window(10000)].Property(OVERLAY.Cleantitle)]`

`$INFO[Window(10000)].Property(OVERLAY.Chtype)]`

`$INFO[Window(10000)].Property(OVERLAY.Mpath)]`

`$INFO[Window(10000)].Property(OVERLAY.Mediapath)]`

`$INFO[Window(10000)].Property(OVERLAY.Chname)]`

`$INFO[Window(10000)].Property(OVERLAY.SEtitle)]`

`$INFO[Window(10000)].Property(OVERLAY.Type)]`

`$INFO[Window(10000)].Property(OVERLAY.DBID)]`

`$INFO[Window(10000)].Property(OVERLAY.EPID)]`

`$INFO[Window(10000)].Property(OVERLAY.Description)]`

`$INFO[Window(10000)].Property(OVERLAY.Playcount)]`

`$INFO[Window(10000)].Property(OVERLAY.Season)]`

`$INFO[Window(10000)].Property(OVERLAY.Episode)]`

**Bool:**

`$INFO[Window(10000)].Property(OVERLAY.isNEW)]`

`$INFO[Window(10000)].Property(OVERLAY.isManaged)]`


**Art:**

Artwork type needs to match what was set

`$INFO[Window(10000)].Property(OVERLAY.poster)]`

`$INFO[Window(10000)].Property(OVERLAY.fanart)]`

`$INFO[Window(10000)].Property(OVERLAY.banner)]`

`$INFO[Window(10000)].Property(OVERLAY.landscape)]`   

`$INFO[Window(10000)].Property(OVERLAY.clearlogo)]`

`$INFO[Window(10000)].Property(OVERLAY.clearart)]`

`$INFO[Window(10000)].Property(OVERLAY.LOGOART)]`

`$INFO[Window(10000)].Property(OVERLAY.ONNOW_ART)]`


Coming Up Next Info

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Chtype)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Chnum)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.TimeStamp)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Year)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.ID)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Genre)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Rating)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Tagline)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Title)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Showtitle)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Cleantitle)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Chtype)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Mpath)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Mediapath)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Chname)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.SEtitle)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Type)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.DBID)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.EPID)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Description)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Playcount)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Season)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.Episode)]`


**Bool:**

`$INFO[Window(10000)].Property(OVERLAY.NEXT.isNEW)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.isManaged)]`


**Art:**

Artwork type needs to match what was set

`$INFO[Window(10000)].Property(OVERLAY.NEXT.poster)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.fanart)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.banner)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.landscape)]`   

`$INFO[Window(10000)].Property(OVERLAY.NEXT.clearlogo)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.clearart)]`

`$INFO[Window(10000)].Property(OVERLAY.NEXT.LOGOART)]`

## script.pseudotv.live.EPG.xml

### Info Properties:

**Textures:**

Artwork type needs to match what was set


`$INFO[Window(10000)].Property(EPG.poster)]`

`$INFO[Window(10000)].Property(EPG.fanart)]`

`$INFO[Window(10000)].Property(EPG.banner)]`

`$INFO[Window(10000)].Property(EPG.landscape)]`   

`$INFO[Window(10000)].Property(EPG.clearlogo)]`

`$INFO[Window(10000)].Property(EPG.clearart)]`

`$INFO[Window(10000)].Property(EPG.LOGOART)]`

**Labels:**

Currently Selected Info

`$INFO[Window(10000)].Property(EPG.Chtype)]`

`$INFO[Window(10000)].Property(EPG.Chnum)]`

`$INFO[Window(10000)].Property(EPG.TimeStamp)]`

`$INFO[Window(10000)].Property(EPG.Year)]`

`$INFO[Window(10000)].Property(EPG.ID)]`

`$INFO[Window(10000)].Property(EPG.Genre)]`

`$INFO[Window(10000)].Property(EPG.Rating)]`

`$INFO[Window(10000)].Property(EPG.Tagline)]`

`$INFO[Window(10000)].Property(EPG.Title)]`

`$INFO[Window(10000)].Property(EPG.Showtitle)]`

`$INFO[Window(10000)].Property(EPG.Cleantitle)]`

`$INFO[Window(10000)].Property(EPG.Chtype)]`

`$INFO[Window(10000)].Property(EPG.Mpath)]`

`$INFO[Window(10000)].Property(EPG.Mediapath)]`

`$INFO[Window(10000)].Property(EPG.Chname)]`

`$INFO[Window(10000)].Property(EPG.SEtitle)]`

`$INFO[Window(10000)].Property(EPG.Type)]`

`$INFO[Window(10000)].Property(EPG.DBID)]`

`$INFO[Window(10000)].Property(EPG.EPID)]`

`$INFO[Window(10000)].Property(EPG.Description)]`

`$INFO[Window(10000)].Property(EPG.Playcount)]`

`$INFO[Window(10000)].Property(EPG.Season)]`

`$INFO[Window(10000)].Property(EPG.Episode)]`

**Bool:**

`$INFO[Window(10000)].Property(EPG.isNEW)]`

`$INFO[Window(10000)].Property(EPG.isManaged)]`