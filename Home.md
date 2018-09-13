DebuffVitals is a plugin for Lord Of The Rings Online.  The intent of this tool is to provide help tracking debuffs and boss states during raids.

The current functionality is:
1. persistent tool-tipping for any number of targets
2. track morale and power of targets
3. various configuration options like load frames automatically, resize, and lock position
4. tracks these debuffs on targets
* Common - Dazed
* Common - Recovering
* Common - Stunned
* Common - Rooted
* Common - Temporary State Immunity
* Burglar - Addle
* Burglar - A Small Snag
* Burglar - Debuffing Gamble
* Burglar - Improved Trick: Disable
* Burglar - Quite A Snag
* Burglar - Reveal Weakness
* Burglar - Trick: Enraged (Trick)
* Captain - Armour Rend
* Captain - Lead the Charge
* Captain - Oathbreaker's Shame
* Captain - Revealing Mark
* Captain - Telling Mark
* Champion - Rend
* Hunter - Barbed Arrow
* Hunter - Penetrating Shot
* Lore-master - Ancient Craft
* Lore-master - Benediction of the Raven
* Lore-master - Fire-lore
* Lore-master - Frost-lore
* Lore-master - Knowledge of the Lore-master
* Lore-master - Ranged Critical Chance
* Lore-master - Shatter Arms
* Lore-master - Sticky Tar: Fire Vulnerability
* Lore-master - Sticky Tar: Slow
* Lore-master - Warding Lore
* Lore-master - Wind-lore
* Runekeeper - Essence of Winter
* Runekeeper - Flurry of Words
* Warden - Diminished Target
* Warden - Marked Target

Installation instructions:
1. get the DebuffVitals_0.9.5.beta1.zip file from (download icon is in the upper right corner) [google drive](https://drive.google.com/open?id=1r18YIL2KCyge1GIR-PHsRSMz1AtQl7D0)
2. unzip the zipfile, and move 'Grimmerthan' into Lotro's plugin folder, commonly at: ...\Documents\The Lord of the Rings Online\Plugins so that the folder structure looks like : ...\Documents\The Lord of the Rings Online\Plugins\Grimmerthan\DebuffVitals\ <files.lua>
3. if not already installed, install "Turbine Classes and Examples" from https://www.lotrointerface.com/downloads/info1012-TurbineClassesandExamples.html (Plugin Compendium is easiest to use for this)
4. if there was an alpha version used, please also remove the pluginData file.  This is located at ...\Documents\The Lord of the Rings Online\PluginData\<user>\<server>\<character>\DebuffVitals.plugindata
5. refresh plugins
6. load plugin
7. target mobs and try it out!


Known behaviours and issues:
1. Lua interfaces are inaccurate when returning list of effects (debuffs/buffs).  Effect tracking may not pick up an effect as quickly as expected.  This is most apparent when solo or when few effects are applied to a mob.
2. If effects are changed outside of combat, eg, mobs change combat states like a target dummy resetting or boss phase, or a character changing trait trees and resetting marks, effect tracking is not be triggered until the next debuff is applied.
3. "Stunned" doesn't come off of the effect bar sometimes.

Next up:
1. feedback 
2. Track corruption counts, for specific boss fights
3. (future) localization
4. player buff tracking, eg, stun immunity
5. creep-side versions

Bugs and feedback:
1. Send me a message on discord if you know where to find me
2. Send me a game mail (mostly on Brandywine, but I'll see it eventually on any NA server)
3. Send me a message on lotrointerface @Grimmerthan