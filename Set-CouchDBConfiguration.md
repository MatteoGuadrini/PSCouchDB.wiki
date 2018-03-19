**NOME**

    Set-CouchDBConfiguration

**RIEPILOGO**

    Set element configuration.


**SINTASSI**
```powershell
    Set-CouchDBConfiguration [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Node] <String>]
    [[-Element] <String>] [[-Key] <String>] [[-Value] <String>] [[-Authorization] <String>] [<CommonParameters>]
```

**DESCRIZIONE**

    Set element configuration of CouchDB.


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

    -Element <String>

        Obbligatorio?                false
        Posizione?                   5
        Valore predefinito                $(throw "Please specify an element.")
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Key <String>

        Obbligatorio?                false
        Posizione?                   6
        Valore predefinito                $(throw "Please specify a key of element $Element")
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Value <String>

        Obbligatorio?                false
        Posizione?                   7
        Valore predefinito                $(throw "Please specify a value of key $Key")
        Accettare input da pipeline?    false
        Accettare caratteri jolly?   false

    -Authorization <String>

        Obbligatorio?                false
        Posizione?                   8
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

    PS C:\>Set-CouchDBConfiguration -Element attachments -Key compression_level -Value 10 -Authorization
```