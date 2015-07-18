## Cassandra CLI
```
docker run -i -t --net=host --entrypoint=/usr/bin/cqlsh \
  spotify/cassandra cassandra-dcos-node.cassandra.dcos.mesos 9160
```