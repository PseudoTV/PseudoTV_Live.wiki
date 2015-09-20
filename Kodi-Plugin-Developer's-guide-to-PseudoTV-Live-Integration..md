**PseudoTV Live detection w/ min dialog playback:**

`PseudoTV = xbmcgui.Window(10000).getProperty('PseudoTVRunning')`

`if PseudoTV == 'True':`

`#play by setresolved`
    `item = xbmcgui.ListItem(path=url)`
    `xbmcplugin.setResolvedUrl(int(sys.argv[1]), True, item)`

