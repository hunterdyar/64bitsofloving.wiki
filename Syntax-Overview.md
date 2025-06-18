64BitsOfLove is a simple language, built around it's constraints.

There are some differences from normal languages.

- There are no functions, or local variables. Procedures are a convenient way to name and then repeat some instructions.
- All variables are pointers, they just refer to a range in the 'heap'.
- Literals are just operations that set the working area to a value.
- There are no types, or type inference. Operators contain the context for manipulating types. For example, "printint/pi" is the command to print a value as an unsigned integer, and "printchar/pc" is the command to print it as it's ASCII/UTF-8 representation.

# Whitespace

Generally, white-space is ignored. It separates the end of tokens (12 is different from 1 2) but otherwise, all programs can run the same on one line with no spaces. This is generally done to lower the byte-count ... after writing a program that works.

# Expressions and Statements
Expressions can be treated as a value. After they are stepped over, they set the working area to a value, which is then read.

Statements do not modify the working value.

---
# Ranges/Pointers
The term range and pointer are used interchangably, but we will stick with 'pointer' here. Range (refers to the syntactic item (thing you type)) and Pointer refers to the runtime item (information about a bit contiguous slice in memory).

`[ index : length ]` - [open squarebracket] [expression] [colon] [expression] [close squarebracket]
Ranges can be nested and can consist of arbitrarily complex expressions. The first value refers to the bit location, the second to the length of bits starting at that one. [0:8] refers to the first 8 bits, [8:8] is the next 8. [0:0] is a valid but useless pointer, and [0:64] refers to the entire heap of memory.

---
# Assignment
There are two types of assignment. 

Assigning a range to a name, and assigning a value to a name. A value must be declared/initialized by being set to a name first.

```
a = [16:8]
a = 42
```
will set the 8 bits starting at position 16 to the 42.
while
```
a = 42
```
on it's own will fail. a doesn't refer to a pointer (yet), so it can't be assigned a value.

## Existing Variables
The following variables have already been defined:
```
a64
a32, b32
a16, b16, c16, d16
a8, b8, c8, d8, e8, f8, g8, h8
a4, b4, c4, d4, e4, f4, g4, h4, i4, k4, l4, m4, n4, o4, p4, q4
x
```

The number is the length. The letter is the position, in multiples of the length. (b32 is the second 32 bits, starting at 32. b4 is the second 4 bits, starting at 4).

# Unary Operators
Unary operators are left-hand-sided. (So `++a8`, not a8++ as in c-inspired languages)

- `~` negates. 
- `++` increments by one.
- `--` decrements by one.

# Binary Operators
Binary is better thought of as "binary-assignment". a '+' here is like a '+=' in other languages, where the left value is also set to the result of the operation.

bits are laid out right-to-left, with the lowest value on the right (think like numbers, not like letters)

- `>>` shifts [right] bits right (inserts a zero on the left most, discards the right most)
- `<<` shifts [right] bits left (inserts a zero on the right most, discards the left most)
- `>>>` cycles [right] bits to the right (also called a rotate)
- `<<<` cycles [right] bits to the left (also called a rotate)
- `+` adds [left] and [right] as unsigned integers
- `&` bitwise and. For any bit, true if both of the bits at that position are true, or both are false.
- `|` bitwise or. For any bit, true if either or both of the bits at that position are true.
- `^` bitwise exclusive or. For any bit, true if either of the bits at that position are true, but not both.

# Control Flow
Control Flow is done with the 'block call' syntax (dot colon semicolon), which looks like this: `[identifier].[operands]:[statement];`
Operands are a comma separated list of at least one expression, and statements are just any valid code.

- if runs the statements if the expression is non-zero
- ifz runs the statements if the expression is zero
- while runs the expression if the expression is non-zero, repeating. (shorthand 'w')
- for runs the expression if the expression is non-zero, while also calling "decrement" on the expression each time. (shorthand 'f')

```
a8 = 3
if.a8:
printint.a8
;
```
is a basic if statement.

The following while loop
```
a8 = 9
while.a8:
printint.a8
--a8
;
```
is the same as the following for loop
```
a8 = 9
for.a8:
printint.a8
;
```
