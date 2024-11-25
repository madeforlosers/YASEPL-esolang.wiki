# create 'em
theres 2 ways to create variables of different types. theres `=`, and `£`. (and technically `!` but that will be explained later)

# `=`

(syntax: `= <[varname] variable>`)

creates a variable and sets it to the number 0. This does not limit what you can set the variable to. you can change it to a string, for all that I care!

this will add `variable` to `tempvar`

# `£`

(syntax: `£ <[varname] listname>`)

creates an empty list variable.

this will add `<variable name>` to `tempvar`

# use 'em

theres 3 different ways a variable is taken for a command to use. 

1. from `tempvar`
2. from the arguments as what it contains
3. from the arguments as the name of the variable (**varstring**)


## sidetrack wtf is `tempvar`

`tempvar` is a temporary variable that contains the name of the last loaded variable to use in commands. 

you can use the `! <[varname] variable (= firstvar)>` command to change it to a given variable

for example, the `+` command adds (unless stated in argument) 1 to the currently loaded variable. 

`=a+<` prints 1. `=a+3<` prints 3.

## ok what do the other ones mean

### from arguments as what it contains

gets the content of the variable itself and uses it. this is applicable to any command that also supports the same type as what the variable holds. 

This isn't labeled as a type because this works pretty much exactly how variables work when used arithmetically in javascript lol

### from arguments as what the name of the variable

*this is labeled as its own type, called **varstring***

gets the name of the variable and uses it. usually, any command that does this needs the variable name to be surrounded by quotes.

**except `!` though. that's an odd exception to it.**

(work on this)
