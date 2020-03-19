This tool contains all the tools for developing in hyeo-ung programming language.

## `hyeong build FILE.hyeong`

```
hyeong-build
Compiles hyeong code

USAGE:
    hyeong build [OPTIONS] <input_file>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -O, --optimize <optimize>    optimize level (0: no optimize, 1: basic optimize, 2: hard optimize [default: 2]
    -o, --output <output>        binary output file (filename by default)

ARGS:
    <input_file>    input file to compile
```

Builds FILE into binary (or exe). Extension of `FILE` has to be `.hyeong`.

### How it works?

It makes rust code with hyeong code. Then, it compiles with cargo to make binary.

## `hyeong check FILE.hyeong`

```
hyeong-check
Parse your code and check if you are right

USAGE:
    hyeong check <input_file>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <input_file>    input file to check
```

This parses the code of `FILE` and prints the result in better format. This feature can be used in checking typos.

## `hyeong debug FILE.hyeong`

```
hyeong-debug
Debug your code command by command

USAGE:
    hyeong debug [OPTIONS] <input_file>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -f, --from <from>    place to start debugging from [default: 0]

ARGS:
    <input_file>    input file to debug
```

This is the debugger for hyeong. Writing hyeong code is difficult... So, we made a debugger that has huge features. 

```
break(b)       show breakpoints
break(b) NUM   set/unset breakpoint on NUM
exit           Exit debugger
help(h)        Print this
next(n)        goto next command
state(s)       print state status
previous(p)    move to previous state
run(r)         run until breakpoint
```

These are the features for the debugger. It can be used as typing one of the commands above. All of the commands have shorten way to type except exit. Hope you use well!

## `hyeong run FILE.hyeong`

```
hyeong-run
Run hyeong code directly

USAGE:
    hyeong run [OPTIONS] <input_file>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -O, --optimize <optimize>    optimize level (0: no optimize, 1: basic optimize, 2: hard optimize) [default: 2]

ARGS:
    <input_file>    input file to run
```

This runs the hyeong code directly. It can be used when you don't want to make binary.

## `hyeong` (interpreter)

This is the hyeong interpreter. It would print stdout and stderr separately for you.

## `hyeong install` and `hyeong uninstall`

This installs (or make cargo dir) to fully operate `build` command. `build` would build the cargo project with pre-made dir. If you don't want to use `build`, you don't have to run these commands.

When uninstall, it just removes the dir.