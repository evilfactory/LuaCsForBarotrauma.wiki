## Instructions
1. Download [latest version of Barotrauma Lua](https://github.com/evilfactory/Barotrauma-lua-attempt/releases/download/v4.6/barotrauma_lua_windows.zip)
2. Extract the zip file, you should get a folder called barotrauma_lua
3. Find the Content folder in your original Barotrauma game:

 ![](https://cdn.discordapp.com/attachments/799752463619325968/833120013149929492/unknown.png)
 ![](https://cdn.discordapp.com/attachments/799752463619325968/833120379378991104/unknown.png)
 ![](https://cdn.discordapp.com/attachments/799752463619325968/833120841277374464/unknown.png)

4. Copy the Content folder to the barotrauma_lua folder

![](https://cdn.discordapp.com/attachments/799752463619325968/833133217300742154/unknown.png)

5. Download [Latest version of the Traitor Mod](https://github.com/evilfactory/Barotrauma-lua-attempt/releases/download/v4.6/traitormod.zip)
6. Extract the zip file into the Lua folder of barotrauma_lua

![](https://cdn.discordapp.com/attachments/799752463619325968/833134237698883624/unknown.png)

7. Done! Now run Barotrauma.exe to run the modded game

### Extra

You may want to copy the configuration files from your old game so you don't loose your ban list and server configuration.

## Configuration
You may want to change some settings of the Traitor Mod, you can do that by opening the file `Lua/traitormod/traitorconfig.lua` in your favorite text editor and editing it

When Traitor Ship is enabled, it uses the respawn shuttle to spawn the traitors,
disabling the respawn shuttle will lead to a warning being displayed in chat every round,
and will ignore the infiltration round.

if you want respawn shuttles, set this

`config.traitorShipEnabled = true`

to

`config.traitorShipEnabled = false`
in the `traitorconfig.lua` file

When changing config while the server is active, you can type in the debug console (f3) the command `reloadlua`. warning: don't do this while a round is being played, or it can lead to unexpected behaviour.

### Sample Config
```lua
local config = {}

local codewords = {
	"pomegrenade", "tabacco", "fish", "nonsense", "europa", "clown",
	"thalamus", "hungry", "renegade", "angry", "green", "flamingos", "sink",
	"mask", "boomer", "sweet", "ice", "charybdis", "cult", "secret", "moloch",
	"husk", "rusted", "ruins", "red", "boat", "cats", "rats", "jeepers", "bench",
	"tire", "trunk", "blow sticks", "thrashers"
}


config.codewords = codewords
config.amountCodewords = 2
config.traitorSpawnDelay = 5
config.nextMissionDelay = 60
config.chooseBotsAsTraitorTargets = false

config.endRoundWhenAllTraitorsDie = false
config.endRoundDelayInSeconds = 60

config.overrideDefaultTraitors = true

config.assassinationEnabled = true

config.infiltrationEnabled = true -- set this to false for the respawn shuttles to work
config.infiltrationChance = 15
config.infiltrationShipGodModeDistance = 4000

config.thethingEnabled = false
config.thethingChance = 50

config.enableCommunicationsOffline = true
config.communicationsOfflineChance = 15

-- Gameplay Options
config.enableSabotage = true -- allow everyone to sabotage
config.enableWifiChat = true -- fixes wifi chat
config.disableCrewMenu = true -- disables the crew menu by changing everyone's team to friendly npc

-- Traitor Selection Options
config.roundEndPercentageIncrease = 10
config.firstJoinPercentage = 10
config.traitorPercentageSet = 5
config.traitorPenalty = 5

-- >=12 players = 3 traitors, >=8 players = 2 traitors, default = 1 traitor
config.getAmountTraitors = function (amountClients)
	if amountClients >= 12 then return 3 end -- if theres 12 or more players, 3 traitors will be selected

    if amountClients >= 8 then return 2 end -- if theres 8 or more players, 2 traitors will be selected

    return 1 -- if theres less than 8 players, there will only one traitor
end

-- infiltration traitors, the things and assassination traitors will be selected equally
config.getAmountInfiltrationTraitors = config.getAmountTraitors
config.getAmountTheThings = config.getAmountTraitors


return config;
```

