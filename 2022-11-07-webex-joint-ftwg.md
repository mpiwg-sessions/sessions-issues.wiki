#11/07/22 webex notes

### Attending: Howard Pritchard, Aurelian Bouteilier, Dominik Huber, Grace Nansamba, Martin Schultz, Dan Holmes, Trupesh Patel

## Agenda items

* Fault tolerance and MPI\_Comm\_create\_from\_group - continued
* SC items

## Discussion

Aurelian reviews what we have in MPI-4 now for error handling, beginning with MPI\_Init . Review initial error hander and text in Chap.
11 concerning failures at initialization.  Aurelian notes advice to errors section.  Implementation is allowed to return success even
if there was some failure as long as the state of MPI is in a usable state wrt the implementation.  Discuss a bit about if the
implementation can't determine MPI\_COMM\_SELF.

Aurelian reviews ULFM related text about failures with MPI\_Comm\_spawn. Discuss failures in the spawned application.  0-size remote group
possibility?  Does MPI\_ERR\_SPAWN mean the op failed completely?  hard probably yes.  Martin points out that soft is more complicated -
it does allows the app to specify certain number of procs, like power-of-two, etc.  Dan isn't entirely happy with the behavior with
MPI\_ERR\_SPAWN returned if not all processes requested started.  Discuss behavior in the spawnee processes.  Should MPI\_COMM\_WORLD be
broken in the spawnees if fewer processes started than requested? Ghost process situations discussion.  Discuss issue of spawners not
being able to spawn new processes at all due, example, to failure to allocate a comminicator ID for the intercommunicator. Distinguish errors 
occurring before attempt to create new processes vs after one or more new processes were already started.

Next steps - map MPI\_Comm\_from\_group - how to map to failure model for MPI\_Init.

SC preparations.




 
















