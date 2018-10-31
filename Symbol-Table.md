# Symbol Table

[symbol.h](https://github.com/alexander-novo/CS460Novotny/blob/master/symbol.h)  
[symbol.cpp](https://github.com/alexander-novo/CS460Novotny/blob/master/symbol.cpp)

## Implementation details
The Symbol Table is implemented as a linked structure of Scope objects with a tree framework. Each Scope object is a [balanced Binary Tree](https://github.com/alexander-novo/CS460Novotny/blob/master/binary_tree.hpp) of SymbolType objects. Each SymbolType object represents a single identifier found in the input source code, and its various properties. It contains information about the name of its identifier and the line number/scope level it was declared on. The symbol table was originally designed with a LIFO framework, however this presented difficulties when trying to reference variables later. Instead, scopes are linked together in a tree structure and while parsing, navigation is only done *up* the tree - in a similar way to LIFO.

## Important Public Member Variables
`mode` - Controls which mode (read or write) the symbol table currently is in.  
`scopeLevel` - _Read Only_. The current level of scope the symbol table is in. Global scope is 0.  

## Important Public Member Functions
`pushScope` - Adds new scope to the stack. Increments `scopeLevel`.  
`insert` - Adds new identifier to current scope.  
`find` - Finds and returns a reference to a SymbolType with a given name, if possible.  
`popScope` - Removes most recently pushed scope from the stack, if possible. Decrements `scopeLevel`.  