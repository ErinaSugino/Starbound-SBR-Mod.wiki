An overview about all the different config options Sexbound Reborn has, what they do and with what values you can modify them.

______
<details>
<summary><h2>Main Config</h2><br><i><b>sexbound.config</b> - The general purpose config</i></summary>

The main config file for the mod. It controls logging, enabled mechanics, general purpose configuration, language settings and more.<br>
Most of this file is irrelevant for the normal user as it contains specific data about the inner workings of the mod. So we will only cover the relevant options here.

<details>
<summary><h3>requirePlayerAgeVerification</h3></summary>

Values: Boolean (`true` or `false`)

This setting controls whether or not you get an age confirmation popup when starting for the first time.
</details>
<details>
<summary><h3>immersionLevel</h3></summary>

Values: Number (`0 - 2`)

This setting sets what level of in-game notifications you want to receive for certain events, like announcing pregnancies.<br>
0: No immersion. You get informed about everything that happens in bloody detail.<br>
1: Immersion. You only get stripped down/flavor text notifications about important events, like pregnancies.<br>
2: Realism. You do not get any dedicated notifications and have to find out everything that's happening yourself.
</details>
<hr>
<h3>Category: Sex</h3>
<details>
<summary><h3>allowSwitchRoles</h3></summary>

Values: Boolean (`true` or `false`)

This setting determines whether or not players can switch which roles everyone has during sex, e.g. switching between dom and sub roles.
</details>
<details>
<summary><h3>forceAllPositions</h3></summary>

Values: Boolean (`true` or `false`)

Sexbound Reborn added position filtering - i.e. sex positions only become available to be selected in the Sex UI when the participating actors allow said position to make sense. E.g. two females will not have any positions available that require penetration.<br>
This setting, however, allowes you to disable this filtering mechanic and restore the way things were handled in original Sexbound, where everything is always available even if it doesn't make sense or isn't fully supported.
</details>
<details>
<summary><h3>npcStartSex</h3></summary>

Values: Boolen (`true` or `false`)

This setting controls if NPCs are allowed to manually start interaction by choosing a position when no player is in the same sexnode.<br>
Sexbound Reborn introduces standalone idling, i.e. just because two people join the same sexnode doesn't mean they automatically start having sex. You first need to choose a position to do it in, otherwise you just idle around and nothing happens. When this setting is `false`, it means NPCs will never automatically choose a position and will always just wait for a player to come around, or their arousal to subside.
</details>
<details>
<summary><h3>defaultLanguage</h3></summary>

Values: Text (`"something"`)

Setting for which language to use for the mod. You can change this to another language, however, this will only work if said language is installed. Otherwise nothing will show up. Also keep in mind that this only affects Sexbound specific notifications and dialogues, not any item names and descriptions as Starbound doesn't support dynamically loading texts for these.<br>
Best just leave it on "english".
</details>
<details>
<summary><h3>enableHeadBangingPhysics</h3></summary>

Values: Boolean (`true` or `false`)

Original Sexbound, in one of its latest versions, added an experimental head bobbing feature. Since the head artwork is static and not animated in Starbound and hence only moved around, it adds bobbing movement to the head during sex. This can add more immersion, however also create nightmare fuel. Use at your own risk.
</details>
<details>
<summary><h3>useSexMusic</h3></summary>

Values: Boolean (`true` or `false`)

Controls whether or not you want custom music to play while lounging in a sexnode. Music is defined in `sexMusicPool`. If that is empty, turning this on will silence game music during sex.
</details>
<details>
<summary><h3>sexMusicPool</h3></summary>

Values: List of text (`["value1", "value2", "value3"]`)

A list containing the file path of the sound file relative to Starbound's root folder. You can just add your own if you want.<br>
Example: If you have file located in `.../SteamApps/common/Starbound/music/coolMusic.ogg`, you want to add `/music/coolMusic.ogg` to this list.<br>
For simplicity make sure it is a `.ogg` file, but .mp3 and .wav should work too.
</details>
<details>
<summary><h3>subGenderList</h3></summary>

Values: Gender Object (`{"parameter1": "value1", "parameter2": "value2"}`)

This list determines which sub-genders the game recognizes, and which body traits these genders have. Sub-genders are a way to change sexual properties of a character beyond just choosing "male" or "female" on character creation. The name is the one with which the sub-gender is registered in-game, and available for selection in the Sexbound Customizer interface.

Every gender object needs the 5 properties "name", "canOvulate", "canProduceSperm", "hasPenis" and "hasVagina". Declaring a sub-gender name twice will overwrite the first declaration - this also allows changing behaviour of the normal "male" and "female" genders.
</details>
<details>
<summary><h3>naturalHorninessRate</h3></summary>

Values: Number Range (`[min, max]`)

A range of numbers between which an entity's arousal naturally increases over time. Values are in "points of arousal per second". At 100 points of arousal a NPC becomes horny and seeks out sexual interaction.
</details>
<hr>
<h3>Category: Actor</h3>
<details>
<summary><h3>plugins</h3></summary>

This section controls which plugins are enabled, for whom and under what conditions. Changing anything here is complex and error prone, unless you just want to enable or disable a plugin entirely. Then just change the value of "enable" for a given plugin to `true` or `false`.

Example:
```json
"emote": {
  "enable": false,
  
},
```
This disables the emote module, and hence the entire mechanic to change facial expressions during sex.
</details>
<hr>
<h3>Category: Log</h3>

This controls how much information is dumped into Starbound's log file. Levels are "Error", "Warn", "Info" and "Debug", all of which are Booleans that have to be either `true` or `false`. Turning of Error makes no sense. Turning off Warn reduces the logging to only the most severe of errors that break the mod. Enabling Info and Debug level logging will increase the log size immensely and should only be done when you are asked to do so for debugging purposes, or want to debug things yourself.
</details>
<details>
<summary><h2>Climax Config</h2><br><i><b>sxb_plugin.climax.config</b> - The config for the climax logic</i></summary>

The config file for the climax plugin - the part which controls everything related to an actor's ability to climax during sex.

<details>
<summary><h3>enableNPCAutoClimax</h3></summary>

Values: Boolean (`true` or `false`)

In the Sex UI a player can click on the climax bar for any actor to make them climax when the conditions are met. This setting controls whether or not NPCs are allowed to climax all by themselves, even without a player to control them. <b>Note: When a player is present in the same sexnode, NPCs will never climax automatically.</b> If the pregnancy plugin is enabled, turning this off can prevent NPCs from repopulating uncontrollably.
</details>
<details>
<summary><h3>enableMonsterAutoClimax</h3></summary>

Values: Boolean (`true` or `false`)

Same setting as `enableNPCAutoClimax`, but for monsters. Sexbound Reborn generally supports sexual interaction for monster entities. However, without addon mods there is no interaction with monsters available in Sexbound Reborn by itself.
</details>
<details>
<summary><h3>enableClimaxSounds</h3></summary>

Values: Boolean (`true` or `false`)

Controls whether or not to play defined climax sound effects during climax or not. Configuring climax sound effects is done via the `sounds` setting further below.
</details>
<details>
<summary><h3>enableClimaxParticles</h3></summary>

Values: Boolean (`true` or `false`)

Controls whether or not to render climax particles flying from the genitals during climax or not.
</details>
<details>
<summary><h3>enableSpawnLiquids</h3></summary>

Values: Boolean (`true` or `false`)

In addition to the merely visual particles, climax can also produce liquid drops in the game world. This setting controls whether to do this or not. This is obviously a feature solely for kinky unrealism, and you should turn it off if you don't want having to deal with draining rooms full of cum.
</details>
<details>
<summary><h3>defaultIncrease</h3></summary>

Values: Number Range (`[min, max]`)

A range determining possible values for how fast the climax bar of an actor fills during sex by default. This may be multiplied depending on the position and role of the actor in it.
</details>
<details>
<summary><h3>defaultDecrease</h3></summary>

Values: Number Range (`[min, max]`)

A range determining possible values for how fast the climax bax of an actor empties while idling.
</details>
<details>
<summary><h3>drainMultiplier</h3></summary>

Values: Number (`0.1 - 20`)

This values determines who many climax points an actor loses per second while climaxing. A climax continues for as long as the climax points are >0, so making this setting smaller results in longer climaxes and vice versa.
</details>
<details>
<summary><h3>arousalPenalty</h3></summary>

Values: Number Range (`[min, max]`)

A range of possible numbers determining how many arousal points an actor loses when climaxing. When a horny NPC's arousal reaches 0 they leave and return to their normal life. The lower these values, the more often they can climax before leaving. Keep in mind that these values are doubled when using special climax, and that NPCs can never leave while a climax is still going on, unless their timer runs out. (Safety fallback to not lock them forever into a sexnode.)
</details>
<details>
<summary><h3>shotCooldown</h3></summary>

Values: Number Range (`[min, max]`)

This setting defines a range of numbers for how many seconds delay there is between individual bursts during climax. If `enableSpawnLiquids` is enabled, lower values result in more of a mess.
</details>
<details>
<summary><h3>sounds</h3></summary>

Values: List of text (`["value1", "value2", "value3"]`)

This list defines all the sound files that may be used as sound effects for climax bursts. Values in the list are relative file paths based on Starbound's root directory.<br>
Example: If you have a file at `.../SteamApps/common/Starbound/sfx/splurt.ogg` then you need to add `/sfx/splurt.ogg` to this list.<br>
For simplicity, make sure the files are `.ogg` files. Though .mp3 and .wav should work too.
</details>
</details>
<details>
<summary><h2>Emote Config</h2><br><i><b>sxb_plugin.emote.config</b> - The config for emotes during sex</i></summary>

This config mostly contains sensitive internal data that should not be messed with. Only changable setting is `talkingIsPriority`, a Boolean than can be either `true` or `false`. When enabled it means that - should the sextalk plugin be enabled - the talking animation overrides emotions. If disabled, emotions like, e.g., Ahegao continue playing even when the actor talks.
</details>
<details>
<summary><h2>Lactate Config</h2><br><i><b>sxb_plugin.lactate.config</b> - The config for lactation mechanics</i></summary>

This plugin controls tiny particle effects originating from a female's actor nipples, indicating breast milk. There are continuous single pixel drops aswell as bigger bursts during climax.

<details>
<summary><h3>excludedSpecies</h3></summary>

Values: List of text (`["value1", "value2", "value3"]`)

If an actor is of a species defined in this list, they will not lactate no matter the conditions. The species name must be the same as their `.species` file.
</details>
<details>
<summary><h3>nextBurstTime</h3></summary>

Values: Number Range (`[min, max]`)

Range of numbers defining how long it takes between lactation bursts during climax.
</details>
<details>
<summary><h3>requiresPregnancy</h3></summary>

Values: Boolean (`true` or `false`)

This setting determines whether or not lactation only occurs while the character is pregnant, or anytime, and is obviously only for kink reasons.
</details>
</details>
<details>
<summary><h2>Moan Config</h2><br><i><b>sxb_plugin.moan.config</b> - The config for moan sound effects</i></summary>

This config solely consists of curcial internal settings that a normal user should not meddle with.
</details>
<details>
<summary><h2>Income Config</h2><br><i><b>sxb_plugin.passiveincome.config</b> - The config for sexbux earnings</i></summary>

This plugin is responsible for gaining Sexbound's currency `sexbux` by simply having sex. In Sexbound Reborn this currency is needed to modify your character.

<details>
<summary><h3>rewardAmount</h3></summary>

Values: Number <i>or</i> Number Range (`[min, max]`)

This setting can either be a single number or a number range between which the reward amount will be chosen. Every now and then during sex this amount of the chosen currency will be awarded. Only full numbers, no decimals, obviously.
</details>
<details>
<summary><h3>rewardCooldown</h3></summary>

Values: Number or Number Range (`[min, max]`)

This setting can either be a single number or a number range between which the cooldown will be chosen. This determines the cooldown between every instance of generating income during sex.
</details>
<details>
<summary><h3>rewardCurrency</h3></summary>

Values: Text or List of Text (`["value1", "value2", "value3"]`)

This setting defines which currency or currencies will be awarded. Unless you have other mods adding more currencies, only available options are "sexbux" and "money".
</details>
</details>
<details>
<summary><h2>Pregnancy Config</h2><br><i><b>sxb_plugin.pregnant.config</b> - The config for everything around pregnancies</i></summary>
b
</details>
<details>
<summary><h2>Sextalk Config</h2><br><i><b>sxb_plugin.sextalk.config</b> - The config for dirty talk dialogue</i></summary>
b
</details>
<details>
<summary><h2>Subgender Config</h2><br><i><b>sxb_plugin.subgender.config</b> - The config for everything around sub-genders</i></summary>
b
</details>