CSV2 wish list for 2019
=======================

over the next week, I'd like to complete the list of items and I'd also like to prioritize the items on the wishlist

recent monitoring changes:
--------------------------
- history of #jobs, # idle is ES / Kibana
- logfiles in ES / Kibana via filebeat and logstash<br/>
  (https://elk.heprc.uvic.ca:15601)

external:
---------
- constant flow of jobs, changed to job type "any" last week, hope that
  current empty queues are due to long Xmax-break (filling since this morning)

general:
--------
- tag releases and release candidates
  * create branches for releases so that patches can be applied to only this branch
    and ported to other (release) branches (incl. master) if needed
  * major developments should also be done in branches
    release branches and master should always be ~functional
  
- modularize code for e.g.
  * remote condor (Colson ?)
  * containerize CVS2 with kubernetes (Danika + Rolf ?)

core SW / csmain:
-----------------
- no more crashes in main - problematic, because main doesn't restart by itself now (Colin + Mike ?)
  * restart could be now implemented, if postprocessing of logfiles is improved (no tracebacks appear so far)

- support other cloud providers via libcloud, other libraries (?) (Mike ?)

- scheduler improvements (details, Mike ?)
  * csv2 now seems to boot way more resources than needed (10 idle jobs, and all clouds
    booting vms until their respective limit)
  * maybe 'prioritize' clouds ? right now, first vms appear on cc-east, then cc-west.
    would be nice to have them first locally.

pollers: (Colson ?)
--------
- unit tests - how ? and what to test ? might need csv2-dev2 for this
  * check that code changes don't break anything
  * test new versions of external software like condor (or mariadb etc.)

web gui:
--------
- low priority right now, more important is testing<br/>
  exception: time series

testing:
--------
- unit tests (all, increase code coverage)
- csv2-dev2 to run condor dummy jobs submitted via cron tasks (was on csv2-dev due to mis-communication) (Rolf)

- testing by *developers* for basic functionality on csv2-dev2 before handing over:
  * retiring vms, killing vms, etc (mostly via cli, web gui currently low priority) (Kevin ?)

installation:
-------------
- use ansible to do a full re-install on csv2-dev2 and csv2
- provide means to backup the configuration settings in the DB like users, groups, clouds, metadata, as well
  as current limits (to provide a smooth startup after re-install)


next releases
-------------
decide beforehand:
- bugs that need to be fixed ?
- required new features
- nice to have new features
