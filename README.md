# Ham_Licensees
Project retrieves ULS data and updates a database with the records. Great for clubs and ARES groups to see who has a license in their area.
This software uses the GNU license. 
Required beyond what is provided:
1. [ ] A version on Linux
2. [ ] Python version 3.14
3. [ ] A PostgreSQL database.

Lets run down the files included.

1. README.md - this file.
2. Usage.md - how to operate the program.
3. Technical.md - How it is constructed.
4. requirements.txt - the python modules needed. Currently tested under Pyton version 3.14
5. ULSToPostgreSQLStyle.py - use this to take the SQL file provided by the FCC and convert it to PostgreSQL format. Also includes other needed tables in an optupt you run against your PostgreSQL database.
6. CleanCheckFormat.py - module to include which, normalizes addresses, standardizes casing, and cleans/checks files. Each is described within the function.
7. ProcessLicenseInformation.py - the main program which retrieves and processes the weekly files from the FCC.
8. ProcessLicenseInformation-Daily.py - the main program which retrieves and processes the daily files from the FCC.
9. StateSpecificList.sql - This pulls the tables together and creates a report, just put your state 2 character abbreviation on line 27.