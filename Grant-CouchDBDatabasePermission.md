**NAME**

    Grant-CouchDBDatabasePermission
    
**SYNOPSIS**

    Grant permission on database.
    
    
**SYNTAX**
```powershell
    Grant-CouchDBDatabasePermission [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-AdminUser] 
    <Array>] [[-AdminRoles] <Array>] [[-ReaderUser] <Array>] [[-UserRoles] <Array>] [[-Authorization] <String>] 
    [<CommonParameters>]
```    
    
**DESCRIPTION**

    Grant permission on database. Specify Admins and/or Readers.
    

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
        
    -AdminUser <Array>
        
        Required?                    false
        Position?                    4
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -AdminRoles <Array>
        
        Required?                    false
        Position?                    5
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ReaderUser <Array>
        
        Required?                    false
        Position?                    6
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -UserRoles <Array>
        
        Required?                    false
        Position?                    7
        Default value                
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
    
    PS C:\>Grant-CouchDBDatabasePermission -Database example -AdminUser admin -AdminRoles technician -ReaderUser user1 
    -Authorization "admin:password"
```   