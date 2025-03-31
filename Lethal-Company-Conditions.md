***These conditions are specific to Lethal Company and require [an addon](https://thunderstore.io/c/lethal-company/p/loaforc/loaforcsSoundAPI_LethalCompany/) to be accessed!***

A lot of these are "magic" values and eventually a tool will be made to help with that.

Up to date with version `2.0.5` - WIP

## `Apparatus State`
Gets status of apparatus. <br/>
Values are:
- `plugged_in`
- `pulled`
```json
"condition": {
    "type": "LethalCompany:apparatus_state",
    "value": "pulled"
}
```

## `Ship State`
Gets status of ship. <br/>
Values are:
- `TBD`
```json
"condition": {
    "type": "LethalCompany:ship:state",
    "value": "TBD"
}
```

## `Player Audio Reverb`
Gets currently active reverb trigger. Can be used to roughly find what sort of environment the local player is in.<br/>
Values can be found in Generated Reports. (Enable in SoundAPI config file)
```json
"condition": {
    "type": "LethalCompany:player:audio_reverb",
    "value": "cave"
}
```

## `Player Alone`
Checks if local player is currently alone. <br/>
Values are:
- `true`
- `false`
```json
"condition": {
    "type": "LethalCompany:player:is_alone",
    "value": true
}
```

## `Player Health`
Gets the local player's current health. <br/>
You can use a [range operator](https://github.com/loaforcsSoundAPI/loaforcsSoundAPI/wiki/Advanced#range-operator) here to select ranges of values.
```json
"condition": {
    "type": "LethalCompany:player:health",
    "value": "50"
}
```

## `Player Sanity`
Gets the local player's current sanity level. <br/>
You can use a [range operator](https://github.com/loaforcsSoundAPI/loaforcsSoundAPI/wiki/Advanced#range-operator) here to select ranges of values.
```json
"condition": {
    "type": "LethalCompany:player:insanity",
    "value": "..10"
}
```

## `Player Location`
Gets location of local player.
> [!TIP]
> Combine with Reverb Trigger check for further specification

Values are:
- `inside`
- `outside`
- `on_ship`
```json
"condition": {
    "type": "LethalCompany:player:location",
    "value": "inside"
}
```

## `Player Standing On`
Gets type of ground local player is standing on. <br/>
Values are:
- `Aluminum`
- `Carpet`
- `Concrete`
- `Catwalk`
- `Gravel`
- `Grass`
- `Puddle`
- `Rock`
- `Tiles`
- `Untagged`
- `Wood`
```json
"condition": {
    "type": "LethalCompany:player:standing_on",
    "value": "Aluminum"
}
```

## `Moon Name`
Gets the current moon name.
> [!IMPORTANT]
> LLL may change certain names of LE moons, you may need to use an `or` condition to target both.
```json
"condition": {
    "type": "LethalCompany:moon:name",
    "value": "AssuranceLevel"
}
```

## `Current Time`
Gets exact time value. <br/>
Values are:
- `TBD`
```json
"condition": {
    "type": "LethalCompany:moon:current_time",
    "value": "TBD"
}
```

## `Time Of Day`
Gets current "stage" of time. <br/>
By default a stinger plays to signify a change in this value. <br/>
Values are:
- `dawn`
- `noon`
- `sundown`
- `midnight`
```json
"condition": {
    "type": "LethalCompany:moon:time_of_day",
    "value": "sundown"
}
```

## `Dungeon Power State`
Gets status of ship. Values are:
- `TBD`
```json
"condition": {
    "type": "LethalCompany:ship:state",
    "value": "pulled"
}
```

## `Dungeon Name`
Gets the current dungeon name.
```json
"condition": {
    "type": "LethalCompany:dungeon:name",
    "value": "Level1Flow"
}
```