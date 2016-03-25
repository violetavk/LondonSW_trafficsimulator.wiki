**Coordinates**

Our basic unit for positioning is a Coordinate which is a two dimension cartesian coordinate system location denoted by *``*X** and **Y** positions, for the former an horizontal point in the x axis and for the latter a vertical point in the y axis, This class is used within the whole system in many other clases like road and lane for the start points and end points. It is also used for the intersection and vehicle position.

The most important features for the Coordinate class besides the getter and setters for the **X** and **Y** positions were the overloading of the equal operator to enable Coordinate comparissons, addition and substraction methods and the capability to add a step to a position regarding the cardinal direction.