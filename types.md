**YASEPL has 6 types. number, string, list, label, varstring and varname**


most of them work exactly like they would in node.js (number, string, lists). 

## number
means a number, or a variable holding a number.

## string
means a string (text surrounded by quotes), or a variable holding a string.

## varstrings
means a string that holds the name of a variable. they are needed due to limitations of the interpreter

## varname
varstring without quotes. this is only required in very few commands.

## list
a list.



## labels

labels are points in the code that you can jump back to. You create them by using the `` ` `` command, and you can jump back to them using the `|` command.

```
=a   ‽set A to 0‽
`1   ‽create label 1‽
!a+  ‽add 1 to A‽
<    ‽output A‽
|1   ‽go back to label 1‽

‽this outputs infinitely.‽
```


not much more here. 

(maybe add more? ask someone when more is done)