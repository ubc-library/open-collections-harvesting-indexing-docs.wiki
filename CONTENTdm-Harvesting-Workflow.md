The following workflow is based on [process-collection.php](https://git.library.ubc.ca/open-collections/harvester/blob/master/bin/contentdm/process-collection) and [ItemManager.php](https://git.library.ubc.ca/open-collections/harvester/blob/master/src/CONTENTdm/ItemManager.php) scripts (restricted access on GitLab).

A diagram version of the workflow is available here: https://github.com/ubc-library/open-collections-harvesting-indexing-docs/blob/master/oc_workflows/OC_contentdm_workflow.pdf

Start a CONTENTdm harvest specifying the environment to process (production or development) and flag:

* `-h` or `--help`: display help message according to argument provided.
* `--skip-daily`: if the item is already in todays daily Index, skip it. 
* `--env`: what environment to work with, this loads the correct DSpace URI.
* `--from`: the date after which if a file was modified, it is ingested. Default is '-2days', format YYYY-MM-dd.
* `--upsert`: force updating (drop current item and force new add). Overrides (--from).
* `--cid`: collection id to process, ingesting items within specific collection specified.

Create new OC API object. If flag is `--debug`, skip to the next step. Otherwise, check system load. If load is being exceeded, pause script for determined time; if not, proceed.

Create a new Curl object and verify CURL SSL peer and host to establish a connection. Create a new CONTENTdm API object. 

Create new ingest control date:
* If flag is `--from`, control date is equal to date time provided.
* For everything else, control date is equal current date minus two days.

For each collection to be ingested, get ID and look for JSON mapping file on OC GitHub repository (Path example: `/../../vendor/ubc-library/harvester-contentdm-crosswalks/{$_n}.json`). If JSON file is not found, provide a message saying: “Could not find a mapping file, you need to create one for the nick using the admin tool”. Otherwise, proceed.

Look for the items list file `/sync/ {$id}.json` for a specific collection. Decode JSON file. If flag is `--debug`, skip to the next step. Otherwise, check system load. If load is being exceeded, pause script for determined time; if not, proceed.

Check if item was ever ingested (if it is in any index):
* If item is in today's daily index, skip item. If no `--upsert` flag was used, get record information, and compare record “date modified” information with control date. If date is not equal or more recent than control date, skip item. If “add item true”, let system decide upsert, then proceed to ingesting process. Otherwise (of if a `--debug` flag was used) skip item. 
* If item is in another index other than today’s, and no `--upsert` flag was used, get record information, and compare record “date modified” information with control date. If date is not equal or more recent than control date, skip item. If “add item true”, let system decide upsert, then proceed to ingesting process. Otherwise (of if a `--debug` flag was used) skip item. 
* If item is in another index other than today’s, a `--upsert` flag was used, and “add item true”, follow upsert instructions given by user and then proceed to ingesting process, unless a `--debug` flag was used. In this case, skip item. 
* If item is not in any index, and “add item true”, proceed to ingesting process, unless a `--debug` flag was used. In this case, skip item. 

For each item to ingest, start ItemManager.php:
* Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.
* Get item nick and item cisoptr. Nick is the nickname assigned to an item as an unique identifier. Cisoptr is a numerical ID for CONTENTdm. A combination of nick+cisoptr retrieves one item. If retrieval was not successful, provide an error message and stop process. Otherwise proceed.
* Write a daily log to a file.
* Find mapping (crosswalk) files. If file is not found, provide the error message “create file using admin tool” and stop process. Otherwise proceed.
* Create new OC API object.
* Get UBC internals (repo, handle, provenance nick).
* Request URL and get record metadata from URL. 

* Start parseItemMetadata function:

    * Find mapping (crosswalk) file. If file is not found, provide the error message “create file using admin tool” and stop process. Otherwise proceed.
    * Decode JSON file and prepare data array for crosswalk.
    * If “language” is empty, assign value “en”. 
    * If “ubc.date.sort” is empty, assign sort date based on 'Date' 'DateIssued' 'DateCreated' or 'DateAvailable'.

* Look for cisoptr. If not found, provide the error message “Cisoptr not found in CONTENTdm” and stop process. Otherwise proceed.

* Retrieve DOI for each record:
    * If a DOI is available from CONTENTdm, create a new DOI API object, update record with existing DOI, sleep for determined time, return existing DOI and add DOI information to IsShownAt property.
    * If no DOI is available from CONTENTdm, create a new DOI API object and lookup DOI:
        * If a DOI is found, update record with existing DOI, return existing DOI and DOI information to IsShownAt property.
        * If a DOI is not found, get new DOI, update record with new DOI, return new DOI and DOI information to IsShownAt property.

* Add provider, digital resource original record and aggregated source repository information.

* Start crosswalk function and get metadata application profile:
    * If metadata is not empty and it is not full text, split crosswalked values, perform crosswalk for each value and return array with crosswalked values.
    * If metadata is not empty and it is a full text, perform crosswalk and return array with crosswalked value.
    * If metadata is empty, skip to the end of the function and return array with crosswalked values.

* Call search transformation.
* Request URL, get image information from URL and parse image information.
* Parse system internals (Digital identifier, internal handle, transcript, etc.) and sort date.
* Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.

* Check for a compound object:
    * If it is not a compound object, skip the rest of the process until get full text step.
    * If it is a compound object, find children, decode JSON file, request URL, get compound object information from URL, request URL again, get each page metadata from URL, decode JSON file. 

    * Start parseItemMetadata function:
        * Find mapping (crosswalk) file. If file is not found, provide the error message “create file using admin tool” and stop process. Otherwise proceed.
        * Decode JSON file and prepare data array for crosswalk.
        * If “language” is empty, assign value “en”. 
        * If “ubc.date.sort” is empty, assign sort date based on 'Date' 'DateIssued' 'DateCreated' or 'DateAvailable'.

    * Start crosswalk function and get metadata application profile:
        * If metadata is not empty OR if it is full text, perform crosswalk for each value and return array with crosswalked values.
        * If metadata is empty, skip to the end of the function and return array with crosswalked values.
    * Request URL, get image information from URL and parse image information.
    * Parse system internals (Digital identifier, internal handle, transcript, etc.) and sort date.
    * If there are more children records to process, repeat the process, otherwise proceed.

* Get full text, verify SortDate.
* Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.
* Verify if a JSON file already exists to write the outputs. If yes, remove the existing file. If not, create a JSON file with metadata contents. Sleep for determined time.
* If file creation was not successful, provide an error message and end the process. If successful, find existing instances of the item and schedule for deletion.
* Create new OC item. If not successful, write log and send error message. If successful and the item is not in daily index, delete old entry. If successful and in daily index, ignore entry.
* Remove JSON file, dailyLog file, add alias to index and sleep for determined time. End of ItemManager.php
* Check system load. If load is being exceeded, pause script for determined time. Otherwise proceed.
* Count records found (cisoptr) and provide a message with the results. 
* Look for duplicates (count > 1) and provide a message with the results. If there are duplicates, list them using JSON encoding. Otherwise proceed.
* Provide a message with the number of items that were skipped because they were in the daily index. Provide message “Finished Looping through Collection: {$id}” and Exit.

