## Installation
Currently, building requires Make and g++. Compatibility has been check on Windows 10 with MinGW, Ubuntu, and OSX. After cloning repository, simply run
```shell
make
```
to build. During the build process, several tests will be run. These tests can be found in the `tests/` and `symbol table tests/` folders. The outputs will be files ending in `.out`.

## How to run Symbol Table test driver
After building, simply execute the command `./symboTest` to run the driver. It will accept input from standard input (and can be piped to) of the form:
```
  quit - Quit the program
  {    - Push a new scope
  }    - Pop current scope
  >>   - Change from variable declarations to variable usage
  <<   - Change from variable usage to variable declarations (default mode)
  DUMP - Output current symbol table to screen and symboTest.out
  [id] - Declare or reference variable (depending on current mode)
```

Line numbers and indentation will also be printed to keep track of current line number and scope level. Currently, the symbol test tests for shadowing and redeclaration, and when in "variable usage" mode, will tell you when a variable was defined (line number and scope level).

## How to  run
After building, you can run the command
```shell
./spi-c [flags] <input file>
```
With the currently supported flags:
```shell
  -h, --help       - Display help menu
  -o <output file> - Output to the given file
  -d[debug levels] - Enable debug flags for various different stages of the compiler.
                     Allowable flags include: s#, l#, p#
                     for symbol table, lexer, and parser
                     (examples: "-dl", "-dl1s4", "-dlps")
```