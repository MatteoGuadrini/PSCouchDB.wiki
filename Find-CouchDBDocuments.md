**NAME**

    Find-CouchDBDocuments
    
**SYNOPSIS**

    Find document data in a database.
    
    
**SYNTAX**
```powershell
    Find-CouchDBDocuments [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Selector] <String>] 
    [[-Value] <String>] [[-Fields] <Array>] [[-Sort] <String>] [[-Operator] <String>] [[-Authorization] <String>] 
    [<CommonParameters>]
 ```   
    
**DESCRIPTION**

    Find document data in a CouchDB database.
    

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
        
    -Selector <String>
        
        Required?                    false
        Position?                    4
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Value <String>
        
        Required?                    false
        Position?                    5
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Fields <Array>
        
        Required?                    false
        Position?                    6
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Sort <String>
        
        Required?                    false
        Position?                    7
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Operator <String>
        
        Required?                    false
        Position?                    8
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Authorization <String>
        
        Required?                    false
        Position?                    9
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
    
    PS C:\>Find-CouchDBDocuments -Database test -Selector "color" -Value "red" -Fields _id,color -Operator eq 
    -Authorization "read_user:password"
 ```   