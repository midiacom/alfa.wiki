Every VMS runs inside an edge node. When the vms is started the edge node need to be selected. The selection can be done manually or automatically. The automatic models are called Resource Allocation (RA) Model. In ALFA each RA is created inside a js file place in the folder 

`controller/node/ra/method_name.js`

When a file is places in this folder automatically the API will send to the web client the new RA option to be select. It is similar to the adiction of a new Edge Node. You need only to create the edge node and the web client will be update.


This is the basic syntax of a resource allocation.

```js
const manual = {
    run: function(payload) {
        return payload.nodes[Math.floor(Math.random()*payload.nodes.length)].ip;
    }
}

module.exports = manual
```
Payload is a object with two fields

1. nodes: the list of all nodes that are available AND has the container image of the VMS
2. params: all the other parameter that your RA will use you must pass here

