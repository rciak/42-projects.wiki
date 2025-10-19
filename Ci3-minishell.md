# Appendix: Collected notes before starting the project

## Exit Codes

Source: <https://stackoverflow.com/questions/1101957/are-there-any-standard-exit-status-codes-in-linux>

In the Bash shell source code, the internal shell.h header defines the following
list of reserved exit codes for the interpreter itself or its built-ins:

```C
/* Values that can be returned by execute_command (). */
#define EXECUTION_FAILURE 1
#define EXECUTION_SUCCESS 0

/* Usage messages by builtins result in a return status of 2. */
#define EX_BADUSAGE 2

#define EX_MISCERROR    2

/* Special exit statuses used by the shell, internally and externally. */
#define EX_RETRYFAIL    124
#define EX_WEXPCOMSUB   125
#define EX_BINARY_FILE  126
#define EX_NOEXEC   126
#define EX_NOINPUT  126
#define EX_NOTFOUND 127
```
