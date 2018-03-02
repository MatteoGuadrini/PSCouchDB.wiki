**NAME**

    Remove-CouchDBUser

**SYNOPSIS**

    Remove an user.


**SYNTAX**
```powershell
    Remove-CouchDBUser [[-Server] <Object>] [[-Port] <Object>] [[-Database] <Object>] [[-Userid] <Object>]
    [[-Revision] <Object>] [[-Authorization] <Object>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

**DESCRIPTION**

    Remove a CouchDB user with roles.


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

    -Revision <Object>

        Required?                    false
        Position?                    5
        Default value                $(throw "Please specify the revision id.")
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Authorization <Object>

        Required?                    false
        Position?                    6
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Force [<SwitchParameter>]

        Required?                    false
        Position?                    named
        Default value                False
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

    PS C:\>Remove-CouchDBUser -Userid test_user -Revision "2-4705a219cdcca7c72aac4f623f5c46a8" -Authorization
    "admin:passw0rd"
```
