# Tutorial: how to run a python script with PySPG
This tutorial will explain step-by-step how to run a python script with PySPG for parameter studies. Note that the installation of PySPG comes with an "`example` folder in your PySPG main-dir. In there you will find a folder `random-walk-py`, which will serve as illustration for the things described below.

## Installation
Install PySPG onto your machine as described HERE. Also, within your home directory create a folder `~/run`. This will be the folder from which we will later run the parameter study. It (or subfolders) will hold your [`simulation.spg`](simulation.spg) file as well as the [`simulation.spgql`](results.sqlite) file for your study.

## Preparation for parameter study - installation of your script

1. Write your simulation as python code, compatible with PySPG, as explained HERE. Put it in some project folder (here: the example folder `random-walk-py`).

2. In the same folder, create files [`random-walk.ct`](base.ct), [`random-walk.stdout`](conf.stdout) and [`MAKEFILE`](Makefile-python). Refer to the wiki pages of the files for explanations.

3. From within the project folder, run `make install`. This will copy the specifications into the right folders in your `~/opt` dir.

## Specifying and running the parameter study
After your script has been "installed" for PySPG, you have to define you parameter study (the parameter space) and run PySPG.

1. Go to any directory (e.g. `~/run`). In here, create your specification for the simulation study, by creating file [`simulation.spg`](simulation.spg). Refer to the wiki page for explanation.

2. From within the same directory, run `spg-db.py init -repeat 10 simulation.spg`. This will create a sqlite database file `simulation.spgql` within the same directory (in this case `~/run`), containing the layout of the tables and the specification of all parameter combinations you want to probe.

3. Run `spg-run.py simulation.spgql`. This will run your parameter study and fill the tables of `simulation.spgql` with the results. 

4. At any point, you can run `spg-results.py save_csv -raw_data simulation.spgql` to get a CSV file (actually a tab-separated file) with the output of the simulation.

5. Voila! 

## Getting results out of the database
To get the results out of the database in a convenient way, refer to the manual of [`spg-results`](spg-results).