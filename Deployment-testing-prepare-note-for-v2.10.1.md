Deployment prepare note for v2.10.1 could be used as an example for further note.  

**Run unit tests for v2.10.1**: `./run_tests alias`  
  alias -- pass  
  cli --  pass (except unsupported cloud type ones and invalid condor fqdn in test_cli_group_update)  
  cloud -- pass (except row check and unsupported local cloud type ones)  
  db -- skip  
  group -- pass  
  job -- pass  
  server -- pass (updated the server_requests_setup.py expected condor poller log level config value to 30 to match the current warning level)  
  user -- pass  
  vm -- pass (except the retain option one)  

**Run web tests for v2.10.1**: `python3 -m web_tests.test_web_group -su -f` (-cb, -o -gc)  
  test_web_alias -- pass  
  test_web_cloud -- pass (update vm keyname failed because the key is not added in the setup step for some of the browser, could update the setupclass for other browsers to be the same as in class TestWebCloudSuperUserChrome in test_web_cloud.py)  
  test_web_config -- pass  
  test_web_default -- pass  
  test_web_group --  pass  
  test_web_image -- pass (image delete might fail because of the order of tests, need review)  
  test_web_key -- pass (test_web_key_update_remove_cloud failed, this might because we are using the same cloud credential for testing, need review; tests take a quite long time to run)  
  test_web_misc -- pass  
  test_web_setting -- pass  
  test_web_status -- pass (teardown could fail as vms take time to be removed and we couldn't remove clouds when there are still vms, so after run this test, manually remove test group/cloud/user)  
  test_web_user -- pass  

**Start deployment testing v2.10.1 on csv2-dev**:  
(view_clouds, view_cloud_status, view_clouds_with_medata_info, view_clouds_with_metadata_names table changed added freeze; condor_job added primary key htcondor_host_id)  
1. Schema backup: run `utilities/schema_backup`, update the `schema/schema_backup/csv2-dev.heprc.uvic.ca/csv2_configuration` to let processmonitor pause initial to false, and then copy it to a new directory `cp -R csv2-dev.heprc.uvic.ca stable-2.10.1.rc1`  
2. Check if needs any update on ansible-playbook, check `heprc/staticvms/vars/csv2-dev-vars.yaml` file, check cs_git_branch is stable-2.10, and update schema_model to stable-2.10.1.rc1  
3. Run a test run of ansible on csv2-dev, `sudo .bin/ansible_util csv2-dev`, `sudo .bin/ansible_util csv2-dev -t csv2[task_id]..`  
4. On csv2-dev, try to generate a db upgrade input parameter file, `utilities/db_upgrade stable-2.10.1.rc1 -f stable-2.10.0.rc1`, but db_upgrade determined that no parameter file was necessary  
5. Update schema_model to stable-2.10.1.rc1 in `heprc/staticvms/vars/csv2-dev2-vars.yaml`; Run ansible on csv2-dev2, `sudo .bin/ansible_util csv2-dev2`  