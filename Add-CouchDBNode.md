**NAME**

    Add-CouchDBNode

**SYNOPSIS**

    Add server nodes.


**SYNTAX**
```powershell
    Add-CouchDBNode [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Name] <String>] [[-Hostname]
    <String>] [[-Authorization] <String>] [<CommonParameters>]
```

**DESCRIPTION**

    Add server nodes of CouchDB.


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
        Default value                5986
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Database <String>

        Required?                    false
        Position?                    3
        Default value                _nodes
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Name <String>

        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify name of node!")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Hostname <String>

        Required?                    false
        Position?                    5
        Default value                localhost
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Authorization <String>

        Required?                    false
        Position?                    6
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

    PS C:\>Add-CouchDBNode -Name test -Authorization "admin:passw0rd"
```