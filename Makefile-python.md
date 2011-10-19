# The MAKEFILE for python scripts

In order to set up the canonical environment for your simulation, it is needed to compile/make your code and to install/copy the specification files for you simulation, i.e. your python script, [`base.ct`](base.ct) and [`conf.stdout`](conf.stdout). This installation procedure is defined by the `MAKEFILE` and executed via calling `make` and `make install` in your project folder.

## Structure of the `MAKEFILE` for python script
Since python is an interpreted language, there is no need to compile (i.e to `make`) an executable. Hence the function of `MAKEFILE` is simply to install the right files at the right place. 

To examine the structure of the `MAKEFILE`, we look at the sample file for the `random-walk-py` example.

`# put common definitions in here`


`BASEDIR         = $(HOME)/opt`

`LIBDIR          = $(BASEDIR)/lib/spg`

`BINDIR          = $(BASEDIR)/bin`

`CONFDIR         = $(BASEDIR)/etc/spg-conf`

`.PHONY: clean all install`

`SCRIPT_NAME=random-walk`

`install:`

`	# scripts`

`	install cts-${SCRIPT_NAME}.py ${BINDIR}/`

`	install -m 0644 base.ct ${CONFDIR}/${SCRIPT_NAME}.ct`

`	install -m 0644 conf.stdout ${CONFDIR}/${SCRIPT_NAME}.stdout`

`	install -m 0644 conf.params ${CONFDIR}/${SCRIPT_NAME}.params`

`	install -m 0644 conf.in ${CONFDIR}/${SCRIPT_NAME}.in`

