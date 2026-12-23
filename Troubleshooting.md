# Troubleshooting

## Wrong answers

Versions before 2.0 could give wrong answers, for example `SOLVE(2^X/3^X=4,X)` said `2`. Update to the [latest release](https://github.com/zvh9svmj4v-ui/SymCE/releases/latest).

## Install messages

The installer checks everything before it deletes or writes. If it stops, the calculator is left as it was.

| Message | What to do |
|---|---|
| Appvar SYMCE2 is missing. | Send every `SYMCE#.8xv` from the same build. |
| Appvar SYMCE2 is from another SymCE build. | The pieces come from two builds. Send them all again. |
| A SYMCE appvar is damaged, or the appvars do not add up to one whole app | Delete every `SYMCE#` appvar, send the whole set again, then run `prgmSYMCE`. |
| Not enough RAM: SymCE unpacks its app in free RAM | Delete or archive variables, then run it again. |
| No blank flash below the last app | Free some archive (2nd mem 2), then run it again. |
| SymCE was built for OS 5.8.4 and does not know this one | Check the OS version under `2nd mem 1`. SymCE does not run on other versions. |

## After a RAM clear

A RAM clear turns off the SymCE hook, but the app stays. Open APPS, then SymCE, then press `1` to turn CAS back on.

On the first install, typing `prgmSYMCE` after a RAM clear gives `ERROR: INVALID` until AsmHook is opened from APPS.

## Error screens

SymCE shows its own error screen for a command it cannot finish. Press `1` to go back.

| Error | Meaning |
|---|---|
| `NO SOLUTION` | No real solution. For complex ones, use CSOLVE(. |
| `ALWAYS TRUE` | True for every value. |
| `TOO WIDE` | The answer is too wide for the screen. |
| `SYMCE LIMIT` | SymCE cannot do this one exactly. For an equation, try NSOLVE( for a decimal answer. |
| `SYNTAX` | Check the arguments. |
| `ARGUMENT` | An argument is in the wrong place or wrong type. |
| `DOMAIN` | Not defined for these values. |

The full list is in [USAGE](https://github.com/zvh9svmj4v-ui/SymCE/blob/main/docs/USAGE.md).

Back to [[Home]].
