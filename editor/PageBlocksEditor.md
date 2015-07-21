# Page blocks

## Overview

When the module export has the `blocks` field defined, the structures in that array will be used to output a web page. Each block can be a form, list, link, SWF object or function. It can also have raw HTML around it if needed. The form and list can use SQL queries to get form/list fields from database. This article describes the available page block functionality.

Note that you can add the blocks manually with specific `ModuleManager` method calls. They are described in the appropriate sections. Or you can use the `ModuleManager.addBlock()` if you want instead.

## Common fields

The `_ExportBlock` type holds the parameters for page blocks. This section describes the parameters common for all block types.

Field | Description
---|---
type | Page block type.
position | Page block position in page.
htmlPre | HTML code to output before the block.
htmlPost | HTML code to output after the block.
title | Page block title.

## List

The `BLOCK_LIST` block type outputs a table to the page. It allows outputting data from a SELECT SQL query, column containing the available actions and page counters.

Field | Description
---|---
action | List action prefix.
actions | List actions list.
actionPost | List action postfix.
fields | List columns.
fieldsExt | Extended list columns.
pageRows | Maximum rows count for list page.
pageAction | Action postfix for next list page link.
pageCount | List page count query.
query | List or form SQL query.
queryTrace | If enabled, displays query string before the list.

Extended list columns allow doing two things: get the "params" row field parameter or output the list field text with a given function.

Basic usage example:
```
{
  type: BLOCK_LIST,
  action: "core/quest.",
  actions: [ "edit" ],
  actionPost: "&chainid=[row.chainid]",
  query: "SELECT q.*, " +
    "FROM Quests AS q " +
    "ORDER BY q.Name, q.Note",
  fields: [ 'id', 'chain', 'name', 'note' ]
}]
```
This basic example will output the list of all quest chains. Each of the rows will have an edit action that will lead to something like this: `http://your-editor.com/index.n?a=core/quest.edit&id=123&chainid=456`. Note the `[row.chainid]`. This is an extension of string parsing for list block type. It allows using a database row field in a string. 

Pages usage example:
```
{
  type: BLOCK_LIST,
  pageRows: 50,
  pageAction: "?a=core/user.search&name=[name]",
  pageCount: "SELECT count(*) AS cnt FROM Users " +
    "WHERE lower(Name) LIKE '%' || lower([name]) || '%'",
  action: "core/user.",
  actions: [ "edit", "del" ],
  query: "SELECT * FROM Users " +
    "WHERE lower(Name) LIKE '%' || lower([name]) || '%' OR " +
      "lower(NetworkID) LIKE '%' || lower([name]) || '%' " +
    "ORDER BY Name",
  fields: [ 'id', 'networkid', 'name', 'isbanned' ]
}]
```
This example is taken from core user module. It outputs a list of users that have a name containing a string given in "name" parameter. The list will be split into pages each containing 50 rows. There will be clickable page numbers above and below the list.

Extended fields usage example:
```
{
  type: BLOCK_LIST,
  action: "core/quest.",
  actionPost: "&chainid=[id]",
  actions: [ "edit", "del" ],
  query: "SELECT * FROM Quests " + 
    "WHERE ChainID = [id] ORDER BY ID",
  fields: [ "id", "name", "note", "author", "ischecked", "isvisible" ],
  fieldsExt: [
    { name: "ischecked", func: questListIsChecked } 
    ]
}
```

```
  function questListIsChecked(row: { ischecked: Bool, id: Int, chainid: Int },
      vars: Vars, perms: String)
    {
      if (manager.checkPermissions('core/questcheck.toggleChecked', perms))
        H.link({ 
          a: 'core/questcheck.toggleChecked&id=' + row.id + '&chainid=' + row.chainid, 
          text: '' + row.ischecked });
      else p(_('' + row.ischecked));
    }
```
This example is taken from core quest chains module. It outputs a list of quests in a chain with an extended column "ischecked", that contains a link to toggle checked status for a quest if the current editor user has permission for it. In the other case only the text will be displayed.

## Form

The `BLOCK_FORM` block type outputs a form into the page. The form can contain a number of different inputs explained below. The values in inputs can be taken from the results of SQL query.

Field | Description
---|---
query | Form SQL query.
queryTrace | If enabled, display query string above the form.
width | Form width.
enctype | Form encoding.
inputs | Form inputs list.

The sections for different input types will contain all the examples.

### Common input parameters

Field | Description
---|---
title | Form input title.
type | Form input type. One of the following: `` (empty string), `file`, `value`, `textarea`, `select`, `header`, `json`.
name | Form input name.
value | Form input value.
isParam | If enabled, will get form input value from JSON object string in `params` field of the form SQL query.

### File

Usage example:
```
{
  type: BLOCK_FORM,
  title: "Upload (CSV)",
  action: "core/locale.upload",
  enctype: "multipart/form-data",
  inputs: [
    { title: "File", name: "file", type: "file" }
  ]
}
```
This example displays a form with a file input field. The example handler for this form is in the "Uploading files" section of [[Modules|ModulesEditor]] article.

### Value

The "value" input type shows the value it is given but does not allow editing it.

Usage example:
```
{
  type: BLOCK_FORM,
  title: "User parameters",
  action: "user.update&id=[id]",
  width: 400,
  query: "SELECT * FROM Users WHERE ID = [id]",
  inputs: [
    { title: "Name", name: "name" },
    { title: "Email", name: "email" },
    { title: "Register Date", type: "value", name: "regdate" },
  ]
}
```
This example shows a form with editable "name" and "email" fields and uneditable "regdate".

### Textarea

The "textarea" input type will output editable text area.

Field | Description
---|---
rows | Text area rows.
cols | Text area cols.

Usage example:
```
{ title: "Note", name: "note", type: "textarea" }
```

### Checkbox

Usage example:
```
{ title: "Is Visible?", name: "isvisible", type: 'checkbox' }
```

### Select

The "select" input type will output a dropdown list. There are two ways to fill it with values. One is through the results of an SQL query and the other is directly with an array of objects.

Field | Description
---|---
values | List of select values.
query | SQL query. Should return { name, value } pairs.

SQL query usage example:
```
{ title: "Operand", name: "operand", type: "select", 
  values: [
    { name: "=", value: "=" },
    { name: ">=", value: ">=" },
    { name: "<=", value: "<=" }
  ]}
```

Array of name-value pairs usage example:
```
{ title: "Attribute", name: "name", type: "select",
  query: "SELECT Name, StringID AS Value " +
    "FROM UserAttributeTypes ORDER BY Name" }
```

### Header

The "header" input type outputs a centered header in the form that can be use for grouping values in large forms.

Usage example:
```
{ title: "Group title", type: "header" }
```

### Date/Time

The "datetime" input type outputs the date/time picker. The textfield for it looks like a normal textfield but clicking on it will show the calendar.

```
{ title: "Start date (DD.MM.YYYY HH:MM)", name: "datestart", type: "datetime" }
```

### JSON

The "json" input type is specific to the case when "isParam" flag is set. It will take the field from parsed "params" object and stringify it back into JSON. This may be needed for quick access to some dynamic structure that you don't want to make a complicated editor for.

Usage example:
```
{ title: "Prize (JSON)", name: "prize", isParam: true, type: "json" }
```
For example, if the "params" field is `{"amount":100,"prize":{"id":10,"autoUse":true}}`, then the form textfield will hold the `{"id":10,"autoUse":true}` string. You can use the following export handler to put it back into the "params":
```
{
  action: "prize.update",
  table: "Prizes",
  updateParams: [ 'json:prize' ]
}
```

## Link

Field | Description
---|---
action
/**
  Link action or list action prefix.
  Used with `link`, `list` form inputs.
**/

## Function call

Field | Description
---|---
func
/**
  Module method to call.
  Used with `func` form input.
**/


## SWF object

Field | Description
---|---
width
/**
  Form or SWF object width.
  Used with `form`, `swf` form inputs.
**/
file
/**
  Local file name.
  Used with `swf` form input.
**/
height
/**
  SWF object height.
  Used with `swf` form input.
**/
