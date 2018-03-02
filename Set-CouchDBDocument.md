**NAME**

    Set-CouchDBDocument

**SYNOPSIS**

    Modify a document.


**SYNTAX**
```powershell
    Set-CouchDBDocument [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Document] <Object>]
    [[-Revision] <Object>] [[-Data] <Object>] [[-Authorization] <Object>] [<CommonParameters>]
```

**DESCRIPTION**

    Modify a CouchDB document json data.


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

    -Data <Object>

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

    PS C:\>$data = '{"album":"...and justice for all", "band":"Metallica"}'

    PS C:\>Set-CouchDBDocument -Database example -Document "001" -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Data $data
    -Authorization "admin:passw0rd"
```