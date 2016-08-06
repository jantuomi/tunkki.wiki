### Design
#### Features  
_tunkki_ is a weakly typed interpreter language that implements both functional and  object-oriented paradigms.

#### Syntax
_tunkki_ uses snappy Polish notation for its syntax. An example of it at work:

    dset main @|
        dset myvar + 1 2
        output? myvar!
    !

    main?!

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
All functions are anonymous callable variables.  
To create a new callable use the `@ parameters | body !` syntax.  
`@` starts a callable definition, after which arguments are listed in order.  
`|` starts a callable body.  
The callable definition ends at `!`. 

The anonymous callable can be stored in a variable.
Example:

    dset my_function @ parameter1 parameter2 |        
        output? + parameter1 parameter2!
    !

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
* Callable

#### Casting
_tunkki_ doesn't do implicit type casts. The builtin module _cast_ contains functions for explicit casts between the core types.

### Control structures
To execute a block if a value is true, use the _if_ function.  
_If_ takes two parameters: a boolean condition and a callable to invoke if the condition is true.
Example:

    dset my_list list? 1 2 3!
    if? contains? my_list 1! @|
        output? "yep it's there"!
    !!

### Modules
To run external _tunkki_ scripts, use the _include_ function. For example:

    include? "my_external_script.tunkki"!

The previous example would execute the script and create a new object variable called `my_external_script` containing the external script's functions and state.

Builtin _tunkki_ modules can be included in a similar fashion, e.g.

    include? "math"!
    math: pow? 10 3!

    /* Outputs: 1000 */
