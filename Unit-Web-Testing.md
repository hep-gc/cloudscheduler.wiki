**Run unit test:**  
  (run unit test in csv2-dev machine, in unit_tests folder)  
- Run a single test file: `./run_tests [test file name without the beginning "test"]`  

  For example run tests in the "test_cloud_add.py" file, run `./run_tests cloud_add`  

- Run a cli test file for example run tests in the "test_cli_alias_add.py", run `./run_tests cli_alias_add`  

- Run all tests related to an object for example all tests related to cloud, run `./run_tests cloud`, the avaiable objects list is in the `unit_tests/run_tests` file, TEST_OBJECTS list


**Run web test:**  
  (run unit test in csv2-web-test(206.12.154.181) machine, could connect to it using shared-key, in unit_tests folder; full instruction is at https://github.com/hep-gc/cloudscheduler/tree/dev/unit_tests/web_tests)  
- To run a test file: `python3 -m web_tests.[test_file_name] -[user_type] -[browser_type]`  

  For example run all tests in the "test_web_group.py" file, could run `python3 -m web_tests.test_web_group -su -f`, the tests are separated by regular user(-ru) and super user(-su) and by different browsers(-o, -f, -gc, -cb)  

- To run a single test inside a test file: `python3 -m unittest web_tests.[test_file_name].[class_name].[test_function_name]`   
  
  For example want to run the test_web_status_plot_open_main test for chrome regular user in test_web_status file, could run `python3 -m unittest web_tests.test_web_status.TestWebStatusRegularUserChrome.test_web_status_plot_open_main`  

- To run multiple single test individually, inside the web_tests folder could try `python3 -m unittest <file1>.<Class1>.<test1> <file2>.<Class2>.<test2>`   

**Note: ** The web test credential files are stored at `~/.csv2/unit-test/settings.yaml` and `cloudscheduler/unit_tests/credentials.yaml`. If change the credential username or other information, make sure to add the public key to the csv2-dev machine under the new username. The keypair is stored at /home/centos/.ssh/id_rsa and /home/centos/.ssh/id_rsa.pub, and we want to add the public key to the csv2 machine we are testing, and use this keypair to make connection  
  
  
**Web test setup:**   
  (full instruction is at https://github.com/hep-gc/cloudscheduler/tree/dev/unit_tests/web_tests)  
1. Create a new vm, git clone repo `git clone https://github.com/hep-gc/cloudscheduler.git`
1. Enable X11 forwarding:

   ```
   # on guest machien (vm), open `/etc/ssh/sshd_config`, enable the line:
   X11Forwarding yes
   X11DisplayOffset 10
   X11UseLocalhost no

   # on host machine, open `/etc/ssh/ssh_config`, enable the line:
   ForwardX11 yes
   ForwardX11Trusted yes
   ```
   In the vm, install the required package `sudo yum install xorg-x11-server-Xvfb`
1. Copy a private/public keypair or [create](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) one and add the public key to csv2-dev or which machine you'd like to connect, don't set a password for this key
1. In a centos7 vm, run the full setup script at `unit_tests/web_tests/setup_scripts/web_test_setup_full_centos.sh`, it will ask you to agree install browsers, and ask you to enter server information. The server information your provide is where you want the web test to run. The following is an example of answers for setting up web test for csv2-dev server:
   ```
   Please enter the CSV2 server’s URL (eg. https://example.ca) that you wish to address: https://csv2-dev.heprc.uvic.ca
   Please enter your CSV2 username on server “https://csv2-dev.heprc.uvic.ca”: [your_username_on_csv2-dev]
   Please enter your CSV2 password for user “dmeng” on server “https://csv2-dev.heprc.uvic.ca”: [your_password_on_csv2-dev]
   Would you like to save these server settings for future use? (y|n): y # this need to be y, otherwise will cause error
   Please enter a short server name (eg. dev, prod, etc.): unit-test # this value must be unit-test in order for test to run
   Please enter the path to a private ssh key with no password that allows you to ssh onto the server: /home/centos/.ssh/id_rsa # this is the private key we created in the last step
   Please enter your server username: [your_username_on_csv2-dev]
   Please enter the server you wish to address: csv2-dev.heprc.uvic.ca
   Please enter the port the server is on: 3121
   # these info will be stored in ~/.csv2/unit-test/settings.yaml file
   ```
1. We are now ready to run tests! Run the whole tests for different users different browsers take many hours, so it's suggestted to run each single test file like `python3 -m web_tests.test_web_group -su -f`, run it under the unit_tests folder. We could also run the test inside the web_tests folder like `python3 -m test_web_alias -su -f`
1. If this is the first time you run a test command, you might need to do the unittest setup, an example as following:
   ```
   [centos@csv2-web-test unit_tests]$ python3 -m web_tests.test_web_group -su -f

   Unittest setup:
   No unit test credentials file found at /home/centos/cloudscheduler/unit_tests/credentials.yaml. Prompting for credentials.
   Cloud authurl (cloud address to give test clouds): https://otter.heprc.uvic.ca:15000/v3/
   Cloud username: [your_username_on_otter]
   Cloud password: [your_password_on_otter]
   Cloud region: Victoria
   Cloud project: testing
   Username on the server vm you wish to address: dmeng
   Port number for the server vm: 3121
   Full path to the private key used to access the server vm: /home/centos/.ssh/id_rsa
   ... key: false
   Maximum time in seconds that web interface pages may take to load (float): 600
   # these info will be stored in cloudscheduler/unit_tests/credentials.yaml
   ```

  
**Trouble shooting for setting up and running web test:**  
1. As the browser versions keep updating, install chrome requires [specific version](https://unix.stackexchange.com/questions/371981/how-to-download-and-install-chrome-browser-with-specific-version-in-terminal) to match the chromedriver version, `sudo wget https://dl.google.com/linux/chrome/rpm/stable/x86_64/google-chrome-stable-90.0.4430.212-1.x86_64.rpm`
1. If see the following error message, remove the csv2 server from `/root/.ssh/known_hosts` or `~/.ssh/known_hosts`
   ```
   @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
   @    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
   @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
   IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
   Someone could be eavesdropping on you right now (man-in-the-middle attack)!
   It is also possible that a host key has just been changed.
   The fingerprint for the ECDSA key sent by the remote host is
   SHA256:DF2S6HORIDR4O4vcRJhOtGJmUgJLosgWA/kcBwjd8KY.
   Please contact your system administrator.
   Add correct host key in /root/.ssh/known_hosts to get rid of this message.
   Offending ECDSA key in /root/.ssh/known_hosts:1
   ECDSA host key for [csv2-dev.heprc.uvic.ca]:3121 has changed and you have requested strict checking.
   Host key verification failed.
   lost connection
   ```
1. if see the following error when run the full setup script, remove unit-test server `cloudscheduler defaults delete -s unit-test` or go into .csv2 directory and remove the unit-test folder:
   ```
   Error: “cloudscheduler defaults set” - the following mandatory parameters must be specified on the command line:
   -s | --server
   For more information, use -H."
   ```
1. Note that the web test is looking for the cloudscheduler module, so the repo name in the web test machine needs to be called cloudscheduler
1. If connect from home using a mac labtop, need to install XQuartz and enable the X11 forwarding, connect to the uvic desktop with -X
1. If the test runs into any error, sometimes it couldn't stop by itself, need to kill the process. Exit the process using `ctrl+z` and then run `ps -ef|grep python` to get the process id and run `pkill -9 <PID>` to kill it
