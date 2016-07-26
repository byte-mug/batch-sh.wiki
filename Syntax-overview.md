# Syntax

### Top level syntax constructs

Code | Meaning
---|---
`i = getit()` | Assignments
`i = (expression)` | Assignments
`generate() | grep g` | Piped commands
`echo "Hello world"` | Regular commands

#### Notes on assignments

Following on the `=` operator, a regular command is being parsed.
This means, that you need to begin with `(` if you just want to write an expression ( such as a literal or variable) as value for the variable you assign to.

For example, the the lua code `i = j` must be written as `i = (j)` in the Batch shell language.

#### Notes on piped commands

Within a piped statement you can mix program invocations and lua function calls. Function calls will be executed in a child process, so you need to be aware of, that changes in lua-objects won't be visible outside.


### Top level syntax constructs (keyword based)

Code | Lua | Meaning
--- | --- | ---
`end` | `end` | Ending a block
`else` | `else` | Else branch
`if ( i < j )` | `if i < j then` | *if* clause
`for i,j in ipairs(arr)` | `for i,j in ipairs(arr) do` | *for* loop
`while ( i < j )` | `while i < j do` | *while* loop
`local i,j` | `local i,j` | variable declarations
`elseif ( i < j )` | `elseif i < j then` | *elseif* clause
`function f(a,b)` | `function f(a,b)` | *function* declaration

#### Notes on `if`, `elseif` and `while`

Following on the `if`, `elseif` or `while` keyword, a regular command is being parsed.
This means, that you need to begin with `(` if you just want to write an expression ( such as a literal or variable) as condition.

Instead of writing:
```
if ( tonumber($days) > 365 )
   echo This is over a year.
end
```
you can write:
```
if test $days '-gt' 365
   echo This is over a year.
end
```

### The command expression

The Batch shell knows 3 types of *commands*:

* program invocations
* function calls
* expressions

#### Program invocations

Program invocations work like in regular shell scripts, with some exceptions: 

* Arguments are based on tokens from the tokenizer. This means `-gt` would be recognized as `-` and `gt` as seperate Arguments.
* The programmer may pass average lua expressions, by enclosing them in parentheses.
* The token `\` is ignored. You have to write it as `"\\"` or `'\\'`

Here is an example:
```
test \ (tostring(myGetDays())) '-gt' 365
```
#### The `do` keyword

To every function call or program invocation you can prepend the `do` keyword without altering it's meaning.
The `do` keyword, however can be used, for example in order to invoke programs, that are named after reserved keywords or are entire pathes.

```
do echo "Hello World!"
do "./myscript.sh"
do ($HOME .. "/bin/myprog")
do (get_function())(1,2,3)
```

#### Expressions

As mentioned above, expressions have to be enclosed in parentheses in order to be destinguished from program invocations
and function calls.

### More non-lua syntax

Code | Meaning
---|---
`$HOME` | Shell variable
`?myStr`| `?` Replaces the `#` operator
`a ~& b`| `~&` Replaces the `|` operator
