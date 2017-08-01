# MPI Sessions Cheatsheet

This wiki gives an overview of the MPI Sessions API as currently proposed, and how to use Sessions to create communicators
and hence do all the great things that the current MPI API allows one to do, once one has a communicator.


## General Scheme

The figure below illustrates the general scheme for using an MPI Session.  First one creates a session using ```MPI_Sesson_init```, 
which returns a session handle to the application. Ths session handle can then be used to query the runtime using the ```MPI_Session_get_names```
method.  This returns a NULL terminated array of strings.  Currently the WG is favoring that these strings have a URI format,
e.g. ```mpi://WORLD``` being the string associated with the resources pertaining to ```MPI_COMM_WORLD``` (in a pre-Sessions MPI
world).  The manner in which the runtime associates these strings with resources is considered outside the scope of the MPI standard.
Each one of these strings is also associated with an ```MPI_Info``` object.  This object can be retrieved using the
```MPI_Session_get_info``` method.  The returned ```MPI_Info``` object can then be queried using pre-defined keys and existing
MPI info query methods.  A MPI group can be instantiated from a session and one of the strings returned from ```MPI_Session_get_names```
using the ```MPI_Group_create_from_session``` method.  The application can then use the existing ```MPI_Comm_create_from_group```
method to obtain a communicator.

## Process Sets

Process sets are the mechanism for MPI applications to query the runtime.  Each process set has a unique ```set name```.  In the current
scheme, set names have a URI format.  Two process sets are mandated:
```
mpi://WORLD
mpi://SELF
```
Many additional process sets may be defined by the runtime, e.g.
```
location://rack/19
network://leaf-switch/37
arch://x86_64
application://redis-server/5
```
Mechanisms for defining process sets, and how system resources are assigned to these sets is currently assumed to be runtime implementation
dependent.


A process set caches key/value tuples which an application can access using ```MPI_Session_get_info```, and subsequent queries of the
returned ```info``` object using existing MPI info object methods.  The ```size``` key is mandatory for all process sets.

## API in a nutshell

* Initialization/Finalization
```
MPI_Session_init(
INOUT MPI_Flags *flags,
IN MPI_Info info,
IN MPI_Errhandler errhandler,
OUT MPI_Session *session)
```
This function is initializes a Session and returns the associated Session handle.  What is the flags argument for?
The ```info``` argument can be used for specifying
the level of thread safety required for the session, and possibly other MPI implementation
specific resource and functionality requirements.  The ```errhandler``` argument specifics an error handler to invoke in the
evnt that the Session initialization call encounters an error. Session initialization
is intended to be a lightweight operation.  A single process may initialize multiple sessions.  ```MPI_Session_init``` is always
thread safe, multiple threads within an application may invoke it concurrently.

```
MPI_Session_finalize(
INOUT MPI_Session *session)
```
This function is the Session level equivalent of ```MPI_Finalize```.  It can block waiting for destruction of objects derived from the Session handle.
Every initialized Session must be finalized using ```MPI_Session_finalize```.

* Runtime Query Functions
```
MPI_Session_get_names(
IN MPI_Session session,
OUT char **set_names)
```
This function is used to query the runtime for available the names of available ```sets```.  The names are returned as a NULL terminated array of strings.
The caller is responsible for freeing the returned array of strings.
```
MPI_Session_get_info(
IN MPI_Session session,
IN const char *set_name,
OUT MPI_Info *info)
```
This function is used to query properties of a specific ```set```.  The returned ```info``` object can in turn be queried with existing MPI info object query
functions.

* Group and Communicator Management Functions
```
MPI_Group_create_from_session_name(
IN MPI_Session session,
IN const char *set_name,
OUT MPI_Group *group);
```
This function can be used to create an MPI group given an input Session handle and a ```set``` name.  The existing ```MPI_Comm_create_group``` function may be
subsequently used to create an MPI communicator.

```
MPI_Create_comm_from_group(
IN MPI_Group group,
IN const char *tag, // for matching (see next slide)
IN MPI_Info info,
IN MPI_Errhandler errhander,
OUT MPI_Comm *comm)
```
This function is proposed as an alternative way to create a MPI communicator from a MPI group.  The ```tag``` argument allows the MPI implementation to
discriminate between potentially concurrent calls by the application to create multiple MPI communicators using the same supplied group.  The function
also allows for an alternate ```errhandler``` to be associated with the returned communicator as part of the communicator creation procedure.

* Scope all MPI_T functions with a t_sess parameter
    * List of pvar and cvar variables depends on session
    * Especially when different sessions use different MPI libraries
    * For example, different thread levels could dlopen libmpi vs libmpi_mt

## PMPI / QMPI

* OR allow MPI_GROUP_EXPAND(parent_group, num_ep, bigger_group[])
    * Create bigger MPI_GROUP, return array of group handles
* OR allow MPI_SESSION_CREATE_ENDPOINTS_COMM(group, tag, num_ep, comm-ep[])
    * Like current proposal, replace parent comm with group and (string) tag, as for other session -> comm functions

# Sessions + hwloc

* Topic discussed in hwloc plenary presentation: obtaining hardware topology knowledge and using it in MPI

* Proposed route (build down):
    * Use MPI_COMM_SPLIT_TYPE with new split type of MPI_SPLIT_TYPE_HARDWARE
    * Splits parent comm according to 'next level' of hardware memory hierarchy
    * New comm mandated to be strictly smaller than parent (or MPI_COMM_NULL)

* MPI Sessions route (build up):
    * Create session
    * Query for set using (pre-defined) dimension and distance function, e.g. dimension: memory, distance 1 OR dimension: network, distance 0 OR dimension: file-system, distance 0
    * Create group from set and comm from group
    * Intention: resulting comm has virtual topology matching hardware topology

* Add ability for topology information to be associated with MPI_GROUP object
    * Most likely code change will just be to move the link/pointer for topology struct from MPI_COMM to MPI_GROUP
    * Maybe also add API for user to create MPI_GROUP with topology, e.g. MPI_GROUP_DIST_GRAPH?? Not needed for this idea

* Make sure that the comm created from the group-with-topology is created with the same topology as the group
    * Hardware topology may not be hierarchy/tree, e.g. torus, grid, hypercube
    * Topology query functions allow user to identify type of topology and obtain neighbourhood, dimensionality/connectivity, etc

* Impact on dynamic sets?
    * Depends on whether querying for set (selecting existing resources) or asking for set (requesting additional resources)
    * Current proposal only covers querying for set(s)
