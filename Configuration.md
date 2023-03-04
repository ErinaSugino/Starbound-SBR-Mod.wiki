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
b
</details>
<details>
<summary><h2>Emote Config</h2><br><i><b>sxb_plugin.emote.config</b> - The config for emotes during sex</i></summary>
b
</details>
<details>
<summary><h2>Lactate Config</h2><br><i><b>sxb_plugin.lactate.config</b> - The config for lactation mechanics</i></summary>
b
</details>
<details>
<summary><h2>Moan Config</h2><br><i><b>sxb_plugin.moan.config</b> - The config for moan sound effects</i></summary>
b
</details>
<details>
<summary><h2>Income Config</h2><br><i><b>sxb_plugin.passiveincome.config</b> - The config for sexbux earnings</i></summary>
b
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