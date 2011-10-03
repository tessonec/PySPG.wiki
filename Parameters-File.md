In a **parameters.dat** file, each line corresponds to one [iterator](Iterator). In principle, iterators van be of three different types:

## Constant Iterator
A line with a leading colon, **:**, a variable name, and its fixed value. An example for the variable _D_ having a value of 2.5 is

`:D 2.5`

## Fixed Data Iterator
A line with a leading period, **.**, a variable name, and a (blank separated) set of values the variable is going to take. For example, for a variable _k_ adopting the values 0.5, 3.5, 7.2, 10.2, the writing of the operator should be

`.D 0.5 3.5 7.2 10.2`

## Operational Iterator
It consists of a binary operator (**+**,**-**,**\***,**\/**), the first value, the last value and the step. For example, if you want to iterate over the variable named _alpha_, and make it adopt the values [0,1,2,3,4,5,6,7,8,9,10], you should write

`+alpha 0 10 1`

If you want a geometric sequence, for _alpha_ adopting [0.25, 0.5, 1, 2, 4, 8, 16, 32, 64] the iterator needed should be

`*alpha 0.25 64 2`

Similar things apply for - and /. Note that, in general, if **@** is the operator, the iterator applies 

`iterator_value = iterator_value  **@** step`

