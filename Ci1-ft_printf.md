# Learnings and notes - short

## Stdarg stuff (va_start, va_arg, va_end)

1. Nowadays variadic functions must have fixed arguments
before the non fixed ones. The historical varargs macros did not require that,
cf. section `BUGS` in the man page (`man stdarg`).

2. The implemation of objects of type `va_list` can be very different, e.g.
   sometimes it is a pointer and sometimes something else. When handing over
   a `va_list` to a function one can
   **not rely that it is handed over by value** in the sense that modifiying
   in the function does not change the outside stuff.

3. `va_copy` seems to be a macro that abstracts away manual creation of a copy,
avoiding pitfalls depending on how `va_list` is
exactly made up / implemented.

# Learnings and notes - more detailed

1. No additional details
2. No additional details
3. While code like

    ```C
    va_list aq;
    va_copy(aq, ap);
    ...
    va_end(aq);
     ```

    should always work, the following is in general *not equivalent* and 
    might work or not:

    ```C
    va_list aq = ap;
    ```

    Additionally `ca_copy` might need (or not) to allocate memory,
    cf. man page.

# Collection of open questions

## Open questions regarding `man stdarg`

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