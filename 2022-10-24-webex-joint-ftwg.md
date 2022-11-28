#10/24/22 webex notes

### Attending: Howard Pritchard, Aurelian Bouteilier, Dominik Huber, Grace Nansamba, Isaias Compris, Ignacia Laguna, Dan Holmes, Martin Schultz

## Agenda items

* Fault tolerance and MPI\_Comm\_create\_from\_group
* Range concept for errors
* MPI 4.1 items (if time)

## Discussion

Aurelian wants to talk about the error handling votes at the last Forum.  Now its PR 644 and issue 588 (which Aurelian opened recently).
It was formerly attached to issue 511.  Martin Schultz says to announce for a reading at the December meeting.

On to FT and MPI\_Comm\_create\_from\_group - Aurelian suggests patterning after MPI\_Init and FT.  Important aspect is that upon
return all processes have a consistent view of which processes succeeded.  First option would be to have the implementation make
sure the communicator is fix/repaired before returning to the user.  Other would be to return broken communicator to the user.
We could get failures before creating the communicator.  Hard vs soft option discussion.  Would we want to have the function
act like MPI\_Comm\_shrink?  But if we did this for MPI\_Comm\_create\_from\_group why not for other communicator creation functions?
There is the notion with ULFM model that we return success for the communicator constructor even if some kind of error is encountered
that result is a broken communicator.

Discussion of hard vs soft for mpiexec.  Hard is not explicitly specified in the standard but soft is.  Lot's of discussion
about the maxprocs (-n) and soft arguments to mpiexec.  Implementation dependent whether to return an error if MPI\_Init encountered
an error.  Distinguish from MPI\_Comm\_spawn required to return an error if the operation failed.

To be continued in two weeks.  



 
















