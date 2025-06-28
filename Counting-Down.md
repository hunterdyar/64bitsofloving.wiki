This challenge is a simple introduction to a few basic elements of the language, assuming the user is coming from familiarity with other languages.

## Required Elements
In 64BOL, there is more than one "print" command:
- `printint` or pi will print unsigned integers
- `printchar` or `pc` will print values as utf-8/ascii encoded characters
- `printbin` or `pb` will print the binary value out as 1's and 0's

To call a command, we type the commands name, then a period, then a comma seperated list of arguments. 

`pi.72` will print out "72".
`pc.72` will print out "H".
`pb.72` will print out "0000000001001000"

The challenge is to use the 'printint' command to print the numbers 9 through 0 in that order.

## Naive Solution

```
pi.9
pi.8
pi.7
pi.6
pi.5
pi.4
pi.3
pi.2
pi.1
pi.0
```

This works, but it is too many bytes (individual characters including whitespace) and too many tokens (pieces of code).

How can we shrink it?

## While and For Loops

The construction of while and for loops are very similar.

You type the keyword (`while` or `w`, `for` or `f`), then a period, an argument, a colon, some code, and then a semicolon.
Basically, we replace () from "normal" function calls with the dot syntax (while(x) becomes while.x, and we replace {}'s with :;'s.

`while(foo){ bar }` becomes `while.foo: bar ;`

A while loop will keep executing the code in 'bar' until the argument ('foo') is zero.

A for loop is a while loop that automatically decrements the argument after each execution. It's the same as this while loop, but you don't have to write "--a8" at the end.

```
a8 = 11
while.a8:
pc.'*'
--a8
;
```

Step away from this document and go try to solve the challenge!

## Hunter's Solution

<details>
<summary>Reveal Solution 1 (21 bytes, 9 tokens)</summary>
<code>a8=10w.a8:--a8 pi.a8;</code>
</details>

<details>
<summary>Reveal Solution 2 (20 bytes, 10 tokens)</summary>
<code>a8=9 f.a8:pi.a8;pi.0</code>
</details>

