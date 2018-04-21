**NAME**

    New-CouchDBReplication
    
**SYNOPSIS**

    Create a new replication job.
    
    
**SYNTAX**
```powershell
    New-CouchDBReplication [[-SourceServer] <String>] [[-TargetServer] <String>] [[-SourcePort] <Int32>] 
    [[-TargetPort] <Int32>] [[-Database] <String>] [[-SourceDatabase] <String>] [[-TargetDatabase] <String>] 
    [-Continuous] [[-Authorization] <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Create a new replication job for a specidfic database.
    

**PARAMETERS**

    -SourceServer <String>
        
        Required?                    false
        Position?                    1
        Default value                localhost
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -TargetServer <String>
        
        Required?                    false
        Position?                    2
        Default value                localhost
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -SourcePort <Int32>
        
        Required?                    false
        Position?                    3
        Default value                5984
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -TargetPort <Int32>
        
        Required?                    false
        Position?                    4
        Default value                5984
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Database <String>
        
        Required?                    false
        Position?                    5
        Default value                _replicator
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -SourceDatabase <String>
        
        Required?                    false
        Position?                    6
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -TargetDatabase <String>
        
        Required?                    false
        Position?                    7
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Continuous [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Authorization <String>
        
        Required?                    false
        Position?                    8
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (https:/go.microsoft.com/fwlink/?LinkID=113216). 
    

    

```powershell    
    -------------------------- EXAMPLE 1 --------------------------
    
    PS C:\>New-CouchDBReplication -SourceServer localhost -TargetServer server1 -SourceDatabase test -TargetDatabase 
    test_replica -Continuous -Authorization "admin:password"
```   