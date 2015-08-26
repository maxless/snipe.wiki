# Users

## Overview

This article describes the various user-related things that are implemented in the Snipe server core. The user record is stored in database and loaded as a block when the client logs in with this user's credentials. The block contents are transferred to slave server that the client has logged in to. The `snipe.slave.data.UserCore` class instance is initialized with all subclasses (or in case if it was extended, the project-specific user class and subclasses). The link to this user instance is then stored in the client instance. The user class also contains a link to user quests and chains class instances. These are initialized from the separate user quests block and described in the [[Quests|QuestsModule]] module article.

The editor can be used to search for user record and edit it in real-time if necessary. It will be edited through the cache server.

## Registration and login

The basics of user registration and login process is described in the [[User Registration and Login|RegistrationAndLogin]] article. This section is focused on extending the basic mechanism.

By default the user record contains nothing, no attributes, no variables, no inventory. To modify the initial contents of user record you can use the editor "Proto-user" link located in the bottom menu of the main page. It leads to the same user edit page as in the case of any real user but the contents that you put into proto-user will be copied over on user registration to the new record.

Extending the registration and login is done through various cache server and slave server subscriptions. The relevant cache server subscriptions (provided by the `snipe.cache.ModuleCache` class) are: 
 * `user.registerModify` allows modifying new user parameters on user registration.
 * `user.registerPost` is called after the user registration and can be used to do some work on cache server.
 * `user.loginPost` is called after the user successfully logs in to game server.

Slave server subscriptions (provided by the `snipe.slave.Module` class):
* `user.registerPre` can be used to disallow user registration in specific cases.
* `user.register` is called after all user registration checks before the actual user registration logic.
* `user.loginPre` is called before the user logs in to game server and can be used to disallow user login.

Server subscriptions are described in detail in [[Module Subscriptions|SubscriptionsServer]] article.

## Attributes

User attributes are a generic container of key-value pairs that can be accessed through the API in `snipe.slave.data.UserAttributesCore` class. There are methods to get, set, increase and decrease attributes that you can read about in the API documentation. The class also provides two useful hooks: `setPre()` and `setPost()`. These can be used to prevent the setting of the attribute or do some work after the attribute has been set, respectively. To gain access to these you will need to extend the base user attributes class. 

Here is how to do it. First, create a class that extends the base class:
```
import snipe.slave.data.UserAttributesCore;

class UserAttributesTest extends UserAttributesCore
{
  public function new(s: ServerClass, u: UserTest)
    {
      super(s, u);
    }

  override function setPre(key: String, oldValue: Dynamic, value: Dynamic): Bool
    {
      // call reputation hook
      if (key == "reputation" && value > oldValue)
        user.reputationUpdated(oldValue, value);

      return true;
    }
}
```
The example here calls a specific hook that does something when user reputation is updated.

Now that the class is ready, you need to do two or three more things to set the server up. First thing is to modify the user class itself or create a new one:
```
import snipe.slave.Block;
import snipe.slave.data.*;

class UserTest extends UserCore<UserAttributesTest, UserVariablesCore,
  UserQuestsCore, UserChainsCore,
  InventoryCore, EffectsCore, BadgesCore>
{
  public function new(s: ServerTest, b: Block, l: String, classes: _UserClassesList)
    {
      super(s, b, l, classes);
      state = '';
    }

  public function reputationUpdated(oldValue: Int, value: Int)
    {
      attrs.set("rank", Std.int(value / 10));
    }
}
```
This class has all the sub-classes names in it. The default user uses the classes from the core. In this example we switched the `UserAttributesCore` to `UserAttributesTest`, our new class.

The next thing to do is open up the game server class file and set up the link to the user sub-class in the constructor like this:
```
class ServerTest extends ServerGame
{
  function new(metav: MetaServer, idv: Int)
    {
      super(metav, idv);
      serverType = 'game';

      coreModuleParams.user.enabled = true;
      coreModuleParams.user.classes.userAttributesClass = data.UserAttributesTest;
    }

  static function main()
    {
      var meta = new MetaServer('game', ServerTest, server.Client);
      meta.initServer();
      meta.start();
    }
}
```

There is one more thing to do if you've just created the UserTest class and that is to fix the `UserClass` type definition. Open up the `UserClass.hx` that should be located in the class path of your project and fix it:
```
typedef UserClass = data.UserTest;
```
If you've followed the [[First Steps|FirstSteps]] tutorial or started your project using its files as a base, you should already have that file.

Since the procedure is largely the same for all user sub-classes (change user class definition, add the new class to game server class constructor), it will not be repeated in the sections below.

## Variables

## Inventory

## Badges

## Effects
