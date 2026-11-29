# Ham_Licensees
Project retrieves ULS data and updates a database with the records. Great for clubs and ARES groups to see who has a license in their area.
This software uses the GNU license. 
Required beyond what is provided:
1. [ ] A version on Linux
2. [ ] Python version 3.14
3. [ ] A PostgreSQL database.
4. [ ] Creating your Python virtual environment (VENV) and installing all the requirements in requirements.txt.

Lets run down the files included.

1. README.md - this file.
2. Usage.md - how to operate the program.
3. Technical.md - the how and why about its construction.
4. requirements.txt - the python modules needed. Currently tested under Pyton version 3.14.
5. ULSToPostgreSQLStyle.py - use this to take the SQL file provided by the FCC and convert it to PostgreSQL format. Also includes other needed tables in the output you run against your PostgreSQL database.
6. CleanCheckFormat.py - module to include which, normalizes addresses, standardizes casing, and cleans/checks files. Each is described within the function.
7. ProcessLicenseInformation.py - the main program which retrieves and processes the weekly files from the FCC.
8. ProcessLicenseInformation-Daily.py - the main program which retrieves and processes the daily files from the FCC. This is identical except for the file naming to the main program and may get merged into one program in the future.
9. StateSpecificList.sql - This pulls the tables together and creates a report, just put your state 2 character abbreviation on line 27.

My goal was to create a program which could just be run as a scheduled task with no flags or user input required. A run manually once, then set and forget. 

The log files will provide detailed information to show how long each stage takes. An empty daily file will just be skipped, so no additional checks needed. Currently, while there is a file there for every day, the actual output is a day behind and only for the 5 workdays. Your Tuesday-Saturday runs will contain information. 

The weekly one is there, to be run on Monday, to catch up anything which may have been missed.

**PLEASE NOTE** there can be misspellings of town names. For example, in Vermont I have this map to correct the names:
```
    PLACE_FIXES = {
    "Benson, Vt.": "Benson",
    "Willston": "Williston",
    "Hartland Four Corner": "Hartland Four Corners",
    "Weat Rutland": "West Rutland'",
    "Ballows Falls": "Bellows Falls",
    "Hinesville": "Hinesburg",
    "Straffored": "Strafford",
    "Waitsfiled": "Waitsfield",
    "Watervill": "Waterville",
    "moretown": "Moretown"
    }

```
And I'll have to check periodically and expand the list as needed.

I have not included this in the code as I leave it to the user where they wish to make the change. It could just as easily be done via a stored procedure run after update as in the dataframe.