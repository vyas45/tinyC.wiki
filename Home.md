Welcome to the tinyC wiki!
==========================

The idea of the project is to build a C interpreter. This is going to be based of a bunch of online references. The rationale to build a simple interpreter is to try out making a compiler(interpreter). The only major difference in the way a full-fledged compiler would differ is that the compiler has a dedicated code-gen phase. For this exercise we are going to have a Lexer + Parser + VM (with assembly instructions)

Phases of the interpreter:
==========================

A compiler has three main phases:
1. Lexical Analysis: converts source strings into internal token stream.
2. Parsing: consumes token stream and constructs syntax tree.
3. Code Generation: walk through the syntax tree and generate code for target platform.

For the interpreter we  will have a:

1. Lexer 
2. Parser
3. VM and instruction set (this replaces the actual target platform)