**欢迎来到FA语言！**
FA语言（目前）是使用ANTLR以及C#实现的一种（函数式）语言。

# FA语言的BNF
1. conversation := sentence
2. sentence     := statments
3. statements   := statement
                 | { (statement,)+ }
4. statement    := declaration
                 | action
5. declaration  := list_decl
                 | tuple_decl
                 | func_decl
                 | num_decl
6. num_decl     := num_name "=>" (action)+
6. list_decl    := '[' element (, element)* ']'
7. tuple_decl   := '(' element (, element)+ ')'
8. func_decl    := func_name "=>" '(' (param_name)* ') "->" (action)*
9. func_name    := word
10. param_name  := word
11. action      := func_decl
                 | list_decl
                 | tuple_decl
                 | num_decl
                 | number
13. natural     := [0-9]+
14. integer     := '-'? natural
14. frag        := integer '.' nuatual
15. exp         := frag 'e' frag
                 | (integer | frag) 'e' (integer | frag)
16. real        := frag
                 | exp
17. imag        := (integer | real) 'i' (integer | real)
18. number      := (integer | real | imag)
