The isolated-galaxy wiki
=======================

**Q**: why doesn't the hash mark sign work for
markdown here?


**A ?**: a special github version of markdown?


**Q**: How do I use _atom.io_ in this context?

n-body lesson **number 1** -- 2010-10-31
------------------------

Below [1] is the syntax error that I got on my second attempt.  When I looked at my latest version of changa-lambb [2]  is was missing a space between 96 and " .  The new version that I have submitted is [3]. Could that space have been the problem?

An SCP error made it difficult to bring the huge lambb.00500 file from my computer to Comet.  I call it the three-day colon.  


***

[1]



ERROR> syntax: Illegal value for 96/home/antpitta/Software/changa/ChaNGalambb.param



***


[2]



#!/usr/bin/env bash



#SBATCH --job-name="changa-lambb"

#SBATCH --output="changa-lambb.o%j.%N"

#SBATCH --partition=compute

#SBATCH --time 02:00:00

#SBATCH --nodes=4

#SBATCH --ntasks-per-node=24

#SBATCH --no-requeue

#SBATCH --mail-user=dna@reed.edu



module purge

module load gnu/4.9.2

module load gnutools/2.69

module list

printenv



declare -xr CHARMRUN_BIN='/home/antpitta/Software/charm-v6.8.2/bin/charmrun'

declare -xr CHANGA_BIN='/home/antpitta/Software/changa/ChaNGa'

declare -xr PBS_NODEFILE="$(generate_pbs_nodefile)"

declare -xr CHARMRUN_NODELIST="nodelist.o${SLURM_JOB_ID}"



echo "$(less ${PBS_NODEFILE} | sort | uniq)">"${CHARMRUN_NODELIST}"

sed -i 's/^/host /g' "${CHARMRUN_NODELIST}"



"${CHARMRUN_BIN}" ++nodelist "${CHARMRUN_NODELIST}" ++p 96"${CHANGA_BIN}"lambb.param


***


[3]



#!/usr/bin/env bash



#SBATCH --job-name="changa-lambb"

#SBATCH --output="changa-lambb.o%j.%N"

#SBATCH --partition=compute

#SBATCH --time 02:00:00

#SBATCH --nodes=4

#SBATCH --ntasks-per-node=24

#SBATCH --no-requeue

#SBATCH --mail-user=dna@reed.edu



module purge

module load gnu/4.9.2

module load gnutools/2.69

module list

printenv



declare -xr CHARMRUN_BIN='/home/antpitta/Software/charm-v6.8.2/bin/charmrun'

declare -xr CHANGA_BIN='/home/antpitta/Software/changa/ChaNGa'

declare -xr PBS_NODEFILE="$(generate_pbs_nodefile)"

declare -xr CHARMRUN_NODELIST="nodelist.o${SLURM_JOB_ID}"



echo "$(less ${PBS_NODEFILE} | sort | uniq)">"${CHARMRUN_NODELIST}"

sed -i 's/^/host /g' "${CHARMRUN_NODELIST}"



"${CHARMRUN_BIN}" ++nodelist "${CHARMRUN_NODELIST}" ++p 96 "${CHANGA_BIN}"lambb.param

my first nodelist
----------------

host comet-02-09

host comet-02-14

host comet-02-16

host comet-02-27
***
n-body lesson **number 2** -- 2010-10-31
-------------------------------------

Attached [1] is the error code for the third run.  It looks as though I solved the syntax error problem from lesson 1. The run that failed this time [2] did not have a space between the last " and lambb.param.  [3] has such a space. 

***

[1]



Charmrun remote shell(comet-06-56.24)> Cannot locate this node-program: /home/antpitta/Software/changa/ChaNGalambb.param

Charmrun remote shell(comet-06-56.24)> Exiting with error code 1

***

[2]



#!/usr/bin/env bash



#SBATCH --job-name="changa-lambb"

#SBATCH --output="changa-lambb.o%j.%N"

#SBATCH --partition=compute

#SBATCH --time 02:00:00

#SBATCH --nodes=4

#SBATCH --ntasks-per-node=24

#SBATCH --no-requeue

#SBATCH --mail-user=dna@reed.edu



module purge

module load gnu/4.9.2

module load gnutools/2.69

module list

printenv



declare -xr CHARMRUN_BIN='/home/antpitta/Software/charm-v6.8.2/bin/charmrun'

declare -xr CHANGA_BIN='/home/antpitta/Software/changa/ChaNGa'

declare -xr PBS_NODEFILE="$(generate_pbs_nodefile)"

declare -xr CHARMRUN_NODELIST="nodelist.o${SLURM_JOB_ID}"



echo "$(less ${PBS_NODEFILE} | sort | uniq)">"${CHARMRUN_NODELIST}"

sed -i 's/^/host /g' "${CHARMRUN_NODELIST}"



"${CHARMRUN_BIN}" ++nodelist "${CHARMRUN_NODELIST}" ++p 96 "${CHANGA_BIN}"lambb.param

***

[3]



#!/usr/bin/env bash



#SBATCH --job-name="changa-lambb"

#SBATCH --output="changa-lambb.o%j.%N"

#SBATCH --partition=compute

#SBATCH --time 02:00:00

#SBATCH --nodes=4

#SBATCH --ntasks-per-node=24

#SBATCH --no-requeue

#SBATCH --mail-user=dna@reed.edu



module purge

module load gnu/4.9.2

module load gnutools/2.69

module list

printenv



declare -xr CHARMRUN_BIN='/home/antpitta/Software/charm-v6.8.2/bin/charmrun'

declare -xr CHANGA_BIN='/home/antpitta/Software/changa/ChaNGa'

declare -xr PBS_NODEFILE="$(generate_pbs_nodefile)"

declare -xr CHARMRUN_NODELIST="nodelist.o${SLURM_JOB_ID}"



echo "$(less ${PBS_NODEFILE} | sort | uniq)">"${CHARMRUN_NODELIST}"

sed -i 's/^/host /g' "${CHARMRUN_NODELIST}"



"${CHARMRUN_BIN}" ++nodelist "${CHARMRUN_NODELIST}" ++p 96 "${CHANGA_BIN}" lambb.param

***
ChaNGa lesson **number 1** -- 2018-11-27
-------------------------------------
nGrowMass  is a ChaNGa option that can be found on the ChaNGa wiki and it is in the very
last part of the ChaNGA Options section.

nGrowMass is specified as a floating 
point number when it _**should**_ be an integer.  That may or may not be parsed
correctly.

It makes sense that nGrowMass needs to be an integer because

" ... the number of particles which are growing."





