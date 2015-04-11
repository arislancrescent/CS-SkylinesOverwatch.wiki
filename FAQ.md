### How can Skylines Overwatch simplify mod creation?

This depends on what your mod needs. Skylines Overwatch watches over your city for active IDs in a few dozen categories, such as residents, seagulls, police cars, etc. If you need to retrieve active IDs in a monitored category, then you won't have to do much more than a simple call to Skylines Overwatch, asking for them. You no longer have to figure out how to get them and how to do it efficiently.

### Do I need Skylines Overwatch?

No, you can implement everything Skylines Overwatch does by yourself. One benefit of open source projects is that you can take what you need, without having to commit to the whole project. If you choose to do that, make sure you check back regularly to see if new optimization measures have been discovered and implemented to keep your version as speedy as possible.

### Why so many animal removing mods?

These are usage samples. They are designed to demonstrate several principles of Skylines Overwatch:

1. Multi-mod efficiency. Skylines Overwatch streamlines active ID querying for mods attaching to it. The performance difference between having one mod attaching to it versus having 10 is negligible. This stands in stark contrast to the traditional approach of each mod implementing its own querying routine. You can test this out by loading one of the animal removers, and then all three of them. See for yourself the performance degradation, or the lack thereof, from piling on two additional mods.

2. Monitor distinction. Skylines Overwatch has two types of monitors: class-based and prefab-based. 

 `Remove Seagulls` and `Remove Cows` demonstrate the first type. You can see in the code how each of them needs to enable different monitors to get the data they need. 

 `Remove Cows` and `Remove Pigs` demonstrate the second type. Cows and pigs are both livestock and fall under the LivestockAI class. Skylines Overwatch distinguishes them through their prefab IDs. Since monitors are on a class level, there are no specific monitors to enable when you are querying for a specific prefab type.