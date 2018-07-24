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
`Selector` is the search field; `Value` is the value of the selector; `Fields` they are the fields that return from the research and `Operator` it is the comparison operator used to compare the selector.
The operators available, for now, are the following:
- 'lt'  	The field is less than the argument.  
- 'lte'   	The field is less than or equal to the argument.
- 'eq'    	The field is equal to the argument.
- 'ne'    	The field is not equal to the argument.
- 'gte'   	The field is greater than or equal to the argument.
- 'gt'    	The field is greater than the to the argument.
- 'exists'	Check whether the field exists or not, regardless of its value.
- 'type'  	Check the document field’s type. Valid values are "null", "boolean", "number", "string", "array", and "object".
- 'in'    	The document field must exist in the list provided.
- 'nin'   	The document field not must exist in the list provided.
- 'size'   	Special condition to match the length of an array field in a document. Non-array fields cannot match this condition.
- 'mod'         Divisor and Remainder are both positive or negative integers. Non-integer values result in a 404. Matches documents where ```field % Divisor == Remainder``` is true, and only when the document field is an integer.
- 'regex'       A regular expression pattern to match against the document field. Only matches when the field is a string value and matches the supplied regular expression. The matching algorithms are based on the Perl Compatible Regular Expression (PCRE) library. For more information about what is implemented, see the see the [Erlang Regular Expression](http://erlang.org/doc/man/re.html "Perl-like regular expressions for Erlang")

`Sort` indicates the field you want to sort ascending data. 

### Find data with other operator
Search data with other comparison operator:
```powershell
Find-CouchDBDocuments -Database test -Selector "answer" -Value 42 -Fields _id,answer -Operator lt
Find-CouchDBDocuments -Database test -Selector "answer" -Value 42 -Fields _id,answer -Operator gt
Find-CouchDBDocuments -Database test -Selector "color" -Value "blue" -Fields _id,color -Operator ne
Find-CouchDBDocuments -Database test -Selector "color" -Value true -Fields _id,color -Operator exists
Find-CouchDBDocuments -Database test -Selector "color" -Value string -Fields _id,color -Operator type
Find-CouchDBDocuments -Database test -Selector "answer" -Value number -Fields _id,answer -Operator type
Find-CouchDBDocuments -Database test -Selector "array" -Value "value1" -Fields _id,array -Operator in
Find-CouchDBDocuments -Database test -Selector "array" -Value "value 2" -Fields _id,array -Operator nin
Find-CouchDBDocuments -Database test -Selector "array" -Value 1 -Fields _id,array -Operator size
Find-CouchDBDocuments -Database test -Selector "answer" -Value 1 -Fields _id,answer -Operator mod
Find-CouchDBDocuments -Database test -Selector "color" -Value "^[rR].[dD]" -Fields _id,color -Operator regex
```
For now, I've used the native powershell logical operators.
### AND
```powershell
((Find-CouchDBDocuments -Database test -Selector "color" -Value "red" -Fields _id,color -Operator eq).docs -and (Find-CouchDBDocuments -Database test -Selector "color" -Value "blue" -Fields _id,color -Operator eq).docs)
```
### OR
```powershell
((Find-CouchDBDocuments -Database test -Selector "color" -Value "red" -Fields _id,color -Operator eq).docs -or (Find-CouchDBDocuments -Database test -Selector "color" -Value "blue" -Fields _id,color -Operator eq).docs)
```
### NOT
```powershell
(-not(Find-CouchDBDocuments -Database test -Selector "color" -Value "red" -Fields _id,color -Operator eq).docs)
```
### NOR
```powershell
(-not((Find-CouchDBDocuments -Database test -Selector "color" -Value "red" -Fields _id,color -Operator eq).docs -or (Find-CouchDBDocuments -Database test -Selector "color" -Value "blue" -Fields _id,color -Operator eq).docs))
```