# Listitem:
## Labels -
### Standard Listitem Properties:
`['genre','country','year','episode','season','sortepisode','sortseason','episodeguide','showlink','top250','setid','tracknumber','rating','userrating','watched','playcount','overlay','director','mpaa','plot','plotoutline','title','originaltitle','sorttitle','duration','studio','tagline','writer','showtitle','tvshowtitle','premiered','status','set','setoverview','tag','imdbnumber','code','aired','credits','lastplayed','album','artist','votes','path','trailer','dateadded','mediatype','dbid']`

EX.`$INFO[Container(#####).ListItem.Label]`
### Custom Listitem Properties:
`"Chnum","Chname","Chtype","ChtypeLabel","Type","Duration","Label","Title","Description","Genre","MPAA","Rating","ID","Subtitle","TimeStamp","Mediapath","Position","isHD","hasCC","hasPin","isFav","Record","Remind","isManaged","isNEW"]`

EX.`$INFO[Container(#####).ListItem.Property(Chname)]`

## Textures -
### Standard Listitem Properties: 
`["thumb","poster","fanart","banner","landscape","clearart","clearlogo"]`

EX.`$INFO[Container(#####).ListItem.Art(thumb)]`
### Custom Listitem Properties:
`["Chlogo","Icon","newLogo","managedLogo"]`

EX.`$INFO[Container(#####).ListItem.Property(Icon)]`

# Controls -
### Universal Containers:
`40000` - Focused Position MetaInfo, listitem(0).
EX.`$INFO[Container(40000).ListItem(0).Label]`
### script.pseudotv.live.TVOverlay.xml
### script.pseudotv.live.EPG.xml
### script.pseudotv.live.DVR.xml
### script.pseudotv.live.VOD.xml
### script.pseudotv.live.APP.xml



