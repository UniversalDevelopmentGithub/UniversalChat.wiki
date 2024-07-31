# Customizing Your Chat Format

To customize your chat format in the UniversalChat plugin, follow the instructions below. This guide will help you modify the chat appearance according to your preferences using the provided color codes.

## Accessing the Chat Design File

1. Navigate to your plugins folder.
2. Open the `UniversalChat` folder.
3. Locate and open the `ChatDesign.yml` file.

## Default Configuration

By default, the `ChatDesign.yml` file includes the following configurations:

```yaml
ChatFormat:
  default: <bold>[PLAYER] ?playername >> <reset><white>?playermessage
  example-rank: <bold><blue>[EXAMPLE-RANK] ?playername >> <reset>?playermessage

Messages:
  JoinServer: <bold>[+] ?playername
  LeaveServer: <bold>[-] ?playername

Other:
  cfg-version: 1
```
* ?playername: This placeholder will be replaced with the player's actual name.
* ?playermessage: This placeholder will be replaced with the chat message sent by the player.
* Use <reset> to revert to default styles and apply new ones.

```
- <black>: Black
- <dark_blue>: Dark Blue
- <dark_green>: Dark Green
- <dark_aqua>: Dark Aqua
- <dark_red>: Dark Red
- <dark_purple>: Dark Purple
- <gold>: Gold
- <gray>: Gray
- <dark_gray>: Dark Gray
- <blue>: Blue
- <green>: Green
- <aqua>: Aqua
- <red>: Red
- <light_purple>: Light Purple
- <yellow>: Yellow
- <white>: White
- <bold>: Bold Text
- <reset>: Reset Style
```
# Examples

Changing the chat message for the "default" rank:
```
ChatFormat:
  default: <bold><green>[PLAYER] ?playername >> <reset><aqua>?playermessage
```

Changing the join and leave server messages:
```
Messages:
  JoinServer: <bold><gold>[+] ?playername
  LeaveServer: <bold><red>[-] ?playername

```