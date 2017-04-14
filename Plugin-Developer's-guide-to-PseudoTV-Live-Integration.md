*Tips:*

**Detect when PseudoTV Live is running**

`PseudoTV = xbmcgui.Window(10000).getProperty('PseudoTVRunning')`
`if PseudoTV == 'True': do(something)`

**Resolve all playable links**
`item = xbmcgui.ListItem(path=url)`
`xbmcplugin.setResolvedUrl(int(sys.argv[1]), True, item)`

**Flatten folder listitems**
`If you are chunking or using pagination (ie. Next Page>>, etc). Instead choose to flatten listitems when PseudoTV is detected as running. This will allow faster parsing, but is not required.`


**Fill as much meta listitem info as possible**
Important labels that should always be set:
*Labelname/Foldername - Formats for TV and Movies should be "Showtitle (Year)"`
*IsPlayable=True - All playable links, ie: `li.setProperty('IsPlayable', 'true')`
*isFolder=True - All folders, ie: `xbmcplugin.addDirectoryItem(handle=addonHandle, url=url, listitem=li, isFolder=True)`

It's important all plugins set as much setinfolabels as possible. 
http://romanvm.github.io/xbmcstubs/docs/xbmcgui.ListItem-class.html#setInfo