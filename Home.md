DebuffVitals is a plugin for Lord Of The Rings Online.  The intent of this tool is to provide help tracking debuffs and boss states during raids.

The current functionality is:
1. persistent tool-tipping for any number of targets
2. tracks morale and power of targets
3. tracks specific debuffs on targets

Installation instructions:
1. get the DebuffVitals_0.9alpha.zip file from (download icon is in the upper right corner) [google drive](https://drive.google.com/open?id=1eJOewhjVgiu5rnuMqRomGwNI_2QF03s-)
2. unzip the file into Lotro's plugin folder, commonly at: ...\Documents\The Lord of the Rings Online\Plugins so that the folder structure looks like : ...\Documents\The Lord of the Rings Online\Plugins\Grimmerthan\DebuffVitals\ <files.lua>
3. if not already installed, install "Turbine Classes and Examples" from https://www.lotrointerface.com/downloads/info1012-TurbineClassesandExamples.html
4. refresh plugins
5. load plugin
6. target mobs and try it out!

Options Panel
There's an options panel, where one can set which effects to monitor.  Changes are applied and saved to plugindata on apply.

Known behaviours and issues:
1. Lua interfaces are innacurate when returning list of effects (debuffs/buffs).  Effect tracking may not be picked up as quickly as expected.
2. If effects are changed outside of combat, eg, mobs change combat states like a target dummy resetting or boss phase, or a character changing trait trees and resetting marks, effect tracking is not be triggered until the next debuff is applied.
3. Wind-lore tiers are not shown separately

Next up:
1. bug fixing, please find some (I didn't check each and every debuff for proper spelling)
2. feedback 
3. Track corruption counts, for specific boss fights
4. (future) localization
5. (maybe) creep-side version

Bugs and feedback:
1. Send me a message on discord
2. Send me a game mail (mostly on Arkenstone, but I'll see it eventually on any NA server)
3. Send me a message on lotrointerface @Grimmerthan

Possible list of interesting debuffs:
1. champion
* rend
2. burglar
* reveal weakness
* trick: enrage
* trick: disable
3. captain
* revealing mark
* telling mark
* oathbreaker's shame
4. runekeeper
* essence of winter
* <whatever the fire damage debuff is?>
5. lore-master
* fire-lore
* wind-lore
* sticky tar
* ancient craft
* (bear) shatter arms
* (raven) benediction of the raven
* warding knowledge