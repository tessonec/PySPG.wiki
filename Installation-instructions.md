## For Linux / Unix(?) systems
### Pre-requisites
`python`, `python-numpy`, `python-sqlite3`, `git-core`

### Installation instructions
Depending on your desired involvement in the project you can either clone PySPG directly (read-only access) or fork it into your github repository and then clone the latter, if you want to make code contributions. Here we assume that you need read-only access, i.e. simply use PySPG.

1. Clone the PySPG repository into your home

`git clone git://github.com/tessonec/PySPG.git`

2. copy the contents of the "skeleton" directory into your home (i.e. a directory named "opt" should appear in your home)

3. Edit your `.bashrc` (or the one belonging to your shell environment) and add the following two lines (or any equivalent)

`PATH=~/opt/bin:$PATH`

`PYTHONPATH=$PYTHONPATH:~/opt/lib/`

`export  PATH PYTHONPATH `

4. restart your shell

5. run `make install` from within the root directory of your local git repo (in general `PySPG`).

5. For the sake of simplicity you should create a `default` queue in the central database. To do so, execute in the command line

`spg-queue.py add default`




