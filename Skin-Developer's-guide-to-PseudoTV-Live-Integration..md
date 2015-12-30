**Disable DialogSeekBar.xml for PseudoTV Live**

`<visible>Window.IsActive(fullscreenvideo) + !Window.IsActive(script.pseudotv.TVOverlay.xml) + !Window.IsActive(script.pseudotv.live.TVOverlay.xml)</visible>`

Please avoid using `Dialog.Close(dialog[,force])`, Thank You