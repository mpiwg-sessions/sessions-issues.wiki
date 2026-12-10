# MPI Sessions working group wiki

This working group was created to continue the discussions surrounding the ideas initially presented at the February 2016 MPI Forum meeting in Chicago, IL, USA.

The first version of sessions is included as part of the MPI 4 Standard  - https://www.mpi-forum.org/docs/mpi-4.0/mpi40-report.pdf

Sessions functionality as defined in the MPI 4.0 standard is available in the MPICH 4 release stream, and in the Open MPI 5.0.0 release.

Some unit tests are available at https://github.com/open-mpi/ompi-tests-public/tree/master/sessions.  The [mpi4py](https://github.com/mpi4py/mpi4py) also contains a number
of sessions test written using the MPI4PY variant of MPI.

A version of the OSU benchmarks which includes sessions variants of some of the tests is available here:
https://github.com/hppritcha/osu-microbenchmarks-sessions.  

## Regular meeting info

* WG currently meets fortnightly on Mondays.
* Zoom link is not posted publicly.
* To obtain meeting details, please [visit this web page](https://github.com/mpiwg-sessions/mpi-standard/wiki).
* If you get a 404 error on the connection details page, please contact the WG leader(s).

## Mailing list info

* [Mailing archives](http://lists.mpi-forum.org/pipermail/mpiwg-sessions/)
* [Subscribe / unsubscribe](http://lists.mpi-forum.org/mailman/listinfo/mpiwg-sessions)


## Current working documents/presentations

* [Draft Document Spawn/Dict/PsetOP](https://docs.google.com/presentation/d/112ca-bCzk9cThQLR1SOoQ_g8HOICEJ_RYbBBUsZkCYA/edit?usp=sharing)
* [SC 25 MPI BOF](mpi-bof-sc2025.pptx)
* [Sessions and reinit](sessions_reinit.pdf)
* A [presentation](slides_mpi_sessions_03_04_2023.odp) presented by Dominik at a couple of WG meetings in April 2023.  
* [ParTec presentation on another approach for reinitialization of sessions](MPI_Forum_Session_WG_ParaStation_MPI_Malleability_Extensions_2024_May_6.pdf)
* [SC 24 MPI BOF](mpi-bof-sc2024.pptx)

## Recent Publications by team members relevant to Sessions

* [Dynamic Resource Management in HPC Systems using Dynamic Processes with PSets - Huber et al.](https://www.martin-schreiber.info/data/publications/2025_huber_et_al_drm_in_hpc_with_psets.pdf)
* [Bridging the Gap Between Genericity and Programmability of Dynamic Resources in HPC - Huber et al.](https://ieeexplore.ieee.org/document/11018304)
* [A Case Study on PMIx-Usage for Dynamic Resource Management - Huber et al.](https://link.springer.com/chapter/10.1007/978-3-031-40843-4_4)
* [Towards Dynamic Resource Management with MPI Sessions and PMIx - Huber et al.](https://dl.acm.org/doi/10.1145/3555819.3555856)
* [Design Principles of Dynamic Resource Management for High-Performance Parallel Programming Models - Huber et al.](https://arxiv.org/abs/2403.17107)

## Some current topics for MPI 6.0

* local variant of MPI\_Session\_finalize - see https://github.com/mpiwg-sessions/sessions-issues/issues/23
* Sessions-friendly spawn - see https://github.com/mpiwg-sessions/mpi-standard/commits/pr-sessions-spawn
* Dynamic PSets mechanism
* Updated publish/lookup functionality

## Older documents

* https://drive.google.com/drive/folders/1NLAMZtH5B3bVSnWk-ZxM9FhCJesZ92rL
* https://miro.com/app/board/o9J_l_Rxe9Q=/
* If you get a 404 error on the connection details page, please contact the WG leader(s).
* Additions to Sessions API  to better support dynamic resource management currently being discussed:
  * [presentation by Dominik Huber](dynamic_sessions_interface_08_01_22.pdf)
  * code examples for [version 1](dynamic_mpi_sessions_interface_version1.c) and [version 2](dynamic_mpi_sessions_interface_version2.c) from the above proposal
* Various diagrams can be found in the [sketches](https://github.com/mpiwg-sessions/sessions-issues/wiki/sketches) folder.

## MPI Forum WG sessions

* [2025-10-01 MPI Forum](topics_for_forum_wg_block_10_01_25) 
* [2024-03-18 MPI Forum](topics_for_forum_wg_block_03_18_24) 
* [2022-05-23 MPI Forum](topics_for_forum_wg_block_05_23_22)
* [2022-02-28 MPI Forum](topics_for_forum_wg_block_02_28_22)

## Meeting notes
* [2026-12-07 Webex](2026-12-07-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1796651854414)
* [2026-11-23 Webex](2026-11-23-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1795442419822)
* [2026-10-12 Webex](2026-10-12-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1776689934048)
* [2026-09-21 Webex](2026-09-21-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1789995629409) 
* [2026-09-14 Webex](2026-09-14-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1789390746456) 
* [2026-07-27 Webex](2026-07-27-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1785157188374) 
* [2026-07-13 Webex](2026-07-13-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1783947648657)
* [2026-06-29 Webex](2026-06-29-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1782737884590)
* [2026-06-15 Webex](2026-06-15-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1781528323577)
* [2026-05-18 Webex](2026-05-18-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1779109204915)
* [2026-05-04 Webex](2026-05-04-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/video/22170ac8b98b36030ee346a77945e45889454437-1777899611624/)
* [2026-04-20 Webex](2026-04-20-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1776689934048)
* [2026-03-30 Webex](2026-03-30-webex) - [recording](https://balancer.bbb.rbg.tum.de/playback/presentation/2.3/22170ac8b98b36030ee346a77945e45889454437-1774875566010)
* [2026-03-23 Webex](2026-03-23-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/oBTzHcGf2xzQ5tL)
* [2026-02-23 Webex](2026-02-23-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/QitcZ98eCziYw4C)
* [2026-01-26 Webex](2026-01-26-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/A4XX45TQp4DjiKx)
* [2026-01-12 Webex](2026-01-12-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/5Nnr2a5eX7b3D8M)
* [2025-11-03 Webex](2025-11-03-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/QRHfH2y6KkaY9k5)
* [2025-10-06 Webex](2025-10-06-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/xkEPwrxbRTi9pHy)
* [2025-09-22 Webex](2025-09-22-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/NXy3ykM7PYeCXZf)
* [2025-09-08 Webex](2025-09-08-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/WxSdiES3SXR5oNz)
* [2025-08-25 Webex](2025-08-25-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/BYKfSjbSftMX7Fm)
* [2025-07-21 Webex](2025-07-21-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/9SWGXeYPRR3SNQY)
* [2025-07-14 Webex](2025-07-14-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/aFLnkM6i5LXsooy)
* [2025-06-30 Webex](2025-06-30-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/Scito2YeZ4FbjTe)
* [2025-06-02 Webex](2025-06-02-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/TkRScYkJnCXyc6d)
* [2025-05-19 Webex](2025-05-19-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/wqjGLBN8SWKB5gg)
* [2025-05-05 Webex](2025-05-05-webex) - [recording](https://nextcloud.cit.tum.de/index.php/s/M5mNjH7G4XeqC68)
* [2025-04-07 Webex](2025-04-07-webex)
* [2025-03-24 Webex](2025-03-24-webex)
* [2025-03-10 Webex](2025-03-10-webex)
* [2025-01-27 Webex](2025-01-27-webex) - [audio](https://tennessee.zoom.us/rec/share/H56lgESMuXZdJrst3gjlsYr-47NSmQrB1VLeF9TLvFniYVnwaCeVI8QajTpJ5sI-.1-App95DsZjR7Ko1)
* [2024-11-04 Webex](2024-11-04-webex) - [audio](https://urldefense.com/v3/__https://tennessee.zoom.us/rec/share/fvW3pZV1aBlvG1GPZ5BixpM7gBpej688o5l4jq5cOf--MCt7dHhTM0AziyKoAvc.ViGMALTx440HaPR6__;!!Bt8fGhp8LhKGRg!DfO9ZgZyVncAH4tY7jS_zbDM9QDj42k8y6FTUNge6gBc5FUXLpZ6nJpbjp03u__rsO7EyLSmb0SfGxdGROnaJg$)
* [2024-21-04 Webex](2024-10-21-webex)
* [2024-10-08 Webex](2024-10-07-webex) - [audio](https://urldefense.com/v3/__https://tennessee.zoom.us/rec/share/tLJQ0pYZHVG8zZUgi5XyY8LlMY-9xc3OTgXexBKLOjwvS3vZDQDsvcQ11q_kx-mF.AcBUQdrqHmi7gCzr__;!!Bt8fGhp8LhKGRg!EPV0IAhH7UkO9DlUbiH4ejj6TbBTKNDaCcB-7-ToaskQwqqTZW5LWipWO8wOc71q1jBwIvZXL-15NmxudQ$)
* [2024-08-26 Webex](2024-08-26-webex)
* [2024-07-29 Webex](2024-07-29-webex) - [audio](https://urldefense.com/v3/__https://tennessee.zoom.us/rec/share/PxMg4VFx0h5BoYIWmdVcKLKDjVhTyXapjeLYqakec1U-8VAtZcMfXEwqVF-NUdg.9ODC4SqgsbuHKmSk__;!!Bt8fGhp8LhKGRg!AMh9KUE_l63F21rBtFpcc-UgBCFNIFpbEqsA1_lv23Utbpv4FIZlD05WChlqyOIJSswMYqoKg0_9f59N6fUWFg$ )
* [2024-07-01 Webex](2024-07-01-webex)
* [2024-07-01 Webex](2024-07-01-webex)
* [2024-05-20 Webex](2024-05-20-webex)
* [2024-05-06 Webex](2024-05-06-webex)
* [2024-04-22 Webex](2024-04-22-webex)
* [2024-03-25 Webex](2024-03-25-webex)
* [2024-03-04 Webex](2024-03-04-webex)
* [2024-01-29 Webex](2024-01-29-webex)
* [2024-01-22 Webex](2024-01-22-webex)
* [2024-01-15 Webex](2024-01-15-webex)
* [2024-01-08 Webex](2024-01-08-webex)
* [2023-12-18 Webex](2023-12-17-webex)
* [2023-12-11 Webex](2023-12-11-webex)
* [2023-10-23 Webex](2023-10-23-webex)
* [2023-07-31 Webex](2023-07-31-webex)
* [2023-07-17 Webex](2023-07-17-webex)
* [2023-06-26 Webex](2023-06-26-webex)
* [2023-06-19 Webex](2023-06-19-webex)
* [2023-06-12 Webex](2023-06-12-webex)
* [2023-05-08 Webex](2023-05-08-webex)
* [2023-04-03 Webex](2023-04-03-webex)
* [2023-02-13 Webex](2023-02-13-webex)
* [2023-01-30 Webex](2023-01-30-webex)
* [2023-01-09 Webex](2023-01-09-webex)
* [2022-11-28 Webex](2022-11-28-webex)
* [2022-11-21 Webex w FT WG](2022-11-21-webex-joint-ftwg)
* [2022-11-07 Webex w FT WG](2022-11-07-webex-joint-ftwg)
* [2022-10-24 Webex w FT WG](2022-10-10-webex-joint-ftwg)
* [2022-10-10 Webex w FT WG](2022-10-10-webex-joint-ftwg)
* [2022-10-03 Webex w FT WG](2022-10-03-webex-joint-ftwg)
* [2022-09-12 Webex w FT WG](2022-09-12-webex-joint-ftwg)
* [2022-08-29 Webex w FT WG](2022-08-29-webex-joint-ftwg)
* [2022-08-15 Webex w FT WG](2022-08-15-webex-joint-ftwg)
* [2022-08-01 Webex w FT WG](2022-08-01-webex-joint-ftwg)
* [2022-07-25 Webex](2022-07-25-webex)
* [2022-06-27 Webex](2022-06-27-webex)
* [2022-05-02 Webex](2022-05-02-webex)
* [2022-04-25 Webex w FT WG](2022-04-25-webex-joint-ftwg)
* [2022-04-11 Webex w FT WG](2022-04-11-webex-joint-ftwg)
* [2022-04-04 Webex](2022-04-04-webex)
* [2022-03-28 Webex w FT WG](2022-03-28-webex-joint-ftwg)
* [2022-03-21 Webex](2022-03-21-webex)
* [2022-03-14 Webex w FT WG](2022-03-14-webex-j-ftwg)
* [2022-02-14 Webex w FT WG](2022-02-14-webex-j-ftwg)
* [2022-02-07 Webex](2022-02-07-webex)
* [2022-01-31 Webex w FT WG](2022-01-31-webex-j-ftwg)
* [2022-01-24 Webex](2022-01-24-webex)
* [2022-01-10 Webex](2022-01-10-webex)
* [2022-01-03 Webex w FT WG]( 2022-01-03-webex-j-ftwg)
* [2021-11-08 Webex w FT WG]( 2021-11-08-webex-j-ftwg)
* [2021-10-25 Webex w FT WG]( 2021-10-25-webex-j-ftwg)
* [2021-10-18 Webex](2021-10-18-webex)
* [2021-10-11 Webex](2021-10-11-webex)
* [2021-10-04 Webex](2021-10-04-webex)
* [2021-09-27 Webex](2021-09-27-webex)
* [2021-09-20 Webex](2021-09-20-webex)
* [2021-08-23 Webex](2021-08-23-webex)
* [2021-08-16 Webex](2021-08-16-webex)
* [2021-08-09 Webex](2021-08-09-webex)
* [2021-07-26 Webex](2021-07-26-webex)
* [2021-07-12 Webex](2021-07-12-webex)
* [2021-06-21 Webex](2021-06-21-webex)
* [2021-06-14 Webex](2021-06-14-webex)
* [2021-05-10 Webex](2021-05-10-webex)
* [2021-05-03 Webex](2021-05-03-webex)
* [2021-04-26 Webex](2021-04-26-webex)
* [2021-04-19 Webex](2021-04-19-webex)
* [2021-04-12 Webex](2021-04-12-webex)
* [2021-03-22 Webex](2021-03-22-webex)
* [2021-03-15 Webex](2021-03-15-webex)
* [2021-03-08 Webex](2021-03-08-webex)
* [2021-03-01 Webex](2021-03-01-webex)
* [2021-02-01 Webex](2021-02-01-webex)
* [2021-01-11 Webex](2021-01-11-webex)
* [2020-12-21 Webex](2020-12-21-webex)
* [2020-12-14 Webex](2020-12-14-webex)
* [2020-11-30 Webex](2020-11-30-webex)
* [2020-11-23 Webex](2020-11-23-webex)
* [2020-11-09 Webex](2020-11-09-webex)
* [2020-10-19 Webex](2020-10-19-webex)
* [2020-10-12 Webex](2020-10-12-webex)
* [2020-09-14 Webex](2020-09-14-webex)
* [2020-08-31 Webex](2020-08-31-webex)
* [2020-08-24 Webex](2020-08-24-webex)
* [2020-08-03 Webex](2020-08-03-webex)
* [2020-07-13 Webex](2020-07-13-webex)
* [2020-07-06 Webex](2020-07-06-webex)
* [2020-06-22 Webex](2020-06-22-webex)
* [2020-06-08 Webex](2020-06-08-webex)
* [2020-05-18 Webex](2020-05-18-webex)
* [2020-05-04 Webex](2020-05-04-webex)
* [2020-04-20 Webex](2020-04-20-webex)
* ...many meetings where notes were not kept :frown:...(partly because it was just Dan and Howard working on PRs)
* [2018-07-02 Webex](2018-07-02-forum)
* [2018-06-25 Webex](2018-06-11-forum)
* [2018-06-12 MPI Forum meeting](2018-06-11-forum)
* [2018-01-29 Webex](2018-01-29-webex)
* [2017-11-27 Webex](2017-11-27-webex)
* [2017-11-06 Webex](2017-11-06-webex)
* [2017-10-30 Webex](2017-10-30-webex)
* [2017-10-16 Webex](2017-10-16-webex)
* [2017-10-09 Webex](2017-10-09-webex)
* [2017-10-02 Webex](2017-10-02-webex)
* [2017-09-20 MPI Forum meeting](2017-09-20-forum)
* [2017-08-07 Webex](2017-08-07-webex)
* [2017-07-24 Webex](2017-07-24-webex)
* [2017-07-10 Webex](2017-07-10-webex)
* [2017-06-26 Webex](2017-06-26-webex)
* [2017-06-12 Webex](2017-06-12-webex)
* [2017-05-15 Webex](2017-05-15-webex)
* [2017-03-20 Webex](2017-03-20-webex)
* [2017-03-06 Webex](2017-03-06-webex)
* [2017-03-01 MPI Forum meeting](2017-03-01-forum)
* ...many meetings where notes were not kept :frown:...
* [2017-05-15 Webex](2017-05-15-webex)
* [2017-06-12 Webex](2017-06-12-webex)
* [2017-07-10 Webex](2017-07-10-webex)
* [2017-07-24 Webex](2017-07-24-webex)
* [2017-08-07 Webex](2017-08-07-webex)
* [2017-09-20 MPI Forum meeting](2017-09-20-forum)
* [2017-10-02 Webex](2017-10-02-webex)
* [2016-12-12 Webex](2016-12-12-webex)
* [2016-11-28 Webex](2016-11-28-webex)
* [2016-10-31 Webex](2016-10-31-webex)
* [2016-08-08 Webex](2016-08-08-webex)
* [2016-07-25 Webex](2016-07-25-webex)
* [2016-07-11 Webex](2016-07-11-webex)
* [2016-06-27 Webex](2016-06-27-webex)
* [2016-06-13 Webex](2016-06-13-webex)
* [2016-06-07 MPI Forum meeting](2016-06-07-forum)
* [2016-05-30 Webex](2016-05-30-webex)
* [2016-05-16 Webex](2016-05-16-webex)
* [2016-05-02 Webex](2016-05-02-webex)
* [2016-04-18 Webex](2016-04-18-webex)
* [2016-04-04 Webex](2016-04-04-webex)
* [2016-03-21 Webex](2016-03-21-webex)
* [2016-03-02 MPI Forum meeting](2016-03-02-forum)

## Older but not historic material

Proposed [additions](dynamic_session_interface_summary.txt) to sessions interfaces to support dynamic process sets.

## Historical material

Old slide deckes

https://github.com/mpiwg-sessions/sessions-issues/wiki/2016-12-12-webex/2016-12-12-webex.pptx
https://github.com/mpiwg-sessions/sessions-issues/wiki/SessionsV2-ideas.pptx

A somewhat dated sessions cheat sheet

https://github.com/mpiwg-sessions/sessions-issues/wiki/sessions_cheat_sheet
