# PseudoTV Live -Frequently Asked Questions

![screenshot](http://www.cardsentry.com/media/1009/faq-banner.jpg)


1. What is PseudoTV Live?
``PseudoTV Live, PTVL for short is a media aggregator for your Kodi Media Center. PTVL pools all aspects of Kodi (PVR/Videos/Music/Plugins/UPNP/etc) into one user friendly cable like interface. PTVL can also directly populate channels via hdhomerun, http, rtmp, rss and youtube sources.``


2. How does PseudoTV Live work?
``PTVL builds channels from the resources available via channel configurations. Each channel is essentially a playlist. No channel configuration equals No channel... Most channels require you to provide media via the Kodi Library, others can be configured to use Kodi plugins, and other various sources. User can manually create channels using the "In-app" channel manager or type can use the built in "Autotune" feature.``


3. How do I get started? 
``If you are 100% new to PseudoTV I recommend reading, including this wiki:``[Milkman's Guide](https://s3.amazonaws.com/github/downloads/xbmc/xbmc/Milkmans_Guide_to_the_Ultimate_Media_System.pdf)`` Despite being outdated, the general insight and examples lay a good foundation of knowledge.``


4. How do I keep myself informed concerning changes, upcoming releases and project news?[ReadME](https://github.com/PseudoTV/PseudoTV_Live/edit/master/README.md) & [@PseudoTV_Live](https://twitter.com/PseudoTV_Live]@PseudoTV_Live)


5. Where can I find support?[Kodi Forums](http://forum.kodi.tv/forumdisplay.php?fid=231) & [PseudoTV Live Forums](http://pseudotvlive.com/index.php/forum)


6. How do I submit a bug report?[GitHub Issues](https://github.com/PseudoTV/PseudoTV_Live/issues) or [PseudoTV Live Ticket](http://pseudotvlive.com/index.php/support/report-a-bug)














########## todo update below #####






How do I keep myself informed about changes and upcoming releases?
[list=1]
[*]FAQ Thread, Which you're in now...
[*][url=https://twitter.com/PseudoTV_Live]@PseudoTV_Live[/url] twitter
[*][url=https://raw.githubusercontent.com/Lunatixz/XBMC_Addons/master/script.pseudotv.live/changelog.txt]Changelog[/url]/[url=https://github.com/Lunatixz/XBMC_Addons/blob/master/script.pseudotv.live/README.md]Readme [/url]files attached to PTVL


How do I donate?
Visit [url=http://pseudotvlive.com/index.php/donor-information]PseudoTVLive.com[/url] for details.

Is it possible to start PTVL without playing the channel?
Yes, Under "Tweaks" settings tab; Enable "Disable Video playback".

What is Autotune?
Autotune can create channels based on the source types selected under settings. This is only recommend for beginners, If you want to create rich, complex channel lineups use the "In-app" manager.

I received a "unable to populate channels..." Error
PseudoTV Live does not provide media/content, you must supply it whether through Plugins/youtube/RSS/UPNP or local media. Make sure you have scraped your local content into Kodis Library, or properly configured a online channel.

Autotune options grayed out
Your system currently doesn't meet the minimum requirements for that channel. For example if your Kodi system wasn't setup with a PVR backend, PVR autotune option will not be enabled.... another example, You don't have the Youtube Plugin installed... Any autotune options that require youtube will be disabled.

Which music/video plugins work with PseudoTV Live?
PTVL should work universally with all "Modern" Kodi plugins, some plugins may have been written hastily; in those cases PTVL may not be compatible. If you experience lockups, missing channels or missing show information from a particular plugin. Feel free to contact the plugins developer, you can have them contact me "Lunatixz" directly for help adding support.

What versions of kodi is supported?
Only the [url=http://kodi.tv/download/]latest stable release[/url] is supported. Limited backward compatibility is extended to Gotham and up, but its always recommend you use the latest stable kodi release.

Can I disable automatic updates?:
You can disable automatic updates within Kodi. You will not receive support for old builds, support is only offered for the latest version of PseudoTV Live.

Content stops abruptly.
[list=1]
[*]Kodi library has inaccurate run time data for the file.
[*]Video is not properly encoded
[*]Local NFO files may have incorrect <runtime>90</runtime>
[*]See "Channels change on their own?" FAQ


xmltv.xml not properly formatted? 
xmltv.xml file must in UTF-8 format, delete the xmltv file and rebuild using UTF-8.

Missing [url=http://kodi.wiki/view/Artwork]Artwork[/url]?
Make sure that artwork matches the [url=http://kodi.wiki/view/Artwork#Naming_conventions]kodi naming conventions[/url] otherwise use [url=http://kodi.wiki/view/Add-on:Artwork_Downloader]artwork downloader[/url] and enable "local" saving. For internet sourced content please make sure you have find missing info art enabled.

How can I contribute?
[url]http://forum.kodi.tv/showthread.php?tid=233542[/url]

What is the repair channel configurations tool?.
The settings2 repair tool cleans the settings2 and tries to remove bad entries. Its possible "Advanced Channel Rules" and channels will be removed during this process; Be sure to backup before running. Upon launching PTVL after running the repair channel building will take a bit longer to process for the first run. 

Sound too low or loud during channel change.
1)You can adjust the [url=http://kodi.wiki/view/Video_playback#OSD_audio_and_subtitle_settings]volume amplification[/url] to correct

Can't add PVR/UPNP channels via autotune or in-app manager:
If you are running Kodi 15... it's recommended you individually [url=http://kodi.wiki/view/Adding_video_sources]add "pvr://" and "upnp://" as a video source in kodi.[/url]

I'm missing channels!:
[list=1]
[*]If background mode is enabled, PTVL will not build channels while the EPG Guide is open, close to resume channel building.
[*]If your channel is set to not display watched shows, and the amount of new shows runs out the channel will not build.
[*]You have no media that meets the channels criteria.
[*]Channel was temporarily disabled because it failed source validation (Only applies when debug setting "Override Validation" is disabled).
[*]Channel was temporarily disabled because it failed to load while running PTVL, check FAQ "Channels change on their own?"
[*]Also see "Content stops abruptly and proceeds to the next show."


Why are channels building each time I run PseudoTV Live?
[list=1]
[*]Check that media limits are set to an appropriate amount. A "real-time" channel set to a limit of 25 shows with the average duration of 1 hour will run out of content each day, forcing PTVL to rebuild.
[*]Depending on your needs maybe you don't need to have PTVL "Automatically" rebuild channels... Perhaps try a "Weekly" or "Monthly" reset time under settings.
[*]Depending on your viewing habits maybe "real-time" code isn't needed, try disabling "Settop Box mode". Perhaps resuming a show is better suited for you?
[*]If your channel is a LiveTV (Chtype 8) XMLTV Data is updated every 24hrs or when listings data is missing. Try increasing the amount of xmltv days parsed to at least 72hrs

Custom skin no longer working after PTVL update
Custom Skins have been temporarily disabled: [url=http://forum.kodi.tv/showthread.php?tid=169032&pid=1995247#pid1995247]here[/url]

PseudoTV Live takes forever to load:
[list=1]
[*]LiveTV - [url=http://forum.kodi.tv/showthread.php?tid=169032&pid=1973079#pid1973079]Reduce the filesize of your XMLTV file[/url] (lower days fetched, only grab channels your using).
[*]LiveTV - Keep your XMLTV file local, ie not on a shared network drive.
[*]General - Disable Find missing guidedata
[*]General - Reduce the number of channels you have or the channels playlist limit to 250 or less.
[*]General - Set channel reset something other than "automatic".
[*]General - Your Internet bandwidth is low, reduce bitrate of feed if possible.
[*]General - Lower media limit setting.
[*]See "Why are channels building each time..."


Buffering issues - This is not a bug in PTVL... 
[list=1]
[*]Your system is either cpu/memory taxed.
[*]Network bottlenecked, are you running gigabit? cat5e and above?
[*]Internet speed bandwidth is slow, change bitrate of feed if possible.
[*]Try limited the amount of "service" type plugins loaded by XBMC, this includes skin modules.


EPG is sluggish
[list=1]
[*] Turn "Background loading" off, under general settings.
[*] Disable "find missing guidedata" under Tweaks.
[*] Disabled "Debug Logging"
[*] Lower "Global Media Limit"
[*] Use the default kodi skin "Confluence".
[*] Channel logo should be under 128x128, this will improve the EPG performance.
[*] If your EPG is still sluggish, disable EPG coloring, Extra EPG tags, Season/Episode formating. All found under Visuals, EPG settings. Also read the " PseudoTV Live takes forever to load" FAQ
[*] Make sure you have "OS" type properly configured in PTVL settings.


EPG Background missing like shown in this example after changing Kodi skin: https://i.imgur.com/7qoUUe7.jpg
This is what happens when PTVL is not rebooted after changing your Kodi skin. Reboot and you should be good be prompted to patch the window again once launching PTVL.

TV Shows [[Smartplaylist]] is showing file names instead of episode titles: https://i.imgur.com/bTrZ6Sh.jpg
Make sure you change the [[smartplaylist]] type to  "episodes". 

How do I use the "Last Channel" feature?
Easiest way to map the key is to download the Keymap editor program for XBMC, go to "Global", "Virtual Keyboard", "Shift" then map it to whatever key you want. Enjoy :)

"Why are my episodes out of order?" - Could be one of two reasons. 
[list=1]
[*]If you are using a custom playlist with one show set the sort order within the playlist. If your playlist includes multiple shows you'd like evenly sorted. Set the playlist to "random" and within PTVL set advanced rules "show in order" and "Even distribute". 
[*]Make sure either your custom playlist or the Media Limit set in PTVL's settings is set to "Unlimited"
[*]Make sure to enable "Show Ordering" from within PTVL's Channel Manager, this is a per channel rule.


"What is InternetTV Autotune?
When enabled channels based on the plugins installed to your system will be generated automatically along with some Youtube/RSS sample Channels. 

What is AutoTune?
Autotune, automatically populates channels based on the media scraped in your XBMC library and the options selected in settings.This will change your channel settings, so use caution. A built in channel backup will give you an option to restore the "previous" settings

Could I have XMLTV data with my InternetTV?
Yes, just use "LiveTV" chtype; find the timezone that your feed is in and configure your xmltv grabber accordingly.

What does BCT's mean?
( B )umpers, ( C )ommercials, and ( T )railers.

Channels change on their own or randomly jumps back to a previous scene?

[*]PTVL has two internal timers used to predict when a channel fails to play. By Default they are setup with liberal timeout values... But some users may require tweaking. Settings can be adjusted under "Debugging":
[*]If PTVL detects a failed playback, it will try to close any open dialogs ie "Playback Failed", Force Stop playback if the link is hanging. Finally it will trigger the last user action ie. Channel UP/Down/Last Channel.

[list=1]
[*]Wait for Playback (seconds) - How long between a given time (2-4 seconds) should PTVL check if a show is playing.
[*]Force Playback timeout (seconds) - How long should PTVL wait for playback to start.

How Do I auto-tune Community List Channels?

[*]Community Lists are only available to registered users. Please Fill out your email information under PseudoTV Live's settings.


I believe i'm experiencing a bug or I'm having trouble with PseudoTV Live, What should I do?
It's important to be respectful to the developer and or users who are trying to help
[list=1]
[*]Relax, avoid airing out your frustrations... Friendly users tend to receive help over others.
[*]If you believe it's a "BUG" (Bugs are repeatable events). Follow the instructions [url=http://forum.kodi.tv/showthread.php?tid=221352&pid=1955989#pid1955989]here[/url]: 
[*]If you are experiencing trouble setting, using, configuring PTVL, Post your question with as much detail as possible. The more information you provide, the sooner a resolution can be found.


After long periods of time I notice PseudoTV Live just quits working, Can't change channel or bring up EPG/Overlay.
Most of the time this is caused by a line of code below, which is used by some skinners and coders. Its in bad practice to use it, and those developers should be contacted to remove the offending line. Why? because it closes any and all dialog windows, which PseudoTV Live and other plugins uses heavily.
[code] Dialog.Close(all,true) [/code]
Known offenders:
[list=1]
[*]CDartwork Manager
[*]Amber Skin



PseudoTV Live Settings / Channels don't save?
If your settings don't save:
[*]Make sure you have free space for the userdata folder
[*]LowPower Mode forces "Optimized" settings, an Override is available.

If your channels don't save:
[*]Currently PTVL can not be running while editing the channel configurations. If PTVL is running while you edit the channels, changes will be ignored.


What is LowPower Mode?
Some users run Kodi on devices ie. (ATV2, iOS, rPi and Android, PowerPC, AMD APU's and some budget Intel Chips).that have low power consumption or other limiting processing factors ex. (Cache, Multithreading, Cores, RAM). These devices typically feature architecture that lacks the power necessary to run PseudoTV Live smoothly. In the past I released a special build "PseudoTV Lite" which was a stripped down version of "PseudoTV Live" to deal with this problem. Current PseudoTV Live builds have code that self limit it's features automatically, So "Lite" became obsolete. It's important to set the "Device Type" correctly in PTVL's settings. When running in "Low Power" mode features and settings will be optimized, and you may noticed settings changing on their own. If you believe your system can function without the "Low Power" limits there is an override under "Debugging" 

What's disabled in LowPower Mode?
[list=1]
[*]Autotune limit = 25
[*]Media Limit = 50
[*]Extra EPG Info Disabled
[*]Menu SFX Disabled
[*]Unaltered Channel bugs Enabled
[*]Flag Unwatched Videos Disabled
[*]Idle Screensaver Disabled
[*]Find Missing Guidedata/Art Disabled
[*]Sickbeard/Sonar/Couchpotato Support Disabled
[*]New Show Label Disabled
[*]Dynamic Artwork Disabled
[*]Accurate Duration Parsing Limited
[*]"OnNow" Menu and PseudoCompanion controls Disabled.

*LowPower profiling can be overridden under "Debugging"

Troubleshooting steps

[*]Enter PTVL settings and click 'Default' settings, leave settings unchanged.
[*]Autotune sources known to work in Kodi outside of PTVL.
[*]If PTVL loads and functions fine, start one by one enabling your custom settings and channels.
[*]If/When you encounter a problem please report with a full log. Thank You.


A particular plugin does not work with PseudoTV Live
PTVL is written to work universally with all recent Kodi plugins. Some plugin developers use unusual means to obtain media links which can cause a wide variety of anomalies. It's recommended you contact the individual plugin developer.