This page contains information about Scripts and Scripting Resources used in The OQRP Engine. Navigation is identical to the file structure in the engine itself. Use the sidebar to navigate this page. Folders and files are marked with large and medium headings, while individual functions are marked with small headings.
***

# Data

## Arrays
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
## Grids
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

***
## Lists
Location: Scripts/oqrp/Data/Lists

### ds_list_add_list(parent, list)
> Adds a list to a given list and marks it. Marking ensures the data of a nested list is included when its parent is encoded as JSON, as well as destroyed when the parent is.

### ds_list_add_map(parent, map)
> Adds a map to a given list and marks it. Marking ensures the data of a nested map is included when its parent is encoded as JSON, as well as destroyed when the parent is.

### ds_list_cv(list, sample)
> Returns the coefficient of variation for values in a list. Computes for a sample or entire population (default). The coefficient of variation (CV) is defined as the ratio of the standard deviation σ to the mean μ. It shows the extent of variability in relation to the mean of the population.

### ds_list_flip(list)
> Rearranges the values of a list in reverse order.

### ds_list_geometric_mean(list)
> Computes the geometric mean of values in a list. The geometric mean of a data set {a1,a2,…,an} is given by:

> ![image](https://user-images.githubusercontent.com/62673478/219451919-11dca98a-bd5f-4b91-b9db-7cdde23eab64.png)

### ds_list_max(list)
> Returns the maximum value in a list. If the list is empty, undefined is returned. All list elements must be comparable.

### ds_list_mean(list)
> Returns the arithmetic mean of values in a list. If the list is empty, undefined is returned.

### ds_list_median(list)
> Returns the median of the values in the given list.

### ds_list_min(list)
> Returns the minimum value in a list. If the list is empty, undefined is returned. All list elements must be comparable.

### ds_list_pop_standard_deviation(list)
> Returns the population standard deviation for values in a list. In statistics, the standard deviation (SD) (represented by the Greek letter sigma, σ) is a measure that is used to quantify the amount of variation or dispersion of a set of data values. A low standard deviation indicates that the data points tend to be very close to the mean (also called the expected value) of the set, while a high standard deviation indicates that the data points are spread out over a wider range of values.

> ![image](https://user-images.githubusercontent.com/62673478/219452845-4d5e8eac-10b4-4c6b-ac4a-46b6019fa997.png)

### ds_list_range(list)
> Returns the range of the values in a list. If the list is empty, undefined is returned.

### ds_list_select_relative(current, delta, list)
> Returns a value from a list data structure in a position relative to a given value. If a relative position is beyond exents of list, the position is clamped to be within range. If current value isn't among the choices, the return value is undefined. If current value is in the list more than once, the behavior is not defined.

### ds_list_select_relative_wrap(current, delta, list)
> Returns a value from a list data structure in a position relative to a given value. If a relative position is beyond extents of the list, the position is wrapped around until it is within range. If current value isn't among the choices, return value is undefined. If current value is in the list more than once, the behavior is not defined.

### ds_list_standard_deviation(list, sample)
> Returns the standard deviation for values in a list. Computes for a sample or entire population (default). In statistics, the standard deviation (SD) (represented by the Greek letter sigma, σ) is a measure that is used to quantify the amount of variation or dispersion of a set of data values. A low standard deviation indicates that the data points tend to be very close to the mean (also called the expected value) of the set, while a high standard deviation indicates that the data points are spread out over a wider range of values.

> ![image](https://user-images.githubusercontent.com/62673478/219453357-4c00ec96-8129-4895-b287-e2736b147d35.png)

### ds_list_standard_score(list, pos)
> Returns the standard score (z-score) of the value at a position in a list. A standard score is the distance of a value from the mean measured in standard deviations. If the list is empty, undefined is returned. In statistics, the standard score is the (signed) number of standard deviations an observation or datum is above the mean. Thus, a positive standard score indicates a datum above the mean, while a negative standard score indicates a datum below the mean. It is a dimensionless quantity obtained by subtracting the population mean from an individual raw score and then dividing the difference by the population standard deviation. The standard score of a raw score x is `z = (x-μ)/σ` where μ is the mean of the population; σ is the standard deviation of the population.

### ds_list_sum(list)
> Returns the sum of all values in a list. If the list is empty, undefined is returned. All list elements must be comparable.

### ds_list_sum_of_squares(list)
> Returns the sum of squares of all values in a list. The sum of squares, or sum of squared deviation scores, is a measure of variability in a data set. If the list is empty, undefined is returned.

> ![image](https://user-images.githubusercontent.com/62673478/219454140-c63d3de8-647e-42c8-9d24-d109c4b71a56.png)

### ds_list_sum_squares(list)
> Returns the sum of squares of all values in a given list. If the list is empty, undefined is returned.

### ds_list_variance(list, sample)
> Returns the variance of the values in a given list. Computes for a sample or entire population (default). In probability theory and statistics, variance measures how far a set of numbers is spread out. A variance of zero indicates that all the values are identical. Variance is always non-negative: a small variance indicates that the data points tend to be very close to the mean (expected value) and hence to each other, while a high variance indicates that the data points are very spread out around the mean and from each other. In general, the population variance of a finite population of size N with values xi is given by ![image](https://user-images.githubusercontent.com/62673478/219454478-4fdae329-d76f-430e-934d-0da416963cbf.png) where ![image](https://user-images.githubusercontent.com/62673478/219454518-ecb4a424-c843-423f-9741-6d4be8b23be7.png) is the population mean.

### ds_list_vmr(list, sample)
> Returns the variance-to-mean ratio of values in a list. Computes for a sample or entire population (default). In probability theory and statistics, the variance-to-mean ratio (VMR), like the coefficient of variation, is a normalized measure of the dispersion of a probability distribution: it is a measure used to quantify whether a set of observed occurrences are clustered or dispersed compared to a standard statistical model. It is defined as the ratio of the variance σ^2 to the mean μ.

***
## Maps
Location: Scripts/oqrp/Data/Maps

### ds_map_clone(map)
> Clones a map simply to a new copy and returns the created map.

### ds_map_deep_clone(map)
> Clones a map deeply to a new copy, cloning any nested maps and lists, and returning the created root map.

### ds_map_default_value(map,key,val)
> Returns the value of a key from a given map, inserting a default value into the map if the key does not yet exist.

### ds_map_load(file [,delim])
> Loads the contents of a file into a new map data structure, returning its id. Customizable alternative to ds_map_read.

### ds_map_save(id, file [,delim])
> Saves the contents of a given grid data structure into a file. Customizable alternative to ds_map_write.

### ds_map_mirror(id)
> Exchanges map keys with map values.