**Run unit test:**  
  (run unit test in csv2-dev machine, in unit_tests folder)  
- If want to run a single test file: `./run_tests [test file name without the beginning "test"]`  

  For example want to run tests in the "test_cloud_add.py" file, run `./run_tests cloud_add`  

- If want to run cli test file for example "test_cli_alias_add.py", run `./run_tests cli_alias_add`  

- If want to run all tests related to an object for example all tests related to cloud, run `./run_tests cloud`, the avaiable objects list is in the run_tests file, TEST_OBJECTS list


**Run web test:**  
  (run unit test in csv2-web-test(206.12.154.181) machine, could connect to it using shared-key, in unit_tests folder; full instruction is at https://github.com/hep-gc/cloudscheduler/tree/dev/unit_tests/web_tests)  
- To run a test file: `python3 -m web_tests.[test_file_name] -[user_type] -[browser_type]`  

  For example want to run all tests in the "test_web_group.py" file, could run `python3 -m web_tests.test_web_group -su -f`, the tests are separated by regular user(-ru) and super user(-su) and by different browsers(-o, -f, -gc, -cb)  

- To run a single test inside a test file: `python3 -m unittest web_tests.[test_file_name].[class_name].[test_function_name]`   
  
  For example want to run the test_web_status_plot_open_main test for chrome regular user in test_web_status file, could run `python3 -m unittest web_tests.test_web_status.TestWebStatusRegularUserChrome.test_web_status_plot_open_main`  

- To run multiple single test individually, inside the web_tests folder could try `python3 -m unittest <file1>.<Class1>.<test1> <file2>.<Class2>.<test2>`  