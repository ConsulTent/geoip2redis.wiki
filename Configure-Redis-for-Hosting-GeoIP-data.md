# GEOIP on Redis

Redis is perhaps the best server for hosting GEOIP data.  Why?
Because Redis 
* stores the data in-memory and GEOIP data is usually small enough for that to work really well.
* is Fast!
* has a well documented, well known, and highly accessible API that's supported everywhere.
* is easily queryable via practically anything.

Why deal with inefficient BIN blobs delivered by providers that have to be queried by your application directly?  Churning through megabytes for every request can bog your application down significantly!

## Configure Redis for optimal GEOIP serving:

Edit /etc/redis.conf and make the following changes.
If your Redis is dedicated to GEOIP, comment out: `maxmemory` otherwise set it to a high number, depending on your database size, and if there will be other data in there...

Set `maxmemory-policy noeviction`, you don't want Redis purging out entries from infrequently queried visitors.

Set:

`activerehashing no`

`timeout 5`

`tcp-backlog 6000`

`save 10800 1`

`rdbcompression yes`

`rdbchecksum yes`


The above options will help your Redis server be highly responsive with many, many users.  We've clocked over 50k QPS with no issues.  It can handle a lot more.