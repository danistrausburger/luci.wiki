# Welcome to our Luci Parser!

## What it Does:
Our parser works in collaboration with our lexer, which tokenizes user input to then be processed. This user input is compliant with the custom syntax found within the Luci project. Well-known programming staples, such as while and if, are incorporated with our custom-designed keywords. In addition to keywords, our project can process arithmetic, comparison, and logical operations. To understand more about the custom syntax, visit the Luci Lexer page, which has a complete list of tokens, keywords, and all the syntax specifics of our project.

The parser specifically takes in the tokenized user input and generates an Abstract Syntax Tree (AST) out of it. This tree is then returned to the user, showing the now-processed tokens.

This parser is meant to eventually be used for implementation, to make Luci into a functioning programming language.

# Basic Syntax

## Assignments and Expressions
### Variable Assignments
Assigns a value to a variable.
Syntax: `variable_name <- expression`
<br>Example: `x <- 0`

### Arithmetic Expressions
Performs arithmetic operations.
Syntax: `expression *operator* expression`
<br>Examples: `x + 2`
<br> `y * (3 - x)`

### Comparison Expressions
Compares values.
Syntax: `expression *comparison* expression`
<br>Examples: `x < 5`
<br>`y <= x`

### Logic Expressions
Compares expressions.
Syntax: `expression *logic* expression`
<br>Examples: `(x < 6) & (y =? 8)`

### Grouping
Groups expressions for precedence.
Syntax: `(expression)`
<br>Example: `(x + 2) * 3`

## Conditional Statements
### If-elif-el Declarations
Controls program flow based on conditions.
Syntax: `if (expression) action statement cut`
<br>`if (expression) action statement cut elif (expression) action statement cut ...`
<br>`if (expression) action statement cut el action statement cut`
<br>Example: `if (x < 5) action x <- 5 cut elif (x < 7) action x <- 7 cut el action x <- 0 cut`

### Deal-Ex Declarations
Controls program flow based on conditions.
Syntax: `deal (expression) action ex action statement cut cut`
<br>`deal (expression) action ex action statement cut ex action statement cut... cut`
<br>Example: `deal (x) action ex 5 action x <- x++ cut cut`

## Loop Statements
### Scene Declarations
Executes a block of code repeatedly while a condition is true.
Syntax: `scene(expression) action statement cut`
<br>Example: `scene(x < 5) action x <- x++ cut`

### From-to Declarations
Iterates over a range of values.
Syntax: `from (expression) to (expression) action statement cut`
<br>Example: `from x to 5 action x <- x++ cut`