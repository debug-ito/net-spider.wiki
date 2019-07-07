Here is a guide of configuring [JanusGraph](https://janusgraph.org/), an implementation of Tinkerpop Gremlin Server.

## maxParameters: max number of bound variables

If you try to insert FoundNode with a lot of node or link attributes, the request can fail because it contains too many variable bindings. In that case, you have to increase the max number of bound variables.

To do that, edit the config file of Gremlin Server (e.g. gremlin-server.yaml) like the following

```
processors:
  - { className: org.apache.tinkerpop.gremlin.server.op.standard.StandardOpProcessor, config: { maxParameters: 128 }}
```

Pass big enough `maxParameters` field to `StandardOpProcessor`.


## Index of Node ID

TBW
