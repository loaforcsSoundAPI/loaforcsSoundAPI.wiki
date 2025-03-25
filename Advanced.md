# Advanced

> [!IMPORTANT]
> If you are reading this for the first time, read from top to bottom!
>
> The full list of available `Function`s can be found using SoundAPI. See the [Basics](https://github.com/loaforcsSoundAPI/loaforcsSoundAPI/wiki/Basics) page for how to find them.

## Conditions

`Condition`s are the glue of SoundAPI, what makes it powerful and easily adaptable. <br/>
With them you can further specify when sounds should and shouldn't be replaced by using `Function`s.

When activated a `Condition` will become TRUE. <br/>
If a set of sounds/matchers are governed by the activated `Condition`, those sounds will start being replaced.

`Condition`s can be placed in 3 specific positions within a replacer. You can only have one `Condition` in one of these positions. <br/>
If you want to check for multiple `Function`s, you need to use Logic Gates.

<details open>

<summary>(Click for Example)</summary>

```json5
{
	// This condition governs everything within the replacer
	// If FALSE nothing will be replaced
	"condition": {
	},
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			// this condition governs any sounds within this specific matcher
			// If FALSE the matched sounds will not be replaced
			"condition": {
			},
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg",
					// This condition governs this sound specifically
					// If FALSE this specific Sound File will not be used
					// If no other Sound Files are available the matcher is effectively disabled
					"condition": {
					}
				}
			]
		}
	]
}
```

</details>

## Config

SoundAPI can generate config files that allow the end user to choose which sounds are replaced. <br/>
To do this, you need to add the following to a `Condition`. <br/>
The condition will activate if TRUE unless otherwise specified!

<details open>

<summary>(Click for Example)</summary>

```json5
{
	"condition": {
	"type": "config",
	"config": "Category:Option",
	},
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg"
				}
			]
		}
	]
}
```

</details>

We also need to modify `sound_pack.json` and add further information about what this config does

<details open>

<summary>(Click for Example)</summary>

```json5
{
    "name": "MySoundMod"
    "config": {
        "Category:Option": {
            "description": "Enable Zombie attack sound?",
            "default": true
        }
    }
}
```

</details>

You can modify the `Category` and `Option` lines freely, but as before, try to organize them!

<details>

<summary>(Click for Example)</summary>

```json5
{
    "name": "MySoundMod"
    "config": {
        "Enemies:ZombieAttackSounds": {
            "description": "Enable Zombie attack sound?",
            "default": true
        }
    }
}
```

</details>

Configs can also be used to switch between alternative sounds. <br/>
To do this, we need to use the `Value` `Function`. If the config is the same as whatever you wrote in `Value`, the `Condition` will be activated.

Make sure to include available variation names in the description!

<details>

<summary>(Click for Example)</summary>

```json5
{
    "name": "MySoundMod"
    "config": {
        "Enemies:ZombieAttackSound": {
            "description": "Enable Zombie attack sound? (Type1 / Type 2)",
            "default": "Type1"
        }
    }
}
```
```json5
{
	"replacements": [
		{
			// This checks for when the Zombie enemy attacks the Player 
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSoundType1.mp3",
					"condition": {
					"type": "config",
					"config": "Enemies:ZombieAttackSound",
					"value": "Type1"
					},
					"weight": 1
				},
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSoundType2.mp3",
					"condition": {
					"type": "config",
					"config": "Enemies:ZombieAttackSound",
					"value": "Type2"
					},
					"weight": 1
				},
			]
		}
	]
}
```

</details>

You can also use `true` or `false` here. 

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
					"sound": "Enemies/Zombie/MyAttackPlayerSoundType1.mp3",
					"condition": {
					"type": "config",
					"config": "Enemies:ZombieAttackSound",
					"value": true
					},
					"weight": 1
				},
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSoundType2.mp3",
					"condition": {
					"type": "config",
					"config": "Enemies:ZombieAttackSound",
					"value": false
					},
					"weight": 1
				},
			]
		}
	]
}
```

</details>

> [!TIP]
> Some `Variable`s do not need quotation marks `"`, such as `true` and `false`

## Logic Gates

`Condition`s also support Logic Gates. This can be used to nest multiple `Condition`s into each other, among other things.

Some Logic Gates - like `NOT` gates - can only support one nested `Condition`

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			//This would activate if the config value is set to FALSE
			"condition": {
			"type": "not",
			"condition": {
				"type": "config",
				"config": "Enemies:ZombieAttackSound",
				"value": true
				}
			},
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg"
				}
			]
		}
	]
}
```

</details>

Other gates - Like `AND` or `OR` gates - can support multiple `Condition`s.

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			//This would activate if both ZombieAttackSound AND SpiderAttackSound are set to true in configs
			"condition": {
			"type": "and",
				"conditions": [
						{
							"type": "config",
							"config": "Enemies:ZombieAttackSound",
							"value": true
						},
						{
							"type": "config",
							"config": "Enemies:SpiderAttackSound",
							"value": true
						}
					}
				]
			},
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg"
				}
			]
		}
	]
}
```

</details>

> [!IMPORTANT]
> Notice the change from `Condition: {}` to `Conditions: []`
>
> This is once again because `Array`s are required when multiple `Variable`s or `Block`s need to be defined.

## Mod Installed

With this `Function` you can check if a certain mod is installed. The required `Variable` is the mod's GUID.

<details open>

<summary>(Click for Example)</summary>

```json5
{
	"condition": {
		"type": "mod_installed",
		"value": "me.loaforc.soundapi"
	},
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg"
				}
			]
		}
	]
}
```

</details>

This `Condition` is activated when the specified mod is installed

> [!TIP]
> A mod's GUID can usually be found in the "source" section of the Thunderstore page of the mod. 
> 
> Hit CTRL + F and search for `PLUGIN_GUID` to find it quickly!

## Counter

`Counter` can be used to count how many times a matched sound has been played thus far. <br/> 
The counter increases by 1 each time the sound is played.

<details open>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg",
					// This sound will only replace ZombieAttackPlayer the first time it plays
					"condition": {
						"type": "counter",
						"value": "1"
					}
				}
			]
		}
	]
}
```

</details>

Optionally `resets_at` can be used to reset the counter. The reset is inclusive of the number it is set to.

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg",
					"condition": {
						"type": "counter",
						"resets_at": "5",
						// When counter hits 6 it will reset and only after that check which sounds to play
						"value": "1"
					}
				}
			]
		}
	]
}
```

</details>

## Constant

TBD

## Range Operator

This can be used to specify a range of values instead of just one. <br/>
Without the range operator if we wanted to check for values between 0 and 50, we would need to do an OR `Condition` with 50 different value checks (not to mention if it isn't just whole numbers!).

There are 4 different types of range operators:

- "5" only returns true if the input is exactly 5.
- "5.." returns true if the input is equal to or greater than 5
- "5..15" returns true if the input is equal to or greater than 5 AND equal to or less than 15.
- "..15" returns true if the input is equal to or less than 15.

<details>

<summary>(Click for Example)</summary>

```json5
{
	"replacements": [
		{
			"matches": "*:ZombieAttackPlayer",
			"sounds": [
				{
					"sound": "Enemies/Zombie/MyAttackPlayerSound.ogg",
					"condition": {
						"type": "counter",
						"resets_at": "5",
						"value": "1..4"
					}
				}
			]
		}
	]
}
```

</details>

## Check Every Frame

This `Function` will re-validate all `Condition`s within a replacer every frame. <br/>
This can be used to change sound whilst they are still playing, and is particularly useful with looping sounds/sounds that don't stop playing.

> [!IMPORTANT]
> This (Click for Example) uses Lethal Company specific `Function`s, but the principle is the same

> [!CAUTION]
> This function is broken as of v2.0.5 and will be fixed in a future version

<details>

<summary>(Click for Example)</summary>

```json5
{
    "update_every_frame": true,
	"replacements": [
		{
			"matches": "*:PlayerTakeDamage",
			"sounds": [
				{
					"sound": "PlayerLowHealthWarning.wav",
					"condition": {
						"type": "LethalCompany:player:health",
						"value": "..50",
					},
					// This sound will play if the player's health is above 
					"weight": 1
				},
				{
					"sound": "PlayerCriticalHealthWarning.wav",
					"condition": {
						"type": "LethalCompany:player:health",
						"value": "..50",
					},
					"weight": 1
				}
			]
		}
	]
}
```

</details>