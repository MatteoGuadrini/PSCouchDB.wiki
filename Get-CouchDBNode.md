**NAME**

    Get-CouchDBNode
    
**SYNOPSIS**

    Get server nodes.
    
    
**SYNTAX**
```powershell
    Get-CouchDBNode [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Authorization] <String>] 
    [<CommonParameters>]
```  
    
**DESCRIPTION**

    Get server nodes of CouchDB.
    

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
        Default value                _membership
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
    
    PS C:\>Get-CouchDBNode -Authorization "admin:password"
    
 ```   