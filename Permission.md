# The Admin Party
When you start out fresh, CouchDB allows any request to be made by anyone. Create a database and delete some documents? Same deal. CouchDB calls this the Admin Party. Everybody has privileges to do anything.

This is very nice for testing enviroment, but anyone could delete documents or the whole database.
By default, CouchDB, will listen only on your loopback network interface (127.0.0.1 or localhost) and thus only you will be able to make requests to CouchDB, nobody else.
But when it is necessary to expose the service on public ip, you will want to think about restricting access.

CouchDB has the idea of an admin user (for example, an administrator, a super user, or root) that is allowed to do anything to a CouchDB installation. By default, everybody is an admin.

To restrict permissions, one or more administrators must be created.

## Creation of the administrator
For the creation of an administrator and _break_ Admin Party, run this cmdlet:
```powershell
$password = "password" | ConvertTo-SecureString -AsPlainText -Force
New-CouchDBAdmin -Userid admin -Password $password
```
Now, write/delete/create operations required user and password.

## Limit read access
The only one administrator of all databases of entire couchdb service, is _admin_. But reading permissions belong to anyone who makes a Get request. 
For restrict reading access, first create a user with this cmdlet:
```powershell
$password = "read_password" | ConvertTo-SecureString -AsPlainText -Force
New-CouchDBUser -Userid read_user -Password $password -Authorization "admin:password"
```
and now apply permission:
```powershell
Grant-CouchDBDatabasePermission -Database test -ReadUser read_user -Authorization "admin:password"
```
Test the new permission doing a get:
```powershell
Get-CouchDBDatabase -Database test -Authorization "read_user:read_password"
```

## Revoke permission
If you wanted to remove the permissions on a database, run this cmdlet:
```powershell
Revoke-CouchDBDatabasePermission -Database test -Authorization "admin:password"
```

## Delete a read user
If you wanted to delete the user _read_user_ no longer used, run:
```powershell
$rev = Get-CouchDBUser -Userid read_user -Authorization "admin:password"
Remove-CouchDBUser -Userid read_user -Revision $rev._rev -Authorization "admin:password"
```

## Delete the administrator
And go back to _Admin Party_, delete the administrator with this:
```powershell
Remove-CouchDBAdmin -Userid read_user -Authorization "admin:password"
```

## INFO
For more information see [CouchDb the definitive guide](http://guide.couchdb.org/draft/security.html)