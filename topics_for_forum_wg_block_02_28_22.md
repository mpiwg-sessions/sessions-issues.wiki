# Topics for Sessions WG time block at MPI Forum 2/28/22

Current working documents are at

* https://drive.google.com/drive/folders/1NLAMZtH5B3bVSnWk-ZxM9FhCJesZ92rL
* https://miro.com/app/board/o9J_l_Rxe9Q=/

Related links

* www.martin-schreiber.info/pub/tmp/2022_01_11_dominik_huber_dynamic_sessions_interface_annotated.pdf

## Open Issues form MPI 4.1

* https://github.com/mpi-forum/mpi-issues/issues/511
	- https://github.com/mpi-forum/mpi-standard/pull/610
	- https://github.com/mpi-forum/mpi-standard/pull/644

* https://github.com/mpi-forum/mpi-issues/issues/534
	- https://github.com/mpi-forum/mpi-standard/pull/651


* https://github.com/mpi-forum/mpi-issues/issues/535
No pull request opened yet for this issue

## Alternative to MPI_Session_finalize (non pseudo-collective)

## Dynamic Process set discussions

### Concepts from Dominik Huber Thesis et al

* provide one or more MPI methods an app uses to detect change in resources
	- described as delta processes (addition or removal) in Dominik's thesis

* allow application to define new process sets based on existing ones and new ones obtained from RTE
* runtime responsible for starting new processes if change in resources is an addition
* provide mechanism for original processes to sync up with new processes (in event of addition)
	- e.g. MPI\_Session\_accept\_res\_change/MPI\_Session\_confim\_res\_change

* probably want approaches for notification/acceptance of changes in resources both by a single process, or many

### What is going on elsewhere that is seeming related 

* Dynamic process sets in Horovod framework for distributed ML (py-torch, tensorflow, keras, ...)
	- google elastic deep learning
	- https://eng.uber.com/horovod-ray/
	- https://horovod.readthedocs.io/en/stable/elastic_include.html
* Dask task framework
	- https://github.com/dask/dask-mpi/issues/25

## Historical material

Old slide deckes

https://github.com/mpiwg-sessions/sessions-issues/wiki/2016-12-12-webex/2016-12-12-webex.pptx
https://github.com/mpiwg-sessions/sessions-issues/wiki/SessionsV2-ideas.pptx

A somewhat dated sessions cheat sheet

https://github.com/mpiwg-sessions/sessions-issues/wiki/sessions_cheat_sheet
