In a **parameters.dat** file, each line corresponds to one [iterator](Iterator). In principle, iterators van be of three different types:

## Constant Iterator
A line with a leading colon, **:**, a variable name, and its fixed value. An example for the variable _D_ having a value of 2.5 is

`:D 2.5`

## Fixed Data Iterator
A line with a leading period, **.**, a variable name, and a (blank separated) set of values the variable is going to take. For example, for a variable _k_ adopting the values 0.5, 3.5, 7.2, 10.2, the writing of the operator should be

`.D 0.5 3.5 7.2 10.2`

## Operational Iterator

