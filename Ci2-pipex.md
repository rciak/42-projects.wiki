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

# Appendix: Unsorted notes

## Some Commands used in eval 1 by Vitalii (vfrants, 30.11.2025)

In zsh:

```zsh
10007  ./pipex
10008  valgrind ./pipex
10009  valgrind ./pipex 'ls -r' '.' wc -l
10010  valgrind ./pipex 'ls -r' '.' wc 
10011  valgrind ./pipex 'ls -r' '.' 'wc -l' '.'
10012  ls -r | wc -l
10013  bash
10014  infile < cmd1 | cmd2 > outfile
10015  valgrind ./pipex '.' 'ls -r' 'wc -l' '.'
10016  valgrind ./pipex '.' 'ls -r' 'wc -l' 'out'
10017  valgrind ./pipex '.' 'ls -r' 'wc' 'out'
10018  . < ls -r | wc -l > out.t
10019  ls -r < . | wc -l > out.t
10020  valgrind ./pipex '.' 'ls -r' 'wc -l' 'out'
10021  < . ls -r | wc -l > out.t
10022  valgrind ./pipex '.' 'ls -r' 'wc' 'out'
10023  < . ls -r | wc -l > out.t
10024  < . ls -r | wc > out.t
10025  valgrind ./pipex '.' 'ls -r' 'time' 'out'
10026  valgrind ./pipex 'in' 'echo -n' 'time' 'out'
10027  valgrind ./pipex 'in' 'echo -n' 'sleep' 'out'
10028  sleep 5
10029  valgrind ./pipex 'in' 'echo -n' 'sleep' 'out'
10030  echo 5 | sleep
10031  valgrind ./pipex 'in' 'echo -n' 'xargs sleep' 'out'
10032  echo 5 | xargs sleep
10033  valgrind ./pipex 'in' 'echo -n' 'xargs sleep' 'out'
10034  echo 5 | xargs sleep
10035  valgrind ./pipex 'in' 'echo' 'xargs sleep' 'out'
10036  echo < in | xargs sleep
10037  xargs echo < in | xargs sleep
10038  valgrind ./pipex 'in' 'xargs echo' 'xargs sleep' 'out'
10039  valgrind ./pipex 'in' 'xargs echo' 'xargs sleep' 'o'
10040* xargs echo < in | xargs sleep > oo
10041  time valgrind ./pipex 'in' 'xargs sleep' 'sleep 5' '5'
10042  time valgrind ./pipex 'in' 'xargs sleep' 'sleep 5' '10'
10043* xargs echo < in | 'sleep 10' > 11
10044* xargs sleep < in | 'sleep 10' > 11
10045  time valgrind ./pipex 'in' 'xargs sleep' 'sleep 5' '10'
10046* xargs sleep < in | 'sleep 10' > 11
10047  time valgrind ./pipex 'in' 'xargs sleep' 'not found' '10'
10048* xargs sleep < in | 'not found' > 11
10049* xargs sleep < in | 'not found' > output
10050  ./pipex 'in' 'xargs sleep' 'not found' 'output'
10051* xargs sleep < in | 'sleep' > output
10052  ./pipex 'in' 'xargs sleep' 'sleep' 'output'
10053  time valgrind ./pipex 'in' 'xargs sleep' 'sleep 5' '10'
10054  ./pipex 'in' 'xargs sleep' 'sleep 5' '10'
10055* xargs sleep < in | 'sleep 5' > output
10056  ./pipex 'in' 'xargs sleep' 'sleep 5' '10'
10057  time ./pipex 'in' 'xargs sleep' 'sleep 5' '10'
10058* time xargs sleep < in | 'sleep 5' > output
10059* time xargs sleep < in | sleep 5 > output
10060* time xargs sleep < in | sleep > output
10061  time ./pipex 'in' 'xargs sleep' 'sleep' '10'
10062  clear
10063  valgrind ./pipex '/dev/urandom' 'xargs echo' 'xargs sleep' 'o'
10064* xargs echo < /dev/urandom | xargs echo
10065* echo < /dev/urandom | xargs echo
10066* xarg echo < /dev/urandom | xargs echo
10067* xargs echo < /dev/urandom | xargs echo
10068* xargs -0 echo < /dev/urandom | xargs echo
10069  valgrind ./pipex '/dev/urandom' 'xargs -0 echo' 'xargs echo' 'o'
10070  echo $?
10071  valgrind ./pipex '/dev/urandom' 'xargs -0 echo' 'xargs echo' 'o'
10072  echo $?
10073  ./pipex '/dev/urandom' 'xargs -0 echo' 'xargs echo' 'o'
10074  echo $?
10075* xargs -0 echo < /dev/urandom | xargs echo
10076* echo $?
10077  clear
10078  nm -u ./pipex '/dev/urandom' 'xargs -0 echo' 'xargs echo' 'o'
10079  man nm
10080  nm -u ./pipex '/dev/urandom' 'xargs -0 echo' 'xargs echo' 'o'
10081  ./pipex 'in' 'xargs sleep' echo 'hi'
10082* xargs sleep < in | echo hiii
10083* xargs sleep < in | echo > hiii
10084  ./pipex '/dev/urandom' 'tail' echo 'hi'
10085* tail < /dev/urandom | echo > hiii
10086  echo $?
10087* tail < /dev/urandom | echo > hiii
10088* echo $?
10089  tail < /dev/urandom | echo > hiii
10090  echo $?
10091  tail < /dev/urandom | echo > hiii
10092  ./pipex '/dev/urandom' 'tail' echo 'hi'
10093  echo $?
10094* tail < /dev/urandom | echo > hiii
10095* echo $?
10096* bash
10097  make bonus
10098  ./pipex_bonus '/dev/urandom' 'tail' 'xargs sleep' echo 'hi'
10099  ./pipex_bonus 'in' 'echo' 'xargs echo' 'xargs echo' 'hi'
10100  ./pipex_bonus 'in' 'echo' 'xargs echo' 'xargs echo' 'in'
10101  ./pipex_bonus 'in' 'echo' 'xargs echo' 'xargs echo' 'hi'
10102  ./pipex_bonus 'in' 'xargs echo' 'xargs echo' 'xargs echo' 'hi'
10103  ./pipex_bonus 'in' 'xargs echo' 'xargs echo' 'xargs echo' 'xargs echo' 'hi'
10104  ./pipex_bonus 'in' 'xargs echo' 'xargs echo' 'cat' 'cat' 'hi'
10105  ./pipex_bonus 'in' 'cat' 'cat' 'cat' 'cat' 'hi'
10106  ./pipex_bonus 'in' 'xargs cat' 'cat' 'cat' 'cat' 'hi'
10107  ./pipex_bonus 'in' 'xargs cat' 'xargs cat' 'cat' 'cat' 'hi'
10108  ./pipex_bonus 'in' 'xargs cat' 'xargs cat' 'xargs cat' 'cat' 'hi'
10109  ./pipex_bonus 'in' 'xargs cat' 'xargs cat' 'xargs cat' 'xargs cat' 'hi'
10110  ./pipex_bonus 'in' 'cat' 'cat' 'cat' 'cat' 'hi'
10111  ./pipex_bonus 'in' 'xargs cat' 'xargs cat' 'xargs cat' 'xargs cat' 'hi'
10112  ./pipex_bonus '' 'xargs cat' 'xargs cat' 'xargs cat' 'xargs cat' 'hi'
10113  valgrind ./pipex_bonus '' 'xargs cat' 'xargs cat' 'xargs cat' 'xargs cat' 'hi'
10114  valgrind --leak-check-heuristics=fd ./pipex_bonus '' 'xargs cat' 'xargs cat' 'xargs cat' 'xargs cat' 'hi'
10115  valgrind ./pipex_bonus '' 'xargs cat' 'xargs cat' 'xargs cat' 'xargs cat' 'hi'
10116  man valgrind
10117  valgrind --track-fds=yes
10118  valgrind --track-fds=yes ./pipex '/dev/urandom' 'tail' echo 'hi' // than ^C and echo $?\n
10119  valgrind --track-fds=yes time ./pipex 'in' 'xargs sleep' 'xargs sleep 5' '10'  \n
```

Some command in bash:

```bash
  499  tail < /dev/urandom | echo > hiii
  500  echo $?
  501  tail < /dev/urandom | echo > hiii
  502  echo $?
  503  tail < /dev/urandom | xargs sleep | echo > hiii
  504  echo < in | xargs echo | echo > hiii
  505  echo < in | xargs echo | echo > hiii
  506  xargs echo < in | xargs echo | echo > hiii
  507  xargs echo < in | xargs echo | xargs echo > hiii
  508  cat < in | cat | cat > hiii
  509  xargs cat < in | cat | cat > hiii
  510  xargs cat < in | cat | cat > hiii
  511  cat | cat | cat | cat 
```

## Some Commands used in eval 2 by Borkhuu (boenkhja, 30.11.2025)

Executed in zsh (execept a few I think in bash)

```zsh
10110  ./pipex Makefile cat "wc -l" out
10111  cat out
10112  valgrind ./pipex Makefile cat "wc -l" out
10113  valgrind ./pipex Makefile "sleep 2" "sleep 10" out
10114  htop
10115  valgrind ./pipex Makefile "sleep 10" "sleep 20" out
10116  which valgrind
10117  /usr/bin/valgrind ./pipex Makefile "sleep 10" "sleep 20" out
10118  unset PATH
10119  /usr/bin/valgrind ./pipex Makefile "sleep 10" "sleep 20" out
10120  /usr/bin/valgrind ./pipex Makefile "/usr/bin/cat" "/usr/bin/ls" out
10121  cat out
10122  /usr/bin/cat out
10123  ls
10124  /usr/bin/ls out
10125  /usr/bin/ls
10126  /usr/bin/valgrind ./pipex Makefile ./pipex ./pipex out
10127  /usr/bin/valgrind ./pipex Makefile "./pipex" "./pipex" out
10128  /usr/bin/valgrind ./pipex Makefile "./pipex Makefile /usr/bin/cat /usr/bin/wc -l out1" "./pipex Makefile /usr/bin/cat /usr/bin/wc -c out2" out3
10129  /usr/bin/valgrind ./pipex Makefile "./pipex Makefile /usr/bin/cat "/usr/bin/wc -l" out1" "./pipex Makefile /usr/bin/cat "/usr/bin/wc -c" out2" out3
10130  bash
10131  export PATH
10132  bash
10133  echo $PATH
10134  cd ..
10135  ls
10136  cd eval-boenkhja
10137  ls
10138  cd ..
10139  ls
10140  ls AUS_SICHT
10141  mv eval-boenkhja vog_Ci2-pipex_eval2_by_borkhuu
10142  ls
10143  mv vog_Ci2-pipex_eval2_by_borkhuu AUS_SICHT
10144  ls
10145  cd AUS_SICHT
10146  ls
10147  ls -al
10148  history
10149  history | awk { } { print $1 }
10150  history | awk  { print $1 }
10151  history | awk -F '{ print $1 }'
10152  history | awk -F/ '{ print $2 }'
```

## Some commands used in eval 3 by Lukas (lwittwer, 30.11.2025)

zsh

```zsh
 9967  ./pipex_bonus Makefile cat wc "wc -l" in
 9968  cat in
 9969  ./pipex_bonus in 'xargs sleep' 'echo Hello' cat cat cat 'wc -l' out_3
 9970  env -i ./pipex_bonus in 'xargs sleep' 'echo Hello' cat cat cat 'wc -l' out_3
 9971  env -i ./pipex_bonus Makefile /usr/bin/cat /usr/bin/cat /usr/bin/wc out_3
 9972  env -i ./pipex_bonus Makefile /usr/bin/cat bin/cat /usr/bin/wc out_3
 9973  env -i ./pipex_bonus Makefile /usr/bin/cat /bin/cat /usr/bin/wc out_3
 9974  env -i ./pipex_bonus Makefile /usr/bin/cat /bin/cat /usr/wc out_3

 9985  env -i ./pipex_bonus Makefile /usr/bin/cat /bin/cat /bin/wc out_3
 9986  env -i ./pipex_bonus Makefile /usr/bin/cat /bin/bat /bin/wc out_3
 9987  env -i ./pipex_bonus Makefile /usr/bin/cat bat /bin/wc out_3
```