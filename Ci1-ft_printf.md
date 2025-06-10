# Learnings and notes - short

* Nowadays variadic functions must have fixed arguments 
  before the non fixed ones. The historical varargs macros did not require that,
  cf. section `BUGS` in the man page (`man stdarg`).

# Learnings and notes - more detailed

# Collection of open questions

## Stdarg stuff (va_start, va_arg, va_end)

### Open questions regarding the man page (`man stdarg`)

* Quote:

    ```text
    va_start()
       The va_start() macro initializes ap for subsequent use by va_arg() 
       and va_end(), and must be called first.

       The argument last is the name of the last argument before the variable
       argument list, that is, the last argument of which the calling function
       knows the type.

       Because the address of this argument may be used in the va_start() macro,
       it should not be declared as a register variable, or as a function or
       an array type.
    ```

  * Why exaclty should the last mandatory argument not be
    * a register variable (what is a register variable?),
    * a function (a pointer to a function?),
    * an array type?

* Why must there be a mandatory argument at all ?  
  (The man page says in the section "BUGS" that
  in the historical varargs macros there was not such limitations.  
  Why were the old macros non the less not kept?)