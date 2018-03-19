**NOME**

    Get-CouchDBConfiguration

**RIEPILOGO**

    Get configuration.


**SINTASSI**
```powershell
    Get-CouchDBConfiguration [[-Server] <String>] [[-Port] <Int32>] [[-Database] <String>] [[-Node] <String>]
    [[-Authorization] <String>] [<CommonParameters>]
```


**DESCRIZIONE**

    Get configuration of CouchDB.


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

    -Authorization <String>

        Obbligatorio?                false
        Posizione?                   5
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

    PS C:\>Get-CouchDBConfiguration -Authorization "admin:passw0rd"
```