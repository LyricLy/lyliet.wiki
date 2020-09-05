This is the official specification for Lyliet version v0.1.0, owned by LyricLy.

# Target
Lyliet targets the version of Ly specified by the [[Ly specification]] page.

# Grammar

## Tokenisation
The following tokens are lexed:

* Identifiers matching `[a-zA-Z_][a-zA-Z0-9_]*`.
* Brackets, any of `[]{}()`
* Semicolons and commas
* String literals, matching `"([^\\"]|\\.)*?"`
* Character literals, matching `'([^\\"]|\\.)'`
* Integer literals, matching `[1-9][0-9]+`
* Operators: `+`, `-`, `*`, `%`, `^`, `==`, `<`, `>`, `>=`, `<=`, `!`, `||`, `&&`, `=`, `+=`, `-=`, `*=`, `%=`, `^=`
* Comments (matching `//.*`) are ignored.

Anything else is invalid in the source file. Whitespace between tokens is ignored.

## AST
The language's AST, in Haskell syntax, is as follows:
```
type Name = Text
data Expr = Call Name [Expr] | IntLit Int | ListLit [Expr] | Name Name
data Statement = Line Expr
               | If Expr Statement (Maybe Statement)
               | While Expr Statement
               | For Name Expr Statement
               | Block [Statement]
               | Decl Type Name (Maybe Expr)
               | Return Expr
               | Break
               | Continue
data Type = Type Name [Type]
data TopLevel = Def Type Name [(Type, Name)] Statement | Struct Type [(Type, Name)]
```

...