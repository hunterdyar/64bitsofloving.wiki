Welcome to the 64bitsofloving wiki!

- [Syntax](https://github.com/hunterdyar/64bitsofloving/wiki/Syntax-Overview)

# What is this?

64 Bits of Loving is an [esolang](https://en.wikipedia.org/wiki/Esoteric_programming_language) designed for twiddling bits. It's designed for solving fun coding challenges in ways that get programmers to think hard more about memory.

It has two significant limitations. There are only 64 bits of heap memory, and there is no stack. Instead of a stack, just a single 16 bit register is used by the interpreter. No frames. Procedures are just repeatable blocks of code, they can't take arguments or return data.

There is still some hand-holding. Jumps (if, loops, procedures) are handled for you without using this memory, and the interpreter knows if a pointer or a direct value is being stored in the register. Calls to built-in functions can have multiple arguments.


# Who is this for?
This language was written primarily for fun, by a [professor](http://hdyar.com) who has been thinking about new ways to help students think about different parts of programming in different ways. While imagined as a learning tool, it's more about the joy of solving challenges with novel constraints.

# How do I start?
First, check out the [Syntax](https://github.com/hunterdyar/64bitsofloving/wiki/Syntax-Overview) and play with the sandbox on the site. Then, pick a challenge or try to draw an image. 