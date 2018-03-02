**NAME**

    Get-CouchDBDatabase

**SYNOPSIS**

    Get a database.


**SYNTAX**
```powershell
    Get-CouchDBDatabase [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Authorization] <Object>]
    [<CommonParameters>]
```

**DESCRIPTION**

    Get a CouchDB database informations.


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
        Default value                _all_dbs
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Authorization <Object>

        Required?                    false
        Position?                    4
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

    PS C:\>Get-CouchDBDatabase -Database example -Authorization "admin:passw0rd"
```