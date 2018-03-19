**NOME**

    Add-CouchDBNode

**RIEPILOGO**

    Add server nodes.


**SINTASSI**
```powershell
    Add-CouchDBNode [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Name] <String>] [[-Hostname]
    <String>] [[-Authorization] <String>] [<CommonParameters>]
```

**DESCRIZIONE**

    Add server nodes of CouchDB.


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
        Valore predefinito                5986
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Database <String>

        Obbligatorio?                false
        Posizione?                   3
        Valore predefinito                _nodes
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Name <String>

        Obbligatorio?                false
        Posizione?                   4
        Valore predefinito                $(throw "Please specify name of node!")
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Hostname <String>

        Obbligatorio?                false
        Posizione?                   5
        Valore predefinito                localhost
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Authorization <String>

        Obbligatorio?                false
        Posizione?                   6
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

    PS C:\>Add-CouchDBNode -Name test -Authorization "admin:passw0rd"
```