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

### Custom Listitem Properties:
`["thumb","poster","fanart","banner","landscape","clearart","clearlogo","Chlogo","Icon","newLogo","managedLogo"]`

EX.`$INFO[Container(#####).ListItem.Property(Icon)]`

### Miscellaneous Properties:

`OVERLAY.Time`

`OVERLAY.PLAYING.Time`

`OVERLAY.PLAYING.TimeRemaining`

`PTVL.CHLOGO`

`PTVL.LOGO`

`PTVL.IDLE_LABEL`

`OVERLAY.DYNAMIC_LABEL`

`EPG.DYNAMIC_LABEL`

`OVERLAY.BACKGROUND_TEXT`

`OVERLAY.BACKGROUND_TEXT2`

`OVERLAY.BACKGROUND_STATUS`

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
`<control type="button" id="33000">`

`<control type="button" id="33001">`

`<control type="button" id="33002">`

`<control type="button" id="33003">`

`<control type="button" id="33004">`

`<control type="label" id="33005">`

`<control type="image" id="33006">`

`<control type="label" id="33007">`

`<control type="label" id="33101">`

`<control type="label" id="33102">`

`<control type="label" id="33103">`

`<control type="image" id="33008">`

`<control type="image" id="33009">` 
  
`<control type="image" id="33010">` 
    
`<control type="label" id="33111">`

`<control type="label" id="33112">`

`<control type="label" id="33113">`

`<control type="label" id="33114">`

`<control type="label" id="33115">`

`<control type="label" id="33116">`

`<control type="label" id="33211">`

`<control type="image" id="33311">`

`<control type="label" id="33212">`

`<control type="image" id="33312">`

`<control type="label" id="33213">`

`<control type="image" id="33313">`

`<control type="label" id="33214">`

`<control type="image" id="33314">`

`<control type="label" id="33215">`

`<control type="image" id="33315">`

`<control type="label" id="33216">`

`<control type="image" id="33316">`

`<control type="image" id="33411">`

`<control type="label" id="33511">`

`<control type="image" id="33412">`

`<control type="label" id="33512">`

`<control type="image" id="33413">`

`<control type="label" id="33513">`

`<control type="image" id="33414">`

`<control type="label" id="33514">`

`<control type="image" id="33415">`

`<control type="label" id="33515">`

`<control type="image" id="33416">`

`<control type="label" id="33516">`

`<control type="group" id="33611">`

`<control type="group" id="33612">`

`<control type="group" id="33613">`

`<control type="group" id="33614">`

`<control type="group" id="33615">`

`<control type="group" id="33616">`

`<control type="image" id="33011">`

`<control type="image" id="33012">`

`<control type="image" id="33013">`

`<control type="group" id="33014">`

`<control type="button" id="33015">`  
   
`<control type="group" id="33016">`

### script.pseudotv.live.DVR.xml

### script.pseudotv.live.VOD.xml

### script.pseudotv.live.APP.xml



