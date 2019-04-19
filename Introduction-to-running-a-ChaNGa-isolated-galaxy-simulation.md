Below is an expanded version of the first paragraph
of "Initial Conditions and Parameter File" from "Running Gasoline."

This introduction is based on using the Comet supercomputer operated by NSF's XSEDE.  References to the command line are
from the Comet environment.  

Both ChaNGa and Gasoline require a pair of files to begin a simulation.  The files are an **initial condition** file and 
a **parameter file**.   The purpose of the initial conditions file is to provide ChaNGa with the values of properties of the gas, star, and dark matter (DM) particles in the simulation.  An example of such a value is the fraction of baryons in
the simulation. (See Jakob Herpich's pyICs page for more examples and an explanation.)  The initial condition file cannot be read using the command line command "nano" (any other editor is fine) because of its file type. More about how this file is produced shortly.  The purpose of the parameter file is to _configure_ the simulation options. In the case of ChaNGa, the list of options is available on the N-body shop github under the Wiki https://github.com/N-BodyShop/changa/wiki/ChaNGa-Options.  Unlike the initial conditions file, the parameter file can be read and edited using "nano."    




 The initial condition file can be obtained from Jakob Herpich's github site pyICs. an initial condition which contains the initial properties of the gas/star/dark matter particles to be evolved, and a parameter file that configures the simulation options. Parameters can also be passed on the command line, but parameter files are preferred for better reproducibility.