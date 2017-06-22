# InfoLabels -
http://kodi.wiki/view/InfoLabels

# Listitems -
## Labels:
### Standard Listitem Properties:
`['genre','country','year','episode','season','sortepisode','sortseason','episodeguide','showlink','top250','setid','tracknumber','rating','userrating','watched','playcount','overlay','director','mpaa','plot','plotoutline','title','originaltitle','sorttitle','duration','studio','tagline','writer','showtitle','tvshowtitle','premiered','status','set','setoverview','tag','imdbnumber','code','aired','credits','lastplayed','album','artist','votes','path','trailer','dateadded','mediatype','dbid']`

EX.`$INFO[Container(#####).ListItem.Label]`
### Custom Listitem Properties:
`"Chnum","Chname","Chtype","ChtypeLabel","Type","Duration","Label","Title","Description","Genre","MPAA","Rating","ID","Subtitle","TimeStamp","Mediapath","Position","isHD","hasCC","hasPin","isFav","Record","Remind","isManaged","isNEW"]`

EX.`$INFO[Container(#####).ListItem.Property(Chname)]`

## Textures:
### Standard Listitem Properties: 
`["thumb","poster","fanart","banner","landscape","clearart","clearlogo"]`

EX.`$INFO[Container(#####).ListItem.Art(thumb)]`
### Custom Listitem Properties:
`["Chlogo","Icon","newLogo","managedLogo"]`

EX.`$INFO[Container(#####).ListItem.Property(Icon)]`

# Controls -
### Containers:
`<control type="fixedlist" id="40000">` - Focused Position MetaInfo, listitem(0).
EX.`$INFO[Container(40000).ListItem(0).Label]`
### script.pseudotv.live.TVOverlay.xml

`<control type="image" id="32000">`

`<control type="image" id="32001">`

`<control type="group" id="32002">`

`<control type="label" id="32003">`

`<control type="progress" id="32004">`

`<control type="button" id="32005">`

`<control type="group" id="32006">`

`<control type="button" id="32007">`

`<control type="button" id="32008">`

`<control type="button" id="32009">`

`<control type="button" id="32010">`

`<control type="progress" id="32011">`

`<control type="button" id="32012">`

`<control type="group" id="32013">`

`<control type="group" id="32014">`   

`<control type="progress" id="32015">`

`<control type="group" id="32016">` 

`<control type="button" id="32017">`

`<control type="button" id="32018">`

### script.pseudotv.live.EPG.xml
### script.pseudotv.live.DVR.xml
### script.pseudotv.live.VOD.xml
### script.pseudotv.live.APP.xml



