## What is PySPG?

* It is a (python) library that allows you to execute programs (usually numerical simulations) in which a large amount of parameters vary systematically (a so called "parameter study") while all the data is stored in an consistent way
* It will automatically writes all your data back into a sqlite database file and generate the plots for the results and eventually analyse the data. Data storage is abstracted by the library, and you can easily interact with it through the programs provided.
* The programs can either run in a distributed cluster system or in a local computer, with PySPG scheduling the tasks, and retrieving the data automatically.
* And all of this, without having to write too much code for it.

## Pages

* [Installation instructions](wiki/Installation-instructions)

* [Tutorial: A crash course from the basics to multi-threaded running](wiki/Tutorial:-A-crash-course)

* [Input file](wiki/executable:input-file)

* [Simulation configuration](wiki/simulation.spg)

* [Commands provided](wiki/Commands)

## Status
* **How complete is it**? While there is some advanced functionality that is projected to be implemented in the future, the library itself is feature-complete and production-ready. 

* As of 02.06.2014, the latest released version is 3.9.6. 
* Version 3.X are the product of a complete rewrite form the original code-base downloadable from _SourceForge_ (1.9.9 in 2005) and of the latest commit in the old svn 2.9 in svn repository. Therefore, **use only the github versions**
