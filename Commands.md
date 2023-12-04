# ZNPCsPlus Commands

This page provides a comprehensive list of commands available in ZNPCsPlus, along with detailed explanations and examples for each command.

## Basic Commands

### `/npc create <id> <type>`

Creates a NPC with the specified ID and type. The `id` parameter is a unique identifier for the NPC, and the `type` parameter determines the type of the NPC. List of [All NPC Types](NPCTypes)

**Examples:**
- `/npc create my_npc zombie`
- `/npc create npc1 player`
- `/npc create shop_npc villager`

### `/npc delete <id>`

Deletes the NPC with the specified ID. This command permanently removes the specified NPC from the world.

**Example:**
- `/npc delete my_npc`
- `/npc delete npc1`

### `/npc changeid <old> <new>`

Changes the ID of an existing NPC. This command allows you to update the identifier of an NPC.

**Example:**
- `/npc changeid old_npc new_npc`
- `/npc changeid villager_npc trader_npc`

### `/npc toggle <id>`

Toggles the state of an NPC, making it visible or invisible. This command switches the NPC's visibility between being active and inactive.

**Example:**
- `/npc toggle my_npc`
- `/npc toggle npc1`

### `/npc list`

Lists all existing NPCs.

### `/npc type <id> <type>`

Changes the type of an NPC. List of [All NPC Types](NPCTypes)

**Example:**
- `/npc type my_npc skeleton`
- `/npc type npc1 cow`

## Location and Movement Commands

### `/npc near <distance>`

Lists NPCs within a specified distance. This command shows a list of NPCs located within the specified range from the player.

**Example:**
- `/npc near 10`
- `/npc near 5`

### `/npc center <id>`

Moves the NPC to the center of the block in the X and Z axes without changing its elevation

**Example:**
- `/npc center my_npc`
- `/npc center npc1`

### `/npc lookatme <id>`

Makes the NPC look at the player. This command adjusts the NPC's orientation to face the player.

**Example:**
- `/npc lookatme my_npc`
- `/npc lookatme npc1`

### `/npc setlocation <id> <x> <y> <z>`

Sets the location of an NPC. This command allows you to specify the exact coordinates (x, y, z) where the NPC should be placed.

**Example:**
- `/npc setlocation my_npc 100 64 200`
- `/npc setlocation npc1 50.5 70 -30.5`

### `/npc setrotation <id> <yaw> <pitch>`

Sets the rotation of an NPC. This command adjusts the yaw and pitch angles of the specified NPC.

**Example:**
- `/npc setrotation my_npc 180 45`
- `/npc setrotation npc1 90 0`

Adjusting rotation can be useful for directing the NPC's orientation within the game.

### `/npc move <id>`

Moves the NPC to the player's location.

**Example:**
- `/npc move my_npc`
- `/npc move npc1`

### `/npc teleport <id>`

Teleports the player to the location of the specified NPC.

**Example:**
- `/npc teleport my_npc`
- `/npc teleport npc1`

## Skin Command

### `/npc skin <id> <type> <args>`

Changes the skin of an NPC. This command allows you to customize the appearance of the specified NPC with different skin types and additional arguments.

There are four types of skins available for the `/npc skin` command:

1) **Static:**
   - Used to set the skin using a player's username.
   - The skin remains unchanged even if the player changes their skin.
   - Placeholders are not allowed.
   - Example: `/npc skin my_npc static D3v1s0m`

2) **Dynamic:**
   - Used to set the skin using a player's username.
   - The skin updates according to the input.
   - Placeholders are allowed; it updates if the player changes their skin or based on a specified placeholder.
   - Example: `/npc skin my_npc dynamic Notch`
   - Example: `/npc skin my_npc dynamic %player_name%`

3) **Mirror:**
   - Makes the NPC have the same skin as the player viewing it.
   - For each player, it shows their own skin.
   - Example: `/npc skin my_npc mirror`

4) **URL:**
   - Sets the skin using the URL of the skin file.
   - Two skin variants available: Classic (4-pixel skin) and Slim (3-pixel skin or Alex slim).
   - Example: `/npc skin my_npc url classic http://textures.minecraft.net/texture/5d6f51d459e743fc87cf61f1ca6d312e46270847c5ce293a0744be3e73d26751`
   - Example: `/npc skin my_npc url slim https://imgur.com/VZ8Yo58`

## Other Commands (Wiki WIP)

- `/npc property help`
- `/npc holo help`
- `/npc action help`
- `/npc storage help`