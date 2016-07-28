### Design
#### Features  
_tunkki_ is a weakly typed interpreter language with support for simple object-oriented paradigms.

#### Syntax
_tunkki_ uses snappy Polish notation for its syntax. An example of it at work:

    func main as
        decl myvar
        set var + 1 2
        output? var!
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

#### Return values  
Functions return the last evaluated value.

