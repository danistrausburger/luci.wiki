# Welcome to our Luci Parser!

## What it Does:
Our parser works in collaboration with our lexer, which tokenizes user input to then be processed. This user input is compliant with the custom syntax found within the Luci project. Well-known programming staples, such as while and if, are incorporated with our custom-designed keywords. In addition to keywords, our project can process arithmetic, comparison, and logical operations. To understand more about the custom syntax, visit the Luci Lexer page, which has a complete list of tokens, keywords, and all the syntax specifics of our project.

The parser specifically takes in the tokenized user input and generates an Abstract Syntax Tree (AST) out of it. This tree is then returned to the user, showing the now-processed tokens.

This parser is meant to eventually be used for implementation, to make Luci into a functioning programming language.

## Grammar Rules
Our grammar rules in the form of BNF describing what the syntax of our language follows and analyzed by our parser.
### If-elif-el Statements
`expression : IF LPAREN expression RPAREN ACTION expression CUT opt_el
              | IF LPAREN expression RPAREN ACTION expression CUT elif_statements opt_el`
<br>`elif_statements : elif_statement
                    | elif_statements elif_statement`
<br>`elif_statement : ELIF LPAREN expression RPAREN ACTION expression CUT`
<br>`opt_el : EL ACTION expression CUT`
### Scene Loop Statements
`expression : SCENE LPAREN expression RPAREN ACTION expression CUT`
### From_to Loop Statements
`expression : FROM LPAREN expression RPAREN TO LPAREN expression RPAREN ACTION expression CUT` 
### Deal_ex Statements
`expression : DEAL LPAREN expression RPAREN ACTION ex_list CUT`
<br>`ex_list : ex_list ex
        | ex`
<br>`ex : EX expression ACTION expression CUT`
### Arithmetic
`expression : expression ADD expression
                | expression SUB expression
                | expression MULT expression
                | expression DIV expression`
### Comparisons
`expression : expression LESS expression
                | expression GREATER expression
                | expression LEQUAL expression
                | expression GREQUAL expression
                | expression EQUALS expression
                | expression ISNOT expression`
### Logic
`expression : expression AND expression
               | expression OR expression
               | NOT expression`
### Data types and Assignments
`expression : SCRIPT`
<br>`expression : CHARCHAR ASSIGN expression
               | CHARCHAR INCR
               | CHARCHAR DECR`
<br>`expression : NUMBER
               | negative_number
               | CHARCHAR
               | LPAREN expression RPAREN`
<br>`negative_number : SUB NUMBER %prec UNARY`

