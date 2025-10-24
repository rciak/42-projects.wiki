# Learnings and notes - short

# 

1. a
2. b
3. 

# Learnings and notes - more detailed

1. 
    *

    *

      ```math
      e^{2\pi i} = 1
      ```

2. No additional details

## Exit codes

The table was compiled using perplexity. (See below for a more compact version)
But it did not gave the values 124,125 that were manually added, cf. also
<https://github.com/bminor/bash/blob/master/shell.h>
(a section of that is also in Ci3-minishell.md)

| Exit Code      | Bash Exit Code Description                           | sysexits.h Constant & Description               |
|----------------|------------------------------------------------------|-------------------------------------------------|
| 0              | Success: Command completed without errors            | EX_OK: Successful termination                   |
| 1              | General error: miscellaneous failure                 |                                                 |
| 2              | Misuse of shell builtins or syntax error             |                                                 |
|  [  3 .. 63 ]  | **Custom exit codes**                                |                                                 |
| 64             |                                                      | EX_USAGE: Command line usage error              |
| 65             |                                                      | EX_DATAERR: Data format error                   |
| 66             |                                                      | EX_NOINPUT: Cannot open input                   |
| 67             |                                                      | EX_NOUSER: Addressee unknown                    |
| 68             |                                                      | EX_NOHOST: Host name unknown                    |
| 69             |                                                      | EX_UNAVAILABLE: Service unavailable             |
| 70             |                                                      | EX_SOFTWARE: Internal software error            |
| 71             |                                                      | EX_OSERR: System error (e.g., can't fork)       |
| 72             |                                                      | EX_OSFILE: Critical OS file missing             |
| 73             |                                                      | EX_CANTCREAT: Can't create output file          |
| 74             |                                                      | EX_IOERR: Input/output error                    |
| 75             |                                                      | EX_TEMPFAIL: Temporary failure; user may retry  |
| 76             |                                                      | EX_PROTOCOL: Remote protocol error              |
| 77             |                                                      | EX_NOPERM: Permission denied                    |
| 78             |                                                      | EX_CONFIG: Configuration error                  |
|  [ 79 .. 123]  | **Custom exit codes**                                |                                                 |
| 124            | Avoid for own exit codes ?! --> bash   EX_RETRYFAIL  |                                                 |
| 125            | Avoid for own exit codes ?! --> bash  EX_WEXPCOMSUB  |                                                 |
| 126            | Command found but not executable                     |                                                 |
| 127            | Command not found                                    |                                                 |
| 128            | Invalid argument to exit  ?? cf. (\*)                |                                                 |
|       128 + n  | Terminated by a signal                               |                                                 |
| 129 = 128 + 1  | SIGHUP                                               |                                                 |
| 130 = 128 + 2  | SIGINT  (Ctrl+C)                                     |                                                 |
| 131 = 128 + 3  | SIGQUIT                                              |                                                 |
| 132 = 128 + 4  | SIGILL  (Illegal Instruction)                        |                                                 |
| 133 = 128 + 5  | SIGTRAP (Trace/breakpoint trap)                      |                                                 |
| 134 = 128 + 6  | SIGABRT (Aborted)                                    |                                                 |
| 135 = 128 + 7  | SIGBUS  (Bus error)                                  |                                                 |
| 136 = 128 + 8  | SIGFPE  (Floating-point exception)                   |                                                 |
| 137 = 128 + 9  | SIGKILL (Killed)                                     |                                                 |
| 138 = 128 + 10 | SIGUSR1 (User-defined signal 1)                      |                                                 |
| 139 = 128 + 11 | SIGSEGV (Segmentation fault)                         |                                                 |
| 140 = 128 + 12 | SIGUSR2 (User-defined signal 2)                      |                                                 |
| 141 = 128 + 13 | SIGPIPE (Broken pipe)                                |                                                 |
| 142 = 128 + 14 | SIGALRM (Alarm clock)                                |                                                 |
| 143 = 128 + 15 | SIGTERM (Termination signal)                         |                                                 |
|  [144 .. 254]  | Better AVOID to not confuse with signal induced codes|                                                 |
| 255            | Exit status out of range or fatal error              |                                                 |

## Exit codes - compact

| Exit Code      | Bash Exit Code                         | sysexits.h     |
|----------------|----------------------------------------|--------------- |
| 0              | EXECUTION_SUCCESS                      | EX_OK          |
| 1              | EXECUTION_FAILURE                      |                |
| 2              | EX_BADUSAGE   EX_MISCERROR             |                |
|  [  3 .. 63 ]  | **Custom exit codes**                  |                |
| 64             |                                        | EX_USAGE       |
| 65             |                                        | EX_DATAERR     |
| 66             |                                        | EX_NOINPUT     |
| 67             |                                        | EX_NOUSER      |
| 68             |                                        | EX_NOHOST      |
| 69             |                                        | EX_UNAVAILABLE |
| 70             |                                        | EX_SOFTWARE    |
| 71             |                                        | EX_OSERR       |
| 72             |                                        | EX_OSFILE      |
| 73             |                                        | EX_CANTCREAT   |
| 74             |                                        | EX_IOERR       |
| 75             |                                        | EX_TEMPFAIL    |
| 76             |                                        | EX_PROTOCOL    |
| 77             |                                        | EX_NOPERM      |
| 78             |                                        | EX_CONFIG      |
|  [ 79 .. 123]  | **Custom exit codes**                  |                |
| 124            | EX_RETRYFAIL                           |                |
| 125            | EX_WEXPCOMSUB                          |                |
| 126            | EX_BINARY_FILE  EX_NOEXEC   EX_NOINPUT |                |
| 127            | EX_NOTFOUND                            |                |
| 128            | Invalid argument to exit  ?? cf. below |                |
|       128 + n  | Terminated by a signal                 |                |
| 129 = 128 + 1  |   SIGHUP                               |                |
| 130 = 128 + 2  |   SIGINT                               |                |
| 131 = 128 + 3  |   SIGQUIT                              |                |
| 132 = 128 + 4  |   SIGILL                               |                |
| 133 = 128 + 5  |   SIGTRAP                              |                |
| 134 = 128 + 6  |   SIGABRT                              |                |
| 135 = 128 + 7  |   SIGBUS                               |                |
| 136 = 128 + 8  |   SIGFPE                               |                |
| 137 = 128 + 9  |   SIGKILL                              |                |
| 138 = 128 + 10 |   SIGUSR1                              |                |
| 139 = 128 + 11 |   SIGSEGV                              |                |
| 140 = 128 + 12 |   SIGUSR2                              |                |
| 141 = 128 + 13 |   SIGPIPE                              |                |
| 142 = 128 + 14 |   SIGALRM                              |                |
| 143 = 128 + 15 |   SIGTERM                              |                |
|  [144 .. 254]  | Better AVOID                           |                |
| 255            | Exit status out of range or fatal error|                |

**Annotation to (\*):**
`bash | exit 3.14` creates empty $?

### 📚 References

* **Bash Exit Code Constants:** cf. Bash source code shell.h
* **sysexits.h Constants:** cf. /usr/include/sysexits.h

# Collection of open questions

# Notes after I evaluated pipex projects of other persons

# Collection of intersting testcases (also for minishell)

* Check if really no Zombies are produced by putting in a sleep 30 in
    wait__without_creating_zombies
  and checking top or htop or something like that

* `> writeprotected_file`
  bash: outfile2.txt: Permission denied

* `> ""`
  bash: : No such file or directory

* `bash | exit 3.14`
  bash: exit: 3.14: numeric argument required
  *I would have expected error code 128 but `echo $?` gives empty output...*
  