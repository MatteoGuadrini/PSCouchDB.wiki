**NAME**

    Get-CouchDBUser
    
**SYNOPSIS**

    Get an user.
    
    
**SYNTAX**
```powershell
    Get-CouchDBUser [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Userid] <String>] 
    [[-Authorization] <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Get a CouchDB user.
    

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
        
    -Authorization <String>
        
        Required?                    false
        Position?                    5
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
    
    PS C:\>Get-CouchDBUser -Userid test_user -Authorization "admin:password"
```  