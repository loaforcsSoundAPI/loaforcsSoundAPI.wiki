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