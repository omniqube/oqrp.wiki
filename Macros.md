**_This is a list of Macros and GML shortcuts/modifications available in the OQRP Engine._**

### elif
> Substitute for "else if".

### norun
> Ignore this line of code. (Use {} for multiple lines)

### defer/after
> Delay code execution until AFTER is completed. (Usage: `defer {[CODE#2]} after {[CODE#1]}`)

### log
> Shows a debug message. (Usage: log("MESSAGE"))

### implies
> Implication, `a (->) b` where if a is true, but b is false, the expression evaluates to false; otherwise, the expression evaluates to true.

### bimplies
> Bitwise implication, useful for bitmasking.

### seq
> Sequential loop composition. GML can only handle for loop composition with statement terminators (;). The shortcoming of this system is apparent in the name - (;) can only be used in statements. This is quite a disadvantage because it means that for loops typically only allow a single incrementor. Here is an example of a for loop constructed with a sequential operator:
```
for (
  var i   = 0,
      key = ds_map_find_first(map);
  key != undefined;
  key = (i++ seq ds_map_find_next(map, key))
) {
  show_message("the key at index " + string(i) + " is " + string(key));
}
```

### echo
> Show a message in the Console.

### sudo
> Run a command in the Console.

### _nxtprint
> Shows a debug message after code initialization.