# Welcome to the Luci project!

### Luci: Lexer & Parser
This project is a custom designed lexer, and parser, that we named Luci. Luci is media themed, with things like keywords customized to fit our theme. The lexer was the first part of the project, and now we're on the parser, which works with the lexer.

### What it Does:
Our parser takes input that is luci specific, then creates a Abstract Syntax Tree (AST) out of it. This parser uses the tokens created by our luci lexer to parse sample programs and generate the tree output. To understand more about the custom syntax, visit the lexer page, which has a complete list of tokens, keywords, and all the syntax specifics of our project.

Well known programming staples, such as while and if, are incorporated with our custom-designed keywords. In addition to keywords, our parser can also process arithmetic operations, and logical operations.

In the future, this parser will be used in implementation, to create a functioning programming language.