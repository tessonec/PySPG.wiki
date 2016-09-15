# A crash course from the basics to multi-threading

This is the transcription of a bunch of e-mails. But serves the purpose 

## SPG-sation of code
spg-ising the code means stripping it off from all the parameter loops. It must run a single parameter set. It also reads a configuration file. And produces some text output (blank separated)

In all the following examples, we take a name nakamoto.py as executable file. It may be anything else, just replace the name accordingly. Any of the examples in the corresponding directory works in the same way

Running a simple parameter set
1) Run the simulation. Any program must  receive as argument the input file

in Linux it is simply

     python nakamoto.py input.dat

If you make nakamoto.py executable ( command in linux 'chmod u+x nakamoto.py' ) you can simply run

     ./nakamoto.py input.dat

This should execute nakamoto.py with input.dat as input.

Upon execution, it must output a set of numbers…..

2) If you look at nakamoto.stdout you will see that each column in the output is specified by a row in nakamoto.stdout

3) If you open with the nakamoto.ct with a text editor, you will see that you have a list of all the input variables you need for the program. You see that some are integers, some float… The third column (after : ) is the default value if you do not specify it in the input.dat file.  For example net_delay is given a value of 60 because it is not in input.dat

4) Now you understood the logic:

nakamoto.ct specifies the INPUT VARIABLES
nakamoto.stdout specifies the set of outputs of your program
nakamoto.py outputs all measurements as SIMPLE NUMBERS WITHOUT ANY FANCIFYING STRING.


And in our example, input.dat is an incarnation of parameter values. The file can have any name, just run 

     python nakamoto.py WHATEVERFILENAME.WHATEVEREXTENSION


5) If you want to add additional input parameters that the program will use, you need to add them obviously into the nakamoto.py but also to the nakamoto.ct (following the same examples in the file)

6)  If you want to add additional outputs (i,e, new measurements) you must add them also to the nakamoto.stdout. 


> Code works well. As practice, I have tried to add one more input 'block interval' and one more output 'repetition time'. Please instruct next step.

Beautiful ,.. congratulations!

## Iterating over parameters (single threaded running)

Now to our business... You got the idea that your simulations produces the results for a single parameter set. In our case it was

     ./nakamoto.py input.dat

input.dat had the input parameters. One thing that is important to remark is that in an input.dat the order of the parameters doesn’t matter. It will always work.

Now let us create a full-blown simulation, where a parameter varies … Let us take the previous input.dat file as template.. Let us imagine we want to vary the nodes_conn from 5 to 20 for all the values in nodes_conn, i.e. 5,6,7,8…. 20

If this is the case, we can create a file named simul-example.spg (the convention is to have the .spg extension)

     @execute nakamoto.py
     :simulating_days 1
     :num_nodes 100
     +nodes_conn 5 20 1


The first line tells the name of the command to execute
The second and third lines are led by a : (i.e. a colon ) this means that this parameter is kept constant
The fourth row is led by a + and then after the parameter there are three numbers… it means that nodes_conn will iterate from 5 to 20 with a step of 1, i.e. it will sum (+) 1 to the previous value until it reaches 20
Non written parameters in this file have their default value (defined in the nakamoto.ct) 

With this in mind, the nice thing is that you can create a file like this one

     @execute nakamoto.py
     :simulating_days 1
     *num_nodes 20 20480 2
     +nodes_conn 5 20 1

meaning that num_nodes will iterate also, taking values 20, 40, 80, 160, … 20480. It is important to mention that in the simulation defined now, the first set of parameters will have (consecutively) the following values

     num_nodes 20
     nodes_conn 5

     num_nodes 20
     nodes_conn 6

     ... 

     num_nodes 20
     nodes_conn 20

     num_nodes 40
     nodes_conn 5

          

     num_nodes 20480
     nodes_conn 20


All the parameter variation can be setup as you wish. and the order of the variables is arbitrary as well... The number of iterators is simply limited by the number of parameters you have

Now, there is also another interesting iterator that is the following:

     .num_nodes 20 100 5000

It is led by a . and it means that num_nodes takes all the values written to the right (as if it was a list), i.e. 20, 100, and 5000

Important note: There can be no blank lines in the .spg file. Even not below the last line. A bug that will be fixed someday


Now that you understood how to create a full simulation project, you can execute the following:

1) initialise the simulation

     spg-db.py init simul-example.spg

Alternatively, you can also 

     spg-db.py init --repeat=100 simul-example.spg

If you want to repeat each parameter set 100 times

2) Now, you run the simulation

     spg-run-standalone.py simul-example.spg

3) After it has finished running (or while it is running!), you can get the output of your simulation

     spg-table.py save_table simul-example.spg

Become familiar with all of this. Once this works, I will show to you how to run in multiple threads. It is trivial.

A shorter way

In a single-threaded setup, the simulations can be run also in the following way:

     spg-run-standalone.py --init simul-example.spg

Or, if you want multiple repetitions...

     spg-run-standalone.py --init --repeat 100 simul-example.spg

Trying to run in this multiple times would give you an error, because the --init tries to regenerate the database containing the simulation results that was already generated by the previous iteration. The solution for this is in two ways:

Preserving previous simulation runs: obviously, run it without the --init
     spg-run-standalone.py  simul-example.spg

Removing previous simulation runs: 
     spg-run-standalone.py --purge --init  simul-example.spg
(as always, the --repeat is optional)


### Triaging errors


As for spg, I got trouble. I run the command as you written. Only for the second command, I delete the bar, otherwise it report error. Here is how it looks.
-----------------------------------
> shaowen@satoshi:~/data$ spg-db.py init simul_setting.spg
>  **-- init       - 2: '/home/shaowen/data/simul_setting.spgql'

> shaowen@satoshi:~/data$ spg-run-standalone.py simul_setting.spg
> [spg-run-standalone.py -   MSG ] running simulation

> shaowen@satoshi:~/data$ spg-table.py save_table simul_setting.spg
>   +- table:  'simul_setting_results.csv'
---------------------------------------

The problem is csv file turns out to be empty. In fact, in the second step(running simulation), it takes less than 1 second, which means the code is not really running. Attached is the spg files I'm using(I tried + and * as well).


There were a couple of really minor issues. 

First, let me tell you something…

If you run

     spg-run-standalone.py --test-run simul_setting

It will run only for a single parameter set. Upon termination, you will get three files for example 
     simul_setting_2.tmp_input
     simul_setting_2.tmp_stdout
     simul_setting_2.tmp_stderr


(the number will vary)

the file tmp_input has the old input.dat file we have been talking about. 
the file tmp_stdout has the things that the program printed as output 
the file tmp_stderr has the error messages 

1) 

     tessonec@satoshi:~/data2$ spg-run-standalone.py --purge --init --test-run simul_setting
     [spg-run-standalone.py -   MSG ] initialising database
     [spg-run-standalone.py -   MSG ] running simulation
     tessonec@satoshi:~/data2$ cat simul_setting_1.tmp_input 
     simulating_days 2

You see that everything is fine here

     tessonec@satoshi:~/data2$ cat simul_setting_1.tmp_stderr 
     /bin/sh: 1: ./nakamoto.py: Permission denied

So, this is the first problem: nakamoto.py is not executable (in Unix, any file can be executed, but it must have a flag that mentions it)

You can see if  file is executable by executing

     tessonec@satoshi:~/data2$ ls -la nakamoto.py
     -rw-rw-r-- 1 tessonec tessonec 23770 Aug  9 18:04 nakamoto.py

There should be an x after the first ‘rw” in the first column (the first rw  means that you can read and write this file)
So, to correct this you do

     tessonec@satoshi:~/data2$ chmod a+x nakamoto.py
     tessonec@satoshi:~/data2$ ls -la nakamoto.py
     -rwxrwxr-x 1 tessonec tessonec 23770 Aug  9 18:04 nakamoto.py

Now, you see that nakamoto.py has an x after the rw, so that was it



Now, the second problem (this one, many people would have had a lot of trouble to find out)


     tessonec@satoshi:~/data2$ spg-run-standalone.py --test-run simul_setting
     [spg-run-standalone.py -   MSG ] running simulation
     tessonec@satoshi:~/data2$ cat simul_setting_2.tmp_stderr 
     /bin/sh: 1: ./nakamoto.py: not found

How is is saying it if nakamoto.py is there??? Remember that the tmp_input file has the input to be read by the execution, so let us run it barebones, without spg


     tessonec@satoshi:~/data2$ ./nakamoto.py simul_setting_2.tmp_input 
     bash: ./nakamoto.py: /usr/bin/python^M: bad interpreter: No such file or directory

Now the reason is clear: You edited nakamoto.py in windows (with this nonsense newline+carriage return) whereas Unix systems use just newline so Linux cannot understand who should execute nakamoto.py. Converting it into unix format is as simple as running

     tessonec@satoshi:~/data2$ dos2unix nakamoto.py
     dos2unix: converting file nakamoto.py to Unix format ...

Now it runs,  (in the next command --init does the same as running spg-db.py init but in a single line …. --purge removes the old initialisation, i.e. removes any trace of previous runs. Use this --purge with care, it is in general good advice to just create a new .spg file)…

To avoid this in the future, setup notepad++ to edit the text files in Unix format. There is for sure an option.

So now it  runs 

     tessonec@satoshi:~/data2$ spg-run-standalone.py --init --purge simul_setting
     [spg-run-standalone.py -   MSG ] initialising database
     [spg-run-standalone.py -   MSG ] running simulation
     Traceback (most recent call last):
       File "/opt/bin/spg-run-standalone.py", line 72, in <module>
         executor.dump_result()
       File "/opt/lib/spg/simulation/ensemble.py", line 305, in dump_result
         self.execute_query(cc)
       File "/opt/lib/spg/simulation/ensemble.py", line 60, in execute_query
         ret = [i for i in self.cursor.execute(query, args)]
     sqlite3.OperationalError: 11 values for 12 columns

... and fails

Doing another test-run gives the explanation:

     tessonec@satoshi:~/data$ cat simul_setting_2.tmp_stdout
     2 82 0.150087260035 573 487 86 236.972121349 3524.02177111
     126.827055931

You see that the problem was that the new variable you added was not printed in the same line.  I corrected it


Now...


     tessonec@satoshi:~/data2$ spg-run-standalone.py --init --purge simul_setting
     tessonec@satoshi:~/data2$ spg-table.py save_table simul_setting
       +- table:  'simul_setting_results.csv'
     tessonec@satoshi:~/data2$ cat simul_setting_results.csv 
     simulating_days,max_branch,num_branch,orph_blc_rate,num_blocks,num_onchain_blocks,num_orph_blc,mean_prop_time,max_prop_time,repetition_time
     2,1.0,32.0,0.121212121212,264.0,232.0,32.0,220.916772145,2059.38219634,58.092621088
     4,2.0,96.0,0.161129568106,602.0,505.0,97.0,267.297817995,3706.050951,123.361490965
     6,2.0,127.0,0.142857142857,903.0,774.0,129.0,249.813928746,3174.45938043,187.399448872
     8,1.0,179.0,0.152860802733,1171.0,992.0,179.0,241.76797772,2189.52417497,245.869639158
     10,2.0,179.0,0.124914207275,1457.0,1275.0,182.0,238.332228834,3368.49766667,320.849345922

So it works :)

You can follow all this steps in your own files. Otherwise, they are also in my home directory.



## Iterating over parameters (multithreaded running)

Multi-threading is the next piece of the puzzle.

Now you know the command ‘cat’, so the following makes perfect sense for you

     [tessonec@lacar-vm:nakamoto-abm] cat simul_setting.spg
     @execute nakamoto.py
     .num_nodes 100
     :simulating_days 2
     *net_delay 0.01 1000 2

So, this is what we want to run. It is a bit more involved that spg-run-standalone because standalone running encapsulates (for simplicity) some of the steps required. The first thing is that s simulation file (.spg) must be initialised. Initialising also registers it in a central database and makes it ready to run in a multi-threaded environment… In the following command, I am telling that I want to repeat the iteration over all the parameters in simul_setting.spg 10 times (hence, the --repeat=10)

     [tessonec@lacar-vm:nakamoto-abm] spg-db.py init --repeat=10  simul_setting.spg 
      **-- init       - 1: '/mnt/hgfs/tessonec/Development/nakamoto-abm/simul_setting.spgql’   


I can list all the “registered” simulation files and even get information about their status

     [tessonec@lacar-vm:nakamoto-abm] spg-db.py ls
      --- registered dbs
         1: simul_setting.spgql (1.00000)
      --- cwd matches found
     : simul_setting.spgql 
     [tessonec@lacar-vm:nakamoto-abm] spg-db.py info 1
      ---    1: simul_setting.spgql
        -+ status = R /  weight: 1.00000 
        -+ total  = 17*10 / done: 0 (0.00000) - running: 0 - error: 0 


Now, I can see the current configuration and setup how many threads I want to run concurrently

     [tessonec@lacar-vm:nakamoto-abm] spg-db.py get_jobs
      +--- no_jobs = 8 
     [tessonec@lacar-vm:nakamoto-abm] spg-db.py set_jobs 4
     [tessonec@lacar-vm:nakamoto-abm] spg-db.py get_jobs
      +--- no_jobs = 4



This means that four parameter sets will run at the same time.


Now… run screen

from screen execute the following command

     [tessonec@lacar-vm:nakamoto-abm] spg-run-threaded.py
     -D- [   1]- ----- /mnt/hgfs/tessonec/Development/nakamoto-abm/simul_setting.spgql / 1
     -D- [   2]- ----- /mnt/hgfs/tessonec/Development/nakamoto-abm/simul_setting.spgql / 2
-D- [   3]- ----- /mnt/hgfs/tessonec/Development/nakamoto-abm/simul_setting.spgql / 3
-D- [   4]- ----- /mnt/hgfs/tessonec/Development/nakamoto-abm/simul_setting.spgql / 4
[spg-run-threaded.py - STATUS ] [n_jobs=4] run=4 ::: new=0


This says that is it running. Detach the screen session. 

You are now in a terminal but spg-run-threaded.py is still running in the computer. 

At any point in time you can execute from outside the screen

[tessonec@lacar-vm:nakamoto-abm] spg-db.py info simul_setting.spg
 ---    1: simul_setting.spgql
   -+ status = R /  weight: 1.00000 
   -+ total  = 17*10 / done: 19 (1.11765) - running: 4 - error: 0 
   -+ time   = 119.801513 / mean: 6.305343 - min: 2.330835 - max: 8.069417


In this case it says that the status is running (R) that each iteration round is composed of 17 simulation parameters, and it will be repeated 10 times. done 19 (which means a coverage of 1.11) 4 are currently running, none gave an error

Total execution time, mean/min and max running times.




Job management

There is a very important aspect of the workflow with spg…. you can initialise new simulation files (for example a new simul_test2.spg) whenever you like, even if spg-run-threaded.py is running. 

So if you do

[tessonec@lacar-vm:nakamoto-abm] spg-db.py init --repeat=10  simul_test2.spg 
 **-- init       - 2: '/mnt/hgfs/tessonec/Development/nakamoto-abm/simul_test2.spgql’   

And listing the registered databases

[tessonec@lacar-vm:nakamoto-abm] spg-db.py ls
 --- registered dbs
    1: simul_setting.spgql (1.00000)
    2: simul_test2.spgql (1.00000)

spg-run-threaded.py will detect the new simulation and will start running it straight away. You can also do

     spg-db.py pause simul_test2.spg

to pause it and later resume it with

     spg-db.py start simul_test2.spg

and everything will continue as it should

Once you are sure you want to stop s particular simulation from execution, you can deregister it. 

     spg-db.py deregister simul_test2.spg


You can altogether remove all the results you obtained for a particular simulation (meaning that you lose all your data) by running

     spg-db.py purge simul_test2.spg


### Protocol for errors

If something failed in between… let me know. I may have had a typo.

If there are errors, go back to the spg-run-standalone.py with the —test-run option and check what is going on. This is always needed to triage bugs. Remember that you can always run your program without spg (and with an input file) to verify if there is a bug in your code before blaming spg (which may still have some bug around :) )



## Output of the results
Regardless of whether the simulation ended or not, you can execute

     spg-table.py save_table simul_setting.spg

and it will create a .csv file with the results



You can also do

     spg-plotter.py simul_setting.spg

and it will produce a PDF with all the plots inside. 

### Addressing Problems

Two things here

     tessonec@satoshi:/home/shaowen/data$ ls -la
     total 16
     drwxrwxr-x 4 shaowen shaowen 4096 Aug 11 14:39 .
     drwxr-xr-x 8 shaowen shaowen 4096 Aug 10 13:54 ..
     drwxrwxr-x 3 shaowen shaowen 4096 Aug 11 14:40 nakamoto-abm
     drwxrwxr-x 2 shaowen shaowen 4096 Aug  8 08:43 __pycache__
     -rw-r--r-- 1 shaowen shaowen    0 Aug 11 14:27 simul-example.spgql
     -rw-r--r-- 1 shaowen shaowen    0 Aug 11 14:39 simul_setting.spgql


You see that both files simul-example.spgql and simul_setting.spgql


are empty (the 5th column, after the second shaowen is the file size, 0). Moreover, something I forgot to add: A simulation file with extension .spg must always be accompained with a .spgql . In this case you removed (or moved) a .spg without deregisreting it from spg

you can do 

     spg-db.py deregister simul-example.spgql 
     spg-db.py deregister simul_setting.spgql 

and then it show work

Now, a related and interesting point…

spg-run-threaded.py does not need any argument. You just run

     spg-run-threaded.py

It knows all the simulation files it must execute from the registration you did while initialising the databases. 

I hope I was clear enough. 