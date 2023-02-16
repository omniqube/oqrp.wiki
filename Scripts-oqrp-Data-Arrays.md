# Arrays

***

### array(args)
Compiles the provided arguments into a given array.

### array_add(array, args)
Adds the provided arguments into an existing array.

### array_sort(array, asc)
Sorts a number array based on size, asc = ascending.

### array_explode(array, delimiter)
Returns an array of strings parsed from a given string of elements separated by a delimiter.

```
names = "Juliett,Victor,Mike,Charlie,Romeo,Oscar";

array = array_explode(",", names);

//  array[0] == "Juliett"
//  array[1] == "Victor"
//  array[2] == "Mike"
//  array[3] == "Charlie"
//  array[4] == "Romeo"
//  array[5] == "Oscar"
```
