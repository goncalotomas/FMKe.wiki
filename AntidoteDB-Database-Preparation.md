FMKe has an AntidoteDB driver available. In fact, FMKe was originally designed to evaluate AntidoteDB!

When configured to use the AntidoteDB driver, FMKe does not make many assumptions. In short, the cluster is supposed to be in a stable state and ready to query by the time the FMKe application server boots. To do that, please consult the [official documentation page](https://antidotedb.gitbook.io/documentation/) for AntidoteDB.

Once the cluster is set up (which can include setting up multiple clusters in several datacenters and then connecting them together) then FMKe servers can be spawned.