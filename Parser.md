# Welcome to our Luci Parser!


### What it Does:
Our parser works in collaboration with our lexer, which tokenizes user input to then be processed. This user input is compliant with the custom syntax found within the Luci project. Well known programming staples, such as while and if, are incorporated with our custom-designed keywords. In addition to keywords, our project can process arithmetic, comparison, and logical operations. To understand more about the custom syntax, visit the Luci Lexer page, which has a complete list of tokens, keywords, and all the syntax specifics of our project.

The parser specifically takes in the tokenized user input and generates an Abstract Syntax Tree (AST) out of it. This tree is then returned back to the user, showing the now processed tokens.

This parser is meant to eventually be used for implementation, to make Luci into a functioning programming language.