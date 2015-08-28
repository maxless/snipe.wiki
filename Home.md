# Documentation Overview

This article describes what the Snipe server documentation has to offer:

Overview

 * [[Documentation|Documentation]] - This article.
 * [[Snipe Platform|SnipePlatform]] - Platform description.

Getting started

  * [[Server Installation|InstallationServer]] - Describes how to install, compile and run the server.
  * [[Editor Installation|InstallationEditor]] - Shows how to compile and run the editor.
  * [[First Steps|FirstSteps]] - Describes how to create the base server classes and modules, how to compile the servers, what to expect when running them and how to test the code.
  * [[User Registration and Login|RegistrationAndLogin]] - Simplified description of user registration and login.

Server

  * [[Server Structure|Structure]] - Describes the logical structure of Snipe server.
  * [[Server Modes of Operation|ModesServer]] - Shows how to use different modes of operation. 
  * [[Сonfiguration|ConfigurationServer]] - Describes server configuration files.
  * [[Data Blocks|DataBlocks]] - Shows how to work with server data blocks.
  * [[Cache Server Modules|CacheServerModules]] - Describes the cache server modules functionality, how to make a module, what it can do and how to call its methods from slave servers.
  * [[Slave Server Modules|SlaveServerModules]] - Describes the slave server modules, how to make a module and what it can do. 
  * [[Notifications|NotificationsServer]] - Describes the various server notification mechanisms.
  * [[Subscriptions|SubscriptionsServer]] - Describes the module subscriptions mechanism. 
  * [[Stopping the Server|StoppingServer]] - Shows how to properly stop the server. 
  * [[Logging|Logging]] - Describes the logging mechanisms. 

Library

  * [[Asynchronous Worker|AsyncWorker]] - Cache server asynchronous worker thread.
  * [[Autosave Manager|Autosave]] - Cache server data autosaving.
  * [[Demons|Demons]] - Various demons for running tasks on cache or slave servers. 
  * [[FODS Parser|FODSParser]] - .FODS OpenOffice format parser.
  * [[Logger|Logger]] - Logging facility.
  * [[Real-time Stats|RealtimeStats]] - Real-time statistics.
  * [[Server List|ServerListLibrary]] - Automatic server list.
  * [[Temp Directory|TempLibrary]] - API to work with the temp directory.
  * [[Thread Names|Threadname]] - Library for naming threads.
  * [[Worker|WorkerLibrary]] - Slave server asynchronous worker.

Tools

  * [[Performance and Stress Testing|PerfTest]] - Describes the Snipe server performance testing tool.
  * [[Script-based Testing|ScriptTest]] - Describes the tool used for script-based server functionality testing and the used script language.

Modules

  * [[Calendar Events|CalendarEventsModule]] - Describes the calendar events module.
  * [[Game Variables|GameVariablesModule]] - Describes the game variables module.
  * [[Items and Bundles|ItemsBundlesModule]] - Describes the ingame items and item bundles modules.
  * [[Localization Support|LocalizationModule]] - Describes the localization support.
  * [[Quests|QuestsModule]] - Describes the game quests and quest chains.
  * [[Shop|ShopModule]] - Describes the ingame shop support.
  * [[Users|UsersModule]] - Describes the users-related functions and classes.

Editor

  * [[Configuration|ConfigurationEditor]] - Describes the editor configuration variables. 
  * [[User Authentication|AuthenticationEditor]] - Describes the editor authentication mechanism. 
  * [[Modules|ModulesEditor]] - Describes the editor modules, what they can do, and how they can extend functionality provided by the core modules.
  * [[Page Blocks|PageBlocksEditor]] - Describes how the editor draws the page and how do editor modules define that.
  * [[Main Page|MainPageEditor]] - Shows the main editor page API and describes how to add content to it.
  * [[Notifications|NotificationsEditor]] - Describes the editor to server notification and request mechanism.
  * [[Subscriptions|SubscriptionsEditor]] - Shows how the editor modules can subscribe to events produced by the core modules.
  * [[Localization|LocalizationEditor]] - Shows the editor localization mechanism. 
  * [[Profiler|ProfilerEditor]] - Describes the internal server profiler and what information it can provide.
  * [[Stats|StatsEditor]] - Describes the statistics gathering tool and access to the statistics in the editor. 

