# Performance and Stress Testing

## Overview

This article describes the tool for performance and stress testing. It is located in "tools/perfTest/" directory. The tool creates a given number of threads with each one establishing connection to the game server and sending messages until the time runs out or indefinitely. After the tool finishes work, it prints some useful statistics.

### Populating database

Before starting the testing you will need to create test users en masse. This is done with tool located in "tools/userCreate/" directory. This tool inserts the needed user records into database.

The configuration file ("script.cfg") is simple enough:

Configuration variable | Description
---|---
database.host | Database host.
database.name | Database name.
database.password | Database password.
database.port | Database port.
database.user | Database user.
user.amount | Amount of users to create. 
user.prefix | User name prefix. The resulting user name will be `<prefix>.<user ID>`
user.startID | Starting user ID.

### Configuration file 

The configuration file for perfTest tool is called "test.cfg" and can contain the following variables:

Configuration variable | Description
---|---
server.enableReconnect | If enabled, will try to reconnect when the initial socket connection cannot be established.
server.enableScript | If enabled, will run the "test.txt" script first. 
server.enableTest | If enabled, will send test messages in a loop.
server.host | Game server host.
server.host\<id\> | One of game server hosts. Used when `server.multipleServers` is enabled.
server.multipleServers | If enabled, each thread will connect to a different game server.
server.port | Game server port.
server.port\<id\> | One of game server ports. Used when `server.multipleServers` is enabled.
server.printMessages | If enabled, will print each message sent and received to stdout.
server.printTime | If enabled, will print the time to send and receive each message to stdout.
server.runTime | Time to run the test in seconds.
server.skipSecondResponce | If enabled, will skip second responce message after each message in the script.
server.testMessage | Test message type.
server.threads | Number of threads to use.
user.prefix | User name prefix. The resulting user name will be `<prefix>.<user ID>`
user.startID | Starting user ID.

### Script file contents

The "test.txt" script file contains lines with JSON-encoded messages. If script is enabled, these messages will be converted to server message format and sent to server. The script will receive a single responce after each message and ignore it. There is a special configuration variable called `server.skipSecondResponce` that allows skipping a second responce after each message if you need it.

Script example:
```
{"messageType":"user.login","name":"$name","networkid":"$networkid","password":"","lang":"en"}}
```
Note the `$name` and `$networkid`. These are special variables defined in the configuration file. They contain the same thing: user name prefix + user ID.

