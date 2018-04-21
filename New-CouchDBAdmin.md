**NAME**

    New-CouchDBAdmin
    
**SYNOPSIS**

    Create a new admin user.
    
    
**SYNTAX**
```powershell
    New-CouchDBAdmin [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Node] <String>] [[-Userid] 
    <String>] [[-Password] <SecureString>] [[-Authorization] <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Create a new CouchDB admin user.
    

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
        Default value                _node
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Node <String>
        
        Required?                    false
        Position?                    4
        Default value                couchdb@localhost
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Userid <String>
        
        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the admin username.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Password <SecureString>
        
        Required?                    false
        Position?                    6
        Default value                $(throw "Please specify a password for admin username $Userid")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Authorization <String>
        
        Required?                    false
        Position?                    7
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
    
    New-CouchDBAdmin -Userid test_user -Password $password -Authorization "admin:password"
```    
    