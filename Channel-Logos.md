There are two types of Channel logos used within PseudoTV Live:
* Channel Logos - Used within the GUI
* Channel Bugs  - Used by the overlay screen as a visual channel reminder, ie. Logo in the bottom corner of screen.


Supported logo formats `*.png` or `*.gif`. Naming schema must match the channel name exactly and you can denote a "Bug" image using the tag `*.bug`. ex. Channel name = `ABC Family`
* Animated Logo = `ABC Family.gif`
* logo = `ABC Family.png`
* Animated Bug = `ABC Family.bug.gif`
* Bug = `ABC Family.bug.png`


User have several logo options, However parsing order is:
* User Folder (`*.gif`,`*.png`)

User Folder can be configured in PseudoTV Live "Visual" settings tab. The folder must be flat (ie. subfolders are ignored) and contain a valid/matching image.
* URL provided by meta provider (ie. logo found in xmltv file, etc).
* [Resource Folder](https://github.com/PseudoTV/PseudoTV_Resources)
 
Image Resource Folder can also be selected via the "Visual" settings tab and packages can be downloaded via the PseudoTV Live repository or manually download via [Resource Source](https://github.com/PseudoTV/PseudoTV_Resources)
* [TheLogoDB](https://www.thelogodb.com)