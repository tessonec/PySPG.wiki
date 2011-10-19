# What is the `base.ct` file?

The `base.ct` defines the type of the input parameters of your script. 

## The `base.ct` of the `random-walk-py` example

We will explain the structure of the `base.ct` file by examining the example file.

`choice:str:model:"UNBIASED","BIASED","MODEL2":model type`

`val:float:D:1.0:diffusion coefficient`

`val:float:drift:0.0:drift coefficient`

`val:int:filter_timesteps:0:filtering time equalts this times ts`

`val:int:simulation_timesteps:100:fnumber of timesteps in the simulation`

For the python example, only the second and third line are of interest. The second line

`val:float:D:1.0:diffusion coefficient`

defines that variable `D` has description `diffusion coefficient`, is float and if not set in the `parameters.dat` file will be assigned value `1.0`.

The third line

`val:float:drift:0.0:drift coefficient`

does the same for variable `drift`. 