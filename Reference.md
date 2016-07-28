### Design
#### Features  
_tunkki_ is a weakly typed interpreter language with support for simple object-oriented paradigms.

#### Syntax
_tunkki_ uses snappy Polish notation for its syntax. An example of it at work:

    func main as
        decl myvar
        set myvar + 1 2
        output? myvar!
    end

    /* Output: 3 */

### Variables  
To declare a variable use the keyword `decl`. To set a value, use `set`.  
Example:

    decl my_variable
    set my_variable 10

    /* my_variable is now 10 */

You can also use the composite keyword `dset` to both declare and define a variable.
Example:

    dset new_variable 10

    /* new_variable is now 10 */

### Functions
#### Defining functions
To create a new function use the `func - as - end` syntax.
Example:

    func my_function parameter1 parameter2 as
        output? + parameter1 parameter2!
    end

    /* my_function now sums two parameters and outputs the result */

#### Calling functions
To call a function, supply a question mark `?` at the end of the name of the function.  
The parameter list is terminated with a exclamation point `!`.
Example:  

    output? "hello"!

    /* Output: hello */

#### Builtins
_tunkki_ has a builtin function library containing useful functions.

#### Return values  
Functions return the last evaluated value.

### Types
In release v0.1, _tunkki_ supports the following types:
* Integer
* Double
* String
* Boolean
* Void
* List
* Object

#### Casting
_tunkki_ doesn't do implicit type casts. The builtin function library contains functions for explicit casts between the core types.

### Control structures
To execute a block if a value is true, use `if - end`.
Example:

    dset my_list list? 1 2 3!
    if contains? my_list 1! then
        output? "yep it's there"!
    end
