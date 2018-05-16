NDataAudit now has the concept of outputs. This helps to separate the code for creating HTML emails from the rest of the system. The current output types are:
* Audit - This is the original NDataAudit output type
* Alert - This is similar to Audit, but with less content
* Unit Test - This creates a report of pass-fail 
* Report - A report that just outputs the results of a SQL SELECT query.