# PSCouchDBQuery class

## Properties

```powershell
bookmark            Property   string bookmark {get;set;}
execution_stats     Property   bool execution_stats {get;set;}
fields              Property   array fields {get;set;}
limit               Property   int limit {get;set;}
r                   Property   int r {get;set;}
selector            Property   hashtable selector {get;set;}
skip                Property   int skip {get;set;}
sort                Property   array sort {get;set;}
stable              Property   bool stable {get;set;}
stale               Property   string stale {get;set;}
update              Property   bool update {get;set;}
use_index           Property   array use_index {get;set;}
```

## Methods
```powershell
AddFields           Method     void AddFields(System.Object fields)
AddIndexies         Method     void AddIndexies(System.Object indexies)
AddLogicalOperator  Method     void AddLogicalOperator(System.Object operator)
AddSelector         Method     void AddSelector(System.Object key, System.Object value)
AddSelectorOperator Method     void AddSelectorOperator(System.Object operator), void AddSelectorOperator(System.Object operator, System.Object key, System.Object value)
AddSortAsc          Method     void AddSortAsc(System.Object selector)
AddSortDesc         Method     void AddSortDesc(System.Object selector)
DisableUpdate       Method     void DisableUpdate()
Equals              Method     bool Equals(System.Object obj)
GetHashCode         Method     int GetHashCode()
GetNativeQuery      Method     string GetNativeQuery()
GetType             Method     type GetType()
RemoveFields        Method     void RemoveFields()
RemoveIndexies      Method     void RemoveIndexies()
RemoveSelector      Method     void RemoveSelector(System.Object key)
RemoveSort          Method     void RemoveSort()
ReplaceSelector     Method     void ReplaceSelector(System.Object key, System.Object value)
SetBookmark         Method     void SetBookmark(System.Object bookmark)                                                                                                  
SetExecutionStat    Method     void SetExecutionStat(System.Object bool)
SetLimit            Method     void SetLimit(System.Object limit)
SetReadQuorum       Method     void SetReadQuorum(System.Object r)
SetSkip             Method     void SetSkip(System.Object skip)
SetStable           Method     void SetStable(System.Object bool)
SetStale            Method     void SetStale()
ToString            Method     string ToString()
```

## Build a query
Build a query is simple, run this:
```powershell
using module PSCouchDB
$query = New-Object PSCouchDBQuery
```
Verify our object:
```powershell
$query.GetType()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    PSCouchDBQuery                           System.Object
```

### Work with selector
A CouchDB query is interpreted by Mango engine, so must have some elements. *Selector* is first our element which allows to have a search criterion.
#### Add selector
Add one or more selector is easy; use `AddSelector` method:
```powershell
$query.AddSelector('key', 'value')
```
where the search criterion and its exact `key` and your `value`. Now, to verify our query, just get the json, with this method `GetNativeQuery`:
```powershell
$query.GetNativeQuery()
{
    "selector":  {
                     "key":  "value"
                 },
    "update":  true
}
```
This means that by applying the query we will search all the documents in the database that have `key` equal to `value`.
#### Remove selector
If we were wrong to enter the values, it will be enough to remove them and then insert them again:
```powershell
$query.RemoveSelector('key')
$query.AddSelector('answer', 42)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  42
                 },
    "update":  true
}
```
#### Replace selector
Instead if we were wrong to enter only the value of our search key, just do a replace, using the ReplaceSelector method:
```powershell
$query.ReplaceSelector('answer', 43)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Limit and Skip
If the search result were to return millions of lines, we might need to set a `limit` or to `skip` th and line. Run this for set limit and / or skip:
```powershell
$query.SetLimit(5)
$query.SetSkip(1)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "limit":  5,
    "skip":  1,
    "update":  true
}
```
Instead to remove them, run:
```powershell
$query.limit = $null
$query.skip = $null
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Sort
To add a sort criterion, use the `AddSortAsc` method for ascending and` AddSortDesc` for the descendant:
```powershell
$query.AddSortAsc('answer')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "sort":  [
                 {
                     "answer":  "asc"
                 }
             ],
    "update":  true
}
```
or this:
```powershell
$query.AddSortDesc('answer')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "sort":  [
                 {
                     "answer":  "desc"
                 }
             ],
    "update":  true
}
```
To reset the sort, just remove sorting with this:
```powershell
$query.RemoveSort()
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Fields
`Fields` are the values that return from the query. To add them run:
```powershell
$query.AddFields('_id')
$query.AddFields('_rev')
$query.AddFields('answer')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "fields":  [
                   "_id",
                   "_rev",
                   "answer"
               ],
    "update":  true
}
```
To remove all `fields`, run this:
```powershell
$query.RemoveFields()
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Indexies
To configure indexes created previously (see `help New-CouchDBIndex`) in our query, just run this cmdlet:
```powershell
$query.AddIndexies('myindex')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "use_index":  [
                      "myindex"
                  ],
    "update":  true
}
```
and this to remove it:
```powershell
$query.RemoveIndexies()
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### ReadQuorum
For setting `ReadQuorum` run this:
```powershell
$query.SetReadQuorum(2)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "r":  2,
    "update":  true
}
```
and remove it:
```powershell
$query.r = $null
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Bookmark
To configure bookmarks created previously in our query, just run this cmdlet:
```powershell
$query.SetBookmark('mybookmark')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "bookmark":  "mybookmark",
    "update":  true
}
```
and remove it:
```powershell
$query.bookmark = $null
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Update, Stable and Stale
For disabling `update` query mode, run this cmdlet:
```powershell
$query.DisableUpdate()
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  false
}
```
and re-enable:
```powershell
$query.update = $true
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
For enabling `stable` properties run this:
```powershell
$query.SetStable($true) #or $query.SetStable(1)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "stable":  true,
    "update":  true
}
```
and disable:
```powershell
$query.SetStable($false) #or $query.SetStable(0)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
`stale` properties, basically sets `update` to false and` stable` to true. See here:
```powershell
$query.SetStale()
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "stale":  "ok",
    "stable":  true,
    "update":  false
}
```
To set up our query as it was before, run this:
```powershell
$query.update = $true
$query.stable = $false
$query.stale = $null
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### ExecutionStat
For return execution statistic, just enable it like this:
```powershell
$query.SetExecutionStat($true) #or $query.SetExecutionStat(1)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "execution_stats":  true,
    "update":  true
}
```
and disabling:
```powershell
$query.SetExecutionStat($false) #or $query.SetExecutionStat(0)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
### Selector Operators
The `selector operators` that can be used are the following: `$lt,$lte,$eq,$ne,$gte,$gt,$exists,$type,$in,$nin,$size,$mod,$regex`.
The method `AddSelectorOperator` works in two ways: by specifying only the operator, so it will be applied to all the selector; by specifying the selector and the value that you want to associate.
#### $lt,$lte,$eq,$ne,$gte,$gt
With the current query, we can search for all documents that have the `answer` key **equal** to the` 43` value. This means that the implicit operator used is `$eq`.
Test this:
```powershell
$query.AddSelectorOperator('$eq')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  {
                                    "$eq":  43
                                }
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
The `AddSelectorOperator` method append operators at the designated `selector`:
```powershell
$query.AddSelectorOperator('$lt')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  {
                                    "$lt":  {
                                                "$eq":  43
                                            }
                                }
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
For restore selector to origin, remove and add selector again:
```powershell
$query.RemoveSelector('answer')
$query.AddSelector('answer',43)
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  43
                 },
    "update":  true
}
```
The other operators shown above work in the same way
#### $exists,$type,$in,$nin,$size,$mod
With these operators we must also specify the selector we want and its value. For example:
```powershell
$query.AddSelectorOperator('$exists','answer','true')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  {
                                    "$exists":  true
                                }
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
or this:
```powershell
$query.RemoveSelector('answer')
$query.AddSelector('answer',43)
$query.AddSelectorOperator('$type','answer','string')
$query.GetNativeQuery()
{
    "selector":  {
                     "answer":  {
                                    "$type":  "string"
                                }
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
or again:
```powershell
$query.RemoveSelector('answer')
$query.AddSelector('answer',43)
$query.AddSelector('name','Arthur')
$query.AddSelector('planet',@('heart','magrathea'))
$query.AddSelectorOperator('$in','planet','magrathea')
$query.GetNativeQuery()
{
    "selector":  {
                     "planet":  {
                                    "$in":  [
                                                "magrathea"
                                            ]
                                },
                     "name":  "Arthur",
                     "answer":  43
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
and again:
```powershell
$query.RemoveSelector('answer')
$query.RemoveSelector('name')
$query.RemoveSelector('planet')
$query.AddSelector('answer',43)
$query.AddSelector('name','Arthur')
$query.AddSelector('planet',@('heart','magrathea'))
$query.AddSelectorOperator('$nin','planet','vogsphere')
$query.GetNativeQuery()
{
    "selector":  {
                     "name":  "Arthur",
                     "planet":  {
                                    "$nin":  [
                                                 "vogsphere"
                                             ]
                                },
                     "answer":  43
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
or apply operator for all `selector`:
```powershell
# reset Depth for GetNativeQuery()
$query.Depth = 0
$query.RemoveSelector('answer')
$query.RemoveSelector('name')
$query.RemoveSelector('planet')
$query.AddSelector('answer',43)
$query.AddSelector('name','Arthur')
$query.AddSelector('planet',@('heart','magrathea'))
$query.AddSelectorOperator('$in')
$query.GetNativeQuery()
{
    "selector":  {
                     "name":  {
                                  "$in":  [
                                              "Arthur"
                                          ]
                              },
                     "planet":  {
                                    "$in":  [
                                                "heart",
                                                "magrathea"
                                            ]
                                },
                     "answer":  {
                                    "$in":  [
                                                43
                                            ]
                                }
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
#### $regex
CouchDB support regular expression (BRE and ERE); now try with an example:
```powershell
$query.RemoveSelector('answer')
$query.RemoveSelector('name')
$query.RemoveSelector('planet')
$query.AddSelector('answer',43)
$query.AddSelector('name','Arthur')
$query.AddSelector('planet',@('heart','magrathea'))
$query.AddSelectorOperator('$regex','name','^[Aa]r{1}[th]{2}.r$')
$query.GetNativeQuery()
{
    "selector":  {
                     "name":  {
                                  "$regex":  "^[Aa]r{1}[th]{2}.r$"
                              },
                     "planet":  [
                                    "heart",
                                    "magrathea"
                                ],
                     "answer":  43
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
### Logical operators
PSCouchDBQuery object support logical operators; these are the allowed operators: `$and`,`$or`,`$not`,`$nor`,`$all`,`$elemMatch`,`$allMatch`.
#### $and,$or,$not,$nor
With method `AddLogicalOperator` logical conditions can be added. Try this:
```powershell
$query.RemoveSelector('answer')
$query.RemoveSelector('name')
$query.RemoveSelector('planet')
$query.AddSelector('answer',43)
$query.AddSelector('name','Arthur')
$query.AddSelector('planet',@('heart','magrathea'))
$query.AddLogicalOperator('$or')
$query.GetNativeQuery()
{
    "selector":  {
                     "$or":  [
                                 {
                                     "name":  "Arthur"
                                 },
                                 {
                                     "planet":  [
                                                    "heart",
                                                    "magrathea"
                                                ]
                                 },
                                 {
                                     "answer":  43
                                 }
                             ]
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
#### $all,$elemMatch,$allMatch
With these logical operators, return a single or all matches. An example:
```powershell
$query.RemoveSelector('$or')
$query.AddSelector('name','Arthur')
$query.AddLogicalOperator('$elemMatch')
$query.GetNativeQuery()
{
    "selector":  {
                     "$elemMatch":  {
                                        "name":  "Arthur"
                                    }
                 },
    "update":  true
}
Find-CouchDBDocuments -Database test -Find $query.GetNativeQuery()
...
```
### Native query format (Mango)
To receive the object in native format (Mango query) use the `GetNativeQuery` method, as previously seen:
```powershell
$query.GetNativeQuery()
{
    "selector":  {
                     "$elemMatch":  {
                                        "name":  "Arthur"
                                    }
                 },
    "update":  true
}
```