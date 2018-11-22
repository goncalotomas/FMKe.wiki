Here are the instructions to run the FMKe benchmark.

Software you will need:
- [Erlang 21](http://erlang.org/downloads)
- [rebar3](http://www.rebar3.org)
- R (programming language, for generating pretty graphs in the end)
- FMKe application server (this repository)
- [fmke_populator](https://github.com/goncalotomas/fmke_populator)
- [fmke_client](https://github.com/goncalotomas/fmke_client)

To compare the results of multiple databases you can follow these steps:
1. Deploy your database instances using a specific configuration (e.g. geo-distributed, single cluster, etc)
1. [FMKe application server]: configure `config/fmke.config` too look something like [this](https://gist.github.com/goncalotomas/2460a6f44d43b1918662bf9dd8f5a015), changing the port numbers or the IP addresses according to your deployment
1. [FMKe application server]: Run `rebar3 shell --name fmke@127.0.0.1` on a terminal, this will run the FMKe application server
1. Compile [fmke_populator](https://github.com/goncalotomas/fmke_populator), it will serve to populate the database through the FMKe server before the benchmark.
1. [fmke_populator]: Run `./_build/default/bin/fmke_populator fmke@127.0.0.1`. It might take a few minutes but it will populate your Redis cluster through the already running FMKe application server.
1. Compile [fmke_client](https://github.com/goncalotomas/fmke_client). This is the part of the benchmark that will now generate load and measure the performance of the database. If you are running the setup in localhost with the fmke.config file I provided, you don't need to change the configuration.
1. [fmke_client]: Run `./_build/default/bin/lasp_bench fmke_client.config`. This will start the benchmark and will keep going for 20 minutes (configurable in `config/fmke_client.config`). After it is done, you can use `make results` and that will run an R script that will generate graphs from the benchmark that you just run. Give this file an appropriate name so that you don't forget which configuration was used to generate those results.
1. [fmke_client]: Repeat the above steps for any supported database that you want to compare your version of Redis with (or even a vanilla version of Redis Cluster!).

Once you're able to do these tests, you can distribute the components through different machines and the only thing you'll need to change are some configuration files.

Please let me know if you have any issues going through these steps!