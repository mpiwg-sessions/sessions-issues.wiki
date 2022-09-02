#08/29/22 webex notes

### Attending: Howard Pritchard, Trupesh Patel, Thomas Hines, Isais Compres Urena, Aurelian Bouteiller, Dominik Huber

## Agenda items

- Discuss Dominik's code examples version 1 and 2.
- MPI\_Session\_finalize

## Discussion

Consider the second version of the API.  Synchronizing on the collective pset argument to MPI\_Session\_Dyn\_Recv\_res\_change.

The idea is that this function will only return when the new processes have been started, or another option would be to 
have some kind of yet-to-be-defined barrier across the process set describing the union of the old and new processes.

Aurelian asks why a request based approach has not been considered.  Isais compares this dyn receive behavior to the behavior os MPI\_Comm\_spawn - which might block for an indefinite time while the the resource manager may/may not provide resources to complete the spawn request.  

Aurelian thinks we are not handling one case well, namely if the RM can't/won't provide extra resources, the app doesn't find out about this except indirectly.  Example of a kind of MPI\_Cancel type of functionality if a request for 
new resources can be canceled if the RM doesn't appear to be able to satisfy the request.  PMIx allocation function might serve as a template.  This PMIx function does have an option to attach a user defined reqid to such a request.  But right now not an easy way to, maybe via the notification mechanism?

Isais discusses application teams they are working with: tsmp - some type of multi-physics code (weather forecasting),  some parts can be maleable some not.  Another is an adaptive mesh refinement application with load balancing can sometimes be candidates for maleabiity - not always though. tsmp link is https://www.terrsysmp.org/.

Who will be at EuroMPI:  Dominik will be there, Aurelian has a conflict but will call in to some sessions.

Sessions finalize and free. Aurelian added some comments to issue #23 about a session\_free proposal.















