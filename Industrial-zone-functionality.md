**Industrial Zone Functionality**

Purpose of the Component
Within the simulation, the Industrial Zone has been designed to mimic the industrial area growth and resource production and pollution dynamics. Each of the industrial cells represents a unit producing goods from the population and impacting its unit of environment through pollution.
Industrial zones play the role of consumer and tie up with the commercial zone in providing them with goods. They also tie up with the residential zones by feeding on the available workers, thus forming a realistic supply-demand relation. Moreover, the pollution emanating from these zones adds onto the complication of affecting Residential areas in terms of growth and liveability.
Industrial cells are initialized with a specific zone type ('I') and are connected to the region through a pointer. This connection allows them to:
Access shared regional resources like available workers and goods.
Interact with nearby cells using utility functions for environmental checks.
By implementing population growth logic, goods distribution to the nearest Commercial zones, and pollution spread mechanics, the Industrial component captures the challenges and benefits of industrial development.

**Data Storage and Maintenance** 

Industrial Cell Structure
The Industrial component uses the Industrial class to represent individual industrial cells. This class inherits from the abstract Cell class, which provides a standardized structure for all zone types. Key attributes of an industrial cell include:
Zone Type (char zoneType):
Identifies the type of zone, always set to 'I' for industrial cells.
Position (int x, int y):
Specifies the cell’s coordinates within the simulation grid.
Population (int population):
Tracks the number of workers in the cell. The population determines the number of goods produced.
Pollution (int pollution):
Represents the pollution level of the cell. Pollution spreads outward from the cell, affecting adjacent zones.
Region Pointer (Region* region):
Links the cell to its region, enabling shared resource access and interaction with neighboring cells.
Constructor: The constructor for the Industrial class initializes these attributes and ensures the cell is properly linked to its region for accessing shared functionality.

**Region and Grid Representation** 

The Region class provides the overall structure for the simulation and manages the 2D grid where all cells, including Industrial zones, are stored. This grid is implemented as a 2D vector of Cell*. The design allows polymorphic behavior for different cell types (Residential, Industrial, etc.).
Key shared resources managed by the Region class:
Workers (int workers):
Represents the number of available workers in the region.
Industrial zones consume workers for population growth.
Goods (int goods):
Represents the number of goods produced by Industrial zones.
Distributed to Commercial zones for their growth.
Utility Functions: The Region class also includes functions that enable Industrial cells to interact with their environment:
adjToPowerline(int x, int y):
Determines if the cell is adjacent to a powerline.
getCountPopulatedAdjCell(int x, int y, int population):
Counts the number of neighboring cells with a specified minimum population.
getAvailableWorkers() and modifyAvailableWorkers(int count):
Allow Industrial cells to consume workers during population growth.
getAvailableGoods() and modifyAvailableGoods(int count):
Manage the goods produced and consumed across the simulation.

<div align="center">
  <center><p>For more details visit the <a href="https://github.com/Aseel-Sh/SimCity/wiki/High-level-description-of-the-entire-system">High level description of the entire system</a> page</p></center>
</div>

**Functionality** 

Growth Logic
The primary functionality of the Industrial component is its grow() method, which governs population growth based on regional conditions. Growth is influenced by:
Proximity to powerlines.
The number of nearby populated cells.
Availability of workers in the region.
Each growth step:
Increases the population of the Industrial cell.
Consumes 2 workers from the region.
Produces goods proportional to the new population.
Conditions for Growth:
Population 0 → 1:
Adjacent to a powerline or at least one populated cell.
At least 2 workers are available.
Population 1 → 2:
At least 2 neighboring cells with a population of 1 or more.
At least 2 workers are available. 

`void Industrial::grow() {
    bool nearPowerline = region->adjToPowerline(x, y);
    int availableWorkers = region->getAvailableWorkers();

    if (this->population == 0 && (nearPowerline || region->getCountPopulatedAdjCell(x, y, 0) >= 1) && availableWorkers >= 2) {
        this->population++;
        region->modifyAvailableWorkers(-2);
    }

    // Generate goods based on population
    region->modifyAvailableGoods(this->population);
}
`


**Goods Distribution** 

Industrial cells distribute goods to the nearest Commercial zone using a Breadth-First Search (BFS) approach. This ensures that goods are allocated to the closest zones first.
Logic:
Start BFS from the Industrial cell's position.
Search for the nearest Commercial cell.
Allocate one unit of goods to the Commercial cell, increasing its population.
Repeat until goods are exhausted or no eligible Commercial zones are found.


**Pollution Spread** 

Industrial zones generate pollution equal to their population. This pollution spreads outward, decreasing in intensity with distance.
Logic:
Initialize pollution with the Industrial cell’s population.
Spread pollution to adjacent cells using BFS.
Reduce pollution by 1 for each layer.


**Conclusion** 

The Industrial component supports the city’s growth by:
Generating goods for Commercial zones.
Introducing pollution that impacts nearby cells.
Modeling resource dependencies between zones.
For more details, visit the "High-Level Description of the Entire System".