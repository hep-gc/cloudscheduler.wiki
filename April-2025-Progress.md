# Availability zones in openstack:
Availiability zones can be used on compute nodes, block storage and networks without 1 easy simple way to get all zones. In the openstack sdk on connection.network, block_storage and compute all have .availiability_zones() methods which can be used to get the specific set of availability zones. I have created a small script which can get all availiability zones from each which is below and is currently just printing/logging them. Im not sure whether the best apporach for availability zones is to make an availability zone poller and get all or add the availiability zone portion to the current pollers.

```
#!/usr/bin/env python3

import sys
import logging
import datetime
from pytz import timezone
from dateutil import tz
import openstack

# Logging config
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)

def current_time():
    return datetime.datetime.now(timezone('UTC')).astimezone(tz.tzlocal()).strftime('%Y-%m-%d %H:%M:%S %Z')

def create_connection(auth_url, username, password, project_name, user_domain_name):
    return openstack.connection.Connection(
        auth_url=auth_url,
        project_name=project_name,
        username=username,
        password=password,
        user_domain_name=user_domain_name,
        project_domain_name=user_domain_name,
    )

def list_azs(conn):
    # Compute AZs
    compute_azs = list(conn.compute.availability_zones())
    logging.info("Compute (Nova) Availability Zones:")
    for az in compute_azs:
        logging.info(f" - {az.name} (available: {az.state['available']})")

    # Block Storage AZs
    volume_azs = list(conn.block_storage.availability_zones())
    logging.info("\nBlock Storage (Cinder) Availability Zones:")
    for az in volume_azs:
        logging.info(f" - {az.name}")

    # Network AZs
    network_azs = list(conn.network.availability_zones())
    logging.info("\nNetwork (Neutron) Availability Zones:")
    for az in network_azs:
        logging.info(f" - {az.name} (state: {az.state})")

def main():
    if len(sys.argv) != 6:
        print("Usage: python availability_zones.py <auth_url> <username> <password> <project_name> <domain_name>")
        sys.exit(1)

    auth_url, username, password, project_name, domain_name = sys.argv[1:]

    try:
        conn = create_connection(auth_url, username, password, project_name, domain_name)
        logging.info(f"Authenticated as {username}")
        logging.info(f"Timestamp: {current_time()}")
        list_azs(conn)
    except Exception as e:
        logging.error(f"Failed to connect or fetch AZs: {e}")
        sys.exit(1)

if __name__ == "__main__":
    main()
```

# Unit / Web test progress
## Unit Tests
Fully passing 
### Changes made
- Oracle added to return values for some tests
- Fields to update length threshold increased to account for metadata updated field

## Web Tests
All suites pass individually and together only around 2-5 failed tests total
### Current Issues
- Web test vms are unregistered likely condor related look at altas
- Clean up exceptions occur likely related to unregistered vms
  - I have noticed when removing vms, it will create new ones after the first batch is deleted. It says it removes the jobs from the queue but it might not. Could also be related to the openstack poller not updating. can be solved by updateing the core limit on the cloud to 0 before deletion.
```
cls = <class 'unit_tests.web_tests.test_web_status.TestWebStatusSuperUserChrome'>

    @classmethod
    def tearDownClass(cls):
>       wtsc.cleanup(cls)

web_tests/test_web_status.py:681: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
web_tests/web_test_setup_cleanup.py:265: in cleanup
    cleanup_objects(browser)
web_tests/web_test_setup_cleanup.py:405: in cleanup_objects
    delete_by_type(gvar, ['cloud', '-wic', '-cn', 'cloud_name', ['-g', gvar['base_group']]], 6)
web_tests/web_test_setup_cleanup.py:472: in delete_by_type
    retry_command(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

subproc = <function delete_by_type.<locals>.<lambda> at 0x7fb459453790>
error = 'cloud delete failed - check the server configuration and try again'
cycles = 20

    def retry_command(subproc, error, cycles=1):
        for attempt in range(cycles):
            res = subproc()
    
            if res.stdout: print(res.stdout.decode(), end='')
            if res.stderr: print(res.stderr.decode(), end='')
    
            if res.returncode == 0:
                if attempt > 4:
                    print("NOTICE: Succeeded on attempt", attempt)
                break
    
            sleep(10)
    
        else:
>           raise CleanUpException(error)
E           unit_tests.web_tests.web_test_setup_cleanup.CleanUpException: cloud delete failed - check the server configuration and try again

web_tests/web_test_setup_cleanup.py:498: CleanUpException
```
### Changes made
- When vms are created for web tests Alma9-grid image and key for ci-server account used
- Updated nova commands to openstack server as nova cli is no longer directly supported