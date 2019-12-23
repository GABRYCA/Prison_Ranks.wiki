Welcome to the PrisonRanks wiki!

For info, choose one of the following

### Commands:
*   ## Rankup:
Command needed to **rankup**
*   ## Prestige:
Command needed to **prestige**
*   ## AddRank:
Command needed to add a rank to the config, the usage it's /addrank <Rank> <Prefix> <Price>
*   ## AddRankupCommand:
Command needed to add a command to execute when the player rankup to that rank, the usage it's /addrankupcommand <Rank> <Command>
*   ## AddPrestige:
Command needed to add a prestige to the config, the usage it's /addprestige <Prestige> <Prefix> <Price>
*   ## AddPrestigeCommand:
Command needed to add a command to execute when the player prestige to that prestige, the usage it's
/addprestigecommand <Prestige> <Command>
*   ## DelRank:
Command needed to delete a rank from the config, the usage it's /delrank <Rank>
*   ## DelRankupCommand: Added in 0.2
Command needed to delete a rankup command from a rank, the usage it's a bit more complicated than others commands, but here's how to use it:
First step, do the command /delrankupcommand RankName to see a list of commands of the rank with their ID, it should look like this:
[1 <--ID] <command>
[2 <--ID] <command>
Now, if you want to delete the first command, do /delrankupcommand RankName <1>, instead for the second /delrankupcommand RankName <2>, just replace the number with the ID in the [x].
*   ## DelPrestige:
Command needed to delete a Prestige from the config, the usage it's /delprestige <Prestige>
*   ## DelPrestigeCommand: > Added in 0.2
Command needed to delete a prestige command from a prestige, the usage it's a bit more complicated than others commands, but here's how to use it:
First step, do the command /delprestigecommand prestige to see a list of commands of the rank with their ID, it should look like this:
[1 <--ID] <command>
[2 <--ID] <command>
Now, if you want to delete the first command, do /delprestigecommand prestige <1>, instead for the second /delprestigecommand prestige <2>, just replace the number with the ID in the [x].
*   ## ChangeRankPrefix: 
Command needed to change a rank prefix, the usage it's /changerankprefix <Rank> <NewPrefix>
*   ## ChangeRankPrice: 
Command needed to change a rank price, the usage it's /changerankprice <Rank> <NewPrice>
*   ## ChangePrestigePrefix:
Command needed to change a prestige prefix, the usage it's /changeprestigeprefix <Rank> <NewPrefix>
*   ## ChangePrestigePrice:
Command needed to change a prestige price, the usage it's /changeprestigeprice <Rank> <NewPrice>
*   ## Ranks:
Command needed to open the GUI showing the list of ranks, the usage it's /ranks
*   ## Prestiges:
Command needed to open the GUI showing the list of prestiges, the usage it's /prestiges
*   ## ResetPlayerPrestige: > Added in 0.2
Command needed to reset a player prestige to the default one, usage: /resetplayerprestige <Name>, WARNING! IT COULDN'T WORK SOMETIMES
*   ## ResetPlayerRank: > Added in 0.2
Command needed to reset a player rank to the default one, usage: /ResetPlayerRank <Name>, WARNING! IT COULDN'T WORK SOMETIMES
*   ## ChangePlayerPrestige: > Added in 0.2
Command needed to change a player prestige to another, usage: /changeplayerprestige <PlayerName> <RankNumber>, WARNING! IT COULDN'T WORK SOMETIMES
*   ## ChangePlayerRank: > Added in 0.2
Command needed to change a player rank to another, usage: /ChangePlayerRank <PlayerName> <RankNumber>, WARNING! IT COULDN'T WORK SOMETIMES
*   ## PrestigeInfo: > Added in 0.3
Command needed to see info about a prestige, usage /prestigeinfo <Prestige>
*   ## RankInfo: > Added in 0.3
Command needed to see info about a rank, usage /rankinfo <Rank>
*   ## AddMultiplier: > Added in 0.3
Add a multiplier to a prestige, usage /AddMultiplier <Prestige> <Multiplier>, what's a multiplier? A multiplier it's that "added price" to a rank, normally on many servers, after you did a prestige the next ranks will be more expensive than before the prestige, the extra price it's the multiple.
*   ## DelMultiplier: > Added in 0.3
Remove a multiplier from a prestige, usage /DelMultiplier <Prestige>
*   ## RanksManager: > TO DO

### Config parameters:
*  `Settings:` 
*    `Prestiges-enabled: true` By default on true, you can set it to false to disable prestiges
*    `Fireworks-rankup: true` > TO DO
*    `Ranks-GUI-Permission: false` Set it to TRUE to Enable the permission to open the GUI /ranks, by default it's FALSE so you don't need any permission to open it
*    `Prestiges-GUI-Permission: false` Set it to TRUE to Enable the permission to open the GUI /prestiges, by default it's FALSE so you don't need any permission to open it
*    `Default-Rank-Material: "TRIPWIRE_HOOK"` Change the material of a reached rank in the GUI
*    `Default-Prestige-Material: "TRIPWIRE_HOOK"` Change the material of a reached prestige in the GUI
*    `Default-NotReachedRank-Material: "REDSTONE_BLOCK"` Change the material of an unreached rank in the GUI
*    `Default-NotReachedPrestige-Material: "REDSTONE_BLOCK"` Change the material of an unreached prestige in the GUI
*    `Rankup-Broadcast: true` Enable or disable the broadcast message to all the server when a player rankup, by default it's true
*    `Prestige-Broadcast: true` Enable or disable the broadcast message to all the server when a player prestige, by default it's true

### Permissions:
* Permission for /Ranks (can be enabled or disabled in the config, by default it's false Ranks-GUI-Permission: false): "PrisonRanks.Ranks"
* Permission for /Prestiges (Can be enabled or disabled in the config, by default it's false   Prestiges-GUI-Permission: false): "PrisonRanks.Prestiges"
* Admin-Management: "PrisonRanks.Admin"