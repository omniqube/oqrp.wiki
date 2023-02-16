This page contains information about Scripts and Scripting Resources used in The OQRP Engine. Navigation is identical to the file structure in the engine itself. Use the sidebar to navigate this page. Folders and files are marked with large and medium headings, while individual functions are marked with small headings.
***

# Arrays
Location: Scripts/oqrp/Data/Arrays

### array(args)
> Compiles the provided arguments into a given array.

### array_add(array, args)
> Adds the provided arguments into an existing array.

### array_sort(array, asc)
> Sorts a number array based on size, asc = ascending.

### array_explode(delimiter, string)
> Returns an array of strings parsed from a given string of elements separated by a delimiter.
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

### array_explode_real(delimiter, string)
> Returns an array of real values parsed from a given string of elements separated by a delimiter.

### array_implode(array, delimiter)
> Returns a string of elements from a given array of strings and separated by a delimiter.
```
array[0] = "Juliett"
array[1] = "Victor"
array[2] = "Mike"
array[3] = "Charlie"
array[4] = "Romeo"
array[5] = "Oscar"
 
names = implode(",", array);
 
//  names == "Juliett,Victor,Mike,Charlie,Romeo,Oscar"
```

### array_implode_real(delimiter, array)
> Returns a string of elements from a given array of real values and separated by a delimiter.

***
# Grids
Location: Scripts/oqrp/Data/Grids

### ds_grid_delete_column(grid, col)
> Deletes from a grid the column at a given column index. The grid is reduced in width by one. Warning: Attempting to delete a column from a grid with only one column will generate an error.

### ds_grid_delete_row(grid, row)
> Deletes from a grid the row at a given row index. The grid is reduced in height by one. Warning: Attempting to delete a row from a grid with only one row will generate an error.

### ds_grid_draw(grid, x, y)
> This script will draw the contents of a grid data structure which is populated by numerical data. It performs a normalization process so that the entire range of values within the grid are drawn from black to white. While the script is very simple and lacks options, it can be especially useful for development and debugging purposes.
> ![](https://www.gmlscripts.com/images/ds_grid_draw.png)

### ds_grid_duplicate(grid)
> Creates and returns a new grid data structure that is an exact duplicate of the given grid data structure.

### ds_grid_filter_gaussian(grid, sigma)
> Performs a Gaussian convolution on a given grid. If sigma <= 0, no operation is performed.

> ![image](https://user-images.githubusercontent.com/62673478/219234733-1987082b-4f94-4cf2-9ff0-3543d7ecddac.png) Example: Image on the right has a sigma value of 5.

### ds_grid_filter_gaussian_wrap(grid, sigma)
> Performs a Gaussian convolution on a given grid, wrapping around the boundaries of the grid if needed. If sigma <= 0, no operation is performed.

### ds_grid_flood_fill(grid, x, y, val)
> Fills a bounded area within a grid with a given value. The area is bounded by values unequal to the initial value found at a given seeded position.

### ds_grid_get_bicubic(grid, x, y)
> Returns the bicubic interpolation of the sixteen grid cells surrounding the given fractional coordinate. Samples taken outside of grid are treated as zero.

> ![image](https://user-images.githubusercontent.com/62673478/219242358-2fb358b0-dec8-4161-9a0a-e07833b987f0.png) ![image](https://user-images.githubusercontent.com/62673478/219242481-dd4f7cb6-a874-4739-bfc8-2b829ee4dabd.png)

### ds_grid_get_bilinear(grid, x, y)
> Returns the bilinear interpolation of the four grid cells surrounding a given fractional coordinate. Samples taken outside of grid are treated as zero.

> ![image](https://user-images.githubusercontent.com/62673478/219242881-6eb60da0-1255-403e-93b6-932cb8150580.png) ![image](https://user-images.githubusercontent.com/62673478/219242956-de612012-2ae8-4d84-8824-0ea115c06b30.png)

### ds_grid_mirror(grid, horiz, vert)
> Rearranges the elements of a given grid by mirroring horizontally and/or vertically.

> ![image](https://user-images.githubusercontent.com/62673478/219243286-9abe2283-bf13-4917-a19a-ae0d52e4f75d.png)

### ds_grid_swap_columns(grid, col1, col2)
> Exchanges the contents of two entire grid columns.

### ds_grid_swap_rows(grid, row1, row2)
> Exchanges the contents of two entire grid rows.

### ds_grid_translate(grid, horiz, vert)
> Shifts the contents of a grid by a given number of rows and columns. The contents are shifted so that they wrap around to the opposite side of the grid data structure.

> ![image](https://user-images.githubusercontent.com/62673478/219244580-cd3ca85a-e862-4395-976a-d3e7e25449b1.png)



