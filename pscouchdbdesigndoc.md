# PSCouchDBDesignDoc class

## Properties

```powershell
lists               Property   hashtable lists {get;set;}
shows               Property   hashtable shows {get;set;}
validate_doc_update Property   string validate_doc_update {get;set;}
views               Property   hashtable views {get;set;}
```

## Methods
```powershell
AddList             Method     void AddList(System.Object name)
AddShow             Method     void AddShow(System.Object name), void AddShow(System.Object name, System.Object key)...
AddValidation       Method     void AddValidation(array requirements), void AddValidation(array requirements, System...
AddView             Method     void AddView(System.Object name), void AddView(System.Object name, System.Object key)...
Equals              Method     bool Equals(System.Object obj)
GetDesignDocuments  Method     string GetDesignDocuments()
GetHashCode         Method     int GetHashCode()
GetType             Method     type GetType()
SetName             Method     void SetName(System.Object name)
ToString            Method     string ToString()
```

## Build a design document
Build a design document is simple; run this:
```powershell
using module PSCouchDB
$ddoc = New-Object PSCouchDBDesignDoc
```
Verify our object:
```powershell
$ddoc.GetType()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    PSCouchDBDesignDoc                       System.Object
```

## Work with views
Views are the primary tool used for querying and reporting on CouchDB documents. With `AddView` it is possible to add four types of predefined views; now let's see how it works.
### Simple view
```powershell
$ddoc.AddView('myview')
$ddoc.GetDesignDocuments()
{
    "views":  {
                  "myview":  {
                                 "map":  "function(doc) {\r\n    emit(doc._id, doc._rev)\r\n}"
                             }
              },
    "language":  "javascript"
}
```
### View if document key exists
```powershell
$ddoc.AddView('myviewexists','key')
$ddoc.GetDesignDocuments()
{
    "views":  {
                  "myviewexists":  {
                                       "map":  "function(doc) {\r\n    if (doc.key) {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                   },
                  "myview":  {
                                 "map":  "function(doc) {\r\n    emit(doc._id, doc._rev)\r\n}"
                             }
              },
    "language":  "javascript"
}
```
### View if document key exists and your value is value specified
```powershell
$ddoc.AddView('myviewvalue','key','value')
$ddoc.GetDesignDocuments()
{
    "views":  {
                  "myview":  {
                                 "map":  "function(doc) {\r\n    emit(doc._id, doc._rev)\r\n}"
                             },
                  "myviewexists":  {
                                       "map":  "function(doc) {\r\n    if (doc.key) {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                   },
                  "myviewvalue":  {
                                      "map":  "function(doc) {\r\n    if (doc.key \u0026\u0026 doc.key == \"value\") {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                  }
              },
    "language":  "javascript"
}
```
### View if document key exists and your value is value specified, and return entire doc
```powershell
$ddoc.AddView('myviewdoc','key','value',$true)
$ddoc.GetDesignDocuments()
{
    "views":  {
                  "myview":  {
                                 "map":  "function(doc) {\r\n    emit(doc._id, doc._rev)\r\n}"
                             },
                  "myviewexists":  {
                                       "map":  "function(doc) {\r\n    if (doc.key) {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                   },
                  "myviewvalue":  {
                                      "map":  "function(doc) {\r\n    if (doc.key \u0026\u0026 doc.key == \"value\") {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                  },
                  "myviewdoc":  {
                                    "map":  "function(doc) {\r\n    if (doc.key \u0026\u0026 doc.key == \"value\") {\r\n        emit(doc._id, doc)\r\n    }\r\n}"
                                }
              },
    "language":  "javascript"
}
```
## Work with Lists
`list` functions are used to represent documents in various formats, commonly as HTML pages with nice formatting. Use `AddList` for add one list or more. List functions they need at least one view. 
```powershell
$ddoc.AddList("mylist")
$ddoc.GetDesignDocuments()
{
    "language":  "javascript",
    "views":  {
                  "myview":  {
                                 "map":  "function(doc) {\r\n    emit(doc._id, doc._rev)\r\n}"
                             },
                  "myviewexists":  {
                                       "map":  "function(doc) {\r\n    if (doc.key) {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                   },
                  "myviewvalue":  {
                                      "map":  "function(doc) {\r\n    if (doc.key \u0026\u0026 doc.key == \"value\") {\r\n        emit(doc._id, doc._rev)\r\n    }\r\n}"
                                  },
                  "myviewdoc":  {
                                    "map":  "function(doc) {\r\n    if (doc.key \u0026\u0026 doc.key == \"value\") {\r\n        emit(doc._id, doc)\r\n    }\r\n}"
                                }
              },
    "lists":  {
                  "mylist":  "function(head, req) {\r\n    start({\r\n        \u0027headers\u0027: {\r\n            \u0027Content-Type\u0027: \u0027text/html\u0027\r\n        }\r\n    });\r\n    send(\u0027\u003chtml\u003e\u003cbody\u003e\u003ctable\u003e\u0027);\r\n    send(\u0027\u003ctr\u003e\u003cth\u003eID\u003c/th\u003e\u003cth\u003eKey\u003c/th\u003e\u003cth\u003eValue\u003c/th\u003e\u003c/tr\u003e\u0027)\r\n    while(row = getRow()){\r\n        send(\u0027\u0027.concat(\r\n            \u0027\u003ctr\u003e\u0027,\r\n            \u0027\u003ctd\u003e\u0027 + toJSON(row.id) + \u0027\u003c/td\u003e\u0027,\r\n            \u0027\u003ctd\u003e\u0027 + toJSON(row.key) + \u0027\u003c/td\u003e\u0027,\r\n            \u0027\u003ctd\u003e\u0027 + toJSON(row.value) + \u0027\u003c/td\u003e\u0027,\r\n            \u0027\u003c/tr\u003e\u0027\r\n        ));\r\n    }\r\n    send(\u0027\u003c/table\u003e\u003c/body\u003e\u003c/html\u003e\u0027);\r\n}"
              }
}
```
## Work with Shows
With `AddShow` it is possible to add three types of predefined show function; now let's see how it works. Only one function is allowed at a time.
### Simple show
```powershell
# reset object
$ddoc = New-Object PSCouchDBDesignDoc
$ddoc.AddShow("myshow")
$ddoc.GetDesignDocuments()
{
    "language":  "javascript",
    "shows":  {
                  "myshow":  "function(doc, req) {\r\n    return {\r\n        body: \"\u003ch1\u003e\" + doc._id + \"\u003c/h1\u003e\" +\r\n        \"\u003ch2\u003e\" + doc._rev + \"\u003c/h2\u003e\" +\r\n        \"\u003cbr\u003e\"\r\n    }\r\n}"
              }
}
```
### Show if document key exists
```powershell
# reset object
$ddoc = New-Object PSCouchDBDesignDoc
$ddoc.AddShow("myshow","key")
$ddoc.GetDesignDocuments()
{
    "language":  "javascript",
    "shows":  {
                  "myshow":  "function(doc, req) {\r\n    if (doc.key) {\r\n        return {\r\n            body: \"\u003ch1\u003e\" + doc._id + \"\u003c/h1\u003e\" +\r\n            \"\u003ch2\u003e\" + doc._rev + \"\u003c/h2\u003e\" +\r\n            \"\u003cp\u003e\" + \"key\" + \"\u003c/p\u003e\" +\r\n            \"\u003cbr\u003e\"\r\n        }\r\n    }\r\n}"
              }
}
```
### Show if document key exists and your value is value specified
```powershell
# reset object
$ddoc = New-Object PSCouchDBDesignDoc
$ddoc.AddShow("myshow","key","value")
$ddoc.GetDesignDocuments()
{
    "language":  "javascript",
    "shows":  {
                  "myshow":  "function(doc, req) {\r\n    if (doc.key \u0026\u0026 doc.key == \"value\") {\r\n        return {\r\n            body: \"\u003ch1\u003e\" + doc._id + \"\u003c/h1\u003e\" +\r\n            \"\u003ch2\u003e\" + doc._rev + \"\u003c/h2\u003e\" +\r\n            \"\u003cp\u003e\" + \"key\" + \": \" + doc.key + \"\u003c/p\u003e\" +\r\n            \"\u003cbr\u003e\"\r\n        }\r\n    }\r\n}"
              }
}
```
## Work with Validation
A design document may contain a function named validate_doc_update which can be used to prevent invalid or unauthorized document update requests from being stored. Use `AddValidation` for add one. Only one function is allowed at a time.
```powershell
# reset object
$ddoc = New-Object PSCouchDBDesignDoc
$ddoc.AddValidation("myvalidation")
$ddoc.GetDesignDocuments()
{
    "validate_doc_update":  "function(newDoc, oldDoc, userCtx) {\r\n    function require(field, message) {\r\n        message = message || \"Document must have a \" + field;\r\n        if (!newDoc[field]) throw({forbidden : message});\r\n    };require(\"myvalidation\");            }",
    "language":  "javascript"
}
```
or add also user authorization:
```powershell
# reset object
$ddoc = New-Object PSCouchDBDesignDoc
$ddoc.AddValidation("myvalidation",$true)
$ddoc.GetDesignDocuments()
{
    "validate_doc_update":  "function(newDoc, oldDoc, userCtx) {\r\n    function require(field, message) {\r\n        message = message || \"Document must have a \" + field;\r\n        if (!newDoc[field]) throw({forbidden : message});\r\n    };require(\"myvalidation\");    if (newDoc.author) {\r\n        enforce(newDoc.author == userCtx.name,\r\n        \"You may only update documents with author \" + userCtx.name);\r\n    }\r\n}",
    "language":  "javascript"
}
```
## Native design document
To receive the design document in native format use the `GetDesignDocuments` method, as previously seen:
```powershell
$ddoc.GetDesignDocuments()
{
    "validate_doc_update":  "function(newDoc, oldDoc, userCtx) {\r\n    function require(field, message) {\r\n        message = message || \"Document must have a \" + field;\r\n        if (!newDoc[field]) throw({forbidden : message});\r\n    };require(\"myvalidation\");    if (newDoc.author) {\r\n        enforce(newDoc.author == userCtx.name,\r\n        \"You may only update documents with author \" + userCtx.name);\r\n    }\r\n}",
    "language":  "javascript"
}
```
and finally, create an our design document:
```powershell
New-CouchDBDesignDocument -Database test -Document "mydesigndoc" -Data $ddoc.GetDesignDocuments() -Authorization admin:password
```