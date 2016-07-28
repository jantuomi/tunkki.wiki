### Syntax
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
