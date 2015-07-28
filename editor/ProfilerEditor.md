# Profiler

## Overview

The Snipe core provides some low-level real-time statistics to the editor. The amount of that information can be increased by turning on the in-engine profiler. It will calculate time spent processing client requests on all slave servers and cache server and executing SQL queries. It also provides information regarging network traffic, asynchronous worker and message serializer components.

There are three distinct pages of profiler information: the main page with cache server information and profiler controls, the slave server information page and the data blocks cache information page.

## Main page

On top of the main page you can see the links to profiler controls (start/stop and reset), a list of connected slave servers and a link to data blocks information page. Below that there is the following information:

 * Slave server thread statistics, total and with the list of requests made from these slave servers, time spent working on it, min/avg/max time spent per single request of this type and percentage of total time spent. Some of the tags have "callPost" suffix added. This means some work was done in the `CacheServer.callPost()` method after that request.
 * Asynchronous worker statistics. Each request routed into the asynchronous worker is tagged and measured. At the very least user registration goes through it.
 * Network traffic statistics. This only concerns server to server or server to editor traffic.
 * Database statistics. Each SQL query made into the database is stripped of unique identifiers and the like and the time spent executing it is measured. Though the cache server has a pool of database connections, they are considered one connection for the purpose of statistics gathering. There are also separate connections for data blocks cache manager and asynchronous worker. These are counted separately.

Note the last field in all of the tables: "--- the rest ---". Each potential table row that takes less than one percent of total is summed into this row. 

## Slave server page

When you click a link to the specific slave server on the main page, you will go to a page that has statistics collected on that server. That information includes:

 * Table of network threads for receiving client messages with the amount of open sockets on each of them. Below is the amount of these threads and total amount of sockets.
 * Client responce sender information. That includes number of messages to send in the queue, total amount of messages added to the queue, amount of unsent messages (due to client disconnecting or network problems), amount of attempts to send messages.
 * Server configuration file contents.
 * Main thread profiler information. Each row in the table corresponds to a client message handled in the main thread. That also includes server notifications handling (with "onCacheNotify" prefix).
 * Time spent sending and receiving cache server requests. Since all of these are synchronized and ran in main thread, the time spent will be a subset of previous table.
 * Network traffic information. That includes only the traffic sent from this slave server to the clients. There are two parts of that table. The first one calculates the uncompressed traffic, the second one is for compressed.
 * Message serializer information. That includes a row for every serializer thread that shows how much time was spent serializing and compressing client responces.
 * Detailed information for sending and receiving data through the cache connection.

## Data blocks cache page

This page holds real-time statistics for data blocks cache. You do not need to start the profiler to see it. There is a table for each type of blocks containing the various data blocks statistics variables.
