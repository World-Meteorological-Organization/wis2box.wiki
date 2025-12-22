# Introduction

After a new release has been cut (e.g. a wis2box-release.zip archive created) and before the release is announced officially, the wis2box-release test plan is followed to ensure any issues not detected by the GitHub-actions are caught.

## wis2box-release test setup 

1. Spin up a new instance with user "wis2box_test" on the EWC using the command `prepare-new-training-instance.sh wis2box_user` available at the EWC-jumphost
2. Connect the new instance to the WIS2Dev infrastructure using centre-id=int-wis2box-test
3. Using the new EWC-instance, follow the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/initializing-wis2box/ to setup the new instance using the new wis2box-release.zip archive
4. Edit the wis2box.env and set WIS2BOX_STORAGE_DATA_RETENTION_DAYS=3 and WIS2BOX_STORAGE_API_RETENTION_DAYS=2
5. Add datasets as per the instructions at https://training.wis2box.wis.wmo.int/practical-sessions/configuring-wis2box-datasets/ using centre-id=int-wis2box-test

6. Add stations '0-1234-5-TEST1' and '0-1234-6-TEST2' using station editor with random coordinates
7. Upload this script in the home-directory and activate the script in the crontab with `*/60 * * * * /usr/bin/python3 /home/wis2box_user/scripts/upload_data.py urn:wmo:md:int-wis2box-test:synop-dataset >> /home/wis2box_test/cronjob.log 2>&1`

Once the setup is complete leave it running for at least 4 days.

## wis2box-release verification

Connect to the WIS2Dev GB and subscribe to the topics:
- monitor/a/wis2/int-wis2box-test
- origin/a/wis2/int-wis2box-test/#
- cache/a/wis2/int-wis2box-text/#

Verify that the WIS2Dev GB and WIS2Dev GC process the notifications from the wis2box test node correctly by checking notifications are re-published on origin and cache topics.

Verify that the WIS2Dev GDC has cached the datasets by visiting the URLs:
https://gdc.wis2dev.io/collections/wis2-discovery-metadata/items/urn:wmo:md:int-wis2box-test:synop-dataset
https://gdc.wis2dev.io/collections/wis2-discovery-metadata/items/urn:wmo:md:int-wis2box-test:forecast-dataset
https://gdc.wis2dev.io/collections/wis2-discovery-metadata/items/urn:wmo:md:int-wis2box-test:aviation-metar




