**Disable DialogSeekBar.xml for PseudoTV Live**

`<visible>Window.IsActive(fullscreenvideo) + !Window.IsActive(script.pseudotv.TVOverlay.xml) + !Window.IsActive(script.pseudotv.live.TVOverlay.xml)</visible>`

In-order to add overlay support, please include the following file in the 1080i or 720i skin folder.
https://github.com/PseudoTV/PseudoTV_Live/blob/master/resources/skins/Default/1080i/custom_script.pseudotv.live_9506.xml

Please avoid using `Dialog.Close(dialog[,force])`, Thank You