**NAME**

    Remove-CouchDBDocument
    
**SYNOPSIS**

    Remove a document.
    
    
**SYNTAX**
```powershell
    Remove-CouchDBDocument [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Document] <String>] 
    [[-Revision] <String>] [[-Authorization] <String>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Remove a CouchDB document with json data.
    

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
        
    -Document <String>
        
        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify the document id.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Revision <String>
        
        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the revision id.")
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
    
    PS C:\>Remove-CouchDBDocument -Database test -Document "001" -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" 
    -Authorization "admin:password"
```    