# vault_research-common.toml

This file is the only one outside of the dedicated vault_research folder, and can be found with most of the other configs in the config folder.

## teamsEnabled
### Default: true

Determines whether or not teams should be enabled. Currently, this just means whether or not players should be able to invite other players to a team.

## xpGain
### Default: true

Determines whether or not picking up vanilla XP orbs should add vault research XP.

## noResearchFarming
### Default: true

Stops mob farming for vault research XP.

## playerStartingPoints
### Default: 0

Determines how many research points a player should receive when they join a world for the first time.

# TNL Function

The rest of the config options all modify how the TNL function works.

**Modifying any of these options requires you to delete your vault_levels.json for the changes to take effect.**

## baseValue
### Default: 500

The starting value for the TNL function. Usually, this will be the amount of XP required for the player to advance to level 1.

## e
### Default: 50.0

The value used in calculating what is added to the baseValue for each level. More explanation in funcType below.

## funcType
### Default: LINEAR

This value determines what kind of function your TNL function is: linear or exponential. For linear functions, the equation is

```nextLevel = baseValue + e * currentLevel```

For exponential functions, the equation is

```nextLevel = baseValue + currentLevel^e```