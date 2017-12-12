The following workflow is based on [process-collection-oai.php](https://git.library.ubc.ca/open-collections/harvester/blob/master/bin/dspace/process-collection-oai) and [ItemManager.php](https://git.library.ubc.ca/open-collections/harvester/blob/master/src/DSpace/ItemManager.php) scripts (restricted access on GitLab).

A diagram version of the workflow is available here: 
https://github.com/ubc-library/open-collections-harvesting-indexing-docs/blob/master/oc_workflows/OC_dspace_workflow.pdf

Start a DSpace OAI harvest specifying the environment to process (production or development) and flag:

* `-h` or `--help`: display help message according to argument provided.
* `--skip-daily`: if the item is already in todays daily Index, skip it. 
* `--env`: what environment to work with, this loads the correct DSpace URI.
* `--from`: the date after which if a file was modified, it is ingested. Default is '-2days', format YYYY-MM-dd.
* `--from-utc`: same of above, but using coordinated universal time (UTC).
* `--cron`: set date to today. Cron runs at 23H and 08H.

Set ingest control interval, and ingest control date as now. Set ingest date time according to flag provided:

* If flag is `--from`, set ingest date time starting from value provided and adjust DateTimeUntil accordingly.
* If flag is `--from-utc`, set ingest date time starting from UTC and adjust DateTimeUntil and ControlDate accordingly.
* If flag is `--cron`, set ingest date time starting now and adjust DateTimeUntil and ControlDate accordingly.
* For everything else ingest date time from -1 day and adjust DateTimeUntil accordingly.

Create new OC API object. Create a new Curl object and verify CURL SSL peer and host to establish a connection. Create a new DOMDocument (XML document). Inform the scanning range (DateTimeFrom to DateTimeUntil).

Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.

GET Dspace OAI elements (new, deleted and edited items based on scanning range). Provide and error message if not successful, otherwise proceed.

Process identifiers and record command to start ItemManager.php to each item to be ingested. Proceed until all items are processed. If flag is `--skip-daily`, skip items already in today's index and CMDS array.

Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.

If there is another day range to process, go back to process identifiers and record command to start ItemManager.php to each item to be ingested. Otherwise, for each item to ingest, start ItemManager.php:

Get parent collection metadata (handle), and extract collection level metadata from parent collection. Get record metadata, decode JSON file, and prepare data array for crosswalk. Assign sort date based on 'DateIssued' or 'DateAvailable'.

Get and parse record bitstreams (Full text and annotations). Note that, according to the latest cIRcle changes, embargoed bitstreams are not available for unauthorized users (OC account is not authorized).

Generate sort date for record, in this format order: 
* '`YYYY BC`' or
* 'converts e.g. `16th century` to `1500 AD'` or
* 'coerce into `YYYY-MM?-DD? AD` and correct the incomplete dates'

Get existing DOI for record or generate new and update doi.library.ubc.ca.
Add digital resource original record, aggregated source repository and provider information.
Transform metadata (crosswalk), and store results in a JSON file. Provide and error message if not successful, otherwise proceed.
Create new OC item (puts item to ES), delete all old items and add alias to index.
ItemManager.php done, sleep for determined time.

Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.

Check if there are more items to ingest. If yes, run ItemManager.php again until all items are processed. If no, provide a message with the number of records processed.

POST results to webhook endpoint, which means to send a slack report to the oc- harvest channel. Build report with items ingested and email it to ubclbry-a-opencollec@mail.ubc.ca.

Provide a message with the number of items found, sleep to process and then exit.

