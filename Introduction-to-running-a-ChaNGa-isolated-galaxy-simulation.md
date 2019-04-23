This page is a work in progress and for _absolute beginners_ wanting to learn how to
use ChaNGa.

Below is an expanded version of the first paragraph
of "Initial Conditions and Parameter File" from "Running Gasoline."  References are included at the end -- as usual.

This introduction is based on using the Comet supercomputer operated by NSF's XSEDE.  References to the command line are
from the Comet environment. This author only has experience -- limited as it is -- with ChaNGa. 

ChaNGa requires a pair of files to begin a simulation.  The files are an **initial condition** file and 
a **parameter file**.   The purpose of the initial conditions file is to provide ChaNGa with the initial values of properties for the gas, star, and dark matter (DM) particles in the simulation.  An example of such a value is the fraction of baryons in
the simulation. (See Jakob Herpich's pyICs page [1] for more examples and an explanation.)  The initial condition file cannot be read using the command line command "nano" (any other editor is fine, somewhat obviously) because of its file type. More about how this initial condition file is produced shortly.  The purpose of the parameter file is to _configure_ the simulation options. In the case of ChaNGa, the list of options for the parameter file is available on the N-body shop github under the Wiki [2].  Unlike the initial conditions file, the parameter file can be read and edited using "nano."  Much time has been spent modifying the parameter file for a large variety of reason related to a successful simulation.  An example is the option "dDelta."  The value of dDelta is crucial for being able to obtain data files from a simulation, but that value depends in a complicated way on other parameters and options the supercomputer is taking as input.

The initial condition files can be very efficiently produced using the Python code from Jakob Herpich's pyICs github
site in a Jupyter Notebook [3].  Herpich's site -- as he mentions -- relies heavily on pynbody [4] which is an incredibly valuable tool for the N-body simulation community with incredible depth. Equivalently, that Python code can be typed into the iPython or an equivalent version of Python. The Python program outputs a file to the directory on -- in our case -- a local computer and needs to be sent to the supercomputer.  The command-line command "scp" is useful for this purpose.  (Sobell's book, _A practical guide to linux_  [5] is particularly useful for neophytes to this often confusing and long command. Incidentally, this book is a great alternative to the man pages.)

The parameter will be explained next.    




 The initial condition file can be obtained from Jakob Herpich's github site pyICs. an initial condition which contains the initial properties of the gas/star/dark matter particles to be evolved, and a parameter file that configures the simulation options. Parameters can also be passed on the command line, but parameter files are preferred for better reproducibility.


**REFERENCES**

[1] https://github.com/jakobherpich/pyICs/tree/master/pyICs

[2] https://github.com/N-BodyShop/changa/wiki/ChaNGa-Options

[3] https://jupyter.org/

[4] http://pynbody.github.io/pynbody/

[5] M. G. Sobell, _A Practical Guide to Linux_, third ed.(Prentice Hall, Upper Saddle River, 2013).