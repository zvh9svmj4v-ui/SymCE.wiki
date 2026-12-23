# TI-BASIC Programs

A TI-BASIC program can use SymCE. Write the commands straight into the program:

```
FACTOR(X²-1)→Str1
Disp Str1
Disp SOLVE(X²=2,X)
```

- In the program editor, press 2nd MATH, then LEFT to Alg, Calc or Geo, and pick a command. SymCE types its name for you. You can also type the name in capitals with ALPHA, then `(`.
- The answer is a string. Store it in a string such as `Str1`, or show it with `Disp`.
- Your program is never changed. SymCE runs a hidden copy of it.
- If the last line is a SymCE command (no `Disp`), the home screen shows that answer in place of `Done`, and UP keeps it. `Disp` lines are not kept in the history; that is how every TI-84 works.
- If a command fails, the error screen offers `2:Goto`, which opens your program at that command.
- `expr("FACTOR(X²-1)")` works too.
- Limits: a program over about 8000 bytes, an archived program, or very little free RAM runs without this feature.

For the commands themselves, see [[Commands]]. Back to [[Home]].
