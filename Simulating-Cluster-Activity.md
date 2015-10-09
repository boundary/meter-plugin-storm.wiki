## Install the truesightpulse-vagrant-storm environment:

First setup an environment a testing Storm cluster with:

```sh
$ git clone http://github.com/boundary/truesightpulse-vagrant-storm
$ cd truesightpulse-vargrant-storm
$ API_TOKEN=<your_api_token> vagrant up ubuntu-14.04
```
## Uploading a demo topology to generate some metric data

### Download the [apache-storm-0.9.3.tar.gz](http://mirrors.nxnethosting.com/apache/storm/apache-storm-0.9.3/apache-storm-0.9.3.tar.gz) binary package;
```
$ wget http://mirrors.nxnethosting.com/apache/storm/apache-storm-0.9.3/apache-storm-0.9.3.tar.gz
```

### Extract the tar
```
$ tar -zxf apache-storm-0.9.3.tar.gz
$ cd apache-storm-0.9.3/
```
### Upload a some topology to Storm

```
$ bin/storm jar \
  examples/storm-starter/storm-starter-topologies-0.9.3.jar \
  storm.starter.WordCountTopology \
  word-count-topology \
  -c nimbus.host=localhost

$ bin/storm jar \
  examples/storm-starter/storm-starter-topologies-0.9.3.jar \
  storm.starter.ExclamationTopology \
  exclamation-topology \
  -c nimbus.host=localhost \

$ bin/storm jar \
  examples/storm-starter/storm-starter-topologies-0.9.3.jar \
  storm.starter.ReachTopology \
  reach-topology \
  -c nimbus.host=localhost \
```