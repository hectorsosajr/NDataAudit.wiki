
# Audit Files

The audit files are just standard XML.

**auditgroup** - Root node in file  
**audit** - Root node for a single audit  
**sqlcommand** - Holds the SQL that will be used to retrieve the data that will be tested  
**sqltype** - This tells the engine if we want to run straight SQL or a stored procedure  
**connectionstring** - The database information that the audit will use to retrieve data  
**emails** - This contains the emails for those that will receive the reports. This includes recipients, cc, and bcc.  
* email - Addresses for recipients
* ccEmail - Addresses for carbon copy recipients
* bccEmail - Addresses for blind carbon copy recipients  
* **smtp** - Contains the information for sending emails to the SMTP server.
    * sourceEmail
    * address
    * port
    * usessl
    * smtpcredentials
        * username
        * password

**test** - Holds the testing information that will be used against the data from the query or stored procedure.  
    * column 
    * criteria 
    * operator 
    * testreturnedrows 
    * failiftrue 
    * usecriteria 
    * rowcount 
    * instructions 
    * includedetailinemail 
    * reportTemplate 
    * testrunon 