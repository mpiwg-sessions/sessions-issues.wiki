#11/08/21 webex notes for joint FT/Sessions WGs meeting

### Attending: Howard Pritchard, Thomas Hines, Trupeshkumar Patel, Martin Schreiber, Martin Schulz, Isaias Urenak,  Grrace Nansamba

## Agenda items

* Discuss Reinit proposal
* Other

### Reinit proposal

Wes gives a highlevel overview of this proposal since no one from the WG who promotes it was present. 
Good for BSP style applications using CPR style approaches.  Asynchronous vs synchronous error notification.  If an error occurs,
code gets re-inited.  The app specifies a function to call when an error is detected by the MPI/runtime. Sync error notification
related to a new function MPI\_Test\_failure.

If a process goes away, the reinit proposal will restart/spawn a new process.  Wes not sure about options for how this appears
to the application.  Desire to make it as close to CPR as possible.     

A main target is legacy BSP style applications.  Desire to make minimal changes to these applications to make use of reinit
functionality.  How would one implement MPI\_Reinit if it were implemented by an external library?

Some historical discussion.

### Future topics

* Should we discuss MPI Stages at some point?
* Tools and Sessions

Links:

Google doc we're using - https://docs.google.com/document/d/1l7LQ8eeVOUW69TDVG9LjKJUuerfE3S3teaMFG5DOudM/edit#heading=h.voobxhw94rt3
Miro document - https://miro.com/app/board/o9J_l_Rxe9Q=/

### TODOS





