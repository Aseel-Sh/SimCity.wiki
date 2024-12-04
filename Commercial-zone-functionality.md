![SimCityFlowChart](uploads/6ffbbdd4aa80cf0c66425dcbb031a1f9/SimCityFlowChart.jpeg)

## Purpose of the Component
The Commercial component is designed to simulate the growth and development of commercial zones within the simulation. Each commercial cell represents an individual unit within the region, where its position, population, and interaction with shared resources and environmental factors determine its behavior. This component handles the growth logic for commercial cells, ensuring that they evolve over time based on realistic conditions, such as proximity to powerlines and neighboring populated cells.

Commercial cells are initialized with a specific zone type (`'C'`) and are linked to their respective region using a pointer. This connection allows them to access shared resources like available workers and goods, as well as utility functions for checking environmental conditions. By implementing detailed growth rules and maintaining ties to the region, the Commercial component models the progression of commercial zones as they adapt to their surroundings.

In addition to managing growth, the Commercial component includes functionality to duplicate cells through cloning. This feature is valuable for advanced simulation capabilities, such as saving simulation states.

---
## Data Storage and Maintenance

### Commercial Cell Structure

The Commercial component uses the `Commercial` class to represent individual commercial cells. This class inherits from the abstract `Cell` class, which provides a standardized structure for all types of zones. Each commercial cell is initialized with specific attributes that define its behavior and interaction with the simulation grid.

Key attributes of a commercial cell include:
- **Zone Type (`char zoneType`)**: Identifies the type of zone. For commercial cells, this is always set to `'C'`.
- **Position (`int x`, `int y`)**: Specifies the cell’s coordinates within the simulation grid.
- **Population (`int population`)**: Tracks the number of individuals in the cell, starting at `0`. Growth logic depends on this value.
- **Region Pointer (`Region* region`)**: Links the cell to its region, enabling it to access shared resources and utility functions.

The constructor for the `Commercial` class initializes these attributes and ensures the cell is properly associated with its region. This association allows the cell to utilize shared functionality, such as checking for powerline adjacency or retrieving available workers and goods.

### Region and Grid Representation

The `Region` class provides the overarching structure for the simulation and manages the grid where all cells, including commercial cells, are stored. The grid is implemented as a 2D vector of `Cell*`, with each pointer referencing a specific cell. This design allows the simulation to represent different cell types within a unified data structure while maintaining flexibility for cell-specific behaviors.

The region also manages critical shared data:
- **Workers (`int workers`)**: Represents the number of available workers in the region.
- **Goods (`int goods`)**: Represents the number of available goods in the region.

These resources are updated dynamically as cells grow or consume resources. The region provides utility functions like `getAvailableWorkers` and `modifyAvailableGoods` to enable cells to interact with these shared values.

<div align="center">
  <center><p>For more details visit the ["High level description of the entire system"](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/High-level-description-of-the-entire-system) page</p></center>
</div>

### Utility Functions for Environmental Interactions

The `Region` class also includes functions to evaluate environmental conditions, which are critical for commercial cell growth:
- **`adjToPowerline(int x, int y)`**: Determines if a cell is adjacent to a powerline, a necessary condition for growth.
- **`getCountPopulatedAdjCell(int x, int y, int population)`**: Counts the number of neighboring cells with a population greater than or equal to a specified value.

These utility functions allow commercial cells to assess their surroundings and make growth decisions based on the state of nearby cells and infrastructure.

<div align="center">
  <center><p>For more details visit the ["High level description of the entire system"](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/High-level-description-of-the-entire-system) page</p></center>
</div>


---
## Functionality

### Growth Logic

The core functionality of the Commercial component is its `grow` method, which defines the rules for population growth. The growth process is influenced by the cell’s current population, its environment, and the availability of regional resources. Growth occurs in two stages, with specific conditions for each stage:

### From 0 → 1
- **If**: If a cell has a population of 0, and:
  - Is adjacent to a powerline (`zoneType 'T'` or `'#'`).
  - At least 1 worker and 1 good are available.
- **Or**: If a cell has a population of 0, and:
  - Is adjacent to at least one cell with a population of at least 1.
  - At least 1 worker and 1 good are available.
- **Then**:
  - The cell’s population increases by 1 in the next time step.
  - One worker and one good are assigned to the job (resources are decremented).

### From 1 → 2
- **If**: If a cell has a population of 1, and:
  - Is adjacent to at least **two cells** with a population of at least 1.
  - At least 1 worker and 1 good are available.
- **Then**:
  - The cell’s population increases by 1 in the next time step.
  - One worker and one good are assigned to the job (resources are decremented).

### Environmental Interactions and Resource Checks

The `grow` method heavily relies on the region for checking environmental conditions and resource availability. It uses the `adjToPowerline` function to determine if the cell has access to infrastructure and the `getCountPopulatedAdjCell` function to evaluate neighboring activity. Additionally, it calls `getAvailableWorkers` and `getAvailableGoods` to ensure resources are available before increasing the population.



---

### Short Code Example

The method checks if the cell is near a powerline and counts the number of populated adjacent cells and gets the region's current available workers/goods

```cpp
int availableWorkers = region->getAvailableWorkers();
int availableGoods = region->getAvailableGoods();
bool nearPowerline = region->adjToPowerline(x, y);
int nearbyPopulatedCells = region->getCountPopulatedAdjCell(x, y, 1)
```````
This for example is how you can validate whether the cell meets the conditions for population growth.
```cpp
(nearPowerline || nearbyPopulatedCells >= 1) && availableWorkers >= 1 && availableGoods >= 1)
```````
If the conditions are met, the cell’s population is incremented, and the required resources are decremented.
```cpp
population += 1; //increment cell's population
region->modifyAvailableWorkers(-1);  //decrement region's workers
region->modifyAvailableGoods(-1);    //decrement region's goods
```````