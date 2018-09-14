# Purpose

The idea here is to create an example of how a feature can be created in low-resolution, and then eventually made more sophisticated. This is by no means a pitch for how mines _should_ be-- Rather, it's an approach for how they can be implemented and improved incrementally.

# Interaction with the rest of the game

The mine converts player effort into resources. The resources populate a Resource Pool. Other stuff (wagons) interact with the Resource Pool.

_How_ the mine populates the Resource Pool is up to the developer(s) working on mines. It may change frequently and dramatically, but the rest of the game interacts with it the same way: Through the Resource Pool.

# Phases

* Click a button to mine the resource. There is only one button and only one resource.
* Click a button to mine a resource. Change the resource with a dropdown.
* Click a button n times to break the ground underneath your character. When you do so, the "depth" counter increments by 1 and you get some resources.
* The deeper you go, the harder the rocks are to break (the more clicks they take). Now you can upgrade your pick.
* The deeper you go, the more valuable the resources you get are; You can also opt to mine laterally instead.
* Same as before, but the mine is represented on a graphical map.
* The player uses the arrow keys to run around the map, and can dig tunnels in arbitrary directions.
* The mine sometimes contains enemies to defeat, and bonus treasure to collect. It's basically Dig-Dug now.

# Conclusion

The point here is not to plan out each of these phases in advance, as they're laid out here-- It's quite the opposite. The intent is to plan a low-res version, implement it, and then enhance it incrementally in whatever way seems interesting at the time. 

In that way, the bulleted list above better represents a _history_ of versions, rather than a _roadmap_.

Hope that's maybe helpful to someone.