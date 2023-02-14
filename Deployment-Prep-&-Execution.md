# Deployment prepare/testing routine
(an example of deployment prepare for version 2.10.0)

1. Schema backup: On csv2-dev machine, run `utilities/schema_backup`, update the `schema/schema_backup/csv2-dev.heprc.uvic.ca/csv2_configuration` to let processmonitor pause initial to false, and then copy it to a new directory `cp -R csv2-dev.heprc.uvic.ca stable-[new_version].rc[version]` (for example `cp -R csv2-dev.heprc.uvic.ca stable-2.10.0.rc1`), commit and push the changes to remote  

   If want to generate a db upgrade input parameter file (normally don't need), run `utilities/db_upgrade [new_schema] -f [old_schema]`(for example `utilities/db_upgrade stable-2.10.0.rc1 -f stable-2.9.2.rc3`), but if no big database change, it will just show db_upgrade determined that no parameter file was necessary

2. Update ansible: On elephant06, should have two repositories, ansible-system and Inventory. Go to the ansible-system repo, should on the latest branch (for example branch csv2-stable-2.10) and check the `heprc/staticvms/vars/csv2-dev-vars.yaml` file, check if cs_git_branch is stable-2.10(or whatever the latest code in), and update schema_model to stable-2.10.0.rc1(the one just generated in the last step)

3. Run a test run of ansible on csv2-dev: On elephant06, go to the Inventory repo, could use the master branch(or the latest), run `sudo .bin/ansible_util csv2-dev`  
   Some useful commands:  
       To list tasks of csv2-dev: `.bin/ansible_util csv2-dev -s`  
       To run a specific task: `.bin/ansible_util csv2-dev -t [task_id]`  
       To run all tasks after a specific one: `.bin/ansible_util csv2-dev -t [task_id]..`  

4. If all is good and no errors on dev, test on dev2: On csv2-dev2 machine, make sure dev2 is running the last release version, the same version as in production. If want to convert to a specific version for example v2.9.2, checkout the code to tag 2.9.2, and then stop all services, run `utilities/db_upgrade stable-2.9.2.rc3 -r live`, which will convert the database to use the schema in v2.9.2

5. Update ansible: On elephant06, ansible-system repo, update cs_git_branch and schema_model value in `heprc/staticvms/vars/csv2-dev2-vars.yaml` to be the same as we updated for csv2-dev-vars in step 2

6. Run a test run of ansible on csv2-dev2: On elephant06, go to the Inventory repo, run `sudo .bin/ansible_util csv2-dev2`

7. If all is good and no errors on dev2, update the ansible for csv2 production variables and do the production upgrade


# Upgrade Steps

Assumptions: new release is tagged and tested and ready to deploy, db schema is set and a db_upgrade file is provided if required.

1. Check the Inventory vars and secrets files to ensure they are properly configured and pointing at the proper release tag.
2. Shut down all csv2 services on the server and disable all the remote condor pollers (to make sure there are no errors in step 3)
3. Restart mariadb (to sever any hung connections) and create a Schema backup via /opt/cloudscheduler/utilities/schema_backup    If you want to save the local structure changes git commit the server backup. Check the local data backup to ensure the clouds, groups, and users were backed up at /var/local/cloudscheduler/schema_backups. If you are rebuilding the VM make sure you copy these backups off the server as they don't exist anywhere else.
4. Run the ansible playbook
5. If doing a live upgrade with VMs running turn off csv2-main once the update is finished so you don't accidentally delete good VMs.
6. Install the newest version of condor poller on all the condor hosts following the instructions at https://csv2.heprc.uvic.ca/repo/
7. Once the condor pollers and openstack poller are running successfully again they will begin to rebuild the tables with VM and machine information. You may need to submit a group update to ensure csv2 properly opens the firewall for the remote pollers.
8. After a manual inspection of the rebuilt data making sure all the VMs are accounted for it should be safe to start csv2-main again and continue status-quo production.