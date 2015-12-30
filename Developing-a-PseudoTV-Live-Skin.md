**Available Properties :**

script.pseudotv.live.TVOverlay.xml (ie, Main Window & Currently Playing Info)

Setting Properties :

Artwork:

`Each window is allowed a max of 4 artwork types, ie (poster,fanart, banner,landscape,clearlogo,clearart)`

`<onload>SetProperty(OVERLAY.type1,landscape,10000)</onload>`
`<onload>SetProperty(OVERLAY.type2,poster,10000)</onload>`
`<onload>SetProperty(OVERLAY.type3,landscape,10000)</onload>`
`<onload>SetProperty(OVERLAY.type4,poster,10000)</onload>`
`<onload>SetProperty(OVERLAY.ONNOW_TYPE,landscape,10000)</onload>`
`<onload>SetProperty(OVERLAY.POPUP_TYPE,landscape,10000)</onload>`
`<onload>SetProperty(EPG.type1,landscape,10000)</onload>`
`<onload>SetProperty(EPG.type2,poster,10000)</onload>`
`<onload>SetProperty(EPG.type3,landscape,10000)</onload>`
`<onload>SetProperty(EPG.type4,poster,10000)</onload>`

Other:
`Change Row Count, recommend 3min, 6max`

`<onload>SetProperty(EPG.rowCount,6,10000)</onload>`

Info Properties:

Textures:
`Artwork type needs to match what was set`
`$INFO[Window(10000)].Property(OVERLAY.poster)]`
`$INFO[Window(10000)].Property(OVERLAY.fanart)]`
`$INFO[Window(10000)].Property(OVERLAY.banner)]`
`$INFO[Window(10000)].Property(OVERLAY.landscape)]`   
`$INFO[Window(10000)].Property(OVERLAY.clearlogo)]`
`$INFO[Window(10000)].Property(OVERLAY.clearart)]`

Labels:

`$INFO[Window(10000)].Property(%s.type1)]`

`$INFO[Window(10000)].Property(%s.type2)]`   

`$INFO[Window(10000)].Property(%s.type3)]`  
 
`$INFO[Window(10000)].Property(%s.type4)]`   

`$INFO[Window(10000)].Property(%s.Year)]`

`$INFO[Window(10000)].Property(%s.ID)]`

`$INFO[Window(10000)].Property(%s.Genre)]`

`$INFO[Window(10000)].Property(%s.Rating)]`

`$INFO[Window(10000)].Property(%s.Tagline)]`

`$INFO[Window(10000)].Property(%s.Title)]`

`$INFO[Window(10000)].Property(%s.Showtitle)]`

`$INFO[Window(10000)].Property(%s.Cleantitle)]`

`$INFO[Window(10000)].Property(%s.Chtype)]`

`$INFO[Window(10000)].Property(%s.Mpath)]`

`$INFO[Window(10000)].Property(%s.Mediapath)]`

`$INFO[Window(10000)].Property(%s.Chname)]`

`$INFO[Window(10000)].Property(%s.SEtitle)]`

`$INFO[Window(10000)].Property(%s.Type)]`

`$INFO[Window(10000)].Property(%s.DBID)]`

`$INFO[Window(10000)].Property(%s.EPID)]`

`$INFO[Window(10000)].Property(%s.Description)]`

`$INFO[Window(10000)].Property(%s.Playcount)]`

`$INFO[Window(10000)].Property(%s.Season)]`

`$INFO[Window(10000)].Property(%s.Episode)]`

`$INFO[Window(10000)].Property(%s.isNEW)]`

`$INFO[Window(10000)].Property(%s.isManaged)]`