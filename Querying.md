# How to query the data?

Data querying is based off of [this blog post.](https://blog.ip2location.com/knowledge-base/importing-ip2location-data-into-redis-and-querying-with-php/) for the all the current supported databases.

In short, you need to convert an IP address to a long, then query via zrevrangebyscore.  Like so:


![](https://user-images.githubusercontent.com/691270/53140126-b8b24b80-35c6-11e9-94ef-b031471d7153.png)

Now we can query Redis using 1746489367 which we got from looking up 8iz.com, which had an IP of 104.25.80.23.
We quickly converted that ip on the cli using PHP:
`echo "<?php echo \"\n\"; echo ip2long('104.25.80.23'); echo \"\n\n\"; ?>" |php`

![](https://user-images.githubusercontent.com/691270/53140134-bea82c80-35c6-11e9-88a7-4355531d0081.png)

As you can see, querying either the IP2Location or the Software77 database yields identical data using:
`zrevrangebyscore DB1 1746489367 1 LIMIT 0 1`