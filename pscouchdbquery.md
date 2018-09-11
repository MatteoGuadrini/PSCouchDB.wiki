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
    "limit":  5,
    "skip":  1,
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
    "limit":  5,
    "skip":  1,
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
    "limit":  5,
    "skip":  1,
    "update":  true
}
```