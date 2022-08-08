#08/01/22 webex notes

### Attending: Howard Pritchard, Dan Holmes, Isais Compres, Martin Schreiber, Dominik Huber, Thomas Hines, Aurelian Bouteiller, Grace Nansamba, Trupesh Patel

## Agenda items

Dominik Huber presents some of his research into dynamic process set management.

## Discussion

Howard asks about applicability to a model like DASK.  Asks about DMR-API (BSC). Barcelona supercomputing center.
Dan says we need something in MPI to support request for specific resources.  Give me another rack kind of thing.
Resource manager - can't separate entirely from the picture.

set of resources vs set of mpi processes - Dan gives examples of various mappings. DSL example of slurm, probably don't want 
this in MPI API.

Set of resources, set of processes, set of instructions to mape the processes to resources.

Martin Schreiber brings up idea of the initial batch script asking the resources.

Discuss an "opaque" resource handle.  Does this mean we really shouldn't have a new mpi\_exec?  

Isais points out this idea of dynamic process sets is not currently widely used.  Concept of a configurable slots.  

Martin Schreiber returns to ideas of smaller specialized blocks verses a more monolithic style API. We need to make decisions about this. 








