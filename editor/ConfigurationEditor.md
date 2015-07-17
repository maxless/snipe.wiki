# Editor Configuration

## Overview

This page describes editor configuration variables loaded from configuration file. The configuration file for the editor is located in "cfg/hweb.cfg"

Note that configuration file access should be disabled from outside.

## Configuration file

Configuration variable | Description
---|---
database.host | Database host.
database.lang | Language for database strings in tables that should be localized.
database.name | Database name.
database.password | Database password.
database.port | Database port.
database.user | Database user.
files.location | Location of static web files, images, etc. All `snipe.edit.HTML` class methods will use that to generate web page.
project | Project name. Will be displayed on top of the web page.
server.host | Cache server host.
server.isProduction | If enabled, editor will be marked as being on the production server, disabling parts of functionality. Server status is displayed on top of the web page.
server.port | Cache server port.

The `database.lang` configuration variable is described fully in [[Editor Localization |LocalizationEditor]] article.
