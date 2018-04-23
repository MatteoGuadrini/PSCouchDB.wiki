**NAME**

    Set-CouchDBUser
    
**SYNOPSIS**

    Set an user properties.
    
    
**SYNTAX**
```powershell
    Set-CouchDBUser [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Userid] <String>] [[-Password] 
    <SecureString>] [[-Roles] <Array>] [[-Revision] <String>] [[-Authorization] <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Set a CouchDB user properties with roles. Reset password user.
    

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
        
    -Password <SecureString>
        
        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify a password for username $Userid")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Roles <Array>
        
        Required?                    false
        Position?                    6
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Revision <String>
        
        Required?                    false
        Position?                    7
        Default value                $(throw "Please specify the revision id.")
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
    
    PS C:\>$password = "password" | ConvertTo-SecureString -AsPlainText -Force
    
    Set-CouchDBUser -Userid test_user -Password $password -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" 
    -Authorization "admin:password"
```    