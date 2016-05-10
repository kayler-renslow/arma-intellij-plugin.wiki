### Why does createvehicle or \<insert non-camel case command here\> give a syntax error even though it works in Arma?
Commands are required to be camelCase because that is how the lexer is set up. Currently, there are roughly 2,000 lexer rules to match all of the commands. To match non-camel case commands, that would add an additional 2,000 rules. That is a useless amount of extra computation for bad coding style. You can view the lexer file [here](https://github.com/kayler-renslow/arma-intellij-plugin/blob/master/src/com/kaylerrenslow/a3plugin/lang/sqf/grammar/SQF.flex).

### Can I turn off the error checking?
No. Virtually every feature that makes the plugin stand out from Notepad++ or any other text editor is dependent on the grammar. The grammar's parser is what reports the errors and what makes an AST (abstract syntax tree). Besides, avoiding the problem doesn't fix the problem.

### Why does this thing report an error even though it isn't?
The grammar is designed to be short and concise. Arma's scripting interpreter isn't strict at all and will take a lot of small variations of the same script. Since almost every feature is dependent on the grammar, the messier it is, the harder it is to implement features like function lookup. Also, there really should be a better standard for SQF scripting...

The grammar is meant to report errors when there are actually errors and fixing the other fake-errors that are reported just make SQF more standard.
