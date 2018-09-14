# Industries

An industry is a type of resource pool that generates resources. It may hand off the resources to a wagon.

### Mines

[Halp] A Mine is an Industry where minerals can be extracted from the ground somehow. So that’s neat.


# Wagons

A wagon is a resource pool that has a carrying capacity and a speed. It can travel between locations (industries and markets) on the map (or “map”), and load/unload resources. In a pinch, a Wagon may behave like a Vendor if it is in a location where a Vendor can be (i.e. a market).


# Markets

Markets are a type of resource pool that simulate demand, and based on that demand, they make purchases from any attached Vendors. Oh yeah, and they can attach Vendors.

### Vendors

Vendors are a type of resource pool that attaches to and interacts with a Market (future abstraction: a Buyer), and can give prices to Resources. The player collects Thalers from it _[Halp]_: 

* a) automatically 
* b) by clicking 'collect'
* c) by retrieving the money with a wagon and bringing it Home