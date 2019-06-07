Welcome to the NDataAudit wiki!

The code uses XML audit files to do its testing. These files can have any file extension as long as the contents is proper XML. There are currently four (4) output types:
* Alert
* Audit
* Report
* Unit Test

The audit file schema consists of a top level AuditCollection, which contain a list of Audits. The thought behind the schema is flexibility.
