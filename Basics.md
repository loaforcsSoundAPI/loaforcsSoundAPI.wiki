# Basics

Go ahead and open the `examplereplacer.json` file you created before, and copy the following into it.

```json5
{
	"replacements": [
		{
			"matches": "<Match String Here>",
			"sounds": [
				{
					"sound": "<Sound File Name Here>"
				}
			]
		}
	]
}
```

> [!TIP]
> If using Notepad ++ pressing TAB allows for quicker creation of this ladder style formatting 

Right now there are two elements missing from our replacer; the ***Match String*** and a ***Sound File***. 

**A Sound File** can be found on the internet or made using the various programs listed at the beginning of this page, but it ***must*** be in `wav`, `ogg`, or `mp3` format. <br/>
`wav` is an uncompressed file format and trades file size for higher quality audio. If you want to make sure your mod is quick to install, use files in `ogg` or `mp3` format. <br/>
Files can easily be converted to other formats using an audio editor like [Audacity](https://www.audacityteam.org/) or websites like [CloudConvert](https://cloudconvert.com/). <br/>
Be sure to place Sound Files in the `sounds` folder you previously created!

**A Match String** can be found using SoundAPI itself or by decompiling the game, but doing both is recommended!

______________
## SoundAPI method

The SoundAPI method is simple and gives you more information, however it can be more difficult to find certain Match Strings as they only appear when the corresponding sound plays ingame.

### Instructions:

- **Step 1:** Find and open SoundAPI's config file (`me.loaforc.soundapi.cfg`) inside BepInEx' `config` folder 
  - Alternatively do this in the config section of your chosen mod manager
- **Step 2:** Enable/set to "true" `MatchStrings` and `GenerateReports`
- **Step 3:** Run the game and play until you hear the sound(s) you wish to replace play once
  - This part can likely be sped up with the help of other mods
- **Step 4:** When you hear the sound you want to replace, check BepInEx' console for Match String Debug entries made by SoundAPI. These entries will appear the moment you hear the sound. Common sense is usually enough to figure out which entry refers to which sound.
  - If you cannot see any Debug entries, check BepInEx' config file and enable Debug logging
- **Step 5:** Find and open folder named "loaforc-loaforcsSoundAPI" inside BepInEx' `plugins` folder
- **Step 6:** Open folder named "loaforcsSoundAPI", then open folder named "reports"
- **Step 7:** Open most recently generated report(s)

Within these report files is information on any sounds that played when you had the game open, among other things such as available conditions.

Right now, all you need to do is find the Match String of the sound you wish to replace (See Step 4 or Decompiling method to find out which one it is). <br/>
The match string will likely look similar to this `Enemy:EnemySounds:EnemyAttackPlayer`

> [!IMPORTANT]
> SoundAPI uses up to three sections (`GameObject:AudioSource:SoundFile`) of specification for when a sound should be replaced, but if a Sound File is used in multiple places you may want to include an `AudioSource` and/or `GameObject` to specify when exactly it should be used.

Once you've found your Match String, copy it into the Match String section. <br/>
Then take *your replacement* Sound File and copy its name *and* format into the Sound File section.

Your `examplereplacer.json` should now look something like this

```json5
{
	"replacements": [
		{
			"matches": "*:EnemyAttackPlayer",
			"sounds": [
				{
					"sound": "MyAttackSound.wav"
				}
			]
		}
	]
}
```

> [!TIP]
> Make sure to put a \* in the place of the `AudioSource` if you do not know what it is or don't want to use it 


______________
## Decompiling method

Decompiling gives you access to all available sounds. <br/> 
This makes it easy to find the sound you want to replace, but leaves out some technical information

### Instructions:

> [!CAUTION]
> This section will only cover decompiling Unity games using [AssetRipper](https://github.com/AssetRipper/AssetRipper/releases)
> 
> Developers may also prohibit/frown upon the decompiling of their game - especially if you *share* any decompiled files - so do this at your own risk

First, open up AssetRipper and on the top toolbar go to File > Open Folder, and select "%GAMENAME%_Data", which you can find in the directory where the game is installed. <br/>
(if you don't know where your game is installed, just go to Steam, right click on the game in your library, and then go to Manage > Browse Local Files)

Now, to extract ALL the audio files from the game, you need to find and open a folder named AudioClip. <br/>
Once you've found a file within an AudioClip folder, select it and at the top click on Export > Export All Files of Selected Type. <br/>
Afterwards, select where you would like to save the audio files and click Select Folder. 

Now go to the directory you exported the audio files to, then go to %GAMENAME%\ExportedProject\Assets\AudioClip, and there you should be able to see all the audio files that are currently in the game! <br/>
Feel free to copy these files somewhere else or to delete the .meta files.

> Originally written by FutureSavior

You can now browse through these files to find the sound you want to replace, *but to speed up the process you may want to use the SoundAPI method*

> [!IMPORTANT]
> SoundAPI uses up to three sections (`GameObject:AudioSource:SoundFile`) of specification for when a sound should be replaced, but this method will only give you one of them; the `SoundFile`.

Once you've found the sound you want to replace, copy its name into the Match String section. <br/>
Then take *your replacement* Sound File and copy its name *and* format into the Sound File section.

Your `examplereplacer.json` should now look something like this

```json5
{
	"replacements": [
		{
			"matches": "*:EnemyAttackPlayer",
			"sounds": [
				{
					"sound": "MyAttackSound.wav"
				}
			]
		}
	]
}
```

> [!CAUTION]
> As you do not know the `GameObject` or `AudioSource`, you _have_ to put \*: right before the name of the original Sound File

______________

As with our `sound_pack.json` this is the bare minimum ***required*** for a replacer to work

Once you've filled the two sections, go ahead and start the game and see if your mod works. <br/>
If it doesn't, there will likely be an Error in the BepInEx console, which should help you figure out what went wrong. 

***Be careful with grammar, many things are case specific!***
______________
# Multiple Replacers

You can create as many `replacer.json` files as you want and _even rename them_, but keep in mind each replacer increases load times and RAM usage, so only create new ones if necessary!

______________
# Multiple Matches and Sounds

Within a replacer you can bind multiple Match Strings to multiple Sound Files, which can be done as such.
<details open>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": [
			"*:EnemyAttackPlayerVariation1",
			"*:EnemyAttackPlayerVariation2",
			],
			"sounds": [
				{
					"sound": "MyAttackSoundVariation1.mp3",
					"weight": 1
				},
				{
					"sound": "MyAttackSoundVariation2.mp3",
					"weight": 1
				}
			]
		}
	]
}
```

</details>

> [!TIP]
> Make sure to always include a weight value when binding multiple sounds to a matcher. By increasing the weight value, you can make a sound more likely to play.
> 
> e.g. two sounds, one with a weight of 1 and the other with a weight of 99, will mean the former has a 1% chance to play and the latter has a 99% chance to play.

You can also include as many matchers as you want.

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": [
			"*:EnemyAttackPlayerVariation1",
			"*:EnemyAttackPlayerVariation2",
			],
			"sounds": [
				{
					"sound": "MyAttackSoundVariation1.mp3",
					"weight": 1
				},
				{
					"sound": "MyAttackSoundVariation2.mp3",
					"weight": 1
				}
			]
		},
		{
			"matches": [
			"*:EnemyKilledByPlayerVariation1",
			"*:EnemyKilledByPlayerVariation2",
			],
			"sounds": [
				{
					"sound": "MyKillEnemySoundVariation1.mp3",
					"weight": 1
				},
				{
					"sound": "MyKillEnemySoundVariation2.mp3",
					"weight": 1
				}
			]
		}
	]
}
```

</details>

______________
> [!IMPORTANT]
> Notice the presence of Blocks `{ }`, Arrays `[ ]` and commas `,`

Each of these serves a specific purpose, and must be placed properly or SoundAPI will fail to load the `Replacer.json`

It's easier to visualize this part if you think of our Json file as *one continuous line* instead of the open, more easily readable way we've written it thus far.

```json5
{"replacements": [{"matches": ["*:EnemyKilledByPlayerVariation1","*:EnemyKilledByPlayerVariation2"], "sounds": [{"sound": "MyKillEnemySoundVariation1.wav","weight": 1},{"sound": "MyKillEnemySoundVariation2.wav","weight": 1}]}]}
```

```json5
{"replacements": [{"matches": "*:EnemyKilledByPlayerVariation1", "sounds": [{"sound": "MyKillEnemySound.wav"}]}]}
```

*Analyze the former as you're reading the following sections*

### Blocks

Can hold only one of a *certain* type of `Function`, but can hold multiple *different* types of `Function`s.
Always starts with a `{` and must end in a `}`.

### Arrays

Are required when multiple `Variable`s or `Block`s need to (or *can*) be defined
Always starts with a `[` and must end in a `]`.

### Commas

Are used as separators between individual `Variable`s and `Function`s or the `Block`s and `Array`s that may come after

### Functions

Are Dictated by quotation marks `"` on both sides, followed by a colon `:`. (not to be confused with `GameObject:AudioSource:SoundFile`)

There may be `Function`s that are usable outside of this guide, which can be found in SoundAPI's generated reports. Read above sections to find them.<br/>
Thus far we've used: "replacements", "matches", "sounds", "sound", and "weight" <br/>

### Variables

Are interchangeable and there is no specific list of them. A `Function` always expects a `Variable` to be given. Some `Variable`s do not need quotation marks `"`, such as `true` and `false`

______________

# Keep things organized

> [!TIP]
> If you plan on making a bigger mod organizing will make development easier in the long run!**

## Organizing Replacers

`Replacer.json` files cannot be put into folders, however you can still organize them by renaming the `Replacer.json` file itself. <br/>
For example; `Player.json`, `Enemy.json`, `Music.json`

You can also add numbers to the start of the name to group them further. <br/>
For example; `1Player.json`, `1Weapons.json`, `1UI.json`, `2SpiderEnemy.json`, `2ZombieEnemy.json`, `3AmbientMusic.json`, `3BattleMusic,json`

## Organizing Sounds

Sound files can be organized using folders. You can nest as many folders as you want within each other.


```
   sounds/
    ├── Soundtrack1.ogg
    ├── Soundtrack2.ogg
    ├── Soundtrack3.ogg
    ├── Enemies/
    │    ├── Spider/
    │    │     ├── MyAttackPlayerSound.ogg
    │    │     └── MyKilledByPlayerSound.ogg
    │    └── Zombie/
    │          ├── MyAttackPlayerSound.ogg
    │          └── MyKilledByPlayerSound.ogg
    ├── Player/
    │    ├── MyPlayerFootstepSound1.ogg
    │    ├── MyPlayerFootstepSound2.ogg
    │    ├── MyPlayerFootstepSound3.ogg
    │    ├── MyPlayerFootstepSound4.ogg
    │    ├── Weapons/
    │    │     ├── MyCrowbarPickUpSound.ogg
    │    │     ├── MyCrowbarSwingSound.ogg
    │    │     └── MyCrowbarHitSound.ogg
    │    └── UI/
    │          ├── MyTakeDamageSound.ogg
    │          └── MyKillEnemyNotificationSound.ogg
    └── ...  
```

> [!CAUTION]
> Organizing using folders *must* be represented within the respective `Replacer.json` files!

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg"
				}
			]
		},
		{
			"matches": "*:SpiderAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Spider/MyAttackPlayerSound.ogg"
				}
			]
		},
		{
			"matches": "*:SwingCrowbar",
			"sounds": [
				{
					"sound": "Player/Weapons/MyCrowbarSwingSound.ogg"
				}
			]
		}
	]
}
```

</details>

# Comments

In large projects - especially if working with other people - leaving comments can be very useful for quickly understanding what does what and how later in development.

Comments can be created simply by adding `//` to the beginning of the comment.<br/>
Try to avoid using special characters (such as `@#{&%=` ), as they can cause errors if not properly added!

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			// This checks for when the Zombie enemy attacks the Player 
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg"
				}
			]
		},
		{
			// This checks for when the Spider enemy attacks the Player
			"matches": "*:SpiderAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Spider/MyAttackPlayerSound.ogg"
				}
			]
		},
		{
			// This checks for when the Player swings the Crowbar weapon
			"matches": "*:SwingCrowbar",
			"sounds": [
				{
					"sound": "Player/Weapons/MyCrowbarSwingSound.ogg"
				}
			]
		}
	]
}
```

</details>

______________
This is all the basic knowledge you need to use SoundAPI! <br/>
If you only want to change a few sounds, you can probably stop reading the guide here.

If you want to create something more complicated, or just want to learn everything there is to know, see the Advanced page. [(Next Page)](https://github.com/loaforcsSoundAPI/loaforcsSoundAPI/wiki/Advanced)

