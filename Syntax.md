# Welcome to the syntax for our Luci Language!

## Purpose:
This page serves as guide for users to understand the structure of the Luci Language. Here, we will provide the syntax for each feature of our language as well as examples.

## Assignments and Expressions
### Variable Assignments
Assigns a value to a variable.
<br>Syntax: `variable_name <- expression`
<br>Examples: `x <- 0`
<br> `x++`

### Unary Expressions
Negative numbers.
<br>Syntax: `-number`
<br>Example: `-3`

### Scripts
String data types.
<br>Syntax: `string <- "expression"`
<br>Example: `var_name <- "This is a string.`

### Arithmetic Expressions
Performs arithmetic operations.
<br>Examples: `x + 2`
<br> `y * (3 - x)`

### Comparison Expressions
Compares values.
<br>Examples: `x < 5`
<br>`y <= x`

### Logic Expressions
Compares expressions.
<br>Syntax: `expression *logic* expression`
<br>Examples: `(x < 6) & (y =? 8)`

### Grouping
Groups expressions for precedence.
<br>Syntax: `(expression)`
<br>Example: `(x + 2) * 3`

## Conditional Statements
### If-elif-el Declarations
Controls program flow based on conditions.
<br>Syntax: `if (expression) action expression cut elif (expression) action expression cut ... el action expression cut`
<br>Examples: `if (x =? 5) action x++ cut`
<br>`if (x < 5) action x <- 5 cut elif (x < 7) action x <- 7 cut el action x <- 0 cut`

### Deal-Ex Declarations
Controls program flow based on conditions.
<br>Syntax: `deal (expression) action ex action expression cut cut`
<br>`deal (expression) action ex action expression cut ex action expression cut... cut`
<br>Example: `deal (x) action ex 5 action x <- x++ cut cut`

## Loop Statements
### Scene Declarations
Executes a block of code repeatedly while a condition is true.
<br>Syntax: `scene(expression) action expression cut`
<br>Example: `scene(x < 5) action x <- x++ cut`

### From-to Declarations
Iterates over a range of values.
<br>Syntax: `from (expression) to (expression) action expression cut`
<br>Example: `from (0) to (5) action x <- x++ cut`

## Comments
### Single-line comments
Allows users to comment beside their code.
<br>Syntax: `# Comment`
<br>Example: `x <- 0 # Assigning x to 0`
