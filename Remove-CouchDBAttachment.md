**NAME**

    Remove-CouchDBAttachment

**SYNOPSIS**

    Remove an attachment document.


**SYNTAX**
```powershell
    Remove-CouchDBAttachment [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Document] <Object>]
    [[-Attachment] <Object>] [[-Revision] <Object>] [[-Authorization] <Object>] [-WhatIf] [-Confirm]
    [<CommonParameters>]
```

**DESCRIPTION**

    Remove a CouchDB attachment document.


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

    -Attachment <Object>

        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the path of attachment.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Revision <Object>

        Required?                    false
        Position?                    6
        Default value                $(throw "Please specify the revision id.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Authorization <Object>

        Required?                    false
        Position?                    7
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -WhatIf [<SwitchParameter>]

        Required?                    false
        Position?                    named
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Confirm [<SwitchParameter>]

        Required?                    false
        Position?                    named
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

    PS C:\>Remove-CouchDBAttachment -Database example -Document "001" -Attachment test.html -Revision
    "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization "admin:passw0rd"
```
