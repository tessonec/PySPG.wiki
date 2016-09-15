# simulation.spg header

Each parameters.dat has to have a leading line containing the name of the executable file you intend to run:

`@execute <NAME_OF_THE EXECUTABLE>`

Remember that a `simulation.spg` file must be self-contained. So, first the executable name allows PySPG to determine whether the parameters/iterators passed later belong (or not) to the lexicon understood by the executable. 


# Iterator types
In a **simulation.spg** file, each following line corresponds to one [iterator](Iterator). In principle, iterators can be of three different types:


## Constant Iterator
A line with a leading colon, **:**, a variable name, and its fixed value. An example for the variable _D_ having a value of 2.5 is

`:D 2.5`

## Fixed Data Iterator
A line with a leading period, **.**, a variable name, and a (blank separated) set of values the variable is going to take. For example, for a variable _k_ adopting the values 0.5, 3.5, 7.2, 10.2, the writing of the operator should be

`.D 0.5 3.5 7.2 10.2`

## Operational Iterator
It consists of a binary operator (**+**,**-**,*,**/**), the first value, the last value and the step. For example, if you want to iterate over the variable named _alpha_, and make it adopt the values [0,1,2,3,4,5,6,7,8,9,10], you should write

`+alpha 0 10 1`

If you want a geometric sequence, for _alpha_ adopting [0.25, 0.5, 1, 2, 4, 8, 16, 32, 64] the iterator needed should be

`*alpha 0.25 64 2`

Similar things apply for - and /. Note that, in general, if **@** is the operator, the iterator applies 

`iterator_value = iterator_value  **@** step`



## Input Files Iterator
A line with a leading lower-than symbol, **<**, a variable name, and a regexp (as supported by fnmatch) will iterate over the files that match the expression. For example

`<edges_filename *.edges`

will iterate over all the files with extension .edges in the current directory

# Variable substitution

When an iterator is a constant one, there are some replacements that are possible. **[VAR_NAME]** (square brackets around a recognised variable) will be replaced by the current variable value, whereas  **{VAR_NAME}** (curly brackets surrounding a recognised variable name) will be replaced by the variable name and its value. For example, the two lines

`.n_agents 100`

`:n_sites [n_agents]`

`:output_file {n_agents}.dat`

will be replaced into

`:n_sites 100` 

`:output_file n_agents-100.dat`

Moreover, mathematical expressions can be used:
`:n_sites [n_agents]/10+2`

will get replaced by
`:n_sites 12`


