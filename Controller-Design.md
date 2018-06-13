# Control System Overview 

The sailboat has two main modes of operation: Manual Mode and Autonomous Mode. Within autonomous mode, two different modes are implemented, which are waypoint tracking and wind optimization mode. To demonstrate the autonomous capability of the sailboat, waypoint tracking is chosen. To have the sailboat harvest the wind energy most efficiently, a wind optimization mode is developed.

In waypoint tracking, locations that are approximately 20 meters away from each other are pre-determined visually on Google Earth Pro. Locations are chosen in such a way that the sailboat will loop over and over again after hitting all the waypoints.

The goal of the autonomous wind optimization mode is to maximize the boat speed with the purpose of harvesting wind energy in a specific area. After specifying a preset origin and specified radius, the boat will travel in a “bowtie” path, going 45 degrees against the wind, 0 degrees with the wind, -45 degrees against the wind, and, finally, 0 degrees with the wind to complete one circuit.

## Waypoint Tracking
Below is an image of the waypoints specified. This is a map of Lake Spafford, located in Davis, CA. 

![](https://github.com/ucdsailboat/autonomous-sailboat/blob/master/Photos/waypoints.PNG)

Below is our waypoint tracking diagram

![](https://github.com/ucdsailboat/autonomous-sailboat/blob/master/Photos/waypoint%20tracking.PNG)

## Wind Optimization
This figure depicts the proposed path that the sailboat will travel

![](https://github.com/ucdsailboat/autonomous-sailboat/blob/master/Photos/WOphoto.PNG)

The control flow diagram is depicted below

![](https://github.com/ucdsailboat/autonomous-sailboat/blob/master/Photos/WO.PNG)