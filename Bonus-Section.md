## Purpose of the Component

This component allows users to select and analyze a specific portion of the simulation grid. By focusing on a sub-region, users can simulate growth and study metrics such as population and pollution within a defined area. The sub-region functionality provides a detailed view of how localized areas of the simulation behave over time.

The component supports the creation of a deep copy of the original grid, ensuring that operations on the sub-region do not interfere with the primary simulation. This isolated environment allows for precise control over simulations and metrics while preserving the integrity of the main grid.

## Data Storage and Maintenance

### Cloning the Grid

![SimCityFlowChart__19_](uploads/5da19b4ea67b0b8752b8daca3b3a15af/SimCityFlowChart__19_.png)

To enable the creation of a sub-region, the entire grid is first cloned as a deep copy. This is achieved using the `cloneGrid` function in the `Region` class. The cloned grid replicates each cell from the original grid using the `clone` method, a virtual function in the `Cell` class that ensures the correct derived type of each cell is copied.

The `cloneGrid` function constructs a new 2D vector (`clonedGrid`) with the same dimensions as the original grid. Each cell in the original grid is checked, and if it is not `nullptr`, it is cloned and added to the cloned grid.

```cpp
std::vector<std::vector<Cell*>> Region::cloneGrid() const {
    std::vector<std::vector<Cell*>> clonedGrid(rows, std::vector<Cell*>(cols, nullptr));

    for (int row = 0; row < rows; row++) {
        for (int col = 0; col < cols; col++) {
            if (grid[row][col] != nullptr) {
                clonedGrid[row][col] = grid[row][col]->clone(); //clone individual cells
            }
        }
    }

    return clonedGrid;
}
```
---

### Sub-Region Creation

![SimCityFlowChart__10_](uploads/3bc47929e9e47bf6a5c895809723097a/SimCityFlowChart__10_.png)

After cloning the grid, the user specifies the top-left corner of the desired sub-region. The program validates the coordinates to ensure they fall within the bounds of the grid. This prevents errors caused by out-of-bounds selections.

```cpp
std::cout << "Please select an area:\nTop-left coordinate x: ";
std::cin >> x1;
std::cout << "Top-left coordinate y: ";
std::cin >> y1;
```

This is how the program validates the user’s input to ensure the coordinates are within bounds.

```cpp
while (x1 < 0 || y1 < 0 || x1 >= rows || y1 >= cols) {
    std::cout << "Out of bounds re-select an area:\nTop-left coordinate x: ";
    std::cin >> x1;
    std::cout << "Top-left coordinate y: ";
    std::cin >> y1;
}
```
Once valid coordinates are provided, a new `Region` object is created with dimensions based on the selected area. Each cell within this area is cloned from the cloned grid and transferred to the sub-region. The new sub-region is independent of the main grid, ensuring that any changes made during the simulation of the sub-region remain localized.


```cpp
int newRows = rows - x1;
int newCols = cols - y1;
Region* subRegion = new Region(newRows, newCols);
```

Each cell in the selected area is cloned and transferred to the `subRegion`.

```cpp
for (int i = x1; i < rows; ++i) {
    for (int j = y1; j < cols; ++j) {
        if (clonedGrid[i][j] != nullptr) {
            subRegion->grid[i - x1][j - y1] = clonedGrid[i][j]->clone();
        }
    }
}
```
---
### Cleaning Up Cloned Data

To prevent memory leaks, the cloned grid is cleaned up after the sub-region has been created. Each cloned cell is deleted, ensuring efficient memory management.

```cpp
for (auto& row : clonedGrid) {
    for (auto& cell : row) {
        delete cell; //free memory for each cloned cell
    }
}

```
---

## Functionality

### Simulating and Analyzing the Sub-Region

Once the sub-region is created, its initial state is displayed, showing the population and pollution levels at the start. The simulation then runs on the sub-region using the same logic as the main simulation, allowing users to observe how the selected area evolves over time.

The simulation is initiated using the [runSim](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Analysis-of-the-region-and-Output#1-runsimint-timelimit-int-refreshrate) method, which applies the growth logic for all cells within the sub-region. After the simulation is complete, metrics such as total population and pollution levels are displayed.

```cpp
std::cout << "Initial sub-region state (Time step 0):" << std::endl;
subRegion->printRegion();

subRegion->runSim(timeLimit, refreshRate);

subRegion->printTotalPopulations();
subRegion->printRegionPollution();
```
---

### **Example Flow**

In the main program:
1. The region is loaded and cloned.
2. The user selects an area to analyze.
3. The selected sub-region is simulated, and its data are displayed.

```cpp
region.loadRegion(config.regionFile);
std::vector<std::vector<Cell*>> clonedGrid = region.cloneGrid();

region.selectArea(clonedGrid, config.timeLimit, config.refreshRate);
```

---