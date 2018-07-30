# This page is for an in-depth view of connecting to Teradata using Python:

***
## Modules needed to import:
The following are the modules we'll need to import in order to connect and run the program.

`import pandas as pd,
import teradata as td,
import password as pw`

### Pandas
Pandas is a module we use in order to read/write to .txt, .csv, & .xlsx files. It's also used for its read_sql function that allows us to write SQL code in order to grab the specific data we need.

### Teradata
The Teradata contains the information we need to connect to a Teradata DB. For more information on this module, [click here](https://developer.teradata.com/tools/reference/teradata-python-module).

### Password
Password is a module created by yourself and saved as a regular .py file to later be called here to import.
Ex.
1. Open new Spyder file.
2. Write following code:
`username = 'Your tickname'
password = 'Your Password'`
3. Save file as password.py