= Shard-Query 2.5 Manual =

Shard-Query is a MPP (massively parallel processing) query engine implemented with PHP and Gearman.It is primarily designed to run queries over partitioned or <A href="http://en.wikipedia.org/wiki/Shard_%28database_architecture%29">sharded data sets</a>.Shard-Query is targeted mainly at big data problems, and OLAP queries in general.

== Concepts ==

=== Transactions ===
Shard-Query behaves like READ-COMMITTED with respect to each query.  Multi-statement transactions are not supported.  XA transactions are not supported either.  Shard-Query behaves as if auto-commit is in effect.

=== What types of schema work best with Shard-Query ===
Shard-Query works best with data marts utilizing a star schema.  Shard-Query also works well with schema that feature large tables, such as machine generated logs or sensor data.  The thing to keep in mind when creating a schema for Shard-Query is the shard column, or "shard key".  This is the column in your data set that is used to divide the data over individual shards.  The shard key must be present in every table you want to shard.

== Requirements ==
* At least one server for data storage
* A database schema for storing the Shard-Query configuration 
* MySQL 5.1+ 
* Apache
* PHP, PEAR
* gearmand (get it from epel, or compile from gearman.org)
* cron (for automatic gearman management)
* php-mbstring, php-mysql

<hr>

= Sharding Support = 
Shard-Query is designed to work with a <A href="http://en.wikipedia.org/wiki/Shard_%28database_architecture%29">sharded</a> data set.  Shard-Query is designed to make a group of shards behave as one virtual database server, even for complex queries.

Shard-Query includes two shard "mappers", described below.

== Hash mapper ==
Hash based sharding features very fast row to shard lookups (this is called mapping) because no network round trip is required to calculate the lookup.  The downsides are significant though, because the number of shards is fixed.  This can easily lead to data distribution issues unless you are sure that the shard key will evenly distribute at all times.

[http://shard-query.googlecode.com/svn/trunk/doc/hash_mapper.png]

== Directory mapper ==
Directory based sharding uses a database table on a directory database server to map rows to shards.  This can make the system scale more easily, as it allows rows to be migrated between shards.  In addition, the number of shards is not fixed and can be easily grown.  Directory mapping can be a problem if the directory must be very large.  Directory mapping is slower than hash mapping because a round trip and database lookups must be performed.  When examining more than trivial amounts of data, the overhead is negligible.

[http://shard-query.googlecode.com/svn/trunk/doc/directory_mapper.png]

== Automatic Sharding ==
== Tables ==
=== Sharded Tables ===
When setting up Shard-Query, a "shard key" is selected.  This column, when present in a row, identifies the table as being "sharded".  This means that the data in the table will depend on the value of the "shard key" column in each row.  No single server will have an entire copy of a sharded table.  Because the "shard key" is used to determine on which server the row is stored, rows in different tables that shared the same "shard key" value will be stored on the same server.  This means that you can join tables together that are sharded, as long as you included the shard key in the join.

=== Un-Sharded Tables ===
Shard-Query supports un-sharded tables.  Un-sharded tables are tables which do not contain the "shard key".  Insertions into un-sharded tables go to all shards.  When a query does not reference any sharded tables, then the query is sent to only a single shard to prevent duplication of data.

== SQL handling ==
=== SELECT queries ===
Shard-Query uses one of the above mappers in order to determine to which shards a query should be sent based on the WHERE clause used in the query.It may be possible to reduce the number of shards to which to send a query when the WHERE clause includes a condition on the shard column.

Shard-Query automatically rewrites queries so that they return proper results when the query is executed over multiple shards.For example, when the COUNT aggregate function is used, it is executed as the SUM of the COUNT from each of the queried shards.Shard-Query elects a 'coordinator node' for each SELECT query, which is used for aggregating the results.

=== INSERT and loading ===
When loading data or inserting rows, Shard-Query examines the data being inserted and sends the row to the appropriate shard.  The loader is massively parallel and will load delimited files in chunks in parallel.

=== DDL and other statements ===
All SQL except SELECT and INSERT is sent to all shards.

= Built-In tools =
Shard-Query includes
== Command-line tools ==
* bin/run_query - tool to run queries.use php ./run_query --help.This is the tool you should look at to see how to integrate Shard-Query in your own app.

* loader- tool to load (or pre-split) flat files for sharded loading.

== REST UI ==
The REST UI is installed in /usr/share/shard-query/ui by default.

You can reach the UI by visiting the url: `http://your_server/shard_query`

The default username is: user and the password is mpp

== MySQL proxy ==
There is a transparent proxy LUA script in the proxy/ directory.  You must update the LUA script and place the name of the virtual schema inside.  (it defaults to 'default')

You must install the Gearman UDF into the server which you run the proxy against (usually the directory server).  You must set up the gearman UDF with gearman_set_servers() before running the proxy.