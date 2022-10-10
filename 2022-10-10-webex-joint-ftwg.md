#10/10/22 webex notes

### Attending: Howard Pritchard, Thomas Hines, Aurelian Bouteilier, Dominik Huber,  Dan Holmes, Grace Nansamba, Isaias Compris

## Agenda items

* Review results of the last MPI forum
* Items to be addressed in time for readings in December
* Other

## Discussion

Review items on the Kanban board.  

Discuss PR https://github.com/mpi-forum/mpi-standard/pull/644.  We think this should have gone in as part of
resolution of issue 511.  Aurelian will follow-up with Bill G.  about this and see about getting it merged
in to the 4.1.x brach.

Discuss issue 586 - MPI\_Buffer\_attach and sessions.  Dan doesn't like Rolf's proposal to make it an error
to use MPI\_Bsend and frinds with a non-world model communicator.  Leaning toward an advice to users that
warns - possibly in a subtle way - that MPI\_Bsend will concsume space in the attached buffer regardless
of whether the associated communicator was derived from MPI\_COMM\_WORLD or a communicator derived
from an MPI Session.  Discuss whether or not this should be an errata.  

Howard will open a Pr against issue 586 so we can iterate prior to reading at the December forum

Aurelian says we need to start thinking about fault tolerant MPI\_Comm\_create\_from\_group.
Dan brings up the range concept for errors.  Would we add a sessions wide error context.
Aurelian says we'd need to keep track of sessions provenance much more closely than we currently
are - at least in Open MPI.  Dan brings up the overlapping sessions and connectivity picture
again.  Aurelian agrees conceptually with this picture but is concerned about implementation 
complexity.

Aurelian doesn't think we need to tie this with dynamic processes right away but should keep
in mind the implications with respect to fault tolerance.

Aurelian notes the invite running out.  Martin Schulz will check on this.  zoom link will stay good he thinks.


 
















