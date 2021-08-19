# Notes accompany sessions digrams 8/9/21

Notes from Discussion from 7/19

Request for resource change only at Session Init

## CONSEQUENCE:
A session and its contents are immutable - need a new session to get updated resources, within a session we stay stable and retain the core concepts of MPI - also keeps the main assumptions on MPI sessions that Psets don't change and can only be added

### EASY OPTION 1
Polling: create new session, ask for change, delete if not interested
If interested: keep new session, transfer from old session, eventually free old session (handle + derived objects)

OPEN QUESTION: how to check what has changed - need to avoid long string comparisons, also need to avoid the need for comparing groups (not even allowed as cross session - or do we need to allow this in a very restricted way???)

NEED new API to quickly detect changes in particular psets - looking at size is not enough

NEED naming convention?

Got here 16th Aug

### OPTION: query function to get group of processes that are in old and new pset version - SIMILAR TO EXISTING FUNCTIONALITY

MAY need to allow group comparison across sessions on some of the existing functions - OR EVEN all group manipulation functions, but in this case to which sessions does the new session belong to 

### OPTION: supply session handle to place new group? Session group intersection/union ... procedures - ADVANTAGE: won't modify behavior of existing procedures

MAY even go further - only allow groups from different sessions to be passed, otherwise use old procedures?

### OPTION 2 - NOTIFICATION
could provide a handler within the old session, indicating a change in process sets - either for all sets in the session or changes to one particular set

Would initiate a callback - at that point fall back to polling solution

SHOULD THIS CALLBACK PROVIDE THE CHANGE?
name changed pset? Why not, callback knows what has changed!

COULD ALSO BE USED in API for polling API - use the same way to transmit information
LAST
ANY
ALL

COULD THIS JUST BE AN INFO OBJECT
all psets as keys and values are reasons for change

MPI_Session_set_anypsetchangehandler(handler)
MPI_Session_set_onepsetchangehandler(<pset-string>, handler)

Unify APIs, if we figure out how to specify empty strings in Fortran

HOW TO FIND DIFFERENCES (and not having to search all)? No all string comparisons, no group creates?

Query based on two sessions handles?
Create difference session? Seems a bit unnatural

MPI_SESSION_FINDDIFF(oldsession, newsession, *info)
Info has all changed psets
COMMENT: old/new session only used to clear up added/removed "direction"
