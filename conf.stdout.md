# What is the `conf.stdout` file?

The `conf.stdout` file is the equivalent to the `base.ct` file for the output values. Your python script should output the result(s) to the console, separated by a `comma`, using simply the `print` function. 

## The `conf.stdout` file for the `random-walk-py` example

The file reads:

`final_position:help = signal position:texlabel = $X$`

`squared_displacement:help = squared displacement:texlabel = $S$`

The first line defines, that the first output of `print` will have name `final_position`. There is a help string `signal position` associated with it and a textlabel `$X$` for the plot function. Second line accordingly for the second print value.