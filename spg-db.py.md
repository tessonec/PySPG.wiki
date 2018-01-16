# spg-db.py

This script allows you to create/manipulate/manage the databases containing the set of values you have defined in your [Parameters-File](parameters.dat) file.

You can just rung the script and a command line will be prompted. 

    [user@localhost] spg-db.py
    | spg-db :::~ 

You can also give (from the operating system's command line) some commands as arguments

    [user@localhost] spg-db.py init parameters.sqlite`



## Commands
The list of commands available in that restricted command line are:

### cd 
Changes into a given directory 
### info
    info REGEXP 

prints the information of the results databases, filtered by a regular expression, or by its id
prints the information of the results database

    | spg-db :::~ info *
     ---    4: network-gen-modular-pa-nonempty/results-1.sqlite
       -+ status: R / total = 816*400 / D: 103850 (127.26716) - R: 28 - E: 0 
       -+ queue = * / w=1.00000 
     ---    3: network-gen-modular-pa-nonempty/results-2.sqlite
       -+ status: R / total = 408*400 / D: 103563 (253.83088) - R: 24 - E: 0 
       -+ queue = * / w=1.00000 
     ---    2: network-gen-modular-pa-nonempty/results-3.sqlite
       -+ status: R / total = 408*400 / D: 103916 (254.69608) - R: 49 - E: 0 
       -+ queue = * / w=1.00000 
     ---    1: network-gen-modular-pa-nonempty/results-4.sqlite
       -+ status: R / total = 408*400 / D: 86313 (211.55147) - R: 67 - E: 17358 
       -+ queue = * / w=1.00000 
### load
    load DB_NAME|DB_ID

loads one of the registered databases from the master database and sets it as the currently loaded one

### pause / stop / start
sets the database status as paused/stopped/started in the master database

### deregister
removes the currently loaded database from the list of registered ones (NOT from the hard drive)

### clean
resets all the results from the given database

### set
    set  VAR1=VALUE1[:VAR2=VALUE2]
        sets some values in the currently loaded database
        FLAGS::: -help, the possible keys are printed 


### init
    init [-flag ...] PARAMETERS_NAME|DB_NAME [VAR1=VALUE1[:VAR2=VALUE2]]
        Generates a new database out of a parameters.dat
        FLAGS::: -skip-master: the new results.sqlite is created, but gets not registered in master
                 -purge:       deletes the results.sqlite db, if it already existed 


### ls
    ls REGEXP 

lists the currently registered databases, and the ones in the current directory

### register
    register PARAMETERS_NAME|DB_NAME
registers a given results database into the master database

### run_script
    run_script SCRIPT_NAME

executes a script file with commands accepted in this cmdline parser

### shell
You can execute commands in the shell of you operating system by initing the command with a ! sign

    ! fsck /dev/sda1


