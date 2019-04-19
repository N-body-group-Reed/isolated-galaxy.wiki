This page is a work in progress.

Below is an expanded version of the first paragraph
of "Initial Conditions and Parameter File" from "Running Gasoline."

This introduction is based on using the Comet supercomputer operated by NSF's XSEDE.  References to the command line are
from the Comet environment. This author only has experience -- limited as it is -- with ChaNGa. 

ChaNGa requires a pair of files to begin a simulation.  The files are an **initial condition** file and 
a **parameter file**.   The purpose of the initial conditions file is to provide ChaNGa with the initial values of properties for the gas, star, and dark matter (DM) particles in the simulation.  An example of such a value is the fraction of baryons in
the simulation. (See Jakob Herpich's pyICs page https://github.com/jakobherpich/pyICs/tree/master/pyICs for more examples and an explanation.)  The initial condition file cannot be read using the command line command "nano" (any other editor is fine) because of its file type. More about how this initial condition file is produced shortly.  The purpose of the parameter file is to _configure_ the simulation options. In the case of ChaNGa, the list of options is available on the N-body shop github under the Wiki https://github.com/N-BodyShop/changa/wiki/ChaNGa-Options.  Unlike the initial conditions file, the parameter file can be read and edited using "nano."

The initial condition files can be very efficiently produced using the Python code from Jakob Herpich's pyICs github
site in a Jupyter Notebook https://jupyter.org/.  Herpich's site -- as he mentions -- relies heavily on pynbody http://pynbody.github.io/pynbody/ which is an incredibly valuable tool for the N-body simulation community. Equivalently, that Python code can be typed into the iPython or an equivalent version of Python. The Python program outputs a file to the directory on -- in our case -- a local computer and needs to be sent to the supercomputer.  The command-line command "scp" is useful for this purpose.  (Sobell's book, _A practical guide to linux_ is particularly useful for this neophytes to this often confusing and long command.)    




 The initial condition file can be obtained from Jakob Herpich's github site pyICs. an initial condition which contains the initial properties of the gas/star/dark matter particles to be evolved, and a parameter file that configures the simulation options. Parameters can also be passed on the command line, but parameter files are preferred for better reproducibility.