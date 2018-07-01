# Enhancements Commands and Permissions

## Table of contents
* [Commands and Permissions - Custom kits](https://github.com/Plajer-Lair/Village_Defense/wiki/Enhancements-Commands-And-Permissions#commands-and-permissions---custom-kits-module)
* [Commands and Permissions - Achievements](https://github.com/Plajer-Lair/Village_Defense/wiki/Enhancements-Commands-And-Permissions#commands-and-permissions---achievements-module)

## Commands and Permissions - custom kits module
`[required argument] (optional argument)`

💡 **You can use `villagedefense.customkits.*` permission to give all commands permission**

| Command                                              | Permission                                   | Description                                                                                               |
|------------------------------------------------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| /vdck create [kit]                                   | villagedefense.customkits.command.create     | Create new custom kit                                                                                     |
| /vdck edit [kit]                                     | villagedefense.customkits.command.edit       | Edit already existing custom kit                                                                          |
| /vdck delete [kit]                                   | villagedefense.customkits.command.delete     | Delete existing custom kit                                                                                |
| /vdck list                                           | villagedefense.customkits.command.list       | Open inventory will all loaded custom kits                                                                |
| /vdck reload                                         | villagedefense.customkits.command.reload     | Reload configuration and re-register custom kits to update them                                           |
| /vdck potiongen [potion type] [duration] [amplifier] | villagedefense.customkts.command.potiongen   | Create custom potion effect for kits **(effects will be applied to player not given into his inventory)** |
| /vdck mobgen [iron_golem/wolf] [amount of mobs]      | villagedefense.customkits.command.mobgen     | Create custom mobs for kits **(they will be spawned at the start/per wave)**                              |
| /vdck commandgen [player/console] [command]          | villagedefense.customkits.command.commandgen | Create command for kits **(%player% placeholder supported)**                                              |

## Commands and Permissions - achievements module
`[required argument] (optional argument)`

| Command       | Permission                                 | Description                         |
|---------------|--------------------------------------------|-------------------------------------|
| /vdach list   | none                                       | Shows list of unlocked achievements |
| /vdach reload | villagedefense.achievements.command.reload | Reloads achievements configuration  |