**NAME**

    Remove-CouchDBIndex
    
**SYNOPSIS**

    Remove a index of a database.
    
    
**SYNTAX**
```powershell
    Remove-CouchDBIndex [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-DesignDoc] <String>] [[-Name] <String>] [[-Authorization] <String>] [-Force] [-Ss
l] [-WhatIf] [-Confirm] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Remove a index of CouchDB database.
    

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
        
    -DesignDoc <String>
        
        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify the designdoc id for index.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Name <String>
        
        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the name of index.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Authorization <String>
        
        Required?                    false
        Position?                    6
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Force [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
    -Ssl [<SwitchParameter>]
        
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
        about_CommonParameters (https://go.microsoft.com/fwlink/?LinkID=113216). 
    
```powershell
    
    -------------------------- EXAMPLE 1 --------------------------
    
    PS C:\>$ddoc = Get-CouchDBIndex -Database test -Authorization "admin:password"
```
