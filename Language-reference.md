## Code structure

The code consists from **section** and **global commands** (outside of a section). Section starts with *header* and ends with empty line.

```
item "Key" "There is a key on the desk."       <-- this is header
  pick "You put the key in your pocket."       <-- this is section line (indentation recommended)
  use "You used the key... nothing happened."  <-- another section line
                                               <-- empty line (end of section)
var x:= 0                                      <-- global command