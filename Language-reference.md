## Code structure

The code consists from **sections** and **global commands** (outside of a section). Section starts with *header* and ends with empty line.

```
item "Key" "There is a key on the desk."       <-- this is header
  pick "You put the key in your pocket."       <-- this is section line (indentation recommended)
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
arena "You've came int the arena. The crowds are cheering."
```
- STR32 *node* unique node identifier
- STR1024 *"string"* Node description.

### var
Declares and defines a variable.
```
var answer:= 42
```
- **var** keyword
- STR32 *variable* unique variable identifier
- **:=** set operator
- INT32 *number* which is assigned as the default value to the variable.

If non-declared variable is used, no error is generated, the variable is auto-created on the first use and assigned to 0.