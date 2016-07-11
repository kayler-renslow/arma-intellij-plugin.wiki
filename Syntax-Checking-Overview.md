Below is a very technical overview of the grammar for SQF. Everything inside code sections denotes the implementation. Most of the implementation below is a rough mock-up.  

The bar, '|', denotes or. Example: `'a' '=' ('1' | '2') ` can be a=1 or a=2.  

The question mark means that that the rule next to it is optional. For example `'a'? 1` could be _a_ or _a 1_.  

The plus sign and asterisk mean one or more and zero or more respectively. For example, 'a'+ can be a, aa, aaa, etc.
For asterisk, 'a'* can be nothing, a, aa, aaa, etc.  

Anything inside quotes denotes raw text.
## The implementations of the grammar.

### SQF File
An SQF file is made up with zero or more statements.

### Statements
statement ::= `(assignment | case_statement | expression | quest_statement) ';'`  

**Samples:**  
`_test = 1;`  
`test = params["_hello"];`  
`if (true) then {};`

### Assignments
All assignments, no matter where, must end with a semicolon. The semicolon is technically not inside the assignment rule and is added later. Command syntactically will allow any command, but Intellij will make sure that it is only the private keyword, or an error will appear.
assignment ::= `(command? variable) '=' (expression | code_block)`

**Samples:**  
`test = params["_hello"]`  
`_hello = {}`
`private _hello = 0;`

### Expressions
Expressions require an operator and operand(s) or are an operand alone. _Since version 1.0.4, all commands are placed in an expression, which is why "keyword" commands like "if" and "else" were removed._
```
expression ::= conditional_group_
            | add_group_
            | comp_expression
            | mul_group_
            | unary_group_
            | exponent_expression
            | config_fetch_expression
            | command_expression
            | literal_expression
            | paren_expression

add_group_ ::= add_expression | sub_expression
mul_group_ ::= mul_expression | div_expression | mod_expression
unary_group_ ::= unary_expression
conditional_group_::= bool_and_expression | bool_or_expression | bool_not_expression

unary_expression ::= (PLUS | MINUS) (literal_expression | paren_expression)

literal_expression ::= string
                    | macro_call
                    | variable
                    | INTEGER_LITERAL
                    | array_val
                    | DEC_LITERAL

add_expression ::= expression '+' expression
sub_expression ::= expression '-' expression
mul_expression ::= expression '*' expression
div_expression ::= expression '/' expression
mod_expression ::= expression '%' expression

bool_and_expression ::= expression '&&' expression
bool_or_expression ::= expression '||' expression
bool_not_expression::= '!' expression

comp_expression ::= expression ('==' | '!=' | '<' | '<=' | '>' | '>=') expression

config_fetch_expression ::= expression ('/' | '>>') expression

exponent_expression ::= expression (CARET expression)+
command_expression ::= ((('+' | '-' | '!' | 'not')? (paren_expression | literal_expression)) | code_block)? command ((code_block expression?) | expression)?

paren_expression ::= '(' expression ')'
```
**Samples:**  
`1+1`  
`setPos 1`  
`hint format[""] `

### Code Blocks
Code blocks are statements inside curly braces.  
code_block ::= `'{' statement* '}'`  

**Samples:**  
`{ private["_test"]; }`  
`{}`  
`{_test=1; _test=2;}`  

### Non-binary Values
```
string ::= STRING_LITERAL //anything enclosed in single quotes or double quotes

macro_call ::= variable '(' expression (',' expression)* ')'

array_val ::= ('[]') | ('[' array_entry (',' array_entry)* ']' )
array_entry ::= expression | code_block
```

### Scope Managers
Scope managers are anything that can manipulate the scope of the program.  
scope_manager ::= `('goto' ':' string) | ('breakTo' string) | (expression? 'breakOut' string) | 'continue' | 'break' | ('scopeName' string)`  

**Samples:**  
`goto "hello"`  
`1+1 breakOut "scope"`
`continue`

### Misc things
```
case_statement ::= command expression ':' code_block //intellij verifies only 'case' is the command
quest_statement ::= '?' expression ':' expression
```
