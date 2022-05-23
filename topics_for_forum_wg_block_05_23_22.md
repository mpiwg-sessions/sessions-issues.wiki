# Topics for Sessions WG time block at MPI Forum 2/28/22

Current working documents are at

* https://drive.google.com/drive/folders/1NLAMZtH5B3bVSnWk-ZxM9FhCJesZ92rL
* https://miro.com/app/board/o9J_l_Rxe9Q=/

Related links

* www.martin-schreiber.info/pub/tmp/2022_01_11_dominik_huber_dynamic_sessions_interface_annotated.pdf

## Open Issues for MPI 4.1

To be read later this week:

* https://github.com/mpi-forum/mpi-issues/issues/534
	- https://github.com/mpi-forum/mpi-standard/pull/651
* https://github.com/mpi-forum/mpi-issues/issues/545
	- https://github.com/mpi-forum/mpi-standard/pull/657
* https://github.com/mpi-forum/mpi-issues/issues/535
	-https://github.com/mpi-forum/mpi-standard/pull/658
* https://github.com/mpi-forum/mpi-issues/issues/511
	- https://github.com/mpi-forum/mpi-standard/pull/629
	- https://github.com/mpi-forum/mpi-standard/pull/644

## Dynamic Process set discussions

Quite a while ago the WG (in conjunction with FT WG) decided that we would need some kind of versioning of process sets if we want to handle more dynamic usage models.  For example handling case of growing the number of processes available, shrinking, etc.

In the most recent WG meetings, the focus has been on what should be the behavior of MPI\_Comm\_create\_from\_group when the group being supplied by different processes engaged in the operation were derived from process sets with different version numbers.  Some concepts being considered are
* return error code if implementation detects case of differing version numbers being supplied - not decided whether we need the same error code returned to all involved processes.
* a new method that creates a communicator directly from a process set.  This would bypass a lot of the complexity of group lineage that came up for discussion.
* variant of MPI\_Comm\_create\_from\_group that has a process set version number in the argument list

Still being debated whether or not to hide versioning from the application or not.

## Notes

Discuss bypass of group creation function. Wesley had a question about this.  Howard says it would have the semantics of MPI\_Comm\_create\_from\_group but not need a group argument.  Dan brings up question of whether or not pset versions should be updated even if nothing changed.  Example of intersection of ocean with atmosphere where ocean pset may have been updated but not atmos.  What should be the "version number" of the derived communicator.

Fence operation on a session to update psets internally.  Problems of non-locality and synchronization out of context.

Hash discussion for detecting a problem in MPI\_Comm\_create\_from\_group, this would avoid issues with versions and group construction, but would this work?  We need something else it seems.

Dan asks about this from the implementers perspective.  Could this be caught?  snapshot algorithm - but this would not work for non-blocking operations.

Back to the tag argument as a way out of the problem.  Number of times MPI\_Comm\_create\_from\_group called by a process set?  Combine with version + nth call.  Back to a GUID/hash (or full string of pset name + version number) hidden inside the implementation approach - topic for a research paper.  Discuss the czar approach taken by TUM researchers.  Martin Schulz mentions the add proc,del proc, add proc, del proc example

Some general discussions of scalability.  Aurelian describes PMIx global key/value store abstraction.

Back to provenance of sets - Aurelian says if we can solve this we can avoid a exposing a lot of this complexity to the user.  The trying MPI\_Comm\_from\_group until it succeeds.  This doesn't require uniform or non-uniform error return.

## Historical material

Old slide deckes

https://github.com/mpiwg-sessions/sessions-issues/wiki/2016-12-12-webex/2016-12-12-webex.pptx
https://github.com/mpiwg-sessions/sessions-issues/wiki/SessionsV2-ideas.pptx

A somewhat dated sessions cheat sheet

https://github.com/mpiwg-sessions/sessions-issues/wiki/sessions_cheat_sheet
