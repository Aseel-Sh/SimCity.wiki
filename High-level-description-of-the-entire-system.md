#Home

## Class Diagram

![SimCityUML](uploads/33754114bec9838d85bb202e2bcf627d/SimCityUML.jpg)

## FlowChart

<div align="center">
<img src="uploads/98a51c1613ccdde76f8a5ae5b94cb488/SimCityFlowChart__17_.png" alt="SimCity Flowchart" width="550">
</div>

<div align="center">
  <center><p>For more details on the functions please visit the other pages linked below</p></center>
</div>

# Data Storage and Maintenance

### Grid Representation

We used a  **2D grid of pointers**, which serves as the main data structure for managing all zones. Each cell in this grid is dynamically allocated as a `Cell*`, allowing for specialized implementations tailored to the type of zone represented be it `Commercial`, `Residential`, `Industrial`, or `OtherRegion`. By using pointers, the simulation achieves a level of flexibility that makes it easier to manage the unique properties and behaviors of each zone type.

This design choice offers several advantages. First, it improves efficiency during compile time by avoiding the need to copy large objects whenever updates are made. Instead, only references are passed around, reducing the overall computational overhead. Additionally, this setup enhances performance by minimizing object duplication, particularly for zones with complex attributes or behaviors. Finally, dynamically allocating objects ensures that the system only uses as much memory as needed, avoiding unnecessary waste or over-allocation. These benefits combine to create a scalable and efficient framework for managing zones and their interactions.

Each pointer in the grid corresponds to a specific cell, and its dynamic allocation makes it easy to check for adjacency, update properties, or handle the creation of new cells as the simulation progresses.

## Resource Dependencies

To simulate the growth of zones, the system relies on two key resources: **workers** and **goods**. These resources are stored centrally within the `Region` object, which acts as the hub for resource management and ensures that all zones draw from a consistent pool.

- **Workers** are represented as integers (`int workers`) and signify the available workers within the region.
- **Goods**, also stored as integers (`int goods`), represent goods available within the region.

This centralized design simplifies the process of updating and tracking resources. For example, when a worker takes on a job or goods are consumed for growth, the respective values are directly decremented from the central pool. This avoids the complexity of synchronizing multiple resource pools and makes resource management straightforward and reliable.

Using integers for these values, the system keeps resource management lightweight and computationally efficient. Before any growth operation, the system checks resource availability to ensure enough workers and goods to support the action.

### Environmental Dependencies

The environment plays a significant role in determining whether a zone can grow. Two primary factors influence this:

1. **Powerlines**: A cell's proximity to powerlines is crucial for growth. The system uses the `adjToPowerline` function to check if a given cell is adjacent to a powerline, which is necessary for enabling certain types of development.
2. **Populated Neighbors**: The system also considers the presence of neighboring cells with populations. The `getCountPopulatedAdjCell` function calculates the number of adjacent cells with a population greater than a specified number.

---
## Explore More Pages

For more details about specific functionalities and components of the simulation, visit the following pages::

- [Analysis of the Region and Output](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Analysis-of-the-region-and-Output)
- [Bonus Section](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Bonus-Section)
- [Commercial Zone Functionality](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Commercial-zone-functionality)
- [Industrial Zone Functionality](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Industrial-zone-functionality)
- [Pollution Functionality](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Pollution-functionality)
- [Residential Zone Functionality](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/Residential-zone-functionality)

---

## Helper Functions
### 1. `getAdjacentCells(int x, int y)`

<div align="center">
<img src="uploads/0808af9004e1bf1fc6d92eaf68835279/SimCityFlowChart__11_.png" alt="SimCity Flowchart" width="650">
</div>

- Retrieves all valid neighboring cells around a specific cell.
- Provides the foundation for adjacency-based checks, such as detecting powerlines or counting populated neighbors.

#### **How It Works**

Loops over potential neighbors using offsets (`dx`, `dy`) relative to `(x, y)`.

Conditions ensure only valid ranges are considered:

```cpp
//checks the row above (dx = -1) if x > 0.
//checks the row below (dx = 1) if x < rows - 1.
for (int dx = (x > 0 ? -1 : 0); dx <= (x < rows - 1 ? 1 : 0); dx++) 
```

```cpp
//similarly, checks left (dy = -1) and right (dy = 1).
for (int dy = (y > 0 ? -1 : 0); dy <= (y < grid[x + dx].size() ? 1 : 0); dy++)
```
This skips current cell and calculates new (x, y) of neighbor cell
```cpp
if (dx != 0 || dy != 0) //make sure we don't add the current cell
{
    int newX = x + dx; //calculates the row index of the neighbor
    int newY = y + dy; //calculates the column index of the neighbor
}
```
This Ensures neighbors are since we are using a non-uniform grid:
1. Within grid bounds.
2. Not null.

```cpp
if (newX >= 0 && newX < rows && newY >= 0 && newY < grid[newX].size() && grid[newX][newY] != nullptr){
    adjCells.push_back(grid[newX][newY]);
}
```

### 2. `adjToPowerline(int x, int y)`

<div align="center">
<img src="uploads/26751763b7b509e98a2f99aabf9468ef/SimCityFlowChart__12_.png" alt="SimCity Flowchart" width="400">
</div>

- Checks if a cell is adjacent to any powerline (zoneType `'T'` or `'#'`).

#### How It Works

Uses `getAdjacentCells` to get all valid neighbors.

Loops through the neighbors and checks if any are powerlines:

```cpp
for (const auto& cell : adjCells) {
    if (cell->zoneType == 'T' || cell->zoneType == '#') {
        return true;
    }
}
```

### 3. `getCountPopulatedAdjCell(int x, int y, int population)`

<div align="center">
<img src="uploads/1d5be60d751a60325c1c96480fd1b44d/SimCityFlowChart__13_.png" alt="SimCity Flowchart" width="350">
</div>

- Counts how many neighbors have a population above a specified threshold.

#### How It Works
Uses `getAdjacentCells` to retrieve all valid neighbors.

Counts neighbors with a population greater than or equal to the given threshold:

```cpp
for (const auto& cell : adjCells) {
    if (cell->population >= population) {
        count++;
    }
}
```

### 4. `modifyAvailableGoods(int count)`

<div align="center">
<img src="uploads/ddd0935616e62e975550c89f4982330e/SimCityFlowChart__14_.png" alt="SimCity Flowchart" width="250">
</div>

- Adjusts the number of available goods in the region.
- Ensures that goods never drop below 0 when consumed.

#### **How It Works**
Adds `count` to the total goods. If the result is negative, it resets goods to 0:

```cpp
goods += count;
if (goods < 0) {
    goods = 0; //prevents goods from becoming negative
}
```

### 5. `modifyAvailableWorkers(int count)`

<div align="center">
<img src="uploads/3a07ae7d5de7b7aedb1946f67ebcab97/SimCityFlowChart__15_.png" alt="SimCity Flowchart" width="250">
</div>

- Adjusts the number of available workers in the region.
- Ensures that workers never drop below 0 when consumed.

#### **How It Works**
Adds `count` to the total workers. If the result is negative, it resets workers to 0:

```cpp
workers += count;
if (workers < 0) {
    workers = 0; //prevents workers from becoming negative
}
```

### 6. `getAvailableGoods()` and `getAvailableWorkers()`

<div align="center">
<img src="uploads/058a79f7b4d634558e206ae112142b1c/SimCityFlowChart__16_.png" alt="SimCity Flowchart" width="350">
</div>

- Retrieve the current number of goods or workers available in the region.
- These values are checked during growth conditions to determine if resources are sufficient.

#### **How It Works**
Simply return the current value of goods or workers:

```cpp
int getAvailableGoods() const {
    return goods;
}

int getAvailableWorkers() const {
    return workers;
}
```