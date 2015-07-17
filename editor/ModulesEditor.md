# Editor Modules

## Overview

Most of the code written for the editor (as for the server) is inside the editor modules. Modules have access to all of the editor low-level functionality like sending notifications to server or making SQL queries into database.

The module functionality description lies in its exports. Exports are handlers for client requests based on the request type (called editor action). An export is a structure that can either hold some webpage blocks to render, has a link to an SQL-based query like INSERT or UPDATE or contains a link to a method handler.

## Creating a module

The first thing you need to do is create a module class. It should extend the parametric `ModuleEdit` class supplying your editor class as a parameter. Nothing is required beyond that. Here is the minimal example:
```
package modules;

class Test extends snipe.edit.ModuleEdit<ServerTest>
{
  public function new(s: ServerTest)
    {
      super(s);
      name = "test";
      exports = [
        ];
    }
}
```

Note the module name. All client requests are routed to this module using its name. Each client request has to have an action that is used to find an export from "exports" array of that module and do the work described there.

The next thing you need to do is make an editor application class. The editor application is more simple in nature than the server one so there are no additional steps for initialization beyond adding the module class to an array.

Example editor application class:
```
import snipe.edit.EditServer;

class ServerTest extends EditServer
{
  public function new()
    {
      super();
      moduleClasses = [ 
        modules.Test,
        ];
    }


  static var inst: ServerTest;
  static function main() 
    {
      inst = new ServerTest();
      inst.init();
    }
}
```

## Module exports

All requests by the client are handled by module exports. The module export type definition is `\_ModuleExport`. All of its field are optional and some are grouped.
The exports defined in "exports" module property should have "action" field defined. This will be used as an ID to route the client request to.

The HTTP request variable "a" holds the action name. For example, to use the export with an action "test.test", you will need to call the editor URL like this: "https://your_editor.com/index.n?a=test.test". 

There are four main types of exports. Webpage, SQL query, file upload and direct method call. Some export parameters are common for all types, some are specific for the single type.

### Common parameters

Field | Description
---|---
action | Editor action ID in "\<module\>.\<action\>" format.
back | Sets the back link. The behavior changes whether the export contains page blocks. If it does, setting this will output a "Back" link at the end of the page (`HTML.back()`). If it does not, it will redirect the browser to the given link (`HTML.goBack()`).
isDisabledInProduction | If enabled, this export is disabled in production. Production status is controlled by `server.isProduction` configuration variable.
noHeaders | If enabled, disables page headers and footers for this export.
title | Page title.

### Page display mode

Field | Description
---|---
blocks | Page blocks list.
simpleForms | If enabled, all forms in this export are simplified (no jQuery usage). This can be needed when the forms contain drop-down lists with hundreds of variants. 
reload | If set, will send reload notification to cache server after handling the request. Notifications are described in detail in [[Notifications|NotificationsEditor]] article.

The page blocks are described below.

### SQL query mode

Field | Description
---|---
table | Database table name. Used with INSERT, UPDATE or DELETE actions.
insert | If set, the editor will execute INSERT SQL query with given parameters.  Parameter values are taken from request variables.
insertParams | If set, the editor will execute INSERT SQL query with "params" field set to JSON encoded string of the anonymous object with given parameters. Parameter values are taken from request variables.
update | If set, the editor will execute UPDATE SQL query with given parameters. Parameter values are taken from request variables.
updateParams | If set, the editor will execute UPDATE SQL query with "params" field set to JSON encoded string of the anonymous object with given parameters. Parameter values are taken from request variables.
delete | If enabled, the editor will execute DELETE SQL query with row ID taken from `id` request variable.

INSERT SQL query usage example (taken from quest chains module and modified):
```
{
  action: "core/chain.add",
  table: "QuestChains",
  insert: [ 'name' ],
  insertParams: [ 'checkbox:isDaily', 'checkbox:isRepeatable' ]
},
```
This module export will insert a record into "QuestChains" database table with fields "name" and "params" set. "params" field will be something like this: `{"isDaily":true,"isRepeatable":false}`. Note the first part of "checkbox:isDaily" parameter. This is the parameter type. [???]

UPDATE SQL query usage example (taken from quest chains module and modified):
```
{
  action: "core/chain.update",
  table: "QuestChains",
  update: [ 'name', 'parentid', 'tags', 'checkbox:isenabled' ],
  updateParams: [ 'checkbox:isDaily' ] 
}
```

```
{
  action: "core/chain.del",
  table: "QuestChains",
  delete: true
},
```

Both UPDATE and DELETE queries take row ID from "id" request parameter automatically and show an error if it's not found.

### Action mode

upload
  If set, the editor will try to upload a file and save it with the given name.
  The file path is relative to `neko.Web.getCwd())`.

### Direct method call mode

Field | Description
---|---
isMethod
  If enabled, this export will call module method specified in `action`.



## Page blocks

## Parsing strings

## Parsing request parameters

## Module extensions

