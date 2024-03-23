General Conditions are ones that work on all versions of loaforcsSoundAPI and are not game specific.

## `config`
The config condition maps to the `config` section in your `sound_pack.json`. For more info there is a tutorial [here](https://github.com/LoafOrc/loaforcsSoundAPI/wiki/Advanced-Features#creating-custom-config) for a basic config.

### Examples:
Simply check if a boolean is true.
```
"condition": {
    "type": "config",
    "config": "EnabledSounds:Menu"
}
```
Check if a boolean is false.
```
"condition": {
    "type": "config",
    "config": "EnabledSounds:Menu",
    "value": false
}
```
Check if a string matches
```
"condition": {
    "type": "config",
    "config": "Sounds:Scanner",
    "value": "VariationA"
}
```

## `and`
Every condition under `conditions` needs to return true for the `and` condition to return true.
```
"condition": {
    "type": "and",
    "conditions": [ 
        {
            "type": "PlayerHealth",
            "value": "..25"
        },
        {
            "type": "Config",
            "value": "EnabledSounds:LowHealthMusic"
        }
    ]
}
```

## `or`
Like `and` but if anything returns true, `or` returns true.
```
"condition": {
    "type": "or",
    "conditions": [ 
        {
            "type": "PlayerHealth",
            "value": "..25"
        },
        {
            "type": "Config",
            "value": "Sounds:AlwaysPlayerLowHealthMusic"
        }
    ]
}
```

## `not`
If the `condition` returns false, not returns true and vice verse.
```
"condition": {
    "type": "not",
    "condition": [ 
        {
            "type": "PlayerLocationType",
            "value": "on_ship"
        }
    ]
}
```
Plays everywhere *but* the ship.

## `mod_installed`
Checks if a specific mod guid is installed.
```
"condition": {
    "type": "mod_installed",
    "value": "me.loaforc.facilitymeltdown"
}
```