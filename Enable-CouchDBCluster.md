**NAME**

    Enable-CouchDBCluster
    
**SYNOPSIS**

    Create a new cluster.
    
    
**SYNTAX**
```powershell
    Enable-CouchDBCluster [[-Server] <String>] [[-Port] <Int32>] [[-NodeCount] <Int32>] [[-Authorization] <String>] 
    [<CommonParameters>]
```   
    
**DESCRIPTION**

    Create a new cluster CouchDB server.
    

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
        Default value                5984
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -NodeCount <Int32>
        
        Required?                    false
        Position?                    3
        Default value                3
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
    
    PS C:\>Enable-CouchDBCluster -Authorization "admin:password"
```
