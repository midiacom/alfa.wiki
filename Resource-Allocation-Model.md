Every VMS runs inside an edge node. When the VMS is started, the edge node needs to be selected. The selection can be made manually or automatically. The automatic models are called Resource Allocation (RA) Model. In ALFA each RA is created inside a js file place in the folder 

`controller/node/ra/method_name.js`

When a file is placed in this folder automatically, the API will send to the web client the new RA option to be selected. It is similar to the creation of a new Edge Node. You need only to create the edge node, and the web client will be updated.


This is the basic syntax of resource allocation. The example code will return randomly one edge node of the node list.

```js
const ra_random = {
    run: function(payload) {
        return payload.nodes[Math.floor(Math.random()*payload.nodes.length)].ip;
    }
}

module.exports = ra_random 
```
Payload is an object with two fields

1. **nodes**: the list of all nodes that are available AND has the container image of the VMS
2. **params**: all the other parameter that your RA will use you must pass here

The initial method of the RA is the run method, it needs to return, wich was the node selected from the node list received in the payload variable.