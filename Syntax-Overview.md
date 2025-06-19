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
# Assignment and Declaration
Assignment (=) and variable declaration (:=) are two different operators.

Assignment copies the data from the right side to the left side. If the right side is longer (more bits) than the left, the higher-end bits will be ignored. If the left side is longer, the the extra bits on the left will not be changed.

Variables can be re-declared.

We need to declare variables to pointers before they can be used
```
a := [0:8]
a = 42
b = 200
```
will give us an error: unknown variable 'b'.

```
a4 = 4
b4 = 2
a8 = b4
```
Here, the resulting program will a8 not equal 2. Only the first four bits of a8 were changed to the value in b4.

## Preexisting Variables
The following variables have already been defined:
```
a64
a32, b32
a16, b16, c16, d16
a8, b8, c8, d8, e8, f8, g8, h8
a4, b4, c4, d4, e4, f4, g4, h4, i4, k4, l4, m4, n4, o4, p4, q4
```

The number is the length. The letter is the position, in multiples of the length. (b32 is the second 32 bits, starting at 32. b4 is the second 4 bits, starting at 4).

They can be overwritten (re-declared) like any other variable.

In practice, it's normal to rely heavily on these preexisting pointers. Common use for declaring ones own variables is for readability/clarity, where it can save a few bytes, or for 1-bit boolean/flag style variables.

# Unary Operators
Unary operators are left-hand-sided. (So `++a8`, not a8++ as in c-inspired languages)

- `~` negates. All bits flip from positive to negative.
- `++` increments by one. Values treated as unsigned integers. Wraps from all 1's to 0.
- `--` decrements by one. Values treated as unsigned integers. Wraps from 0 to all 1's.

# Binary Operators
Binary operators are better thought of as "binary-assignment". A '+' here is like a '+=' in other languages, where the left value is also set to the result of the operation.

[left] operator [right]

> Bits are laid out right-to-left, with the lowest value on the right (think like numbers, not like letters)

- `>>` shifts [right] bits right (inserts a zero on the left most, discards the right most)
- `<<` shifts [right] bits left (inserts a zero on the right most, discards the left most)
- `>>>` cycles [right] bits to the right (also called a rotate)
- `<<<` cycles [right] bits to the left (also called a rotate)
- `+` adds [left] and [right] as unsigned integers
- `&` bitwise and. For any bit, true if both [right] and [left] bits at that position are true, or both are false.
- `|` bitwise or. For any bit, true if either or both [right] and [left] bits at that position are true.
- `^` bitwise exclusive or. For any bit, true if either the [left] or the [right] bit at that position are true, but not both.

# Control Flow
Control Flow is done with the 'block call' syntax (dot-colon-semicolon), which looks like this: `[identifier].[operands]:[statement];`
Operands are a comma separated list of at least one expression, and statements are just any valid code. They can be nested.

- if runs the statements if the expression is non-zero
- ifz runs the statements if the expression is zero
- while runs the expression if the expression is non-zero, repeating. (shorthand 'w')
- for runs the expression if the expression is non-zero, while also calling "decrement" on the expression each time. (shorthand 'f')

```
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
