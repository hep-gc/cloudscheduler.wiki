planing for release 2.3:
   * include other cloud providers:
      * libcloud: my questions to users-ml unanswered since several weeks, no traffic on that ML
      * look for other solution ? No other python library. Alternative: jClouds (https://jclouds.apache.org) + Py4j (https://www.py4j.org/)

Release 2.2:
first good news:
   * csv2-dev2 can handle ~5000 jobs, this really stresses condor on that machine
   * csv2-dev2 can also handle ~1000 VMs, load is considerably lower than ~5000 jobs

fixes needed in 2.2 release:
   * VMs won't retire if no jobs in queue
   * all VMs retire, if limit is changed, even if under manual control
   * some web display oddities (modifying yamls etc etc)
   * condor_q and web sometimes show quite different numbers 

Observations:
   * VMs on csv2-dev2 retire, but don't go away (on dair, cc-west is / was OK). They even continue to run jobs. So
      - is condor_off issued ? yes, but useless
   * above is because the missing Security Groups
      - should there be a clearer error message ?
      - should the VM be in "retiring state" in this case ?

plans after 2.2:
   * libcloud (target 2.3)
   * ...

release 2.2-LTS (branch imminent):
   * Security groups (50% ?)
     - DB 
     - scheduler
   * VMs in retiring state == 1 won't show up as "Retiring" (nice to have)
   * time series (100% done)
   * cloud_alias (90% done - testing needed)
     - job scheduling missing (job classads)
       Requirements: VMType =?= "bla"  (as implemented in csv1)
       Requirements: Alias =?= "cloudymccloudface"
       Requirements: currently: group_name =?= "gimmeagoodname"
       csv2 will modify default.yaml.j2 (under condor_config.local) at submit time to contain either Alias (if defined)
       user needs to specify either Alias requirements string, group_name still required
       STILL NEEDED: update default.yaml.j2 in database (after this meeting, Feb 25th)
   * stability (80% done)
   * better logging for retiring / terminating VMs (99.5% done)

next features (2.X):
   * other cloud types, via libcloud or other wrapper library (would be nice for target 2.3)
   * performance and stability (CPU plus memory) (required for target 2.3)
       - status poller bottle neck (put time stamp in DB)
   * other common browsers (e.g. safari) support (would be nice target 2.3)
   * windows support (target 20.3)
   * check feature requests
   

other items (new hardware coming - postponed):
   * move csv2 onto condor.heprc.uvic.ca
   * move csv2-dev2 onto csv2

```
2019-02-10 03:18:37,180 - MainProcess  - ERROR - QueuePool limit of size 15 overflow 0 reached, connection timed out, timeout 30 (Background on this error at: http://sqlalche.me/e/3o7r)
Traceback (most recent call last):
  File "/opt/cloudscheduler/csmain", line 41, in main
    config.db_open()
  File "/opt/cloudscheduler/lib/db_config.py", line 134, in db_open
    self.db_connection = self.db_engine.connect()
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/engine/base.py", line 2102, in connect
    return self._connection_cls(self, **kwargs)
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/engine/base.py", line 90, in __init__
    if connection is not None else engine.raw_connection()
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/engine/base.py", line 2188, in raw_connection
    self.pool.unique_connection, _connection)
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/engine/base.py", line 2158, in _wrap_pool_connect
    return fn()
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/pool.py", line 342, in unique_connection
    return _ConnectionFairy._checkout(self)
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/pool.py", line 788, in _checkout
    fairy = _ConnectionRecord.checkout(pool)
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/pool.py", line 529, in checkout
    rec = pool._do_get()
  File "/usr/lib64/python3.6/site-packages/sqlalchemy/pool.py", line 1186, in _do_get
    (self.size(), self.overflow(), self._timeout), code="3o7r")
sqlalchemy.exc.TimeoutError: QueuePool limit of size 15 overflow 0 reached, connection timed out, timeout 30 (Background on this error at: http://sqlalche.me/e/3o7r)

```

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
