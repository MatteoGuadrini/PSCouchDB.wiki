**NAME**

    Set-CouchDBAttachment

**SYNOPSIS**

    Modify attachment.


**SYNTAX**
```powershell
    Set-CouchDBAttachment [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Document] <Object>]
    [[-Revision] <Object>] [[-Attachment] <Object>] [[-Authorization] <Object>] [<CommonParameters>]
```

**DESCRIPTION**

    Modify attachment from CouchDB document.


**PARAMETERS**

    -Server <Object>

        Required?                    false
        Position?                    1
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Port <Object>

        Required?                    false
        Position?                    2
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Database <Object>

        Required?                    false
        Position?                    3
        Default value                $(throw "Please specify the database name.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Document <Object>

        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify the document id.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Revision <Object>

        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the revision id.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Attachment <Object>

        Required?                    false
        Position?                    6
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Authorization <Object>

        Required?                    false
        Position?                    7
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).


```powershell

    -------------------------- EXAMPLE 1 --------------------------

    PS C:\>Set-CouchDBAttachment -Database example -Document "001" -Attachment test.html -revision 2-6489403392303992300 -Authorization "admin:passw0rd"
```
