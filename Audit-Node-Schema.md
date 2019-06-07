**sqlcommand** - Holds the SQL that will be used to retrieve the data that will be tested  
**sqltype** - This tells the engine if we want to run straight SQL or a stored procedure  
**connectionstring** - The database information that the audit will use to retrieve data  
**[emails](https://github.com/hectorsosajr/NDataAudit/wiki/Emails-Node-Schema)** - This contains the emails for those that will receive the reports. This includes recipients, cc, and bcc.  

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