# CouchDB database replication

## Create replica
Replicate a CouchDB database means a full replica of all documents into a specific database, one or more time.

Creation of the *replicator* database and replication agent is automatically in the same time with cmdlet:
```powershell
New-CouchDBReplication -SourceDatabase test -TargetDatabase test_dump -Continuous -Authorization admin:passw0rd
```
Verify that the replication agent was created:
```powershell
Get-CouchDBReplication -Authorization admin:passw0rd
```
Now we have a replica of *test* database (source) in *test_dump* database (target).
The server of replica is **localhost** as we did not specify it.

Test the replication:
```powershell
New-CouchDBDocument -Database test -Document test_for_replication -Authorization admin:passw0rd
Get-CouchDBDocument -Database test_dump -Document test_for_replication
```
Now that we have a document replicated in the *test_dump* database, let's take a look at the change it with this cmdlet:
```powershell
Get-CouchDBDatabaseChanges -Database test_dump -Authorization admin:passw0rd
```

## Change replication settings
To change the replication agent settings (continuous: true | false) just run this cmdlet:
```powershell
# continuous: false
Set-CouchDBReplication -Document localhost-test_localhost-test_dump -Authorization admin:passw0rd
# continuous: true
Set-CouchDBReplication -Document localhost-test_localhost-test_dump -Continuous -Authorization admin:passw0rd
```

## Remove replica
Remove a replication agent is simple with this cmdlet:
```powershell
Remove-CouchDBReplication -Document localhost-test_localhost-test_dump -Authorization admin:passw0rd
```