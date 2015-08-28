# Snipe Platform

The Snipe server platform is a collection of source code and utilities for making MMO game server. It is written in [Haxe](http://www.haxe.org/) programming language and requires Linux operating system and [PostgreSQL](http://www.postgresql.org/) database to run. The web editor component will require a configured web server such as [Apache](http://httpd.apache.org/) with [Neko](http://nekovm.org/) VM support enabled.

The platform consists of the logical subdivisions called servers and the web editor. There is a single cache server that acts as a master server and has a connection to database. And there is at least one slave server of game type plus optionally there can be more slave servers of different types. All clients connect to slave servers, send game logic requests and receive responces. There should always be at least one game server. This server type holds the core game logic - users, shops, items, inventory, etc.

The web editor is ran on a webserver. It can make database and cache server requests to read and modify the data and it can output webpages with this data and controls to change it.

There are two modes that the server can be compiled and ran in. In normal mode, each of the slave and cache servers is a separate application that can be ran on different physical machines and communicate through TCP/IP connections. In uniserver mode all servers are glued together into a single application to run more efficiently on a single machine. In that case all cross-server communication is done through thread messaging which is significantly faster. And you don't have to change any project code to do that.

![Modes of operation](img/modes_of_operation.png)

The platform provides various core modules which are the meat of it. There are the following modules available:

  * **Calendar events**. This module allows to create different events that are active in the given period of calendar time. You define the event types, write game logic handling them, add events through the editor and its done. For example, they can be used to make timed shop prices discounts, display the information page on client login or lock buying of specific items in the shop until the release date.
  * **Game Variables**. This module is used to store game-related server-wide variables in database, read them on server start and update their values on all servers if any changes happen.
  * **Items + Item Bundles**. This module concerns ingame item definitions. These items can be given to players or sold in the shop. Each item has a list of attributes that can hold arbitrary game-related information. Items can be grouped into item bundles if needed.
  * **Localization Support**. This module allows the easy localization of every line of text you have in the game. You can download and upload the CSV file that contains all localization strings through the editor.
  * **Quests**. This module adds quests and quest chains into the game. Quests have lots of useful triggers, requirement types, local quest variables and results. Everything in the quest can be extended. Daily quests are also supported.
  * **Shop**. Ingame shop with unlimited or limited item amounts that are synchronized on the cache server. You can have multiple currencies if you want, the module allows that.
  * **Users**. The largest of the modules, it has sub-modules for things like:
    * Fully customizable **User registration and login** support. 
    * **Badges** (also called achievements) that can be given to players through the quest subsystem when player reaches specific conditions.
    * Temporary ingame **effects** that can be received or removed through the API. When the effect times out, trigger can be called if needed.
    * **Inventory** system.
    * Generic user **attributes** and **variables**.

Everything that is stored in user records is contained in a data block. The data blocks abstraction allows the easy access and modification of dynamic data. The user data block is set up in such a way that you can simply read or modify its parameters through the API and forget about the rest. The system will handle the loading, caching and periodical saving to database. The data blocks API is also extendable with new project-specific data block types.

