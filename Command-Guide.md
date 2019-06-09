By default, LAS comes with 31 commands. Each command has their own **Permission Node** required to run it. This guide will tell you: 
- The command name/args
- What it does
- The permission node required to run it
- An example on how to use it
- Any aliases
All the commands are sorted in their modules.

Module Index:
- [Chat](https://github.com/Livaco/LAS/wiki/Command-Guide#chat)
- [DarkRP](https://github.com/Livaco/LAS/wiki/Command-Guide#darkrp)
- [Groups](https://github.com/Livaco/LAS/wiki/Command-Guide#groups)
- [Misc](https://github.com/Livaco/LAS/wiki/Command-Guide#misc)
- [Punishment](https://github.com/Livaco/LAS/wiki/Command-Guide#punishment)
- [Teleport](https://github.com/Livaco/LAS/wiki/Command-Guide#Teleport)
- [Utilities](https://github.com/Livaco/LAS/wiki/Command-Guide#utilities)


# Chat
### Mute
- Usage: !mute <player>
- Aliases: None
- Permission Node: las.chat.mute 
- Description: Mutes a player, so they cannot speak in chat.
- Example: !mute Livaco

### Unmute
- Usage: !unmute <player>
- Aliases: None
- Permission Node: las.chat.unmute 
- Description: Unutes a player, so if they were previously muted, they are no longer.
- Example: !unmute Livaco

### Gag
- Usage: !gag <player>
- Aliases: None
- Permission Node: las.chat.gag 
- Description: Gags a player, so they cannot Voice Chat.
- Example: !gag Livaco

### Ungag
- Usage: !ungag <player>
- Aliases: None
- Permission Node: las.chat.ungag 
- Description: Ungags a player, so if they were previously gagged, they are no longer.
- Example: !ungag Livaco

### Admin Chat
- Usage: @ {message}
- Aliases: None
- Permission Node: las.chat.adminchat. To see admin chat is las.chat.viewadminchat
- Description: Speaks into the Admin Chat.
- Example: @ HELP! RDM! AJFOJFEJIFEFJWEUIOGOPIVPO:HGORU


# DarkRP 

### Wallet
- Usage: !wallet <player> <arthmetic operator)
- Aliases: !setmoney
- Permission Node: las.darkrp.wallet
- Description: Sets a players DarkRP wallet to the specified value, or performs the + or - operation specified.
- Example: !wallet Livaco -750

### Set Name
- Usage: !setname <player> <new name>
- Aliases: !setalias, !setrpname
- Permission Node: las.darkrp.setname
- Description: Sets a players DarkRP name to the specified name.
- Example: !setname Livaco SomeGuyWhoCantCode


# Groups 

### Set Group
- Usage: !setgroup <player> <new group>
- Aliases: !setaccess
- Permission Node: las.groups.setgroup 
- Description: Sets a players Usergroup.
- Example: !setgroup AbusingAdmin user

### Get Group
- Usage: !getgroup <player>
- Aliases: !getaccess
- Permission Node: las.groups.getgroup 
- Description: Gets a players usergroup.
- Example: !getgroup Livaco


# Misc

### Cloak
- Usage: !cloak <player>
- Aliases: !hide
- Permission Node: las.misc.cloak 
- Description: Cloaks a player so they are hidden.
- Example: !cloak Livaco

### Un Cloak
- Usage: !uncloak <player>
- Aliases: None
- Permission Node: las.misc.uncloak 
- Description: Uncloaks a player so they are no longer hidden.
- Example: !uncloak Livaco

### Freeze
- Usage: !freeze <player>
- Aliases: None
- Permission Node: las.misc.freeze
- Description: Freezes a player so they cannot move.
- Example: !freeze Livaco

### Un Freeze
- Usage: !unfreeze <player>
- Aliases: None
- Permission Node: las.misc.unfreeze 
- Description: Unfreezes a player so they can move.
- Example: !unfreeze Livaco

### Clear Decals
- Usage: !cleardecals <player>
- Aliases: !hide
- Permission Node: las.misc.cleardecals 
- Description: Clears all decals on the map for all users. (Decals are blood, gunshots, ect.).
- Example: !cleardecals 

### SteamID
- Usage: !steamid <player>
- Aliases: None
- Permission Node: las.misc.steamid 
- Description: Gives you a players SteamID.
- Example: !steamid Livaco


# Punishment 

### Kick
- Usage: !kick <player> <reason>
- Aliases: None
- Permission Node: las.punishment.kick
- Description: Kicks the player from the server.
- Example: !kick Livaco Swore on our family friendly christian sever.

### Ban
- Usage: !ban <player> <time> <reason>
- Aliases: None
- Permission Node: las.punishment.ban
- Description: Bans the player from the server with a specific time.
- Example: !ban Livaco 5w DDOS Threats & Mass RDM.

### Unban
- Usage: !unban <steamid>
- Aliases: None
- Permission Node: las.punishment.unban
- Description: Unbans a banned player.
- Example: !unban STEAM_0:1:80376292


# Teleport 

### Goto 
- Usage: !goto <player>
- Aliases: None
- Permission Node: las.teleport.goto 
- Description: Teleports you to a player.
- Example: !goto Livaco

### Bring 
- Usage: !bring <player>
- Aliases: None
- Permission Node: las.teleport.bring 
- Description: Brings a player to you.
- Example: !bring Livaco

### Return 
- Usage: !return <player>
- Aliases: None
- Permission Node: las.teleport.return 
- Description: Returns a player to their original place.
- Example: !return Livaco


# Utilities 

### Health
- Usage: !health <player> <arthmetic operator>
- Aliases: !hp
- Permission Node: las.utils.hp 
- Description: Sets a players health to the specified value, or performs the + or - operation.
- Example: !health Livaco -50

### Armor
- Usage: !armor <player> <arthmetic operator>
- Aliases: None
- Permission Node: las.utils.armor 
- Description: Sets a players armor to the specified value, or performs the + or - operation.
- Example: !armor Livaco 100

### Strip
- Usage: !strip <player>
- Aliases: None
- Permission Node: las.utils.strip 
- Description: Strips a player of their weapons.
- Example: !strip Livaco

### Respawn
- Usage: !respawn <player>
- Aliases: None
- Permission Node: las.utils.respawn 
- Description: Respawns a player.
- Example: !respawn Livaco




If i've missed a command, tell me. Thanks!