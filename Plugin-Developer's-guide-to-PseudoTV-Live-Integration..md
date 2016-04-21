**PseudoTV Live detection w/ min dialog playback:**

`PseudoTV = xbmcgui.Window(10000).getProperty('PseudoTVRunning')`

`if PseudoTV == 'True':`

`#play by setresolved`
    `item = xbmcgui.ListItem(path=url)`
    `xbmcplugin.setResolvedUrl(int(sys.argv[1]), True, item)`

`#flatten folder listitems`

**Integration:**

Important labels that should be set:

*Labelname/Foldername - Formats for TV and Movies should be "Showtitle (Year)"

*IsPlayable=True - All playable links, ie: `li.setProperty('IsPlayable', 'true')`

*isFolder=True - All folders, ie: `xbmcplugin.addDirectoryItem(handle=addonHandle, url=url, listitem=li, isFolder=True)`

Optional labels:

*TVDBID/IMDBID

*Description

*Genre

*Rating

*Tagline

It's important all plugins set as much setinfolabels as possible. 
http://romanvm.github.io/xbmcstubs/docs/xbmcgui.ListItem-class.html#setInfo


