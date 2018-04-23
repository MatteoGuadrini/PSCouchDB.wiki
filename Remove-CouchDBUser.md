**NAME**

    Remove-CouchDBUser
    
**SYNOPSIS**

    Remove an user.
    
    
**SYNTAX**
```powershell
    Remove-CouchDBUser [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Userid] <String>] [[-Revision] 
    <String>] [[-Authorization] <String>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Remove a CouchDB user with roles.
    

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
        Default value                _users
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Userid <String>
        
        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify the username.")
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
    
    PS C:\>Remove-CouchDBUser -Userid test_user -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization 
    "admin:password"
```