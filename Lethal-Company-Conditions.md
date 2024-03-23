These conditions are specific to Lethal Company. A lot of these will be magic values and eventually a tool will be made to help with that.

## `dungeon_name`
Gets the current dungeon name.
```json
"condition": {
    "type": "LethalCompany:dungeon_name",
    "value": "Level1Flow"
}
```

## `moon_name`
Gets the current moon name.
> [!IMPORTANT]
> LLL may change certain names of LE moons, you may need to use an `or` condition as well to target both.
```json
"condition": {
    "type": "LethalCompany:moon_name",
    "value": "AssuranceLevel"
}
```

## `player_health`
Gets the local player's health. You can use a [range operator](https://github.com/LoafOrc/loaforcsSoundAPI/wiki/Advanced-Features#the-range-operator) here to select ranges of values.
```json
"condition": {
    "type": "LethalCompany:player_health",
    "value": "50.."
}
```
Returns true when the players health is greater than 50.

## `player_location`
Gets the type of area the player is in. Values are:
- `outside`, Player is not in the facility or on the ship
- `on_ship`, Player is on the ship
- `inside`, Player is inside the facility
```json
"condition": {
    "type": "LethalCompany:player_location",
    "value": "on_ship"
}
```

## `time_of_day`
Gets about the time of day. Values are:
- `dawn`
- `noon`
- `sundown`
- `midnight`
```json
"condition": {
    "type": "LethalCompany:time_of_day",
    "value": "sundown"
}
```