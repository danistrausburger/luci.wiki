# Welcome to our Luci Parser!

## What it Does:
Our parser works in collaboration with our lexer, which tokenizes user input to then be processed. This user input is compliant with the custom syntax found within the Luci project. Well-known programming staples, such as while and if, are incorporated with our custom-designed keywords. In addition to keywords, our project can process arithmetic, comparison, and logical operations. To understand more about the custom syntax, visit the Luci Lexer page, which has a complete list of tokens, keywords, and all the syntax specifics of our project.

The parser specifically takes in the tokenized user input and generates an Abstract Syntax Tree (AST) out of it. This tree is then returned to the user, showing the now-processed tokens.

This parser is meant to eventually be used for implementation, to make Luci into a functioning programming language.

# Basic Syntax & Grammar Rules
## Assignments and Expressions
### Variable Assignments
Assigns a value to a variable.
<br>BNF: 
<br>`expression : CHARCHAR ASSIGN expression`
               <br>`| CHARCHAR ASSIGN SCRIPT`
               <br>`| CHARCHAR INCR`
               <br>`| CHARCHAR DECR`
<br>`statement : expression`
<br>Syntax: `variable_name <- expression`
<br>Examples: `x <- 0`
<br> `x++`

### Unary Expressions
Negative numbers.
<br>BNF: <br>`negative_number : SUB NUMBER %prec UNARY`
<br>Syntax: `-number`
<br>Example: `-3`

### Scripts
String data types.
<br>BNF: <br>`statement : SCRIPT`
<br>Syntax: `string <- "This is a string"`

### Arithmetic Expressions
Performs arithmetic operations.
<br>BNF: <br>`expression : expression ADD expression`
               <br>`| expression SUB expression`
               <br>`| expression MULT expression`
               <br>`| expression DIV expression`
<br>Syntax: `expression *operator* expression`
<br>Examples: `x + 2`
<br> `y * (3 - x)`

### Comparison Expressions
Compares values.
<br>BNF: <br>`expression : expression LESS expression`
               <br>`| expression GREATER expression`
               <br>`| expression LEQUAL expression`
               <br>`| expression GREQUAL expression`
               <br>`| expression EQUALS expression`
               <br>`| expression ISNOT expression`
<br>Syntax: `expression *comparison* expression`
<br>Examples: `x < 5`
<br>`y <= x`

### Logic Expressions
Compares expressions.
<br>BNF: <br>`expression : expression AND expression`
               <br>`| expression OR expression`
               <br>`| NOT expression`
<br>Syntax: `expression *logic* expression`
<br>Examples: `(x < 6) & (y =? 8)`

### Grouping
Groups expressions for precedence.
<br>BNF: <br>`expression : NUMBER`
               <br>`| negative_number`
               <br>`| CHARCHAR`
               <br>`| LPAREN expression RPAREN`
<br>Syntax: `(expression)`
<br>Example: `(x + 2) * 3`

## Conditional Statements
### If-elif-el Declarations
Controls program flow based on conditions.
<br>BNF: <br>`statement : IF LPAREN expression RPAREN ACTION statement CUT opt_el`
              <br>`| IF LPAREN expression RPAREN ACTION statement CUT elif_statements opt_el`
<br>`elif_statements : elif_statement`
                    <br>`| elif_statements elif_statement`
<br>`elif_statement : ELIF LPAREN expression RPAREN ACTION statement CUT`
<br>`opt_el : EL ACTION statement CUT`
           <br>`|`
<br>Syntax: `if (expression) action statement cut`
<br>`if (expression) action statement cut elif (expression) action statement cut ...`
<br>`if (expression) action statement cut el action statement cut`
<br>Example: `if (x < 5) action x <- 5 cut elif (x < 7) action x <- 7 cut el action x <- 0 cut`

### Deal-Ex Declarations
Controls program flow based on conditions.
<br>BNF: <br>`statement : DEAL LPAREN expression RPAREN ACTION ex_list CUT`
<br>`ex_list : ex_list ex `
        <br>`| ex`
<br>`ex : EX expression ACTION statement CUT`
<br>Syntax: `deal (expression) action ex action statement cut cut`
<br>`deal (expression) action ex action statement cut ex action statement cut... cut`
<br>Example: `deal (x) action ex 5 action x <- x++ cut cut`

## Loop Statements
### Scene Declarations
Executes a block of code repeatedly while a condition is true.
<br>BNF: <br>`statement : SCENE LPAREN expression RPAREN ACTION statement CUT`
<br>Syntax: `scene(expression) action statement cut`
<br>Example: `scene(x < 5) action x <- x++ cut`

### From-to Declarations
Iterates over a range of values.
<br>BNF: <br>`statement : FROM LPAREN expression RPAREN TO LPAREN expression RPAREN ACTION statement CUT`
<br>Syntax: `from (expression) to (expression) action statement cut`
<br>Example: `from x to 5 action x <- x++ cut`