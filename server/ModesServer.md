# Server modes of operation

## Overview

There are two modes of operation for Snipe server. The normal mode of operation is when each slave server (that consists of a metaserver with multiple main threads) and cache server are ran as separate applications. You will need to compile separate Neko files for all of these. You can run these applications on different physical machines thus increasing the amount of resources available to the game. All of the server to server communication is done through TCP/IP connections and will be slower than thread messaging since each message needs to be serialized/deserialized and possibly compressed. 

Compiling the server application in the uniserver mode produces a single Neko file. In this mode cache server and slave servers are all running in the same application as separate threads. All communication between servers is through the thread messaging of links to anonymous objects. Since no serialization needs to happen and it's done thread to thread, the communication is very fast. It's also more convenient to start and stop the uniserver application. The drawback, of course, is that the server application is limited by the resources of a single physical machine.

## Normal mode



## Uniserver mode

Compiling the uniserver will require the compilation of the class that extends `UniServer` class defining the `-D uniserver` compiler parameter.

Example `unidummy.hxml` file (you will have to fix class paths for your project):
```
-main UniServerDummy
-neko unidummy.n
-dce no
-D uniserver
-D no-pattern-matching
-D deprecation-warnings
-cp ../../core/
-cp ../../core/tools/threadname/
-cp ../../core/external-libs/npostgres/
-cp ../common/
-cp ../cache/
-cp ../game/
-cp ../chat/
```

Example `UniServerDummy` class that extends `UniServer` and initializes everything:
```
import snipe.cache.UniServer;

class UniServerDummy extends UniServer
{
  function new()
    {
      super();
    }


// main function
  static var u: UniServerDummy;
  static function main()
    {
      u = new UniServerDummy();
      u.cacheClass = CacheServerDummy;
      u.slaveInfos = [
        {
          type: 'chat',
          client: ChatClient,
          server: ChatServerDummy,
        },
        {
          type: 'game',
          client: Client,
          server: ServerDummy,
        },
        ];
      u.init();
      u.start();
    }
}
```

The `main()` method of the class will have to supply all of the server classes. Here is a line by line guide for it with explanations.

```
      u = new UniServerDummy();
```
Creates a uniserver class instance.

```
      u.cacheClass = CacheServerDummy;
```
Sets the cache server class. The minimal class is provided above in the normal mode section.

```
      u.slaveInfos = [
        {
          type: 'chat',
          client: ChatClient,
          server: ChatServerDummy,
        },
        {
          type: 'game',
          client: Client,
          server: ServerDummy,
        },
        ];
```
This sets the data required to run slave servers. The data is the type name, client and server classes. In this example two metaservers will be created - game and chat. The minimal classes for clients and slave servers are provided in the normal mode section above.

```
      u.init();
```
Initializes internal server state.

```
      u.start();
```
Starts the uniserver.
