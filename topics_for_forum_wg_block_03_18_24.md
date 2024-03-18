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

## Dynamic Process Sets (maybe)

## Notes

## Material from recent MPI forum WG discussions

* https://drive.google.com/drive/folders/1NLAMZtH5B3bVSnWk-ZxM9FhCJesZ92rL
* https://miro.com/app/board/o9J_l_Rxe9Q=/
* www.martin-schreiber.info/pub/tmp/2022_01_11_dominik_huber_dynamic_sessions_interface_annotated.pdf

## Ancient material

https://github.com/mpiwg-sessions/sessions-issues/wiki/2016-12-12-webex/2016-12-12-webex.pptx
https://github.com/mpiwg-sessions/sessions-issues/wiki/SessionsV2-ideas.pptx
