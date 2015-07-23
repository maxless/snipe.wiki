# Editor notifications

## Overview

The editor can send notifications and requests to cache server. This article describes the API for it. There are three groups of requests to cache server. The first group is route to the editor requests handlers of specific modules. The second one can get and update any blocks on cache server if they are unlocked. And the request in the third group can directly update user parameters even if the user is currently playing. All of these requests use low-level API described in the following sections.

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

The main idea behind editor-specific calls is that they are routed to special handlers in modules. These modules can do some work, return data, etc. All requests except the one for getting data are also propagated to all slave servers. Usually they are used to notify cache server about changing some static data in database that needs to be reloaded.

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
  public override function editAdd(c: SlaveClient, type: String, params: Params): Dynamic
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
Note that the "type" variable on slave server does not have its module name in front.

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
  public override function editUpdate(c: SlaveClient, type: String, params: Params): Dynamic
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
Note that the "type" variable on slave server does not have its module name in front.

### Deleting data

Just as with adding and updating, deleting data will generate the same flow. Deleting data on cache server is done with `EditServer.del()` call. On the cache server side the `ModuleCache.editDel()` handler will be called. The editor will receive the responce it returns.

This notification will be propagated to all slave servers. If they have the module with such name, its `Module.editChangedEvent()` will be called. By default it calls `Module.loadTables()`. If the cache server handler is not used, the notification will still be propagated to slave servers.

If you do not want to propagate the notification to slave servers, set the `noSlaves` field of cache server handler responce to `true`.

Usage example (editor side):
```
var ret = server.del('shop.item',
  { id: id, amount: amount });
```

Cache server side ("shop" module):
```
  public override function editDel(c: SlaveClient, type: String, params: Params): Dynamic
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
Note that the "type" variable on slave server does not have its module name in front.


### Reloading data



notify (type:String, params:Dynamic):Void
Sends notification to cache server. Will automatically close socket connection after sending the message without waiting for responce.

reload (type:String, params:Dynamic):Void
Sends reload notification to cache server.


## Data blocks

getBlock (type:String, id:Int):Map<String, Dynamic>
Returns cache data block from cache server as a key-value map. Does not lock it.

updateBlock (type:String, id:Int, params:Dynamic):Void
Updates cache data block on cache server.

Note: Use with caution. Data block is not locked beforehand and the changes are not propagated to slave servers. If the block is currently locked by a slave server and that server has some changes to it that are staged for writing to cache server, they will override changes made by this call on the next data block update from that slave server.

## Users


updateUser (id:Int, group:String, attr:String, value:Dynamic):Void
Updates a single user block attribute to a given value. This method does not have the limitations of updateBlock(). If the user is currently logged on one of slave servers, his block will be updated on that server without any issues.

The group, attr, value arguments are the same as in snipe.slave.Block.set() call.
