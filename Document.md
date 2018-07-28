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
### Attach file in a document
To attach a file to a document, just do this:
```powershell
New-CouchDBAttachment -Database test -Document "001" -Attachment C:\42.txt -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization "admin:passw0rd"
```
### Get attached file
To take the contents of an attachment, run this:
```powershell
Get-CouchDBAttachment -Database test -Document "001" -Attachment 42.txt -Authorization "admin:passw0rd"
```
or save attached file:
```powershell
Get-CouchDBAttachment -Database test -Document "001" -Attachment 42.txt -OutFile C:\hitchhiker.txt -Authorization "admin:passw0rd"
```
### Modify an attached file
To change or replace the attachment, run this:
```powershell
Set-CouchDBAttachment -Database test -Document "001" -Attachment C:\43.html -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization "admin:passw0rd"
```
### Remove an attached file
To delete an attachment, run this:
```powershell
Remove-CouchDBAttachment -Database test -Document "001" -Attachment 43.txt -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization "admin:passw0rd"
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
or using PSCouchQuery's object, like here:
```powershell
using module PSCouchDB
$q = New-Object -TypeName PSCouchDBQuery
$q.AddSelector("color","red")
$q.AddSelectorOperator('$eq')
$q.AddFields("_id")
$q.AddFields("color")
Find-CouchDBDocuments -Database test -Find $q.GetNativeQuery() -Authorization "read_user:password"
```
