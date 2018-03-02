**NAME**

    Find-CouchDBDocuments

**SYNOPSIS**

    Find document data in a database.


**SYNTAX**
```powershell
    Find-CouchDBDocuments [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Selector] <Object>]
    [[-Value] <Object>] [[-Fields] <Array>] [[-Sort] <Object>] [[-Operator] <String>] [[-Authorization] <Object>]
    [<CommonParameters>]
```


**DESCRIPTION**

    Find document data in a CouchDB database.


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

    -Selector <Object>

        Required?                    false
        Position?                    4
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Value <Object>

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

    -Sort <Object>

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

    -Authorization <Object>

        Required?                    false
        Position?                    9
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
    PS C:\>Find-CouchDBDocuments -Database example -Selector "color" -Value "red" -Fields _id,color -Operator eq
    -Authorization "read_user:passw0rd"
```