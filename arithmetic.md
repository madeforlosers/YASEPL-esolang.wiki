this is gonna be wild so strap in

# arithmetic

arithmetic in YASEPL is crazy because it doesn't work like how you'd imagine other languages doing it. it does it in order rather than following PEMDAS, or whatever javascript does

## basic arithmetic

YASEPL supports basic infix arithmetic operators as well as other operators that don't make any sense.

all operators in YASEPL are assignment operators, so keep that in mind.

|operation|operator|default right-hand if nothing is given|
|-|-|-|
|addition|`+`|1|
|subtraction|`-`|1|
|division|`/`|2|
|multiplication|`*`|2|
|exponentiation|`^`|2|
|square root|`&`|NO ARGUMENT|
|modulo|`%`|2|
|subtraction (flipped)|`:`|null|
|binary AND|`œ`|null|


all operators (except for `&`) follow the same syntax being `<[number] right-hand> {number}`
 
`&` doesn't have any arguments.

`tempvar` serves as the left-hand side of the operation and is the one that gets affected EXCEPT for `: <[number] left-hand> {number}`, which has `tempvar` as the right-hand and subtracts it from the argument given.

all of the operators (except for `:`, `œ`, and `&`) have a default right-hand if nothing is given.

example:

```
=a    ‽create variable‽
+4    ‽add 4‽
^     ‽square root it‽
**    ‽times it by 2, twice‽
&     ‽square-root it‽
<     ‽output‽
```
outputs 8. (add 4, square it, times it by 2 twice, square root it, and output)

## not basic

there are 4 "advanced" math functions in YASEPL, being these

|operator|what it does|syntax|
|-|-|-|
|`¢`|produces a random number (inclusive) and sets it to the variable currently in `tempvar`|`¢ <[number] min>,<[number] max> {any}`|
|`π`|sets the variable currently in `tempvar` to Math.PI.|no syntax|
|`≈`|sets the variable currently in `tempvar` to either Math.sin(x), Math.cos(x), or Math.tan(x) (0, 1, and 2 respectively for `choice` variable)|`≈ <[number] code>,<[number] x> {any}`|
|`(`|floor variable in `tempvar`|no syntax|

