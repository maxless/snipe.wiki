# Editor notifications

## Overview

The editor can send notifications and requests to cache server. This article describes the API for it. There are three groups of requests to cache server. The first group is routed to the editor request handlers of specific modules. The second one can get and update any blocks on cache server if they are unlocked. And the request in the third group can directly update user parameters even if the user is currently playing. All of these requests use low-level API described in the following section.

## Cache server requests

All of the requests in this article are based on one of two low-level methods: `EditServer.request()` and `EditServer.notify()`. The `notify()` call is also based on `request()` but closes the connection immediately without waiting for responce. If you wish you can use low-level calls instead.

Usage examples:
```
var ret = server.request("core/profiler.get", {});
```

```
server.notify('core/profiler.update', { state: 'start' });
```

## Editor 

The main idea behind editor-specific calls is that they are routed to special handlers in modules. These modules can do some work, return data, etc. All requests except the one for getting data are also propagated to all slave servers (this behavior can be disabled). Usually they are used to notify cache server about changes in static data in database that needs to be reloaded.

### Getting data

To get data from the cache server you need to use `EditServer.get()` call. The type supplied will be used to find appropriate cache server module and call its `ModuleCache.editGet()` handler. The object it returns will be received on the editor side.

Usage example (editor side):
```
var item: { id: Int, amount: Int } = server.get('shop.item', { id: id }); 
```

Cache server side ("shop" module):
```
  public override function editGet(c: SlaveClientTest, type: String, params: Params): Dynamic
    {
      var responce: Dynamic = { errorCode: 'ok' };

      if (type == 'shop.item')
        {
          var id = params.getInt('id');
          var item = get(id);
          responce = { 
            id: id,
            amount: item.amount, 
            };
        }

      return responce;
    }
```


### Adding data

Adding data to cache server is done with `EditServer.add()` call. On the cache server side the `ModuleCache.editAdd()` handler will be called. The editor will receive the responce it returns.

This notification will be propagated to all slave servers. If they have the module with such name, its `Module.editChangedEvent()` will be called. By default it calls `Module.loadTables()`. If the cache server handler is not used, the notification will still be propagated to slave servers.

If you do not want to propagate the notification to slave servers, set the `noSlaves` field of cache server handler responce to `true`.

Usage example (editor side):
```
var ret = server.add('shop.item',
  { id: id, amount: amount });
```

Cache server side ("shop" module):
```
  public override function editAdd(c: SlaveClientTest, type: String, params: Params): Dynamic
    {
      var responce: Dynamic = { errorCode: 'ok' };

      _acquire();

      if (type == 'shop.item')
        {
          // logic
        }

      _release();

      return responce;
    }
```
Note the use of `_acquire()` and `_release()`. Since the cache server is inherently multi-threaded, we need to acquire the lock on data before changes.

Game server side ("shop" module):
```
  override function editChangedEvent(type: String, params: Dynamic)
    {
      if (type == 'item')
        {
          // logic
        }

      else loadTables();
    }
```
Note that the "type" variable on slave server does not have module name in front.

### Updating data

In general, updating data is not much different from adding data. Updating data on cache server is done with `EditServer.update()` call. On the cache server side the `ModuleCache.editUpdate()` handler will be called. The editor will receive the responce it returns.

This notification will be propagated to all slave servers. If they have the module with such name, its `Module.editChangedEvent()` will be called. By default it calls `Module.loadTables()`. If the cache server handler is not used, the notification will still be propagated to slave servers.

If you do not want to propagate the notification to slave servers, set the `noSlaves` field of cache server handler responce to `true`.

Usage example (editor side):
```
var ret = server.update('shop.item',
  { id: id, amount: amount });
```

Cache server side ("shop" module):
```
  public override function editUpdate(c: SlaveClientTest, type: String, params: Params): Dynamic
    {
      var responce: Dynamic = { errorCode: 'ok' };

      _acquire();

      if (type == 'shop.item')
        {
          // logic
        }

      _release();

      return responce;
    }
```
Note the use of `_acquire()` and `_release()`. Since the cache server is inherently multi-threaded, we need to acquire the lock on data before changes.

Game server side ("shop" module):
```
  override function editChangedEvent(type: String, params: Dynamic)
    {
      if (type == 'item')
        {
          // logic
        }

      else loadTables();
    }
```
Note that the "type" variable on slave server does not have module name in front.

### Deleting data

Just like adding and updating, deleting data will generate the same flow. Deleting data on cache server is done with `EditServer.del()` call. On the cache server side the `ModuleCache.editDel()` handler will be called. The editor will receive the responce it returns.

This notification will be propagated to all slave servers. If they have the module with such name, its `Module.editChangedEvent()` will be called. By default it calls `Module.loadTables()`. If the cache server handler is not used, the notification will still be propagated to slave servers.

If you do not want to propagate the notification to slave servers, set the `noSlaves` field of cache server handler responce to `true`.

Usage example (editor side):
```
var ret = server.del('shop.item',
  { id: id, amount: amount });
```

Cache server side ("shop" module):
```
  public override function editDel(c: SlaveClientTest, type: String, params: Params): Dynamic
    {
      var responce: Dynamic = { errorCode: 'ok' };

      _acquire();

      if (type == 'shop.item')
        {
          // logic
        }

      _release();

      return responce;
    }
```
Note the use of `_acquire()` and `_release()`. Since the cache server is inherently multi-threaded, we need to acquire the lock on data before changes.

Game server side ("shop" module):
```
  override function editChangedEvent(type: String, params: Dynamic)
    {
      if (type == 'item')
        {
          // logic
        }

      else loadTables();
    }
```
Note that the "type" variable on slave server does not have module name in front.


### Reloading data

Same thing here. Reloading data on cache server is done with `EditServer.reload()` call. On the cache server side the `ModuleCache.editReload()` handler will be called. The editor will receive the responce it returns.

This notification will be propagated to all slave servers. If they have the module with such name, its `Module.editChangedEvent()` will be called. By default it calls `Module.loadTables()`. If the cache server handler is not used, the notification will still be propagated to slave servers.

If you do not want to propagate the notification to slave servers, set the `noSlaves` field of cache server handler responce to `true`.

You can also add "reload" field to any module export, that will do the same thing after export handling.

Usage example (editor side):
```
var ret = server.reload('shop.item', { id: id });
```

Cache server side ("shop" module):
```
  public override function editReload(c: SlaveClientTest, type: String, params: Params): Dynamic
    {
      var responce: Dynamic = { errorCode: 'ok' };

      _acquire();

      if (type == 'shop.item')
        {
          // logic
        }

      _release();

      return responce;
    }
```
Note the use of `_acquire()` and `_release()`. Since the cache server is inherently multi-threaded, we need to acquire the lock on data before changes.

Game server side ("shop" module):
```
  override function editChangedEvent(type: String, params: Dynamic)
    {
      if (type == 'item')
        {
          // logic
        }

      else loadTables();
    }
```
Note that the "type" variable on slave server does not have module name in front.

## Data blocks

There is an API to get and update generic data cache blocks on cache server. You can only update the block if it is currently unlocked. You can get the locked block contents, but they may be out of date since the block is currently used by one of slave servers and possibly modified. 

Getting block contents is done with `EditServer.getBlock()` method call. Updating block contents is done with `EditServer.updateBlock()` method call.

Usage example:
```
  var block = server.getBlock('user', id);
  var params = block.get('params');
  var list: List<Dynamic> = params.inventory.list;

  list.push({ id: itemid, amount: amount });
  server.updateBlock('user', id, { params: { inventory: { list: list } } });
```
This example gets the user block contents, adds a new item into inventory and updates user block on cache server. Note that this usage is not recommended in case of user blocks, this is just an example. It is better to update user data with `EditServer.updateUser()`.

## Users

You can update user block attributes directly with `EditServer.updateUser()` method call. This method does not have the limitations of `EditServer.updateBlock()`. If the user is currently logged in to one of slave servers, the block will be updated on that server without any issues.

Usage example:
```
  var block = server.getBlock('user', id);
  var params = block.get('params');
  var list: List<Dynamic> = params.inventory.list;

  list.push({ id: itemid, amount: amount });
  server.updateUser(id, 'inventory', 'list', list);
```
Like in the previous example, we get the user block contents, add an item to inventory and update user block.

