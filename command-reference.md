# legend

references will follow this format:

```
COMMAND <[TYPE(S)] ARG1 ( = DEFAULT)>,<[TYPE(S)] ARG2 ( = DEFAULT)>, ... {TEMPVAR TYPE(S)}
```
there will be a space between the command in the arguments **IN THE REFERENCE** to lessen confusion reading the reference. in practice, this will **NOT WORK**. you **CAN NOT** have spaces between the code and arguments in YASEPL. 

at the end, if the command uses tempvar, there will be `{[TEMPVAR TYPE(S)}` at the end of the reference. this is to show what type `tempvar` has to be for the command to work.


## types:

|name|meaning|
|-|-|
|number|means a number, or a variable holding a number.|
|string|means a string (text surrounded by quotes), or a variable holding a string.|
|varstring (type)|means a string that holds the name of a variable.|
|varname|varstring without quotes. this is only required in very few commands.|
|list|means a varstring holding a list (OR a literal list if said in curly brackets).|
|label|a number that correlates to a valid label.|
|any|means any variable type except a varstring or label.|

## definition table

|name|definition|
|-|-|
|`tempvar`|name of a variable that is temporarily set in current memory that is required for most commands. `tempvar` is NOT a variable in YASEPL. it HOLDS the name of a variable. if it is said that `tempvar` is set to something, it means it is editing the variable that is LISTED inside `tempvar` |
|`firstvar`|name of the first defined variable.|

# list!!!!

## `# <[any] output>`
outputs `output` to stdout without a newline.

## `> <[any] output>`
outputs `output` to stdout with a newline.

## `< {any}`
outputs `tempvar` to stdout with newline.

## `! <[varname] variable (= firstvar)>`
puts `variable` into `tempvar`

## `' {any}`
prompts user for input and sets it to `tempvar`.

## `= <[varname] variable>`
declares a variable with the name `variable`. puts variable into `tempvar`. 

## `$ <[number, string] item (= 1)> {any}`
sets `tempvar` to `item` as a float.

## `) <[any] item> {any}`
sets `tempvar` to `item` without mutation.

## `; <[string] string>,<[number] amount> {any}`
repeats `string` an amount of `amount` times, and sets it to `tempvar`

## `+ <[number] right-hand (= 1)> {number}`
adds `right-hand` to `tempvar`.

## `- <[number] right-hand (= 1)> {number}`
subtracts `right-hand` from `tempvar`.

## `/ <[number] right-hand (= 2)> {number}`
divides `tempvar` by `right-hand`.

## `* <[number] right-hand (= 2)> {number}`
multiplies `tempvar` by `right-hand`.

## `^ <[number] right-hand (= 2)> {number}`
exponentiates `tempvar` by `right-hand`.

## `& {number}`
square-roots `tempvar`.

## `% <[number] right-hand (= 2)> {number}`
modulo `tempvar` by `right-hand`.

## `~ {any}`
outputs `tempvar` to stdout without newline.

## `( {any}`
mutates `tempvar` into an integer.

## `: <[number] left-hand> {number}`
subtracts `left-hand` by `tempvar`, sets it to `tempvar`

## `? <[number] n>`
jump to the `n`th instruction.

## `@ <[label] true (= 1)>,<[label] false (= null)> {number}`
checks if `tempvar` is equal to 1. if it is true, jump to label `true`. if it isn't, jump to `false` if it is NOT null. if all else, continue regularly

## `[ <[label] true (= 1)>,<[label] false (= null)> {number}`
checks if `tempvar` is NOT equal to 1. if it is true, jump to label `true`. if it isn't, jump to `false` if it is NOT null. if all else, continue regularly

## `] <[label] true (= 1)>,<[label] false (= null)> {number}`
checks if `tempvar` is equal to 0. if it is true, jump to label `true`. if it isn't, jump to `false` if it is NOT null. if all else, continue regularly

## `} <[number] operatorCode (= 1)>,<[any] compareTo (= 1)>,<[label] true (= 1)>,<[label] false (= null)> {any}` 
This is a wide-range comparison command. `operatorCode` is the comparison operator choice, `compareTo` is what to compare against `tempvar`, and the rest you probably can guess considering the last few commands.

operatorCode reference:

|code|operator it refers to|
|-|-|
|1|`>`|
|2|`<`|
|3|`==`|
|4|`<=`|
|5|`>=`|
|6|`== undefined`|
|7|`!=`|
|8|`== null`|

essentially: `tempvar <operatorCode> compareTo`

options 6 and 8 don't use the `compareTo` argument, so it doesn't matter what you set it to if you chose any of those.

## `| <[label] label (= 1)>`
jump to the label `label`.

## ``​` <[label] label>``
define a label with the number `label`.

## `¢ <[number] min>,<[number] max> {any}`
creates a random number between `min` and `max` (inclusive) and set it to `tempvar`.

## `£ <[varname] listname>`
create a list with the name `listname`, and put it into `tempvar`.

## `¤ <[number] index>,<[any] item> {list}`
sets item in `tempvar` at index `index` to `item`.

## `¥ <[number] index>,<[list] list> {any}`
gets an item from `list` at index `index` and sets it to `tempvar`.

## `§ {list}`
removes the last item of `tempvar`.

## `© <[any] item> {list}`
pushes `item` to `tempvar`.

## `± <[string] item> {string}`
splits `tempvar` into a list every time `item` occurs.

## `® <[varstring (string, list)] item> {any}`
sets `tempvar` to the length of `item`.

## `» {number}`
sets `tempvar` to a character with the code of `tempvar`. essentially `chr(tempvar)`

## `° {any}`
sets `tempvar` to undefined

## `™ <[list] listname>,<[any] item> {any}`
sets `tempvar` to the index of `item` in `listtname`.

## `š {number}`
literally `console.log(String.fromCharCode(tempvar))`

## `› {number}`
literally `process.stdout.write(String.fromCharCode(tempvar))`

## `œ <[number] right-hand> {number}`
does a bitwise AND comparison between `tempvar` and `right-hand`, and sets it to `tempvar`

## `Ŕ <[number] dateCode>,<[number] date (= Date.now())> {any}`
Can get a wide variety of types of dates and sets it to `tempvar`. similar to `}`, this uses a code (`dateCode`)

|code|what it refers to|
|-|-|
|0|`new Date()`|
|1|`new Date().getDate()`|
|2|`new Date().getFullYear()`|
|3|`new Date().getMonth()`|
|4|`new Date().getDay()`|
|5|`new Date().getHours()`|
|6|`new Date().getMinutes()`|
|7|`new Date().getSeconds()`|
|8|`new Date().getMilliseconds()`|
|9|`new Date().getTime()`|

## `ſ <[any] item> {any}`
concatenates `tempvar` with `item`.

## `π {any}` 
sets `tempvar` to Pi.

## `≈ <[number] code>,<[number] x> {any}`
sets `tempvar` to either sin(`x`), cos(`x`), or tan(`x`) (0, 1, and 2 respectively for `code`).

## `← <[varstring (string)] string>,<[number] max> {any}`
cuts off `string` at the `max`th place and sets it to `tempvar`.

## `↔ <[varstring (string)] string>,<[number] min>,<[number] max> {any}`
slices off a substring from `string`, starting at `min` and ending at `max` and sets it to `tempvar`.

## `‽ < ANYTHING HERE > ‽`
comment.



