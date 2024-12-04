## Purpose of the Component

The Region Simulation component focuses on analyzing the evolution of a simulated grid, representing various zones such as Residential, Commercial, and Industrial. It manages the simulation's progression over time, tracks changes in population and pollution, and provides detailed outputs for user-defined intervals. This component is central to understanding how individual zones interact with environmental conditions and shared resources, as well as analyzing key metrics such as total population and pollution levels.

By providing functions to simulate changes (`runSim`) and analyze outputs (`printTotalPopulations`, `printRegionPollution`, and `printRegion`), this component facilitates in-depth evaluation of the grid's behavior. The simulation halts when either a time limit is reached or the region stabilizes, meaning no changes occur for two consecutive steps. Detailed outputs are provided at regular intervals, ensuring users can track the simulation's progress in real time.

---

## Data Structures Used for Outputs

### Grid Representation

The simulation relies on a **2D grid of pointers** (`std::vector<std::vector<Cell*>>`) to represent the region.

<div align="center">
  <center><p>For more details visit the ["High level description of the entire system"](https://csegitlab.engineering.unt.edu/csce-2110/fall/fa-2024/section-551/team-5/simcity/-/wikis/High-level-description-of-the-entire-system) page</p></center>
</div>

This grid is the primary data structure used for:
- **Population Totals**: Summing up the populations of different zone types (`Residential`, `Commercial`, `Industrial`).
- **Pollution Levels**: Tracking pollution values for each cell.
- **Visualization**: Generating a visual representation of the grid's state.

These properties allow for efficient computation and presentation of the region's metrics.


## How It Works
### 1. `runSim(int timeLimit, int refreshRate)`

![runSim()](uploads/903ed1c05a677a26d45bc69730105f80/Screenshot_2024-11-29_221131.png)

The `runSim` function is central to the simulation process. It iterates over the grid of cells, invoking growth logic specific to each zone type and tracking changes in the region's population and state. The function also outputs the current state of the grid and available resources at regular intervals (`refreshRate`) while ensuring the simulation halts under defined stopping conditions.


1. **Initializing Timers and Counters**  
   The simulation begins by setting two key variables:
   - `timeStep` tracks the progression of the simulation, ensuring it doesn't exceed the specified `timeLimit`.
   - `noChangesCount` monitors consecutive steps with no changes, which is used to determine 
    stabilization. If the region stabilizes (i.e., no changes occur for two consecutive steps), the 
    simulation stops.

   ```cpp
   int timeStep = 0;
   int noChangesCount = 0;
   ```

2. **Simulating Each Time Step**  
   At each step, the function iterates through the grid. It checks every cell, invoking its `grow` method 
   to apply growth logic specific to its zone type. The function compares the cell's initial and updated 
   population to detect changes.

   ```cpp
   for (auto& row : grid) {
       for (auto& cell : row) {
           if (cell != nullptr) {
               int initPopulation = cell->population;
               cell->grow();
               if (cell->population != initPopulation) {
                   changed = true;
                   timeStep++;
   ```

   If growth occurs, the `changed` flag is set to `true`, indicating that the region is still evolving. 
   This ensures that the function continues to simulate further steps.

3. **Outputting the Region's State at Regular Intervals**  
   At user-defined intervals (`refreshRate`), the function outputs the current state of the grid and the 
   remaining resources (`workers` and `goods`). These outputs provide real-time insights into the 
   simulation's progression and help users monitor key metrics such as population growth and resource 
   consumption.

   ```cpp
   if (timeStep % refreshRate == 0) {
       std::cout << "Time step " << timeStep << ":" << std::endl;
       printRegion();
       std::cout << "Available Workers: " << getAvailableWorkers() << std::endl;
       std::cout << "Available Goods: " << getAvailableGoods() << std::endl << std::endl;

       if (timeStep >= timeLimit) {
           return;
       }
   }
   ```

4. **Tracking Changes Across Steps**  
   The function evaluates whether any cells experienced growth during the current time step. If no changes 
   are detected, the `noChangesCount` is incremented. When this count reaches `2`, the simulation halts, 
   indicating that the region has stabilized. If changes occur, the count is reset to `0`.

   ```cpp
   if (!changed) {
       noChangesCount++;
   } else {
       noChangesCount = 0;
   }
   ```

5. **Defining Stop Conditions**  
   The simulation stops when either the `timeLimit` is reached or the grid stabilizes

---

### 2. `printTotalPopulations()`

![printTotalPopulations](uploads/c66a31dc17d5a409abc1231052863995/Screenshot_2024-11-29_222925.png)

This function provides a detailed breakdown of the region's population by zone type (`Residential`, `Commercial`, and `Industrial`). It calculates the total population for each type and outputs the results, offering a clear snapshot of the region's demographic distribution.


1. **Iterating Through the Grid**  
   The function loops through each row in the grid, evaluating every cell. Using `dynamic_cast`, it 
   identifies the specific type of each cell and adds its population to the corresponding total.

   ```cpp
   int totalRes = 0, totalCom = 0, totalInd = 0;

   for (auto& row : grid) {
       for (auto& cell : row) {
           if (cell != nullptr) {
               if (dynamic_cast<Residential*>(cell)) {
                   totalRes += cell->population;
               } else if (dynamic_cast<Commercial*>(cell)) {
                   totalCom += cell->population;
               } else if (dynamic_cast<Industrial*>(cell)) {
                   totalInd += cell->population;
               }
           }
       }
   }
   ```

   This approach ensures that each cell contributes accurately to the population totals of its respective 
   zone type.

2. **Outputting the Results**  
   After calculating the totals, the function prints them, allowing users to analyze how populations are 
   distributed across the region.

   ```cpp
   std::cout << "Residential Population: " << totalRes << std::endl;
   std::cout << "Commercial Population: " << totalCom << std::endl;
   std::cout << "Industrial Population: " << totalInd << std::endl;
   ```

---

### 3. `printRegionPollution()`

![SimCityFlowChart__5_](uploads/34af88df18233ba2d4579b9a0b7f9713/SimCityFlowChart__5_.png)

The `printRegionPollution` function evaluates and displays the environmental impact of the simulation by outputting pollution levels for each cell. It also calculates the total pollution across the region, providing a key metric for assessing the sustainability of growth.


1. **Iterating Through the Grid**  
   The function processes each row in the grid, analyzing every cell. For each non-null cell, it appends 
   pollution values to the output if the cell's pollution level is greater than zero. Empty spaces are 
   printed for null cells to maintain proper formatting.

   ```cpp
   for (const auto& row : grid) {
       for (const auto& cell : row) {
           if (cell != nullptr) {
               //process valid cells
           } else {
               std::cout << std::setw(cellWidth) << " "; //print empty space for formatting
           }
       }
       std::cout << std::endl; //move to the next row
   }
   ```

2. **Displaying Cell Information**  
   For valid cells:
   - If the cell has a population greater than 0, the population is printed.
   - If the cell's population is 0, its zone type is printed instead.

   ```cpp
   if (cell->population > 0) {
       std::cout << std::setw(cellWidth - 3) << cell->population; //print population
   } else {
       std::cout << std::setw(cellWidth - 3) << cell->zoneType; //print zone type
   }
   ```

   **Explanation of `cellWidth` and `setw(cellWidth - 3)`**:
   - `cellWidth`: Determines the total width allocated for each cell when printing. It ensures consistent spacing between cells in the grid, creating a uniform and readable layout.
   - `setw(cellWidth - 3)`: Allocates slightly less space than the full cell width to leave room for appending additional details, such as pollution levels.

   **Example**:  
   If `cellWidth = 6`:
   - A population value of `2` would occupy a width of 3 characters.
   - The remaining space is used to display the pollution value, e.g., `"(5)"`, resulting in the output:  
    `  2  (5)`


<div align="center">
  <center><p<em>Adding this is important to ensure that the grid's output is readable and comprehensible.</em>
</p></center>
</div>


3. **Displaying Pollution Levels**  
   If the cell has pollution (`pollution > 0`), the pollution value is appended in parentheses after the population or zone type. This allows users to see both the environmental and demographic information for each cell.

   ```cpp
   if (cell->pollution > 0) {
       std::cout << "(" << cell->pollution << ")";
       totalPollution += cell->pollution; //add to total pollution
   } else {
       std::cout << "   "; //print spaces for alignment
   }
   ```

4. **Calculating Total Pollution**  
   At the end of the grid, the cumulative pollution across all cells is calculated and printed as a 
   summary of the environmental impact.

   ```cpp
   std::cout << "Total Pollution: " << totalPollution << std::endl;
   ```

#### **Example Output**
Below is an example of how the grid might appear when pollution values are included:

```
  I  (1)      2  (2)       -             
  I  (1)      I  (1)       -               
  I           I            -    
  -           -            -         
      
Total Pollution: 5
```

---

### 4. `printRegion()`

![SimCityFlowChart__18_](uploads/a3f9a91b129e27b41cfa9c6afb80fe20/SimCityFlowChart__18_.png)

The `printRegion` function generates a visual representation of the grid, displaying either the population of populated cells or the zone type for unpopulated cells. 

1. **Iterating Through the Grid**  
   The function processes each row in the grid, looping through every cell. For each cell:
   - If the cell is not `nullptr`, it checks whether the cell is populated.
   - If the cell has a population greater than 0, it outputs the population value.
   - If the cell's population is 0, it outputs the zone type (`zoneType`).
   - For `nullptr` cells, empty spaces are printed to maintain grid alignment.

   ```cpp
   for (const auto& row : grid) {
       for (const auto& cell : row) {
           if (cell != nullptr) {
               if (cell->population > 0) {
                   std::cout << cell->population << " "; //print population
               } else {
                   std::cout << cell->zoneType << " "; //print zone type
               }
           } else {
               std::cout << "  "; //print empty space for null cells
           }
       }
       std::cout << '\n'; //move to the next row
   }
   ```


2. **Example of Grid Output**  
   Below is a potential example of the grid's visual output:

   ```
   R  2   -   I  1       
   R  R   -   I  I      
   -  -   #   -  -        
   ```

   - `R`, `I`, and `C` represent Residential, Industrial, and Commercial zones, respectively.
   - Populated cells display their population value (e.g., `2`, `1`, `3`).
   - Roads are represented by `-`, Powerlines are represented by `#` or `T`, Powerplants are represented 
     by 'P', while unpopulated zones display their zone type.


---

## Example Flow in Main

The following example shows how the functions interact in the main program:

```cpp
std::cout << "Initial region state Time step 0:" << '\n';
region.printRegion();

region.runSim(config.timeLimit, config.refreshRate);

region.printTotalPopulations();
region.printRegionPollution();
```