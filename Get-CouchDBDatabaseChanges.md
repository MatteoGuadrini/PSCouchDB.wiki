**NAME**

    Get-CouchDBDatabaseChanges
    
**SYNOPSIS**

    Get database changelogs.
    
    
**SYNTAX**
```powershell
    Get-CouchDBDatabaseChanges [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Authorization] 
    <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Get database changelogs of CouchDB database.
    

**PARAMETERS**

    -Server <String>
        
        Required?                    false
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Port <Int32>
        
        Required?                    false
        Position?                    2
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Database <String>
        
        Required?                    false
        Position?                    3
        Default value                $(throw "Please specify the database name.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Authorization <String>
        
        Required?                    false
        Position?                    4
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
    
    PS C:\>Get-CouchDBDatabaseChanges -Database test -Authorization "admin:password"
```    