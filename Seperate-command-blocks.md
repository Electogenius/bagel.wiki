Blocks containing separate commands.
# Block 0
For tape-related commands and simple arithmetic operations

```
00: Reserved for later use
01: Move pointer right
02: Move pointer left
03: Reset; Set cell value to 0
04: Set cell value to pointer index
05: increment by 1
06: decrement by 1
07: Purpose unknown, modifies source code in some way

08: adds current cell value to previous cell's value, clears and moves to previous cell
09: adds current cell value to previous cell's value, clears and moves to previous cell
```
# Block 1
For number-related operations
# Block 2
For string modifying commands
# Blocks 3
For array-related commands
# Blocks 4
Extension of block 0