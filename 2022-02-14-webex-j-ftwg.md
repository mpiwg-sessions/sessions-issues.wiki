#02/14/22 meeting notes for joint FT/Sessions WGs meeting

### Attending: Howard Pritchard, Thomas Hines, Trupeshkumar Patel, Brian Smith, Aureien Bouteiller, Isais Urena,  Grace Nansamba, Aurelian Boutelier

## Agenda items

* continue discussion of https://github.com/mpi-forum/mpi-standard/pull/644
* https://github.com/mpi-forum/mpi-issues/issues/538 (more info for the WGs)
* Discuss reinit proposal with sessions additions (if time allows and Ignacio wishes to present)
* Other


### PR 644

Dan thinking of using an implicit session when using the world model and use that sort of verbiage in proposed changes to chap-inquiry/inquiry.tex.
Aurelian has updated the text here to reflect some of the comments from our last meeting.  Worth drawing out trying to do operations using
no-longer-valid handles owing to a call to MPI\_File\_close, etc.

Discussed changes to chap-terms/terms-2.tex and Dan thinks the new text "Last, some errors may be detected after the procedure returns" that
is suppose to replace "some errors may be detected after the associated operation has completed" has a different meanding.  Discussion
of active and enabled.  Discuss enabled in the context of issend.   Two types of completion concepts - disabled? and inactive.

We think with small changes suggested that today that this PR plus PR #629 are ready to present at an upcoming virtual forum.

### Issue 538

Howard just pointed people to this issue and associated PRs.  More for information.

###  Reinit+sessions,

Ignacio not ready yet to present so will leave for two weaks from now.

## TODOS

Howard will send email to Martin Schulz that we're ready to present on 644 and 629.





