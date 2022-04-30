## There be dragons! 

Format autodetection is currently experimental, and will not work in the way you think it will.  It's goal is to auto-detect the DB or ASN format of ip2location data.

It currently isn't tested, nor reliable.  It will certainly do **bad things** when used with *maxmind* format for example (it will override -i and set DB0).

### DO NOT USE IN PRODUCTION