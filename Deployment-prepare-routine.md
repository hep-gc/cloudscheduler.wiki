Deployment prepare/testing routine: (an example of deployment prepare for version 2.10.0)

1. Schema backup: On csv2-dev machine, run `utilities/schema_backup`, update the `schema/schema_backup/csv2-dev.heprc.uvic.ca/csv2_configuration` to let processmonitor pause initial to false, and then copy it to a new directory `cp -R csv2-dev.heprc.uvic.ca stable-[new_version].rc[version]` (for example `cp -R csv2-dev.heprc.uvic.ca stable-2.10.0.rc1`), commit and push the changes to remote.  

   If want to try to generate a db upgrade input parameter file (normally don't need), run `utilities/db_upgrade [new_schema] -f [old_schema]`(for example `utilities/db_upgrade stable-2.10.0.rc1 -f stable-2.9.2.rc3`), but if no big database change, it will show db_upgrade determined that no parameter file was necessary

2. Update ansible: On elephant06, should have two repositories, ansible-system and Inventory. Go to the ansible-system repo, should on the latest branch (for example branch csv2-stable-2.10) and check the `heprc/staticvms/vars/csv2-dev-vars.yaml` file, check if cs_git_branch is stable-2.10(or whatever the latest code in), and update schema_model to stable-2.10.0.rc1(the one just generated in the last step)

3. Run a test run of ansible on csv2-dev: On elephant06, go to the Inventory repo, could use the master branch(or the latest), run `sudo .bin/ansible_util csv2-dev`
   To list tasks of csv2-dev
   ```
   $ sudo .bin/ansible_util csv2-dev -s
   ```
   To run a specific task
   ```
   $ sudo .bin/ansible_util csv2-dev -t [task_id]
   ```
   To run all tasks after a specific one
   ```
   $ sudo .bin/ansible_util csv2-dev -t [task_id]..
   ```

4. If all is good and no errors on dev, test on dev2: On csv2-dev2 machine, make sure dev2 is running the last release version, the same version as in production. If want to convert to a specific version for example v2.9.2, checkout the code to tag 2.9.2, and then stop all services, run `utilities/db_upgrade stable-2.9.2.rc3 -r live`, which will convert the database to use the schema in v2.9.2

5. Update ansible: On elephant06, ansible-system repo, update cs_git_branch and schema_model value in `heprc/staticvms/vars/csv2-dev2-vars.yaml` to be the same as we updated for csv2-dev-vars in step 2

6. Run a test run of ansible on csv2-dev2: On elephant06, go to the Inventory repo, run `sudo .bin/ansible_util csv2-dev2`

7. If all is good and no errors on dev2, update the ansible for csv2 production variables and do the production upgrade