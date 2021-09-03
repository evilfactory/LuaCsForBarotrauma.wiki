If you want to learn how Lua works and the syntax, you can check this website https://www.tutorialspoint.com/lua/lua_overview.htm

(not everything is documented here, i'm still adding stuff)

# Getting started

When creating a new lua mod, you will need to create a new folder on the **Mods** folder, then inside this folder you will need to create a folder called **Lua**, and then inside the Lua folder you create a folder called **Autorun**, inside this folder you can add your lua scripts that will be executed automatically, it will look something like this `Mods/MyMod/Lua/Autorun/test.lua`

Now you can open **test.lua** in your favorite text editor (vscode recommended) and type in **print("Hello, world")**, now start the server by hosting a game or running the server executable manually, you will see in your console a text appear with the text that you entered in print, you can now type in the server console reloadlua, this will rerun all the lua scripts. You can also type in lua (script) to run a short lua snippet, like this `lua print('Hello, world')`, remember to remove double quotes, because barotrauma console automatically formats those.

# Global classes

## Hook

Hooks are basically functions that get called when events happen in-game, like chat messages.

You can add a new hook like this:
```lua
Hook.Add("roundStart", "myRoundStartHook", function()
     print("round has started!")
end)
```
The first argument is the event name, the second is the hook name and the third is the function that will be called.
other example:

```lua
Hook.Add("chatMessage", "myChatMessageHook", function(message, client)
     print(client.name .. " typed in chat " .. message)
end)
```


### List of hooks
* **chatMessage** - Gets called every time someone sends a message, the function provides message and client as the arguments, if you return true, you will cancel the message.
* **think** - Gets called every update in-game.
* **clientConnected** - Gets called every time someone joins the server, provides a client as argument.
* **clientDisconnected** - Gets called every time someone leaves the server, provides a client as argument.
* **roundStart** - Gets called every time the a round starts.
* **roundEnd** - Gets called every time the ends.
* **characterCreated** - Gets called every time a character is created, provides a Character as argument.
* **characterDeath** - Gets called every time a character dies, provides a Character and the killing affliction as argument.
* **afflictionApplied** - Gets called every time an affliction is applied, has 3 arguments, CharacterHealth, Affliction, and Limb (can be nil), you can cancel the affliction by returning true.
* **afflictionUpdate** - Gets called every time an affliction updates, provides the Affliction, CharacterHealth, Limb (can also be nil) and the deltaTime.
* **itemUse** - Gets called every time an Item gets "Used", provides the Item,the character using the item, and the targetLimb. You can return true to cancel the usage.
* **itemSecondaryUse** - Same as itemUse, but theres no targetLimb.
* **itemApplyTreatment** - Gets called whenever an item is used as a treatment (eg. bandages); Provides the Item,the using Character,and the Character getting treated, and the Limb getting treated.
* **itemDrop** - Gets called whenever an item is dropped, returns the Item, the Character that dropped the item. You can return true to cancel.
* **itemEquip** - Gets called whenever an item is equipped, returns the Item,(Character) user. Return true to cancel.
* **itemUnequip** - Same as itemUnequip, but for unequipping.
* **changeFallDamage**
* **gapOxygenUpdate** - Gets called every update when a gap passes oxygen, returns the Gap,First Hull and the Second Hull.
* **signalReceived** - Gets called everytime an Item receives a wire signal, providing: Signal,Connection
* **wifiSignalTransmitted** - Gets called everytime a WifiComponent starts transmitting a signal; Provides the WifiComponent,the transmitting Signal, and sentFromChat. You can return true to cancel the signal from being transmitted.
* **serverLog** - Gets called everytime something is logged to the Server Log, returns the text, and the ServerLogMessageType

## Player
* Character[] GetAllCharacters()
* Client[] GetAllClients()
* SetClientCharacter(Client client, Character character)
* Kick(Client client, string reason = "")
* Ban(Client client, string reason = "", bool range = false, float seconds = -1)
* UnbanPlayer(string player, string endpoint)

## Game
* bool RoundStarted
* SendMessage(string msg, ChatMessageType messageType, Client sender = null, Character character = null)
* SendTraitorMessage(Client client, string msg, string missionid, TraitorMessageType type)
* SendDirectChatMessage(string sendername, string text, Character sender, ChatMessageType messageType = ChatMessageType.Private, Client client = null, string iconStyle = "")
* Explode(Vector2 pos, float range = 100, float force = 30, float damage = 30, float structureDamage = 30, float itemDamage = 30, float empStrength = 0, float ballastFloraStrength = 0)
* SpawnItem(string name, Vector2 pos, bool inventory = false, Character character = null)
* Log(string message, ServerLogMessageType type)
* Character Spawn(string name, Vector2 worldPos)
* ExecuteCommand(string command)
* OverrideTraitors(bool o)
* OverrideRespawnSub(bool o)
* AllowWifiChat(bool o)
* DispatchRespawnSub()
* RemoveItem(Item item)
* Signal CreateSignal(string value, int stepsTaken = 1, Character sender = null, Item source = null, float power = 0, float strength = 1)
* ItemPrefab GetItemPrefab(string itemNameOrId)
* AddItemPrefabToSpawnQueue(ItemPrefab itemPrefab, Vector2 position, DynValue spawned = null)
* AddItemPrefabToSpawnQueue(ItemPrefab itemPrefab, Inventory inventory, DynValue spawned = null)
* ContentPackage[] GetEnabledContentPackages()

## Random
* int Range(min, max)
* float RangeFloat(min, max)

## Timer
* float GetTime()

## Vectors
* Vector2 CreateVector2(x, y)
* Vector3 CreateVector3(x, y, z)
* Vector4 CreateVector4(x, y, z, w)
* https://docs.microsoft.com/en-us/previous-versions/windows/silverlight/dotnet-windows-silverlight/bb199660(v=xnagamestudio.35)
* https://docs.microsoft.com/en-us/previous-versions/windows/silverlight/dotnet-windows-silverlight/bb199670(v=xnagamestudio.35)
* https://docs.microsoft.com/en-us/previous-versions/windows/silverlight/dotnet-windows-silverlight/bb199679(v=xnagamestudio.35)

## Networking

## Client
## Character
## Item
## Level
## Submarine
## WayPoint
## AfflictionPrefab

# Making your mod accept that he is being disabled

Your mod will always be executed even if is it disabled, you can check if your code should be executed with the code below.

```lua
local enabledPackages = Game.GetEnabledContentPackages()
local shouldRun = false

for key, value in pairs(enabledPackages) do
    if value.Name == "MyContentPackage" then
        shouldRun = true
    end
end

if not shouldRun then
    -- make your code stop 
end
```

# Examples

```lua
Hook.Add('chatMessage', 'suicide_mod', function(msg, client)
    if msg == '!suicide' and client.Character ~= nil then
        client.Character.Kill(CauseOfDeathType.Unknown)
        Game.SendMessage(client.name .. ' killed himself!', ChatMessageType.Server)
        return true -- hide message
    end
end)
```

```lua
local characters = Player.GetAllCharacters()
local biteWoundsPrefab

for k, v in pairs(AfflictionPrefab.ListArray) do
    if v.name == "Bite wounds" then 
       biteWoundsPrefab = v 
       break
    end
end

for k, v in pairs(characters) do
   v.CharacterHealth.ApplyAffliction(v.AnimController.MainLimb, biteWoundsPrefab.Instantiate(100));
end
```

```lua
Hook.Add("itemApplyTreatment", "testItemApplyTreatment", function (item, user, character, targetlimb)
    if item.name == "Bandage" then
        local pos = character.WorldPosition
        Game.Explode(pos, 1, 500, 5000, 5000, 5000)

        Game.RemoveItem(item)
    end
end)
```

```lua
-- for example: create an item in xml named RandomComponent and add the wiring inputs/outputs trigger_random and random_out
Hook.Add("signalReceived", "signalReceivedTest", function (signal, connection)
    if connection.Item.name == "RandomComponent" and connection.Name == "trigger_random" then
        connection.Item.SendSignal(tostring(Random.Range(0, 100)), "random_out")
    end
end)
```

```lua
local discordWebHook = "your discord webhook here"

local function escapeQuotes(str)
    return str:gsub("\"", "\\\"")
end

Hook.Add("chatMessage", "discordIntegration", function (msg, client)
    local escapedName = escapeQuotes(client.name)
    local escapedMessage = escapeQuotes(msg)

    Networking.RequestPostHTTP(discordWebHook, '{\"content\": \"'..escapedMessage..'\", \"username\": \"'..escapedName..'\"}')
end)
```
