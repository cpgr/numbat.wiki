## Install MOOSE ##

Numbat is a MOOSE application. In order to run Numbat, you must first install MOOSE. See [http://www.mooseframework.com/](http://www.mooseframework.com) for installation instructions.

## Clone Numbat ##

The next step is to clone Numbat from GitHub. In the following, it assumed that MOOSE was installed to the directory *~/projects*. If MOOSE was installed to a different directory, the following instructions must be modified accordingly.

To clone Numbat, use the following commands

    cd ~/projects
    git clone https://github.com/cpgr/numbat.git
    cd numbat
    git checkout master

## Compile Numbat ##

Next, compile Numbat using

    make -jn

where *n* is the number of processing cores on the computer. If everything has gone well, Numbat should compile without error, resulting in a binary named *numbat-opt*.

## Test Numbat ##

Finally, to test that the installation worked, the small test suite can be run using

    ./run_tests -jn

where *n* is the number of processing cores on the computer.