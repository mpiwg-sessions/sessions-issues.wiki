#04/11/22 meeting notes for joint FT/Sessions WGs meeting

### Attending: Howard Pritchard, Brian Smith, Trupeshkumar Patel, Aurelien Bouteiller, Dan Holmes, Isais Urena, Thomas Hines, Grace Nansamba

## Agenda items

* Continue discussion concerning agreement (see notes at the bottom of the miro document’s note section - https://miro.com/app/board/o9J_l_Rxe9Q=/ in particular we wanted to hear from Martin Schreiber about their asymmetric use of process set names
* Topics from the FT WG (maybe reinit + sessions)?

## Notes

Isaias has taken two ideas he's taking aware about versioning of process set names.  One approach is explicit versions for sessions.  Second approach with the close session/open new session in which case we could hide the version name from the application, mpi_world0, mpi_world1,...  Will MPI internally know about these versions of world?
If A thinks B is in the process set than B must think that A is in the process set - question of scope. A background consistency model such that when a process set is available all processes in the set will "see" it.

Example of ocean and atmosphere.  Going to use MPI\_Intercomm\_create\_from\_groups.  All processes would need to be able to "see" ocean and atmosphere process sets.  Should a process only be able to see the ones in its "job"?  Or maybe system level, like rack1, rack2, etc.

Isais asks if we have multiple proposals or just one?  Dan is of the opinion that we essentially only have one at this point.  We are still thinking that we need a new session handle to pick up changes in process sets.  We still need to define a comparator between process sets from from old and new sessions.  Notification of changes is a separate concern.  Should MPI provide new session handle?  Or should the app make a call to MPI\_SESSION\_INIT?  Still need to decide on this.   psets within a session have to be immutable.  Martin Schreiber doesn't like this idea - immutability of psets.  Dan clarifies that what he means is that once a pset is visible, it can't be changed.  new psets can appear within a given session however.  Discussion of a world1 and a world2 process set names.

Aurelian has a markup example.  This gets back to the version mismatch problem.  Idea, when invoking MPI\_COMM\_CREATE_FROM\_GROUP all groups derived from older psets will be revoked.  Discuss incorporating attempt number to MPI\_COMM\_CREATE\_FROM\_GROUP  in the stringtag argument.  Discuss order of versions?  If we don't use numeric version, but something else.  Need a way to compare process sets with same base names, which is newer?  If we stick with numbers would be simpler but need to state that X is newer than Y if the numberic value X is greater than Y.

Martin Schreiber - MPI pset sync idea - which is allowed to also remove psets for an MPI process.



Snapshot of chat:

11:29:07 From Martin Schreiber to Everyone:
	My connection is very bad, so I'm dropping a chat message.
	I don't think that the multiple sessions workaround (as I see it) is the way how we should advance here because of the overheads.
	I think that we (e.g., Dominik) showed how to do it without this.
11:31:15 From Martin Schreiber to Everyone:
	I also think that we should weaken this statement that the set of psets within a session should be immutable (yet another sentence I understood ...).
11:34:41 From Martin Schreiber to Everyone:
	How about including an "MPI PSET sync" which is allowed to also remove psets for an MPI process?
11:39:21 From Martin Schreiber to Everyone:
	I just want to avoid creating every time a new MPI Session
11:40:54 From Martin Schreiber to Everyone:
	Wounldn't also creating a new MPI Session include this psets sync?
11:41:08 From Dan (Intel) to Everyone:
	Probably
11:41:36 From Dan (Intel) to Everyone:
	otherwise most of the pset names don't mean anything reliable
11:45:08 From Martin Schreiber to Everyone:
	Do we need a full sync of all psets? I think that only getting the information about one particular pset is sufficient. This should be sufficient for the master/root approach.
11:45:44 From Martin Schreiber to Everyone:
	If the pset is then not yet available locally, it needs to be looked up in the "global dictionary"











Martin Schreiber reviews at a high level how Jan Fecht's/Dominik Huber research was using process sets.  Where would a 
consensus mechanism be used in this model?  Dan asks how others are suppose to use the string broadcast from the lead
process set.  This approach implies that the other MPI processes MPI state knows about this process set.  Dan thinks
the consensus has to be done inside MPI.  However, Aurelien was envisioning some fencing mechanism invoked by the
application processes.  Fencing not as an explicit collective operation.  If we require a collective type of operation to query
for process sets, how would processes know who to synchronize with.

Martin Schulz asks couldn't we defer the collective behavior till communicator creation time?  Dan sees the group from pset 
intermediate stage problematic here.

Runtime must expose available process sets to MPI processes in a self-consistent manner.
Discussion of blocking waiting for the runtime to provide updates of the available process sets to help achieve this.
The blocking would be local in an MPI sense.  Isaias notes that at least static process sets would be set up prior to creation 
of the MPI processes.

Mutable process sets - back to versioning again.  Again consider relying on the runtime to provide a consistent view of
process sets with versioning.  Example of a user consensus.  This could be difficult to implement.   Dan thinks
there will need to be a comm_agree like behavior within MPI\_Comm\_create\_from\_group.  Aurelien points out that if you don't know who will be participating then consensus (comm_agree) behavior is not possible.  Example of comm from group where the process set
names used to create the group are different.  Dan argues that this kind of "deadlock" would be detectable.  

The skipping of versions is what could be causing problems.  Example of comm from group where the process set
names used to create the group are different.  Dan argues that this kind of "deadlock" would be detectable.  

The skipping of versions is what introduces complexity here.  Some process for example are using version 3 of 
a process set name to get to a communicator, but some processes were busy doing something else then query the
runtime and get version 5.  Maybe mandate that process sets using versions will be created in order 1,2,...?
Example of a version 3, then a version 4 with fewer processes, then a version 5 with more processes.
Do all processes have to use each of these process sets?  Dan's pretty convinced this is necessary to avoid many 
problems.  Discuss notion of some kind of create from group but not actually to create a communicator - a bit
like the ULFM revoke method.

Aurelien's idea of revoking process sets - initiated by an MPI process.  This would cause calls by other processes to 
currently creating communicators from versions that are being revoked to return error/fail.








