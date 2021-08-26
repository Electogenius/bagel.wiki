Blocks where the second digit doesn’t specify a sub-command but instead acts as a numerical argument.
# Block f
Array. Usage is too complex, might change this
# Block e
Number
## Usage
“Store the number stored in the next [argument + 1] bytes”

So `e1000f` stores 000f, which is hexadecimal for 15.

If argument > 7, “Store the number stored in the next [argument - 7] bytes but as a negative number”

# Block d
Store a string
## Usage
“Store the string in the next [argument + 1] bytes”

So `d2414243` stores “ABC” because A, B and C have hexadecimal values of 41, 42 and 43.

# Block c
Number shorthand
## Usage
Store argument + 1

So `ca` stores 11, because “a” is hex for 10, and 10 + 1 = 11