There are two types of Channel logos used within PseudoTV Live:
* Channel Logos - Used within the GUI
* Channel Bugs  - Used by the overlay screen as a visual channel reminder, ie. Logo in the bottom corner of screen.

Supported logo formats `*.png` or `*.gif`. Naming schema must match the channel name exactly and you can denote a "Bug" image using the tag `*.bug`. ex. Channel name = `ABC`, Animated Logo = logo = `ABC.gif` , logo = `ABC.png` , Animated Bug = `ABC.bug.gif`, Bug = `ABC.bug.png`


User have several options for logos, However PseudoTV Live uses the following parsing order.
User Folder (`*.gif`,*.png`), URL provided by meta provider, [Resource Folder](https://github.com/PseudoTV/PseudoTV_Resources), [TheLogoDB](https://www.thelogodb.com).

* User Folder can be configured in PseudoTV Live "Visual" settings tab. The folder must be flat (ie. subfolders are ignored). 


* Image Resource Folder can also be selected via the "Visual" settings tab and packages can be downloaded via the PseudoTV Live repository or manually download via [Resource Source](https://github.com/PseudoTV/PseudoTV_Resources)