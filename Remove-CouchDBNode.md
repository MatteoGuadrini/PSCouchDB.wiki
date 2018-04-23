**NAME**

    Remove-CouchDBNode
    
**SYNOPSIS**

    Remove server nodes.
    
    
**SYNTAX**
```powershell
    Remove-CouchDBNode [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Node] <String>] 
    [[-Authorization] <String>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Remove server nodes of CouchDB.
    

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
        Default value                5986
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Database <String>
        
        Required?                    false
        Position?                    3
        Default value                _nodes
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Node <String>
        
        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify name of node!")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Authorization <String>
        
        Required?                    false
        Position?                    5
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
    
    PS C:\>Remove-CouchDBNode -Node test -Authorization "admin:password"
```