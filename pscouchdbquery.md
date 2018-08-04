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
