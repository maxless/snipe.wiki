# Autosave Manager

The cache server has a feature for autosaving some data periodically. The check whether it's time to save data will be made when notification arrives, this class does not use any threads. In fact, you can use it to run tasks periodically instead of through the cache server demon if you feel like it. Demon tasks are running periodically in different thread and count time more predictably. On the contrary, autosave manager does everything in the same slave server thread that triggered the execution.

The autosave manager itself resides in `AutosaveManager` class. The autosave controls are instances of `Autosave` class. When the `Autosave.updated()` notification is called, the manager checks if enough time has passed since last save and if it did calls the method that was given in the constructor. Let's take a look at complete example:
```
  var _listTop: List<{ id: Int, name: String }>;
  var autosave: Autosave;

  public function new(s: CacheServerTest)
    {
      super(s);

      // ...

      autosave = server.autosaveManager.create('top.users', 60, saveTop);
    }

  function saveTop()
    {
      var tmp = Lambda.array(_listTop);
      server.temp.save('top_users', tmp);
    }


  public function topAdd(id: Int, name: String)
    {
      _acquire();
      _listTop.add({ id: id, name: name });

      autosave.updated();
      _release();
    }
```
The autosave is created in module constructor with `AutosaveManager.create()` method. It accepts the name, time and method arguments. Note that the `topAdd()` method contents are locked with a module-wide mutex because any slave server thread can make the notification.

