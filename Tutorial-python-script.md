# Tutorial: how to run a python script with PySPG
This tutorial will explain step-by-step how to run a python script with PySPG for parameter studies. Note that the installation of PySPG comes with an "`example` folder in your PySPG main-dir. In there you will find a folder `random-walk-py`, which will serve as illustration for the things described below.
## Installation
Install PySPG onto your machine as described HERE. Also, within your home directory create a folder `~/run`. This will be the folder from which we will later run the parameter study. It will hold your [`parameters.dat`](wiki/parameters.dat) file as well as the [`result.sqlite`](wiki/results.sqlite) file.
## Preparation for parameter study
1. Write your simulation as python code. 