# Syntax Checking Overview

Below is a very technical overview of the grammar for SQF. Everything inside code sections denotes the implementation. Most of the implementation below is a rough mock-up.  

The bar, '|', denotes or. Example: `'a' '=' ('1' | '2') ` can be a=1 or a=2.  

The question mark means that that the rule next to it is optional. For example `'a'? 1` could be _a_ or _a 1_.  

The plus sign and asterisk mean one or more and zero or more respectively. For example, 'a'+ can be a, aa, aaa, etc.
For asterisk, 'a'* can be nothing, a, aa, aaa, etc.  

Anything inside quotes denotes raw text.

One last thing. COMMAND refers to any command for SQF.

## The implementations of the grammar.

### SQF File
An SQF file is made up with zero or more statements.

### Statements
statement ::= `(assignment | params_statement | private_decl | scope_manager | codeblock_expr | control_struct | try_catch | expression) ';'`  

**Samples:**  
`_test = 1;`  
`test = params["_hello"];`  
`if (true) then {};`

### Assignments
All assignments, no matter where, must end with a semicolon. The semicolon is technically not inside the assignment rule and is added later.
assignment ::= `variable '=' expression | params_statement | switch_statement | if_statement | code_block`

**Samples:**  
`test = params["_hello"]`  
`_hello = {}`

### Expressions
Expressions require an operator and operand(s) or are an operand alone.  
expression ::= `exp_operand exp_operator expression | exp_operand`  
exp_operand ::= `exp_command | number | string | variable | code_block | '(' expression ')'`  
exp_command ::= `(number | string | array | variable) COMMAND exp_operand? | COMMAND exp_operand | COMMAND`  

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

### Scope Managers
Scope managers are anything that can manipulate the scope of the program.  
scope_manager ::= `('goto' ':' string) | ('breakTo' string) | (expression? 'breakOut' string) | 'continue' | 'break' | ('scopeName' string)`  

**Samples:**  
`goto "hello"`  
`1+1 breakOut "scope"`
`continue`

### Params statement
params_statement ::= `expression? 'params' '[' params_param (',' params_param)* ']'`  
params_param ::= `('[' string (',' expression)* ']') | string`

**Samples:**  
`[] params ["_test"]`  
`params [["_test", 1]]`  


### Private declaration
private_decl ::= `'private' ('[' string (',' string)* ']') | string`  

**Samples:**  
`private "_test"`  
`private ["_test"]`

### Control Structures
control_struct ::= `if_statement | switch_statement | loop_for | loop_for_from | loop_for_each | loop_while | wait_until_statement | quest_statement`  

if_statement ::= `'if' '(' expression ')' (('then' code_block ('else' code_block)?) | 'exitWith' code_block | 'throw' expression)`  

switch_statement ::= `'switch' ('(' expression ')' | expression) 'do' '{' (switch_case)* '}'`  
switch_case ::= `('case' expression (':' code_block)? ';') | ('default' code_block ':')`  

loop_for ::= `'for' '[' '{' (assignment ';')* '}' ',' '{' expression '}' ',' '{' (assignment ';')* '}' ']' 'do' code_block`  
loop_for_from ::= `'for' string 'from' expression 'to' expression ('step' expression)? 'do' code_block`  
loop_for_each ::= `code_block 'forEach' expression`

loop_while ::= `'while' '{' (assignment ';')* expression? '}' 'do' code_block`  

wait_until_statement ::= `'waitUntil' code_block`  

quest_statement ::= `'?' expression ':' expression`  

**Samples:**  
`if (true) then{}`  
`while {true} do {}`  
`while{a=1; true} do {}`