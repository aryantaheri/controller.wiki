# Intro
Creating virtual network flavors using a combination of meter, queue, path length, link costs, etc. Simply delivering QoS for tenant's networks.
Strategy: core QoS strategies which can be none, meter, queue, meter_queue
ExecType: c: performing measurement for networks with different classes concurrently or no {true,false}
	  i: performing measurement for instances in a network concurrently or no {true,false}
Classes: network flavors
Protocols: OpenFlow1.3, OVSDB


[Code]
My contribution LoC: 8975+1638=10613

ODL controller: 
https://github.com/aryantaheri/controller

Path calc: 
https://github.com/aryantaheri/controller/tree/master/opendaylight/routing/yenkshortestpaths

Differentiated forwarding: 
https://github.com/aryantaheri/controller/tree/master/opendaylight/samples/differentiatedforwarding

Topology:
https://github.com/aryantaheri/miniexp

Processing and Plotting:


[Evaluation]
Setup: 5 physical node, 1 whitebox, Fat-tree topology with k-port switches, 5k^2/4+4 virtual switches
http://www.ux.uis.no/~aryan/docs/dc/vnet-flavor/Summary1.pdf
http://www.ux.uis.no/~aryan/docs/dc/vnet-flavor/Summary2.eps

[Paper]
- Early draft, don't expect much
http://www.ux.uis.no/~aryan/docs/dc/vnet-flavor/vnet-flavours.pdf