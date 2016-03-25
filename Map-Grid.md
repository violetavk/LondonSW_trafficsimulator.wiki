**Map Grid**

The map grid is the underlying structure of our Map. It is a 2D Array of the class Components which has embeded a Road, Intersection or an Empty Cell. The map grid has a width and height which represents the size of the map. One of the most important functionalities is to add a Component to the grid which in this case adds an Intersection or a Road.

``` java

public boolean addComponent(Component c) 
    {
        if(c instanceof Intersection) {
            ...
        }
        else if(c instanceof Road) {
            ...
    	}
    }