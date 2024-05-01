# TV Show Themed Language Lexer Documentation

## Overview
Welcome to the documentation for the Luci lexer of the TV Show-themed language. This lexer is responsible for tokenizing code written in the language, recognizing various categories of tokens.

## Token Types:
### Data Tokens
* 'NUMBER': Represents numeric literals (integers or floats).
* 'SCRIPT': Represents strings.

### Identifier Tokens
* 'CHARCHAR': Represents identifiers (variable names).
### Operation Tokens
#### Arithmetic Operations
* 'ADD' (+): Addition
* 'SUB' (-): Subtraction
* 'MULT' (*): Multiplication
* 'DIV' (/): Division
* 'ADDEQ' (+=): Addition Equals
* 'SUBEQ' (-=): Subtract Equals
* 'MULTEQ' (*=): Multiply Equals
* 'DIVEQ' (/=): Divide Equals
* 'INCR' (++): Increment
* 'DECR' (--): Decrement

#### Comparison and Logic Operation
* 'GREATER' (>): Greater than
* 'LESS' (<): Less than
* 'GREQUAL' (>=): Greater than or equal
* 'LEQUAL' (<=): Less than or equal
* 'ISNOT' (~=): Not equal to
* 'EQUALS' (=?): Equality
* 'NOT' (~): Logical NOT
* 'AND' (&): Logical AND
* 'OR' (|): Logical OR

#### Assignment & Miscellaneous
* 'ASSIGN' (<-): Assignment
* 'EOF' - End of File

### Keyword Tokens
* 'IF' : if
* 'ELIF' : else if
* 'EL' : else
* 'SCENE' : while
* 'FROM', 'TO' : for (specifically, the beginning range to the end)
* 'HANDLE' : switch
* 'EX' : case
* 'ACTION': { (beginning of code block)
* 'CUT' : } (end of code block)
* 'CREATE' : def (define a function)
* 'TARTARUS' : null
* 'TRUTH' : true
* 'LIE' : false
* 'DIE' : break
* 'RETALIATE' : return
* 'GATE' : exit