These features are what set loaforcsSoundAPI apart from LCSoundTool and CustomSounds.

## Creating Custom Config
loaforcsSoundAPI lets you define custom configs that actually use BepInEx's config system.

In your `sound_pack.json` file you can add the `config` parameter to define your custom configs.
```json
{
    "name": "MySoundPack",
    "config": {
        "EnabledSounds:Menu": {
            "description": "Replace menu sounds?",
            "default": true
        }
    }
}
```
This `sound_pack.json` will generate the following config file:
```toml
## Settings file was created by plugin loaforcsSoundAPI v1.0.0
## Plugin GUID: me.loaforc.soundapi

[EnabledSounds]
## Replace menu sounds?
# Setting type: Boolean
# Default value: true
Menu = false
```

Now we can make use of the conditions feature to implement them in our replacers.
```json
{
    "condition": {
        "type": "config",
        "config": "EnabledSounds:Menu"
    },
    "replacements": "<your sound replacers>"
}
```
Now it is required that `EnabledSounds:Menu` is true for this replacer to work.

## Multi-Matching
In some cases we may want to replace multiple sounds with the same sounds. Take the following example:
```
{
    "matches": "AmbienceSource:Random1",
    "sounds": "<ambient sounds>"
}
{
    "matches": "AmbienceSource:Random2",
    "sounds": "<ambient sounds>"
}
```
Here we replace `AmbienceSource:Random1` and `AmbienceSource:Random2` with the same list of sounds. This is error prone and annoying to copy and paste. Here we can change our structure to simplify the second match out. We can change `matches` to a *list*, this is multi-matching. Inside our list any matches will use the `sounds` that we defined.
```
{
    "matches": ["AmbienceSource:Random1", "AmbienceSource:Random2"]
    "sounds": "<ambient sounds>"
}
```
Now both `AmbienceSource:Random1` and `AmbienceSource:Random2` will match to this sound replacement.

## The range operator
Some conditions provide a number value. If we wanted to select a range of values, lets say from 0 to 50, without the range operator we would need to do an `or` condition with 50 different entries (not to mention if it isn't just whole numbers!). That's obviously dumb, and instead we use the range operator.
> [!IMPORTANT]
> Because of the current implementation, `5` is not valid. Only `"5"` is.
> This will be fixed in a later release.

For our example we can have the range operator `"0..50"`. This means for any value equal to or greater than 0 **AND** equal to or less than 50 will match. This is much more readable and more efficient. There are 4 different types of range operators:

- `"5"` only returns true if the input is exactly 5.
- `"5.."` returns true if the input is equal to or greater than 5
- `"5..15"` returns true if the input is equal to or greater than 5 **AND** equal to or less than 15.
- `"..15"` returns true if the input is equal to or less than 15.

### Example
The following example means that the condition will only return true if the player's health is equal to or greater than 50.
```json
"condition": {
    "type": "LethalCompany:player_health",
    "value": "50.."
}
```