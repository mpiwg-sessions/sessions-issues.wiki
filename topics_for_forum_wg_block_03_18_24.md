# Topics for Sessions WG time block at MPI Forum 3/18/24

## Open Issues for MPI 4.2

To be read later this week:

* groups: relax restriction on pset name provenance (second vote and no-no vote)
        - https://github.com/mpi-forum/mpi-issues/issues/811
	- https://github.com/mpi-forum/mpi-standard/pull/938

## Sessions and Reinit

We left off at whether introduction of a "global state" ability to specify a MPI reinit error handler

* most recent slide deck is [here](sessions_reinit.pdf). 

## Sessions and ULFM

* [ULFM slice number one PR](https://github.com/mpi-forum/mpi-standard/pull/947)

None fault aware MPI Sessions example

```c
// general high-level optimistic application
void main() {
    
     MPI_Session session;
     MPI_Session_Init(MPI_INFO_NULL, MPI_ERRORS_ARE_FATAL, &session);
     MPI_Group group;
     MPI_Group_from_session_pset(session, "mpi://world", &group);
     MPI_Comm comm;
     MPI_Comm_create_from_group(group, &comm);
    
     ret = do_stuff_with_comm(comm);
    
     if (MPI_SUCCESS == ret) {
           MPI_Comm_disconnect(&comm);
           MPI_Session_Finalize(&session);
           break;
          
     } else {
           panic();
          
     }
}
```

ULFM style fault tolerant aware MPI Sessions example:

```c
// general high-level pragmatic application
void main() {
    
     // additional code
     while (1) {
    
     MPI_Session session;
     MPI_Session_Init(MPI_INFO_NULL, MPI_ERRORS_RETURN, &session);
     MPI_Group world, failed, group;
     MPI_Group_from_session_pset(session, "mpi://world", &world);
    
     // additional code
     MPI_Session_get_proc_failed(session, &failed); // new API, seems easy to do
     MPI_Group_difference(world, failed, &group);
     MPI_Group_free(&world);
     MPI_Group_free(&failed);
 
     MPI_Comm comm;
     MPI_Comm_create_from_group(group, &comm); // <-- the detail-devils live here
     MPI_Group_free(&group);
    
     ret = do_stuff_with_comm(comm);
    
     MPI_Comm_disconnect(&comm);
     MPI_Session_Finalize(&session);
    
     if (MPI_SUCCESS == ret) {
           break; // all done!
          
     } else if (MPI_ERR_PROC_FAILED == ret) {
           continue; // no more panic
          
     }
    
     // additional code
     } // end while
}
 
```

There has been discussion (emails) about how difficult it will be to implement a fail-stop aware  MPI\_Comm\_create\_from\_group.
 
## Dynamic Process Sets (maybe)

## Notes

## Material from recent MPI forum WG discussions

* https://drive.google.com/drive/folders/1NLAMZtH5B3bVSnWk-ZxM9FhCJesZ92rL
* https://miro.com/app/board/o9J_l_Rxe9Q=/
* www.martin-schreiber.info/pub/tmp/2022_01_11_dominik_huber_dynamic_sessions_interface_annotated.pdf

## Ancient material

https://github.com/mpiwg-sessions/sessions-issues/wiki/2016-12-12-webex/2016-12-12-webex.pptx
https://github.com/mpiwg-sessions/sessions-issues/wiki/SessionsV2-ideas.pptx
