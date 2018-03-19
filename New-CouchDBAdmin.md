**NOME**

    New-CouchDBAdmin

**RIEPILOGO**

    Create a new admin user.


**SINTASSI**
```powershell
    New-CouchDBAdmin [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Node] <String>] [[-Userid]
    <String>] [[-Password] <String>] [[-Authorization] <String>] [<CommonParameters>]
```

**DESCRIZIONE**

    Create a new CouchDB admin user.


**PARAMETRI**

    -Server <String>

        Obbligatorio?                false
        Posizione?                   1
        Valore predefinito
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Port <Int32>

        Obbligatorio?                false
        Posizione?                   2
        Valore predefinito                0
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Database <String>

        Obbligatorio?                false
        Posizione?                   3
        Valore predefinito                _node
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Node <String>

        Obbligatorio?                false
        Posizione?                   4
        Valore predefinito                couchdb@localhost
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Userid <String>

        Obbligatorio?                false
        Posizione?                   5
        Valore predefinito                $(throw "Please specify the admin username.")
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Password <String>

        Obbligatorio?                false
        Posizione?                   6
        Valore predefinito                $(throw "Please specify a password for admin username $Userid")
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Authorization <String>

        Obbligatorio?                false
        Posizione?                   7
        Valore predefinito
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    <CommonParameters>
        Il cmdlet supporta i parametri comuni: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable e OutVariable. Per ulteriori informazioni, vedere
        about_CommonParameters (https://go.microsoft.com/fwlink/?LinkID=113216).

```powershell

    -------------------------- ESEMPIO 1 --------------------------

    PS C:\>New-CouchDBAdmin -Userid test_user -Password Passw0rd -Authorization "admin:passw0rd"
```