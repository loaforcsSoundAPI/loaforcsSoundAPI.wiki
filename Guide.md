

# Setup

> [!IMPORTANT]
> **This page assumes you have BepInEx and SoundAPI installed and have loaded the game at least twice**
> 
> **It is also HEAVILY recommended you enable all types of logging in BepInEx' console through its configuration file**
> 
> **If you end up struggling to follow this guide, there's no shame in downloading someone else's mod to learn from it**

## Tools

All you really need is a text editor - like Windows Notepad - but should you want to create something more complicated the following are recommended

______________
### For editing Json files
- [Notepad ++](https://notepad-plus-plus.org/) | A more capable version of Windows' default Notepad, with an emphasis on coding related functionality.
- [Visual Studio Code](https://code.visualstudio.com/) | A program meant for coding, but has many useful features even for json editing

______________
### For audio creation/manipulation
- [Audacity](https://www.audacityteam.org/) | A simple, free, easy to understand audio editor. Good for beginners.
- [Reaper](https://www.reaper.fm/) | A more complex, general purpose audio workstation. Can be used for free, but *purchase of a license is recommended*.
- [Ableton](https://www.ableton.com/en/) | A professional audio workstation with a focus on music production
- [FL Studio](https://www.image-line.com/) | A professional audio workstation with a focus on music production. Can be used for free, but *purchase of a license is recommended*.

______________
### For getting original assets of games via dissassembly
- [AssetRipper](https://github.com/AssetRipper/AssetRipper/releases)
- [AssetStudio](https://github.com/zhangjiequan/AssetStudio/releases)

______________
### For easier modding of games
- [Gale](https://thunderstore.io/c/lethal-company/p/Kesomannen/GaleModManager/) | Personal recommendation
- [r2modman](https://thunderstore.io/c/lethal-company/p/ebkr/r2modman/)
- [Thunderstore Launcher](https://www.overwolf.com/app/thunderstore-thunderstore_mod_manager)

______________
## Folder Structure

The following folders and files need to be created, and then placed into the `Plugins` folder created by BepInEx. 

```
   BepInEx/
    ├── plugins/
    │   └──── <Mod Name Here>/
    │          ├── replacers/
    │          │     └── examplereplacer.json
    │          ├── sounds/
    │          │     └── <Sound Files Here>
    │          └── sound_pack.json
    └── ...  
```

If you plan on uploading your mod to Thunderstore, see the [Lethal Company Wiki](https://lethal.wiki/dev/publishing-your-mod) for an in-depth guide on how to do so.

## Getting the mod to load

loaforcsSoundAPI automatically scans the `BepInEx/plugins` folder for any files named `sound_pack.json`. 

The `sound_pack.json` will contain basic information about the mod, but all you need is the following.

```
{
    "name": "MySoundMod"
}
```
The name value is ***required***, but can be different to the folder name. If you now run the game, the following should appear in the BepInEx console:

```
[Info   :me.loaforc.soundapi] Starting Sound-pack loading pipeline
[Info   :me.loaforc.soundapi] (Step 1) Loading Sound-pack definitions took 59ms
[Info   :me.loaforc.soundapi] (Step 2) Loading Sound-pack mappings ('0') took 1ms
[Info   :me.loaforc.soundapi] (Step 3) Skipped 0 collection(s), 0 replacement(s), 0 sound(s)
[Info   :me.loaforc.soundapi] (Step 3) Loading sound replacement collections took 5ms
[Info   :me.loaforc.soundapi] (Step 4) Started loading 0 audio file(s)
[Info   :me.loaforc.soundapi] Starting AudioManager.
[Warning:me.loaforc.soundapi] The game will freeze for a moment!
[Info   :me.loaforc.soundapi] (Step 5) All file reads are done, waiting for the audio clips conversions.
[Info   :me.loaforc.soundapi] (Step 6) Took 3ms to finish loading audio clips from files
[Info   :me.loaforc.soundapi] Entire load process took an effective 78ms
```

If there are no `Error` messages in the log instead of these entries, you've done it correctly! (Or you've disabled logging Errors in BepInEx' console)

Let's move on to the basics of writing replacer files next. [(Next Page)](https://github.com/loaforcsSoundAPI/loaforcsSoundAPI/wiki/Basics)










# Basics

Go ahead and open the `examplereplacer.json` file you created before, and copy the following into it.

```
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

Right now there are two elements missing from our replacer; the ***Match String*** and a ***Sound File***. 

**A Sound File** can be found on the internet or made using the various programs listed at the beginning of this page, but it ***must*** be in `wav`, `ogg`, or `mp3` format. 
`wav` is an uncompressed file format and thus boasts large filesizes. If you want to make sure your mod is quick to install, use files in `ogg` or `mp3` format. Files can easily be converted to other formats using an audio editor like [Audacity](https://www.audacityteam.org/) or websites like [CloudConvert](https://cloudconvert.com/)

Be sure to place sound files in the `sounds` folder you previously created.

**A Match String** can be found using SoundAPI itself or by decompiling the game, but doing both is recommended!

______________
### SoundAPI method

The SoundAPI method is simple and gives you more usable information, however it can be more difficult to find certain Match Strings as they only appear when sounds play ingame.

- **Step 1:** Find and open SoundAPI's configuration file (`me.loaforc.soundapi.cfg`) inside BepInEx' `config` folder 
  - Alternatively do this in the config section of your chosen mod manager
- **Step 2:** Enable/set to "true" `MatchStrings` and `GenerateReports`
- **Step 3:** Run the game and play until you hear the sound(s) you wish to replace play once
  - This part can likely be sped up with the help of other mods
- **Step 4:** ***(Optional, but recommended)*** When you hear the sound you want to replace, check BepInEx' console for Match String Debug entries made by SoundAPI. These entries will appear the moment you hear the sound. Common sense is usually enough to figure out which entry refers to which sound.
  - If you cannot see any Debug entries, check BepInEx' configuration file and enable Debug logging
- **Step 5:** Find and open folder named "loaforc-loaforcsSoundAPI" inside BepInEx' `plugins` folder
- **Step 6:** Open folder named "loaforcsSoundAPI", then open folder named "reports"
- **Step 7:** Open most recently generated report(s)

Within these report files is information on any sounds that played when you had the game open, among other things such as available conditions.
Right now, all you need to do is find the Match String of the sound you wish to replace (See Step 4 or Decompiling method to find out which one it is). The match string will likely look similar to this `Enemy:EnemySounds:EnemyAttackPlayer`

> [!IMPORTANT]
> SoundAPI uses up to three sections (`GameObject:AudioSource:SoundFile`) of specification for when a sound should be replaced, but if a Sound File is used in multiple places you may want to include an `AudioSource` and/or `GameObject` to specify when exactly it should be used.

Once you've found your Match String, copy it into the Match String section.

Then take *your replacement* Sound File and copy its name *and* format into the Sound File section.

Your `examplereplacer.json` should now look something like this

```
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
### Decompiling method

> [!IMPORTANT]
> This section will only cover decompiling Unity games using [AssetRipper](https://github.com/AssetRipper/AssetRipper/releases)
> 
> Developers may also prohibit/frown upon the decompiling of their game - especially if you *share* any decompiled files - so do this at your own risk


First, open up AssetRipper and on the top toolbar go to File > Open Folder, and select "%GAMENAME%_Data", which you can find in the directory where the game is installed (if you don't know where your game is installed, just go to Steam, right click on the game in your library, and then go to Manage > Browse Local Files). 

Now, to extract ALL the audio files from the game, you need to find an AudioClip file in one of the available folders. Once you've found an AudioClip file, select it and at the top click on Export > Export All Files of Selected Type. Afterwards, select where you would like to save the audio files and click Select Folder. 

Afterwards, go to the directory you exported the audio files to, and go to %GAMENAME%\ExportedProject\Assets\AudioClip, and there, you should be able to see all the audio files that are currently in the game! Feel free to copy these files somewhere else or to delete the .meta files.

> Originally written by FutureSavior

You can now browse through these files to find the sound you want to replace, *but to speed up the process you may want to use the SoundAPI method*

> [!IMPORTANT]
> SoundAPI uses up to three sections (`GameObject:AudioSource:SoundFile`) of specification for when a sound should be replaced, but this method will only give you one of them; the `SoundFile`.

Once you've found the sound you want to replace, copy its name into the Match String section.

Then take *your replacement* Sound File and copy its name *and* format into the Sound File section.

Your `examplereplacer.json` should now look something like this

```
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

Once you've filled the two sections, go ahead and start the game and see if your mod works. If it doesn't, there will likely be an Error in the BepInEx console, which should help you figure out what went wrong. ***Be careful with grammar, many things are case specific!***
______________
### Multiple Replacers

You can create as many `replacer.json` files as you want and _even rename them_, but keep in mind each replacer increases load times and RAM usage, so only create new ones if necessary!

______________
## Multiple Matches and Sounds

Within a replacer you can bind multiple Match Strings to multiple Sound Files, which can be done as such.

```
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

> [!TIP]
> Make sure to always include a weight value when binding multiple sounds to a matcher. By increasing the weight value, you can make a sound more likely to play.
> 
> e.g. two sounds, one with a weight of 1 and the other with a weight of 99, will mean the former has a 1% chance to play and the latter has a 99% chance to play.

You can also include as many matchers as you want.

```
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
			"*:EnemyKilledByVariation2",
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

______________
> [!IMPORTANT]
> Notice the presence of Blocks `{ }`, Arrays `[ ]` and commas `,`

Each of these serves a specific purpose, and must be placed properly or SoundAPI will fail to load the `Replacer.json`

It's easier to visualize this part if you think of our Json file as *one continuous line* instead of the open, more easily readable way we've written it thus far.

```{"replacements": [{"matches": ["*:EnemyKilledByPlayerVariation1","*:EnemyKilledByPlayerVariation2"], "sounds": [{"sound": "MyKillEnemySoundVariation1.wav","weight": 1},{"sound": "MyKillEnemySoundVariation2.wav","weight": 1}]}]}```

```{"replacements": [{"matches": "*:EnemyKilledByPlayerVariation1", "sounds": [{"sound": "MyKillEnemySound.wav"}]}]}```

Analyze these examples as you're reading the following sections

### Blocks

Can hold only one of a *certain* type of `Function`, but can hold multiple *different* types of `Function`s.
Always starts with a `{` and must end in a `}`.

### Arrays

Are required when multiple `Variable`s or `Block`s need to (or *can*) be defined
Always starts with a `[` and must end in a `]`.

### Commas

Are used as separators between individual `Variable`s and `Function`s or the `Block`s and `Array`s that may come after

### Functions

Are Dictated by quotation marks `"` on both sides, followed by a colon `:`.
(not to be confused with `GameObject:AudioSource:SoundFile`)
There is list of specific `Function`s that are usable. Thus far we've used: "replacements", "matches", "sounds", "sound", and "weight"

### Variables

Are interchangeable and there is no specific list of them. A `Function` always expects a `Variable` to be given. Some `Variable`s do not need quotation marks `"`, such as `true` and `false`

______________

## Keep things organized

#### **If you plan on making a bigger mod organizing will make development easier in the long run!**

### Organizing Replacers

`Replacer.json` files cannot be put into folders, however you can still organize them by renaming the `Replacer.json` file itself. For example; `Player.json`, `Enemy.json`, `Music.json`

You can also add numbers to the start of the name to group them further. For example; `1Player.json`, `1Weapons.json`, `1UI.json`, `2SpiderEnemy.json`, `2ZombieEnemy.json`, `3AmbientMusic.json`, `3BattleMusic,json`

### Organizing Sounds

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
> Organizing using folders *must* be represented within the respective `Replacer.json` files

```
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

## Comments

In large projects - especially if working with other people - leaving comments can be very useful for quickly understanding what does what and how later in development.

Comments can be created simply by adding `//` to the beginning of the comment.

Try to avoid using special characters (such as `@#{&%=` ), as they can cause errors if not properly added!

```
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

______________
This is all the basic knowledge you need to use SoundAPI! If you only want to change a few sounds, you can probably stop reading the guide here.

If you want to create something more complicated, or just want to learn everything there is to know, you can do so in the Advanced page. [(Next Page)](https://github.com/loaforcsSoundAPI/loaforcsSoundAPI/wiki/Advanced)








# Advanced

> [!IMPORTANT]
> Make sure to read the Conditions section first!

## Conditions

Before we move on to the other features

## Config

## Logic

## Mod Installed

## Counter

## Constant

## Check Every Frame

## Range Operator


## Exaxmples


# Lethal Company

###