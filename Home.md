# TSCH-sim - a fast TSCH simulator

TSCH-Sim is a TSCH simulator written in modern, modular JavaScript. It supports cross-platform execution using Node.js. Compared with existing alternatives such the OpenWSN 6TiSCH simulator and Cooja, TSCH-Sim has a much better performance, allowing to simulate networks with many thousands of nodes in real time. The simulator allows to use multiple radio propagation models, including models that have been theoretically or experimentally validated. It also includes support for mobile nodes.

## Setting up TSCH-sim

* [README file](https://github.com/edi-riga/tsch-sim/blob/master/README.md)

## Using TSCH-sim

* [Configuration options](Configuration)
* [Web interface](Web-interface)
* [Compatibility with other simulators](Compatibility)

## Scheduling

* [Orchestra](Orchestra)
* [6TiSCH minimal](6tisch-minimal)
* [Leaf and forwarder scheduler](Leaf-and-forwarder-scheduler)

## Routing

* [RPL](RPL)
* [Leaf and forwarder routing](Leaf-and-forwarder-routing)
* [Null routing](Null-routing)

## Link Types

The different link types allow the user of the simulator to use different radio propagation models. 
A radio propagation model, such as the Unit Disk Graph model, is going to automatically add links between nodes that it thinks should be connected. This connectivity graph can be extended by the user, by manually adding links that use the "Fixed" (i.e. user-configured) parameters. A very simple simulation might only use the "Fixed" links.


* [Unit Disk Graph](UDGM)
* [Logistic loss](Logistic-loss)
* [Pister hack](Pister-hack)
* [Fixed](Fixed-link)
* [Trace-based links](Trace-based-simulations)

## Mobility

* [Mobility](Mobility)

## TSCH-sim Internals

* [Node module](Node-module)
* [Network module](Network-module)
* [Logging module](Logging-module)

## Specific Applications

* [Scalability](Scalability)
