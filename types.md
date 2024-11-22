**YASEPL has 4 types. number, string, list, and labels** (technically there's one more (varstring) but its a subtype of string lol)

they work exactly like they would in node.js (except for labels). 

## labels

labels are points in the code that you can jump back to. You create them by using the `` ` `` command, and you can jump back to them using the `|` command.

```
=a   ¿"set A to 0"
`1   ¿"create label 1"
!a+  ¿"add 1 to A"
<    ¿"output A"
|1   ¿"go back to label 1"

¿"this outputs infinitely."
```

## varstrings

varstrings are just variables, as strings. Sometimes they are needed for commands because of limitations with the interpreter.

not much more here. 

(maybe add more? ask someone when more is done)