## Use of global variables
There are 1 or 3 global variables.
1. **file_root** - where the files will live
2. **name** (needed for daily) - ULS daily files are names l_am_DOW.zip name is the 3 character DOW
3. **ULS_file_root** (needed for daily) - file_root plus the l_am_DOW portion

## Process - ProcessInformation programs
(broken to allow for easy testing of a section):
1. **retrieve_zipfile** - get the file from the FCC
2. **expand_zip** - open the file and place the enclosed files in the proper path
3. **clear_tables** - this clears the staging tables. These are used to prevent an accidental deletion of the tables as well as a quick update. Only the new items or changed items will be updated.
4. **process_uls** - the workhorse. It spins up the procesing of the files in parallel. As they are going into staging tables, there is no interdenedency on the processing. 
5. **run_merges** - included in the output from the ULSToPostgreSQLStyle.py program are additional tables and the SQL to perform the merges.
6. **get_last_comment** - another addition in the SQL is the process to grab just the last comment. This makes joins much faster as the comment table can be large.
   
## CleanCheckFormat
1. Contains the maps to convert addresses to USPS normalized.
2. **proper_case_text** handles all CAPS entries.
3. **normalize_usps_address** applies the normalization to the text passed in.
4. **file_cleaner** handles the comment file (**PUBACC_CO**). The files are | delimited and some of teh comments contain a newline which can mess up the processing. This removes those characters.
5. **check_column_counts** checks to see if the columns have changed or if there is an issue in processing. I noticed taht the GMRS records can contain a | inside of a column and it is not accounted for before the file is created causing incorrect data. This will flag those so they can be corrected prior to processing. In addition, this will catch if the FCC changes the format.
6. **check_value_length** is another process to catch a change by the FCC

## ULSToPostgreSQLStyle
**update FCC_SQL and file_root at the top.** 
This converts the SQL you get from the FCC site into PostgreSQL appropriate commands. It also include the following additional items:
1. **uls_codes** - this table comverts the codes in the PUBACC_AM table to what we are familar with (for example P becomes Technician Plus and E Amateur Extra)
2. **uls_inserts** - populates the table for you
3. **indexes** - joins will be done on unique_system_identifier, so this adds an index on that as well as an index on call_sign on PUBACC_EN to facilitate lookups by call sign.
4. **staging_to_working_procedures** - these handle the staging data being moved into the working tables
   1. **MERGE_INTO_** followed by the table name types add new records and update only if some item has actually changed.
   2. **UPDATE_** followed by a table name handle the inserts differently as it is looking for the new records to add, rather than trying to match on unique_system_identifier. That cannot be used in this case as there is no combination of fields that make a record truly unique.

## StateSpecificList.sql
This PostgreSQL styled SQl statment allows you to retrieve all the operators in your state. Modify line **27** to your 2 character state abreviation.
The output returns the calls sign, name and address information, the license and grant date.
The following exclusions are made:
1. Checks for silent key
2. Checks for terminated, expired, or canceled licenses.
3. Checks that expiration date was within the current two year grace window (note this will be overridden if the LICAN falg is set on the account).
4. Ensures there is no cancellation date on the record

