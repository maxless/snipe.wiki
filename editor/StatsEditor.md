# External Statistics Collection

## Overview

This article describes the system for collecting and viewing statistics outside of running Snipe server. The collection is based on compiling the tool and running it once per day at the start. The tool goes through modules each containing SQL queries that result in key-value pairs of statistics information. These pairs are then inserted into database table for later viewing through the editor.

The core statistics modules include user registrations count and user retention. User retention module uses "TempUserLogins" table and deletes all old records from it. This table has one record per user for each day that user logged in to server. If you do not use this module or do not collect statistics at all using this method, you will need to clear this table periodically. 

Once the tool is compiled and ready to run, you can add it to server cron table like this ("run.sh" script calls Neko interpreter):
```
0 0 * * * $HOME/scripts/stats/run.sh
```

## Configuration file

The stats collector configuration file is called "stats.cfg" and should be located in the same directory with the application.

Configuration variable | Description
---|---
database.host | Database connection host address string.
database.name | Database name.
database.password | Database password.
database.port | Database port.
database.user | Database user.
server.logQuery | If enabled, logs all SQL queries.
server.printLog | Enables printing log to stdout.
server.writeLog | Enables writing log to log files.

## Application and test module

Main stats collection application class needs to extend `snipe.stats.StatsServer` class. Here's the example:
```
import snipe.stats.StatsServer;
import snipe.stats.modules.*;

class StatsServerTest extends StatsServer
{
  public function new()
    {
      super();
      moduleClasses = [
        UserRegsCore, 
        UserRetentionCore,
        ];
    }


  static var inst: StatsServerTest;
  static function main() 
    {
      inst = new StatsServerTest();
      inst.init();
      inst.run();
    }
}
```

Everything is straightforward here. `moduleClasses` array needs to hold module classes that are used. Here's the example of a module class:

```
import snipe.stats.StatsServer;
import snipe.stats.ModuleStats;

class UserAccounts extends ModuleStats
{
  public function new()
    {
      super();
      name = 'user accounts';
    }


  public override function run(server: StatsServer): _ModuleReturn 
    {
      var cnt = server.getCount(
        "SELECT count(*) AS cnt FROM Users");
      return { single: { key: 'user.accounts', value: cnt } };
    }
}
```
The stats collector module needs to override the `run()` method to calculate some value (or multiple values) and return it. The module needs to be added to `moduleClasses`.

## Editor

After the stats collector is ready and running, you can use the editor to view the results (the first item in the top menu). However, if you've added some new modules to the stats collection, you also need to register them in the editor with `StatsEditCore.registerType()` method call.

Usage example (basic):
```
  public function new(s: ServerTest)
    {
      // ...

      server.coreStatsModule.registerType({
        id: 'user.accounts',
        name: 'User Accounts' });
    }
```
This adds the link to the editor stats list page that will display the basic table.

If you need more advanced stats display, you can add function link to the parameters that will output the webpage. For example:
```
  public function new(s: ServerTest)
    {
      // ...

      server.coreStatsModule.registerType({
        id: 'user.accounts',
        name: 'User Accounts',
        func: userAccounts });
    }


  function userAccounts(vars: Vars)
    {
      manager.addList({
        type: BLOCK_LIST,
        query: "SELECT * FROM Stats " +
          "WHERE Key = 'user.accounts' " +
          "ORDER BY ID DESC LIMIT 50",
        fields: [ 'date', 'value' ]
      }, vars); 
    }
```
In this example the function draws a list of statistics values.
