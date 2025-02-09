# DayCycleManager
* Location: _ServerScriptService/Environment/DayCycleManager_
* Type:     _ServerScript_
* Requirements:
  * None
***
# Description
Script simulates Day-Night changing cycle using the Lighting service integrated into roblox evironment.
The whole cycle duration can be adjusted by a variable.

# Code

## Services used:
* `RunService`
* `Lighting`

## Main Variables:
* `dayLength` - Adjusts the duration of whole cycle. **Units**: seconds.

## Functions:

### `updateTime()`
Called in `RunService.HeartBeat` to update time Continuously.
Time is updating by changing `.CloclTime` field of `Lighting` Service.

 