#10/03/22 webex notes

### Attending: Howard Pritchard, Trupesh Patel, Aurelian Bouteilier, Dominik Huber, Martin Schreiber, Joseph Schuchart

## Agenda items

* Discussion of PMIx allocation request behavior
* What transpired at MPI Forum

## Discussion

### PMIx allocation request discussion

How to handle the allocate and potential cancelation of the request.  Ralph has posted to the mailing list about this.
Idea is give an app the opportunity to request additional resources (time, processors, etc.).  Problems Ralph has hit
here is there may be a reason to cancel or alter a resource request.  Focused on the cancel operation for now.
Can get into race conditions with someone, for example wanting to cancel while another process is waiting for
resource request to be satisfied.  If cancel is received by the resource scheduler after the resource request has
been accepted, a NACK is sent back to the canceling process.  Key is the scheduler will be treated as the holder of
truth here.

API discussion.  Ralph prefers attributes not long string.  The later approach would be difficult to maintain across
different schedulers.  Martin describes his concept of the long string being the beginning of a typical batch
script, for example for PBS or SLURM. 

Walk through a simple example of wanting 4 nodes.  But Ralph's been considering a more flexible approach, for instance
give me some now but might not get the rest for a while.  

dynamic vs static scheduling algorithms.  SLURM is an example of a static scheduler.  Example of backfilling.
Most HPC schedulers, all? are static schedulers.  receding horizon scheduler.  Isais is working on enhancements to backfill
in slurm to put some dynamic capability into the scheduler.  Lagrangian multiplier approach for dynamic scheduling?
AI approach to modifying these multipliers?  Good if there are a relatively fixed set of applications that need to be
scheduled.  A vendor is interested in time/energy optimization for their workload.

Discuss process set updates again.

See (https://lists.mpi-forum.org/pipermail/mpiwg-sessions/2022-October/000698.html) for the ideas from Ralph about allocation request/cancelation.

Follow-up in PMIx WGs.

### MPI Forum followup:

Deferred this discussion till next meeting.

https://github.com/mpi-forum/mpi-issues/issues/535 - Language bindings chapter needs updating for Sessions model

passed first vote
 
https://github.com/mpi-forum/mpi-issues/issues/545 - MPI\_LASTUSEDCODE not covered in the sessions model

passed as errata so will be merged soon
 
https://github.com/mpi-forum/mpi-issues/issues/534 - Clarify/fix description and usage of MPI\_GROUP\_NULL

passed first vote
 
https://github.com/mpi-forum/mpi-issues/issues/511 - expansion of error handler association to cover sessions (and clarifications)

passed as errata so will be merged soon

New issue about buffer attach questions - https://github.com/mpi-forum/mpi-issues/issues/586
 
















