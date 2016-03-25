**Component**

We have defined a common denominator between objects that we are able to add to a map.

Currently we have two types of components:

* Road
* Intersection

Lanes are embeded in roads and vehicles are objects that work on top of a map. The same for traffic lights that work on top of an intersection. Likely as the Coordinate, the components are used widely in the whole system.

```Java
if(component instanceof Intersection) 
    {
    	...
    }
    
    else if(component instanceof Road) 
    {
    	...        
    }
```

**Road**

A road is a container for 1 or more lanes, It has a start point and an end point


![Road](https://raw.githubusercontent.com/violetavk/LondonSW_trafficsimulator/master/resources/RoadBackground.png)

**Lane**

> In the context of traffic control, a lane is part of a carriageway (roadway) that is designated for use by a single line of vehicles, to control and guide drivers and reduce traffic conflicts. [Source](https://en.wikipedia.org/wiki/Lane)

![Lanes](https://raw.githubusercontent.com/violetavk/LondonSW_trafficsimulator/master/resources/RoadBackgroundEW.png)