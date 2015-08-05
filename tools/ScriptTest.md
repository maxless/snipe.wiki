# Script-based Testing

## Overview

This article describes the tool for script-based project testing. It is located in "tools/scriptTest/" directory. The tool accepts files written in a custom scripting language that allows sending and receiving messages to cache/slave servers imitating game client. The responces can be checked for validity. It also supports making SQL queries to database.

The script-based testing is very useful during the development, especially when the client-side functionality is not yet ready. It can also be used to periodically check the whole project functionality for any bugs that might have crept up with code changes.

The "tools/scriptTest/include/" directory contains some useful scripts ready to be included in your project scripts. The "login.txt" and "login2.txt" scripts both register a new user and login into the game server. The difference is that they do it on different connections so you can have both users connected at the same time and possibly do some multiplayer game logic.

The configuration file for scriptTest is called "test.cfg" and contains the following variables:

Configuration variable | Description
---|---
database.host | Database host.
database.name | Database name.
database.password | Database password.
database.port | Database port.
database.user | Database user.
server.host.cache | Cache server host.
server.port.cache | Cache server port.
server.host.game | Game server host.
server.port.game | Game server port.
server.host.\<type\> | Host for slave server of this type.
server.port.\<type\> | Port for slave server of this type.

The tool accepts a single command-line parameter with either a file name or a directory name. If the parameter is a directory, all files will be read and executed from it.

## Scripting language

Let's start with a script example that should give you an idea of what to expect:
```
// user 1 registration + login
$name = { 'Auto ' + Std.random(100000000) + ' [$scriptName]'; }
$type = FB

@send.game user.register
name = $name
gender = 1
networkid = $name
networktype = $type

@recv.game
errorCode = ok

@send.game user.login
name = $name
networkid = $name
password =
lang = en

@recv.game user.login
errorCode = ok
id = @save id
```
This script registers a new user and logs into the game server.

And here is the script that includes login script: 
```
@include include/login.txt

// get self user info
@send.game user.info
@recv.game
errorCode = ok
```

### Commentary

You can put commentaries in the script with `//` in front.

### Including other scripts

`@include <file name>` control token will execute a different script as part of this one. The variables declared in included script will still be available after it finishes execution.

Usage example:
```
@include include/login.txt
```

### Declaring variables

You can declare script variables with `$<variable name> = <value>` line. 

Usage examples:
```
$type = FB
$amount = 100
```

The right side of the assignment supports executing Haxe script. Haxe script is a simplified subset of Haxe language for scripting purposes.

Usage example:
```
$name = { 'Auto ' + Std.random(100000000) + ' [$scriptName]'; }

// "name" variable will hold something like "Auto 356920 [login.txt]"
```

At the moment, only `Std`, `Reflect` and `haxe.crypto.Md5` (as `Md5`) classes are available inside the script. Note also there is a variable inside. "scriptName" is a special variable that is always defined. It holds the current name of executed script file.

### Sending messages to servers

Sending the message is done with `@send.<server type> <message type>` control token. Note that the message will not be sent immediately, only the state "sending message" will be set. The message will not be sent until the next control token. Lines after the send token should hold message parameters.

In case of sending message to cache server, use `@send.cache` token.

Usage example:
```
@send.game user.register
name = $name
gender = 1
networkid = $name
networktype = $type
test = false
```
Note the variable usage. The message parameters will be set to variable values with proper types.

By default, all parameters are strings. There are two special cases supported: `true` and `false`. In these cases the parameter will be a boolean type. Since the server handles integer parameters with `Params.getInt()` call, if the parameter will actually be a string, it will be converted without problems to integer type.

The message parameter assignment also supports Haxe script with the same limitations. More usage examples:
```
// "log" is an array
log = { [ 1, 2, 3 ]; }

// "speed" is a float parameter
speed = { 47.30221201; }

// "stage" is an anonymous object
stage = { { test: 10, test2: 20 }; }
```

The scripting language supports multiple connections to the same server. You can use the extended `@send.<server type>.<connection id> <message type>` token for that.
Example usage:
```
@send.chat.2 user.login
id = $id2
password = 
lang = en
info = no info
```
The tool will open new connection the first time it sees a send token with new connection ID.

### Useful tricks for sending messages

There are also a couple of handy tricks worth mentioning. Since the editor communicates with cache server using the same connection mechanism and protocol, you can emulate editor messages for various purposes. Some of the most useful are described in this section.

This example directly sets user attribute whether that user is currently online or offline:
```
// set moderator flag
@send.cache core/edit.update
type = core/user.block
id = $id
group = attrs
key = isModerator
// you have to use Haxe script to have the parameter of integer value
val = { 1; }

@recv.cache core/user.block
errorCode = ok
```
This message works exactly like `EditServer.updateUser()` method.

This example does the same thing through the generic block updating mechanism:
```
// set duel count
@send.cache core/edit.update
type = core/cache.block
blockType = user
blockID = $id
// since we need a "duel.count" object property, we set it through reflection
blockParams = { var a = { params: { vars: {} } }; Reflect.setField(a.params.vars, "duel.count", 30); return a; }

@recv.cache cache.block
errorCode = ok
```
This message works exactly like `EditServer.updateBlock()` method. Keep in mind that this is also subject to the same limitations: this message will fail if the block is currently locked.

This example sends a message to reload calendar events:
```
// reload calendar events
@send.cache core/edit.reload
type = core/calendar.*
@recv.cache core/edit.reload 
errorCode = ok
```
This message works exactly like `EditServer.reload()` method.


### Receiving messages from servers

Receiving message is done with `@recv.<server type> <message type>` control token. Just like the send token, extended token is supported for multiple connections: `@recv.<server type>.<connection id> <message type>`. The message will also not be received until the next control token. In this case, however, lines after the receive token act as checks, whether the received message parameter actually has that value.

There is also simplified token without the message type. In that case the script assumes the message is of the same type as the last one sent and will return an error if it is not so.

Usage example:
```
@recv.game
errorCode = ok
```
When the message is received, the tool will check for message type and for "errorCode" parameter to equal "ok".

After receiving the message you can save its parameters as variables. This is done with inline control token `@save <variable name>`.

Usage example:
```
@recv.game user.login
errorCode = ok
id = @save id
```

### Disconnecting

You can disconnect immediately from any server with `dc.<server type>` or `dc.<server type>.<connection id>` control token.

Usage example:
```
@dc.cache
@dc.game.2
```

### Database queries

You can make SQL queries into database with `@db <query>` control token. If it is a SELECT query, you can check the results for validity like when receiving messages. 

Usage example:
```
@db SELECT * FROM UsersLinked WHERE OldUserID = $id2 AND NewUserID = $id
// will check that the returning row has "olduserid" field and it equals the "id2" variable
olduserid = $id2
```
Note that SQL queries also support script variables. Each variable will be quoted automatically.

### Pausing execution

Pausing the script execution is done with `@pause <seconds>` token.

Usage example:
```
@pause 5
```

This is usually needed when dealing with pending SQL queries.
