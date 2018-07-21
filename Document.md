# Documents operation
## Create a document
For create a simple document, run this:
```powershell
$data = '{"name":"Arthur", "surname":"Dent"}'
New-CouchDBDocument -Database test -Document "001" -Data $data -Authorization "admin:passw0rd"
```
## Modify the document
For modify our document, run this cmdlet:
```powershell
$data = '{"name":"Ford", "surname":"Prefect"}'
Set-CouchDBDocument -Database test -Document "001" -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Data $data -Authorization "admin:passw0rd"
```
## Get the document
Now, get it:
```powershell
Get-CouchDBDocument -Database test -Document "001"
```
## Remove the document
And now remove it:
```powershell
Remove-CouchDBDocument -Database test -Document "001" -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization "admin:passw0rd"
```
## Find a document
Looking for a newly created document is simple, but when do we need to find a document in a million documents?
A simple get is not enough. We must find! Then run this cmdlet:
```powershell
Find-CouchDBDocuments -Database test -Selector "name" -Value "Ford" -Fields _id,name,surname -Operator eq -Authorization "read_user:password"
```
