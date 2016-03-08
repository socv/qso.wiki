~~~
PROGRAM : STATEMENT_LIST

STATEMENT_LIST : (LF)* (STMT END_STMT)* [STMT]

STMT : EXPR 

END_STMT : ';' (LF)* | LF (LF)*

EXPR : EXPR1
EXPR1 : EXPR2 ( (".." | "..." | "=>" ) EXPR1 )*
EXPR2 : EXPR3
EXPR3 : EXPR4 ( [LF] "or" EXPR4)*
EXPR4 : EXPR5 ( [LF] "and" EXPR5)*
EXPR5 : EXPR6 ( ("=" | "+=" | "-=" | "*=" | "/=" | "%=" | "~=" 
              | "<<=" | ">>=" | "&=" | "|=" | "^=" | "&&=" | "||=" | "//=" | "**=" ) EXPR6 )*
EXPR6 : EXPR7 ( [LF] "//" EXPR7 )*
EXPR7 : EXPR8 ( [LF] "||" EXPR8 )*
EXPR8 : EXPR9 ( [LF] "&&" EXPR9 )*
EXPR9 : EXPR10 ( "|" EXPR10 )*
EXPR10 : EXPR11 ( "^" EXPR11 )*
EXPR11 : EXPR12 ( "&" EXPR12 )*
EXPR12 : EXPR13 ( ( "===" | "==" | "!=" ) EXPR13 )*
EXPR13 : EXPR14 ( ( "<" | ">" | "<=" | ">=" ) EXPR14 )*
EXPR14 : EXPR15 ( "~" EXPR15 )*
EXPR15 : EXPR16 ( ( "<<" | ">>" ) EXPR16 )*
EXPR16 : EXPR17 ( ( "+" | "-" ) EXPR17 )*
EXPR17 : EXPR18 ( ( "*" | "/" | "%" ) EXPR18 )*
EXPR18 : EXPR19
EXPR19 : EXPR20 ( "**" EXPR19 )
EXPR20 : ("!" | "~" | "++" | "--" | "&" | "*" | "+" | "-" | "%") EXPR20 | EXPR21
EXPR21 : EXPR21 ("++" | "--") | EXPR22
EXPR22 : EXPR23 ( [LF] "." EXPR23 | ":" EXPR1 | "(" EXPR1 ")" | "[" EXPR1 "]" | "{" EXPR1 "}" )*
EXPR23 : [":"] EXPR24 | EXPR24
EXPR24 : EXPR25 ("::" EXPR25)*
EXPR25 : "(" EXPR1 ")" | "{" EXPR1 "}" | "[" EXPR1 "]" | EXPR26
EXPR26 : ["::"] PRIM
PRIM : C_RETURN | C_DEF | C_LAST | C_NEXT | "self" | LITERAL | IDENTIFIER
LITERAL : STRING | NUMERIC
NUMERIC : /(0|[1-9][0-9]*)(\\.[0-9]*[eE][-+]?[0-9]+)?|0[0-7]+|0x[0-9a-fA-F]+/
IDENTIFIER : /[\x80-\xff_A-Za-z@$][\x80-\xff_0-9A-Za-z]*[?!]?/
STRING : '"' ('\\' | '\"' | ... )* '"'
       | "'" ("\\" | "\'" | ... )* "'"
       | '"""' ( ... )* '"""'
       | "'''" ( ... )* "'''"
~~~
