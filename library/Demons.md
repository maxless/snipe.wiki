# Demons

## Overview

The Snipe server platform has three different demon types for running recurring tasks. The cache server demon runs on cache server in a separate thread that is used both for counting the time and running the tasks. The slave server demons run on specific slave server instances also in separate threads. The tasks can run both in a separate demon thread or in a main execution thread. The third demon, so-called client demon, is located on every slave server and does not have a separate thread. It uses client requests for checking the timeouts and running the tasks. If a particular client does not do any requests, the task will never be triggered (the server will disconnect this client after 3 minutes). Since the execution triggers are client requests, you cannot guarantee the exact time when the task will run but instead you gain the advantage of the work spread over time and possibly even over multiple slave servers.

## Cache server demon

The cache server demon is located in `snipe.cache.DemonCache` class. It has a separate thread for running work. The thread checks for task execution once per second and executes the tasks one by one. You can add new task with `DemonCache.add()` method. Here's the full example (cache server module):
```
  var _topUsers: List<{ id: Int, name: String }>;
  public function new(s: CacheServerTest)
    {
      super(s);

      // ...

      server.demon.add({
        name: 'Top Users',
        method: runSaveTop,
        time: 60,
        dontLog: true
        });
    }

  function runSaveTop()
    {
      _acquire();
      var str = haxe.Json.stringify(_topUsers);
      _release();

      server.query("UPDATE TopUsers SET Params = " + server.quote(str));
    }
```
In this example the users top is saved into database table once per minute. Note that we lock the JSON encoding operation in case the top is modified by concurrent call from one of slave server threads.

## Slave server demon

The slave server demon is located in `snipe.slave.Demon` class. Just like the cache server demon, it runs in a separate thread. The thread checks for task execution once per second and executes the tasks one by one. The task execution can be either done in demon thread or moved back into the main thread. You can add new task with `Demon.add()` method. Here's the full example (slave server module):
```
  public function new(srv: ServerTest)
    {
      super(srv);

      // ...

      server.demon.add({
          name: "Auto-finish old battles",
          method: runFinishOld,
          time: 60,
          isServerThread: true,
          dontLog: false
          });
    }

  function runFinishOld()
    {
      for (battle in manager._list)
        battle.checkFinishOld();
    }
```
In this example the slave server checks for old battles once per minute and finishes them if the timeout is reached. Note the "isServerThread" parameter. When it is set to true, the task method will be running in the main server thread. 

## Client demon

The client demons are located on slave servers and set up in such way that their tasks run after the client requests handling if the timeout is reached. That way we can spread the work in time for each client without having usage spikes produced by the usual demon. Keep in mind that if the client does not send any requests, this demon will not do any work. By default, the clients will be disconnected if no messages were received from them for 3 minutes.

The client demon uses the `snipe.slave.ClientDemon` class. You can add new tasks with `ClientDemon.add()` method. Here's the example taken from the core user effects module:
```
  public function new(srv: Server)
    {
      super(srv);

      // ...

      server.clientDemon.add({
        name: "core/effect.runCheck",
        method: this.runCheck,
        time: 2,
        log: false
        });
    }

  function runCheck(c: ClientGame)
    {
      if (c.user.effects.hasEffects())
        c.user.effects.check();
    }
```
In this example the demon checks for any finished user effects every two seconds.
