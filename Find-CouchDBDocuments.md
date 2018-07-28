**NAME**

Find-CouchDBDocuments

**SYNOPSIS**

Find document data in a database.


**SYNTAX**
```powershell
Find-CouchDBDocuments [-Server <String>] [-Port <Int32>] [-Database <String>] [-Selector <String>] [-Value <String>] [-Limit <Int32>] [-Skip <Int32>] [-Fields <Array>] [-Sort <Array>] [-UseIndex <Array>] [-ReadQuorum <Int32>] [-Bookmark <String>] [-NoUpdate] [-Stable] [-Stale <String>] [-ExecutionStats] [-Operator <String>] [-Authorization <String>] [-Ssl] [<CommonParameters>]

Find-CouchDBDocuments [-Server <String>] [-Port <Int32>] [-Database <String>] [-Find <String>] [-Authorization <String>] [-Ssl] [<CommonParameters>]
```

**DESCRIPTION**

Find document data in a CouchDB database.


**PARAMETERS**

-Server <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Port <Int32\>

    Required?                    false
    Position?                    named
    Default value                0
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Database <String\>

    Required?                    false
    Position?                    named
    Default value                $(throw "Please specify the database name.")
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Selector <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Value <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Limit <Int32\>

    Required?                    false
    Position?                    named
    Default value                0
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Skip <Int32\>

    Required?                    false
    Position?                    named
    Default value                0
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Fields <Array\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Sort <Array\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-UseIndex <Array\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-ReadQuorum <Int32\>

    Required?                    false
    Position?                    named
    Default value                0
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Bookmark <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-NoUpdate [<SwitchParameter\>]

    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Stable [<SwitchParameter\>]

    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Stale <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-ExecutionStats [<SwitchParameter\>]

    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Operator <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Find <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Authorization <String\>

    Required?                    false
    Position?                    named
    Default value
    Accept pipeline input?       false
    Accept wildcard characters?  false

-Ssl [<SwitchParameter\>]

    Required?                    false
    Position?                    named
    Default value                False
    Accept pipeline input?       false
    Accept wildcard characters?  false

<CommonParameters\>
    This cmdlet supports the common parameters: Verbose, Debug,
    ErrorAction, ErrorVariable, WarningAction, WarningVariable,
    OutBuffer, PipelineVariable, and OutVariable. For more information, see
    about_CommonParameters (https://go.microsoft.com/fwlink/?LinkID=113216).

```powershell

-------------------------- EXAMPLE 1 --------------------------

PS C:\>Find-CouchDBDocuments -Database test -Selector "color" -Value "red" -Fields _id,color -Operator eq -Authorization "read_user:password"






-------------------------- EXAMPLE 2 --------------------------

PS C:\>Find-CouchDBDocuments -Database test -Find '{"selector": {"color":{"$eq":"red"}},"fields":["_id","color"]}' -Authorization "read_user:password"






-------------------------- EXAMPLE 3 --------------------------

PS C:\>using module PSCouchDB
$q = New-Object -TypeName PSCouchDBQuery
$q.AddSelector("color","red")
$q.AddSelectorOperator('$eq')
$q.AddFields("_id")
$q.AddFields("color")
Find-CouchDBDocuments -Database test -Find $q.GetNativeQuery() -Authorization "read_user:password"
```
