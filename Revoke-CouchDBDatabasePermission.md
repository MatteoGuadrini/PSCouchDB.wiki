**NAME**

    Revoke-CouchDBDatabasePermission
    
**SYNOPSIS**

    Revoke permission on database.
    
    
**SYNTAX**
```powershell
    Revoke-CouchDBDatabasePermission [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Authorization] 
    <String>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Revoke permission on database. Specify Admins and/or Readers.
    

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
        
    -Force [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -WhatIf [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Confirm [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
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
    
    PS C:\>Revoke-CouchDBDatabasePermission -Database example -Authorization "admin:password"
```