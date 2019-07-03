The following is an extension of Tom Quinn's response to my issue with the gasoline wiki on the -np flag. I am using the spectacularly written undergraduate text: J. Pitt-Francis and J. Whiteley, _Guide to Scientific Computing in C++_,(Springer, London, 2012), Ch. 11.  Chapter 11 of this text is titled _An Introduction to Parallel Programming Using MPI_. Here is the Pitt-Francis definition of a _process_

"Loosely speaking a process is a PART -- my font -- of a program that may be executed independently of the other parts ... -- there is a caveat that I am not including "

Pitt-Francis does not define a _physical processor_, but makes two points about that phrase: (1) It is synonymous with _core_, (2) it's possible to run multiple processes on a single processor.

Importantly, it is explained that processes can be assigned _ranks_, which plays a major role in MPI programming.

In order to discuss _threads_ I need to cite another very important reference: T. Sterling et al., _High Performance Computing_, (Morgan-Kaufmann, Cambridge MA, 2018), Section 4, Ch. 11.

There is an illuminating sentence about processes and threads belonging to different levels of parallelism.

An illuminating suggestion for synonym for thread is "a lightweight process," but Sterling et al. avoid this generic phrase because threads and processes have very specific distinctions.

Suffice it to say that Steling's book has four or five excellent pages on the subject of threads; for example they define the difference between _kernel threads_ and _runtime threads_.

Quinn's point about the MPI version of gasoline is enlightening -- especially when contrasted with ChaNGa: 

"For the MPI version of gasoline, each process has only one thread of control, so it makes sense to assign one process to each core"

SMP means symmetric multiprocessor and this grand step in hardware is explained in detail in T. Sterling's book referenced above: Chap. 6 -- 100 pages.  It's grand to know that charm needs to be built with SMP in mind.

Finally, 

" ... is better to have one process per processor with one thread for each core"

seems to hint at T. Sterling's sentence about different levels of parallelism, no?

__________
Tom Quinn's full quote

"Process: a software concept, a program with a single address space and one or more threads of control.

Processor: a hardware concept that is a little nebulous, generally refers to a single die on which is etched one or more cores each containing one or more integer and floating point units.
For the MPI version of gasoline, each process has only one thread of control, so it makes sense to assign one process to each core. In contrast, ChaNGa can (with the SMP build of charm) run with multiple threads per process, so it sometimes (but not always) is better to have one process per processor with one thread for each core."