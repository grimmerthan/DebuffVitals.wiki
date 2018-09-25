DebuffVitals is a plugin for Lord Of The Rings Online. The intent of this tool is to provide help tracking debuffs and boss states during raids.  This copies DTox's Vitals functionality and extends it to include effects.  A huge thanks to DTox for his work!

At a high level, the current functionality is:
- persistent tool-tipping for any number of targets
- track morale and power of targets
- various configuration options like load frames automatically, resize, and lock position
- tracks a whole bunch of debuffs on targets (too many to list here)

Functionality:
Accessible through the frame:
1) Lock/unlock a target - click the lock icon
2) Select a previously locked target - click anywhere in the morale/power/effects area.
3) Add a new tracking frame - right click the title bar and select new target
4) Remove a tracking frame - right click the title bar and select remove target.  If a frame is locked, it cannot be removed.

Accessible through the options panel in plugins manager (and hit apply)
5) Change the effects - select different effects
6) Hide/show morale and power bars - check or uncheck morale or power boxes
7) Change the height or width of all frame - adjust size via scrollbars 
8) Automatically load a number of frames - select a number of panel.  The next time the plugin is loaded, the specified number of frames will appear.
9) Keep frame locations - when the plugin is loaded, frames will be positioned to saved spots
10) Lock positions - prevent the frames from moving (to move a frame, disable -> apply -> move frame -> enable -> apply)

Plugin Vision - where do I think this is going?
Let me introduce the following ideas (and also please check 'future work' down below):
1) There's value in a creep-side version
2) There's value in looking at player-caused effects targeted at either NPCs or other players
3) Going to the plugin manager options panel is clumsy
4) People sort and consume information in serially unique ways

My current "future version" looks like:
- freep or creep frame
- one can create either an NPC or a player effect frame (and switch between the types.  I don't expect it to dynamically switch through a target change though; this seems ugly)
- interesting effects will be accessible from a frame, via a right-click context menu.  These effects will be pre-filtered via through the options panel
- each frame could show different effects
- sort order will be adjustable (not sure drag-n-drop ordering fits here, at least something in the options panel)
- stored configurations for specific bosses or scenarios

Upcoming and future work:
(up next) - re-order effects 
(up next) - right click context menu for effect selection
(up next) - allow different effects for each frame
- add more effects as requested or apparent
- fix issues (please find some)
- track corruption counts, for specific boss fights
- localization
- player buff tracking, eg, stun immunity
- creep-side versions
- look into garbage collection for possible memory concerns

Installation instructions:
1) download the zipfile
2) unzip the zipfile
3) move 'Grimmerthan' into Lotro's plugin folder, commonly at: ...\Documents\The Lord of the Rings Online\Plugins so that the folder structure looks like : ...\Documents\The Lord of the Rings Online\Plugins\Grimmerthan\DebuffVitals\
4) if not already installed, install "Turbine Classes and Examples" from https://www.lotrointerface.com/downloads/info1012-TurbineClassesandExamples.html (Plugin Compendium also)
5) refresh plugins - /plugins refresh
6) load plugin - /plugins load debuffvitals
7) target mobs and try it out!

Troubleshooting:
1) Delete the  DebuffVitals.plugindata file commonly located at ...\Documents\The Lord of the Rings Online\PluginData\<account ser>\<server>\<character>\ folder.  

Known behaviours and issues:
1) Effect tracking is at the mercy of Lotro's Lua interfaces.  The list of effects is often partial and occasionally duplicated.  This may not pick up an effect as quickly as expected (or not at all in short intervals), especially when soloing or when few effects are in play.  Refreshing the target may help.
2) When a target goes through some transition or similar situation, eg, a target dummy resetting or boss phase, or a character changing trait trees and resetting marks, effects may be tracked inaccurately.  Refreshing the target helps.
3) "Stunned" effect occasionally persists after timing down.  Refreshing the target helps.

Unknown behaviour and possible issue:
1) As a logical extension from how lag increases with larger and larger group sizes and higher and higher mob counts, I'm worried that this plugin can add to it.  Please use and don't use the plugin in the same situations and conditions.  If there is lag that feels unexpected in some way, unload, observer, load, observe.  Next beta will include some common Lua optimizations.

Bugs and feedback:
Message me here or Grimmerthan @ Brandywine!

Version List:
v0.9.5.beta1 - minimum viable plugin
v0.9.5.beta2 - added effects and fixed some non-working ones, added a lot of warden effects
v0.9.5.beta3 - fixed the non-working warden effects (lotro-wiki *shakesfist*)

Lotro-interface location:
https://www.lotrointerface.com/downloads/fileinfo.php?id=1015