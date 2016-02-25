## Code structure

The code consists of **sections** and **global commands** (outside of a section). Section starts with *header* and ends with empty line.

```
item "Key" "There is a key on the desk."       <-- this is header
  pick "You put the key in your pocket."       <-- section line (indent recommended)
  use "You used the key... nothing happened."  <-- another section line
                                               <-- empty line (end of section)
var x:= 0                                      <-- global command
```

### Compatibility

All keywords are case-sensitive, it is recommended not to exceed 32 chars for identifiers and 1024 chars for strings. The source code should be saved in UTF-8. **Comments** are single line starting with #.

### Strings

Strings are in quotes: Multiword text mentioned to be displayed. There are two special chars in strings: | (alternative) and ~ (variable).

```
"You are normal ~age years old guy.|You feel old.|You are who you are."
```
Random part separated by | is displayed. ~age is sibstitued by variable identified as age.

## Global commands
### start
```
start "Welcome to the game. Play or die!" arena
```
- STR32 **start** keyword (must be exacty one in the game)
- STR1024 *"string"* welcome message to the game
- STR32 *node* The starting text node

### node
```
node nodeName "Node description"
```
- STR32 **node** keyword
- STR32 *nodeName* unique node identifier
- STR1024 *"string"* Node description.

**Example**
```
node arena "You've came into the arena. The crowds are cheering."
```

### var
Declares and defines a variable. For time being, variables can contain integers only.

**Syntax**
```
var varName:= number|range|anotherVar
```
- **var** keyword
- STR32 *varName* unique variable identifier
- **:=** assign operator
- INT32 *number* is an integer constant
- STR32 *range* is in format i.e. 1-6 (spaces around dash possible, pick a random number from 1 to 6 inclusive)
- STR32 *anotherVar* is another variable (copied by value)

**Example**
```
var strength := 13 - 18
```
If non-declared variable is used, no error is generated, the variable is auto-created on the first use and assigned to 0.

### property
Defines property, which is displayed next to player's options.

**Syntax**
```
property varName "show" [range]
```
- **property** keyword
- STR32 *varName* (private) variable used for the property
- STR32 *"show"* what to show next to the players options
- STR32 *range* keep the variable in that range

**example**
```
property strength "Current strength" 1-21
```
**Output:** Current strength(17)

### path
Describes path from node to node. Every path is one-way!
**Syntax**
```
path fromNode "Description" toNode [modName]
```
- STR32 *fromNode* unique node identifier; node which the player wishes to leave
- STR32 *"Description"* used as "Go" option. The first big letter is used as activating key and must be unique in node "Go" option.
- STR32 *toNode* unique node identifier; the destination of player's movement
- optional STR32 *modName* unique mod identifier; mod which is executed on the movement; there is a special mod **move** which (if exists) is executed on every move

### pick, check, use, lay
Globally used item action. Details are described in item action, except in the global form item name immediatelly follows action keyword.
**Syntax**
```
  [ [first] pick itemName [no] [(cond)] "textMod"|modName ]...
  [ [first] check itemName [(cond)] "textMod"|modName ]...
  [ [first] use itemName [on target] [(cond)] "textMod"|modName ]...
  [ [first] lay itemName [(cond)] "textMod"|modName ]...
```
- STR32 *itemName* item identifier on which the action is performed.

## section nodes
Summary syntax for nodes.
**Example**
```
nodes
  bathroom "You are in bathroom."
  hall "You are in hall."
  livingroom "You are in living room."
```
## section vars
Summary syntax for vars.
**Example**
```
vars
  strength:= 13-17
  dexterity:= 9-11
  resistance:= 12-16
```

## section properties
Summary syntax for properties.
**Example**
```
properties
  strength "Strength" 1-21
  dexterity "Dexterity" 1-21
  resistance "Resistance" 1-21
```

## section map
Summary syntax for paths.
**Example**
```
map
  room "Out" corridor wentOut
  corridor "Room" room
  corridor "Hall" hall
```

## section item
Describes an item in the game: where it is located, how it can be picked, checked, used or layed.

**Syntax**
```
item name "sign" ["appendix"]
  [ [static] location no|nodeName|player ]
  [ [first] pick [no] [(cond)] "textMod"|modName ]...
  [ [first] check [(cond)] "textMod"|modName ]...
  [ [first] use [on target] [(cond)] "textMod"|modName ]...
  [ [first] lay [(cond)] "textMod"|modName ]...
  [ pick [no]|check|use|lay boring ]...
  [ boring pick|pick no|check|use|lay [,...] ]
```
- STR32 *name* unique item identifier
- STR64 *"sign"* what is displayed to the player in item actions
- STR1024 *"appendix"* what is appended to the node description if the item lays there

### location
If location is ommited, it is placed into player's inventory.
- **static** keyword means that item is not removed from that node by picking (albeit it still can be removed by mod command *delitem*)
- **location** keyword
- **no** keyword means that item is not located anywhere (can be placed by mod command *additem*)
- STR32 *nodeName* places the item to the node
- **player** keyword places the item into player's inventory.

### check
If check is omitted, the item is not displayed as a subject to check. Besides of that, any item in the player's inventory or in the node with the player can be checked.
- **first** keyword applies the mod only on the first check
- **check** keyword
- STR512 *(cond)* mod is run only if the condition is satisfied
- STR1024 *"textMod"* a mod is created; it displays the message 
- STR32 modName a mod is associated with this action

There can be multiple check statements. The last satisfying command is used, but the cond statements, if satisfied, have higher priority and keyword **first** has even higher priority than cond.

### lay
If lay is omitted, the player can't get rid of that item (unless by mod command *delitem*). Besides of that, any item in the player's inventory can be returned in some node. The meaning of other commands is as described in check.

### pick
If pick is ommited, the item can't be picked.
- **no** keyword leaves the item in the node on pick attempt, but still runs the mod
- STR1024 *"textMod"* also places the item into player's inventory (unless **no** keyword was used)

The meaning of other commands is as described in check.

### use
If use is ommited, the item can't be used. Only items in player's inventory can be used.
- **on** keyword uses the item on some other item placed in player's inventory or in the node where the player is located.

The meaning of other commands is as described in check. The **on** priority is higher than **first** priority.

### boring
The boring section provides enables the action and provides the default *textMod* for that.

Example (summary syntax):
```
item key "Key"
  boring pick,check,use,lay
  use on doors (atnode room) unlockDoors
```
Example (per action syntax):
```
item key "Key"
  pick boring
  check boring
  use boring
  use on doors (atnode room) unlockDoors
  lay boring
```

## section mod
Mod is an action invoked by item pick, check, use or lay or by traversing node.
**Syntax**
```
mod modName
  [ [(cond)] message "description"]...
  [ [(cond)] additem nodeName itemName]...
  [ [(cond)] additem itemName]...
  [ [(cond)] delitem itemName]...
  [ [(cond)] setitem itemName "itemSign" ["itemAppendix"] ]...
  [ [(cond)] setnode nodeName "description"]...
  [ [(cond)] addpath fromNode "description" toNode]...
  [ [(cond)] delpath fromNode toNode]...
  [ [(cond)] teleport node]...
  [ [(cond)] var varName :=|+=|-=|*= value[/divider] ]...
  [ [(cond)] callmod modName]...
  [ [(cond)] skip linesCount]...
  [ [(cond)] return]
```

## Conditions
Conditions are written inline in brackets see (cond) above. Members are separated with comma, condition is satisfied if all members are satisfied.

**Syntax**
```
(
[atnode [no] nodeName] [,...]
[, hasitem [no] itemName] [,...]
[, var varName <|>|= value] [,...]
[, number%]
)
```