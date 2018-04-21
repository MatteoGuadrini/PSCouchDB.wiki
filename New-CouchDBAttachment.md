**NAME**

    New-CouchDBAttachment
    
**SYNOPSIS**

    Create a new attachment document.
    
    
**SYNTAX**
```powershell
    New-CouchDBAttachment [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Document] <String>] 
    [[-Attachment] <String>] [[-Revision] <String>] [[-Authorization] <String>] [<CommonParameters>]
```    
    
**DESCRIPTION**

    Create a new CouchDB attachment document.
    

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
        
    -Attachment <String>
        
        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the path of attachment.")
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Revision <String>
        
        Required?                    false
        Position?                    6
        Default value                $(throw "Please specify the revision id.")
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
    
    PS C:\>New-CouchDBAttachment -Database test -Document "001" -Attachment C:\test.html -Revision 
    "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization "admin:password"
```    