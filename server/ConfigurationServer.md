<!-- --- title: Server Configuration -->
# Server Configuration

[[_TOC_]]

This page describes server configuration variables that are loaded from configuration files. All of the slave server types have their own configuration files (named "hserver.\<type\>.cfg"). There is a separate configuration file for cache server ("cacheserver.cfg") and there is another one for uniserver mode ("uniserver.cfg"). 

## Slave server configuration file

The Snipe server uses separate configuration file for each defined type of slave servers available. There should always be a game server with type "game" and its configuration will be stored in "hserver.game.cfg" file in the server runtime folder. 

Configuration variable | Default value | Description
---|---|---
Test | 1 | Test option 2.
