# Specification

#### ❕ All of the below have not yet been implemented

## Datatypes

### Strings

```py
"This is a string\n"
'Hello, World!\n'
```

### Number

```py
10328
142.32
```

### Boolean

```py
doğru
yanlış
```
## Keywords

### de
used to display datatypes to the screen
```py
"Hello, World!\n" de
1232 de ' ' de
doğru de
```
#### Stdout
```stdout
Hello, World!
1232 doğru
```

### ise
if statement in tr-lang
check conditions!
```py
10 0 > ise
  "Hello\n" de
son
```

### yoksa
else statement in tr-lang
What dould you do if `if` was wrong?
```py
10 0 < ise
  "How did we get here?\n" de
yoksa
  "The universe still works!\n" de
son
```

### son
ends an if block

## Comments
so how do you comment code? just start a block comment with `-*` and end it with `*-`
```
-* This will be ignored by tr-lang *-
-* "This won't do anything" de *-
```