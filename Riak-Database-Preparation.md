The existing Riak driver for FMKe makes some assumptions on the type of buckets and bucket types available.
To run a full cluster of Riak nodes to which FMKe can connect to, you need to activate the "maps" and "sets" bucket types, which allow us to store different FMKe entities in different bucket types.

Follow the instructions [here](https://github.com/goncalotomas/riak-docker-fmke/blob/master/supervisord.conf#L5) in order to activate the required bucket types.