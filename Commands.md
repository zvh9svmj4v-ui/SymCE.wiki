# Commands

## Menu

On the home screen, press **ALPHA** then **DOWN**. Three tabs open:

- **Algebra**: solve, factor, expand, polynomial tools, complex, trigonometry and conversions, matrices, whole numbers, step-by-step solutions, formulas
- **Calculus**: derivatives, integrals, limits, sums, series, differential equations
- **Geometry**: distance, midpoint, lines, triangle centres, transformations

Move between tabs with LEFT and RIGHT. Pick an item with its number or with ENTER. The same tabs are in **2nd MATH**.

A command typed from the menu appears in blue on the home screen.

Press `+` on any command to see its syntax, an example, and the formulas that go with it.

## Formulas

- `+` on a command shows its formulas under the help. Press `+` again for a page with all of them; UP and DOWN scroll.
- `+` on most submenu names, such as Trigonometry or Matrix, opens the formulas for that topic.
- **Formulas** is the last item of the Algebra menu (press UP at the top to reach it). It has fifteen topics: algebra rules, exponents and logs, trig identities, unit circle, triangles, areas and volumes, lines and conics, derivatives, integrals, sequences and series, probability, statistics, finance, physics and chemistry.

The formulas are for reference. The calculator does not fill them in.

## Examples

```
FACTOR(X²-4)          -> (X-2)(X+2)
FACTOR(X^4-1)         -> (X-1)(X+1)(X²+1)
EXPAND((X+1)³)        -> X³+3X²+3X+1
SOLVE(X²=4,X)         -> X=-2 or X=2
SOLVE(X²-2X-3≤0,X)    -> -1≤X≤3
DERIV(X³)             -> 3X²
INTEGRAL(X²,X,0,3)    -> 9
LIMIT(sin(X)/X,X,0)   -> 1
DISTANCE((1,1),(4,5)) -> 5
MIDPOINT((1,2),(4,7)) -> (5/2,9/2)
```

## More equations

```
SOLVE(AX²+BX+C=0,X)         -> the quadratic formula
SOLVE(X²>1 and X<3,X)       -> X<-1 or 1<X<3
SOLVE({XY=6,X+Y=5},{X,Y})   -> X=2 and Y=3 or X=3 and Y=2
SOLVE(sin(X)=cos(X),X)      -> X=π/4+πN
SOLVE(2^X=5e^(X),X)         -> X=ln(5)/(ln(2)-1)
```

In answers such as `X=π/4+πN`, N is any whole number. SOLVE does not take `and` and `or` in the same entry.

When there is no exact answer, `NSOLVE(` (Calculus, Numerical Calculations) gives one decimal solution. A third argument is a guess, to choose which one:

```
NSOLVE(X=cos(X),X)          -> X=.7390851332
NSOLVE(X²=2,X,-1)           -> X=-1.414213562
```

## More integrals

```
INTEGRAL(e^(X)sin(X),X)     -> e^(X)sin(X)/2-e^(X)cos(X)/2
INTEGRAL(1/√(X²+1),X)       -> ln(X+√(X²+1))
INTEGRAL(1/X²,X,1,1ᴇ99)     -> 1        (1ᴇ99 is infinity)
```

## Whole numbers

These are in Algebra, then Number:

```
FACTOR(1234567890)          -> 2*3²*5*3607*3803
EXACT(2^100)                -> 1267650600228229401496703205376
ISPRIME(2^31-1)             -> 1        (1 is yes, 0 is no)
NEXTPRIME(100)              -> 101
DIVISORS(12)                -> {1,2,3,4,6,12}
POWMOD(2,100,97)            -> 16
```

## Step-by-step solutions

Put a command inside `steps(` to see the work, one move per step. UP and DOWN scroll:

```
steps(solve(2X+3=7,X))
steps(deriv(X²sin(X),X))
```

## Where to go next

The full list, with every command's syntax, limits and error cases, is in [USAGE](https://github.com/zvh9svmj4v-ui/SymCE/blob/main/docs/USAGE.md).

For graphs, see [[Grapher]]. For errors, see [[Troubleshooting]]. Back to [[Home]].
