## Welcome to the FlareLang wiki!
FlareLang is a general purpose, object-oriented, statically-typed fast programming language that has a beautiful simple syntax and can be compiled or interpreted (yes, both are possible, you will understand why soon).

FlareLang compiles programs in a 4-step process, your source code becomes Flare Bytecode that you can directly interpret with no issues or if you want to compile it you it converts this bytecode to another simplified bytecode where all type error checks, possible runtime issues, potentially unsafe code and a much more comprehensive code is formed after which this simplified bytecode becomes into assembly syntax (or transpiled to other common languages) and then the assembler makes the executable.
What this means is that Flare can be compiled to an executable, interpreted directly, transpiled to other languages or for other purposes. (potentially web development)

FlareLang is currently in the very early stage and will require a lot of work to be stable, for now the interpreter is high priority to get the syntax to bytecode setup.
It is also planned to write FlareLang in C# too besides the primary C++ target.

The syntax is quite easy and intuitive with each part of it being taken from the best looking syntax of other languages. One major difference is the custom pre-process keywords that are required at top of each file. A very nice feature to execute flare code within source code is also there similar to the `exec()` function found in python.

There are a few downsides to FlareLang due to the way it is built, like:
* No pointers, low level stuff (until I know how to add that)
* No realistic way to interact with assembly (not planned right now)
* Quite a limited standard library (just the bare minimum)
* Lot of features you get with compiled languages are cut down (due to interpreted being an option, again might change)
* It's just me making it so its gonna take a long while.