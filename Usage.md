The ULS data returns five files we need.
1. **PUBACC_EN** - The main file with address and callsign infomation.
2. **PUBACC_CO** - comments. This is the only spot that indicates a silent key.
3. **PUBACC_AM** - Provides a code for the operator class that we translate using the ULS_Codes table.
4. **PUBACC_HD** - Provides expiration and cancellation information.
5. **PUBACC_HS** - Used to filter out 'LITERM', 'LIEXP', 'LICAN'. Even though the expiration date may have passed, FCC currently grants a 2 year window to get current.

## Extra tables:
1. **ULS_Codes** - used to turn the code in the ULS file to titmes we recognize.
2. **lastcomment** - pulls the most recent comment so we don't have to search.
   

## Steps
1. [ ] Set up Python
2. [ ] Create your Python virtual enviroment and install from the requirements.txt file.
3. [ ] Set up the PostgreSQL database.
4. [ ] Grab the SQL from the ULS database page and modify ULSToPostgreSQLStyle to point to that file and to place the new SQL.
5. [ ] Run the output SQL against the new database
   

## Before you run
You need to update both process programs to point to a root directory on your machine. 
You can run the database and the programs on the same machine.
[ ] Update the file_root variable(s) after the import section
[ ] Ensure that the paths you defined already exist and are writeable
[ ] After setting up your Python enviroment, you will need to set up the following environment variables:
```    
    username = os.getenv("PG_USER")
    password = os.getenv("PG_PASS")
    server = "localhost"
    port = os.getenv("PG_PORT")
    database = os.getenv("PG_NAME")
```

server can be a direct entry, like the localhost you see here, an IP address, or you can make up an environment variable for that.

In my testing, computers with more than 5 cores can process the weekly file in ~9 minutes. 
Logs are appended to a file in the file_root directory, so you can review timing and see any issues. 

Both the weekly and daliy ones function the same. You will need to set up a bash file simiiar to the folowing:

```
#!/bin/bash
cd  /projects/python/uls
source ulsvars.sh
source ULSvenv/bin/activate
python3 ProcessLicenseInformation-Daily.py
```

1. set the path to the python files
2. read in the environment variables
3. activate your virtual environemt (VENV you created to load the requirements, here it is named ULSvenv).
4. run the python program