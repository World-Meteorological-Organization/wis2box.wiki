# Introduction

After a new release has been cut (e.g. a wis2box-release.zip archive created) and before the release is announced officially, the wis2box-release test plan is followed to ensure any issues not detected by the GitHub-actions are caught.

## wis2box-release test setup 

1. Spin up a new instance with user "wis2box-X.X-test" on the EWC using the command `./prepare-new-training-instance.sh wis2box-X.X-test` available at the EWC-jumphost
2. Connect the new instance to the WIS2Dev infrastructure using centre-id=int-wis2box-X.X-test
3. Using the new EWC-instance, follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/initializing-wis2box/ to setup the new instance using the new wis2box-release.zip archive
4. Edit the wis2box.env and set WIS2BOX_STORAGE_DATA_RETENTION_DAYS=3 and WIS2BOX_STORAGE_API_RETENTION_DAYS=2
5. Add datasets as per the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/configuring-wis2box-datasets/ using centre-id=int-wis2box-test
6. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/configuring-station-metadata/ and also add add stations '0-1234-5-TEST1' and '0-1234-6-TEST2' using random coordinates
7. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/ingesting-data-for-publication/
8. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/data-conversion-tools/
9. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/csv2bufr-templates/
10. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/adding-gts-headers-to-wis2-notifications/
11. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/datasets-with-access-control/
12. Follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/downloading-data-from-wis2/
13. Finally copy the script "ingest_fake_data.py" to the test node and activate the script in the crontab with `*/60 * * * * /usr/bin/python3 /home/wis2box_test/ingest_fake_data.py urn:wmo:md:int-wis2box-test:synop-dataset >> /home/wis2box_test/cronjob.log 2>&1`
14. Connect the test WIS Node to the WIS2Dev environment and verify it passes the [WIS2 Node Assessment Scenario](https://wmoomm.sharepoint.com/:w:/s/INFCOMWorkspace/IQB5B_X6Gik5RZNpWmcuXybaAbJvSJlVd2g4O5i5ZiWTaXw?e=j376cG&xsdata=MDV8MDJ8bWxpbXBlckB3bW8uaW50fDhjZTM1MzZjNjAwOTQ5MzA0YzQ2MDhkZTRmNWZlNWMyfGVhYTZiZTU0NDY4NzQwYzQ5ODI3YzA0NGJkOGU4ZDNjfDB8MHw2MzkwMzU0NzA0NzE0NzEzNDZ8VW5rbm93bnxUV0ZwYkdac2IzZDhleUpGYlhCMGVVMWhjR2tpT25SeWRXVXNJbFlpT2lJd0xqQXVNREF3TUNJc0lsQWlPaUpYYVc0ek1pSXNJa0ZPSWpvaVRXRnBiQ0lzSWxkVUlqb3lmUT09fDB8fHw%3d&sdata=VFl2UW9XT1cyN1NqazdLTFBNaUMwV1UwckxGbDJYTElqWG85aERTZUxzTT0%3d)

## wis2box-release verification

Verify that all steps in the test setup as coming from the wis2box-training website can be completed successfully. Update the wis2box-training website where necessary (for example new screenshots in case the web-interfaces have changed significantly).

Connect to the WIS2Dev GB and subscribe to the topics:
- monitor/a/wis2/int-wis2box-test
- origin/a/wis2/int-wis2box-test/#
- cache/a/wis2/int-wis2box-text/#

Verify that the WIS2Dev GB and WIS2Dev GC process the notifications from the wis2box test node correctly by checking notifications are re-published on origin and cache topics. Note that the cronjob installed at the last step in the test setup will ensure 2 notifications are published hourly the wis2box test node.
Keep the connection running for multiple days to verify the metadata is republished daily.

Verify that the WIS2Dev GDC has cached all datasets using the training materials by visiting the URLs:
* https://gdc.wis2dev.io/collections/wis2-discovery-metadata/items/urn:wmo:md:int-wis2box-test:synop-dataset
* https://gdc.wis2dev.io/collections/wis2-discovery-metadata/items/urn:wmo:md:int-wis2box-test:forecast-dataset
* https://gdc.wis2dev.io/collections/wis2-discovery-metadata/items/urn:wmo:md:int-wis2box-test:aviation-metar

Finally after 4 days check the settings WIS2BOX_STORAGE_DATA_RETENTION_DAYS=3 and WIS2BOX_STORAGE_API_RETENTION_DAYS=2 were applied correctly.

## post test steps

After all tests have successfully completed the following "clean-up" steps should be performed:

1. Unpublish all datasets from the wis2box test node and ensure they are removed from the WIS2Dev GDC
2. Disconnect the wis2box test node from the WIS2Dev GB
3. Delete the instance used by the wis2box test node from the EWC



