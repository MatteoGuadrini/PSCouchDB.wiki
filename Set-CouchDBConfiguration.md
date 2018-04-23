**NAME**

    Set-CouchDBConfiguration
    
**SYNOPSIS**

    Set element configuration.
    
    
**SYNTAX**
```powershell
    Set-CouchDBConfiguration [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Node] <String>] 
    [[-Element] <String>] [[-Key] <String>] [[-Value] <String>] [[-Authorization] <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Set element configuration of CouchDB.
    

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
        
    -Element <String>
        
        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify an element.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Key <String>
        
        Required?                    false
        Position?                    6
        Default value                $(throw "Please specify a key of element $Element")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Value <String>
        
        Required?                    false
        Position?                    7
        Default value                $(throw "Please specify a value of key $Key")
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
    
    PS C:\>Set-CouchDBConfiguration -Element attachments -Key compression_level -Value 10 -Authorization 
    "admin:password"
```