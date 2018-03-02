**NAME**

    New-CouchDBUser

**SYNOPSIS**

    Create a new user.


**SYNTAX**
```powershell
    New-CouchDBUser [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Userid] <Object>] [[-Password]
    <Object>] [[-Roles] <Object>] [[-Authorization] <Object>] [<CommonParameters>]
```

**DESCRIPTION**

    Create a new CouchDB user with roles.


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
        Default value                _users
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Userid <Object>

        Required?                    false
        Position?                    4
        Default value                $(throw "Please specify the username.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Password <Object>

        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify a password for username $Userid")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Roles <Object>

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

    PS C:\>New-CouchDBUser -Userid test_user -Password Passw0rd -Authorization "admin:passw0rd"
```
