# Database operation
## Create a database
For create a database, run this:
```powershell
New-CouchDBDatabase -Database example -Authorization "admin:passw0rd"
```
or in _Admin Party_:
```powershell
New-CouchDBDatabase -Database example
```
## Delete a database
Delete a database, is simple like creation; run:
```powershell
Remove-CouchDBDatabase -Database example -Authorization "admin:passw0rd"
```
of run this, if would than no prompt confirmation:
```powershell
Remove-CouchDBDatabase -Database example -Authorization "admin:passw0rd" -Force
```
## Get info of database
For to verify if database exist or not, run this:
```powershell
Get-CouchDBDatabase -Database example
```
To get information of database change with this cmdlet:
```powershell
Get-CouchDBDatabaseChanges -Database example
```