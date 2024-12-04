**Pollution Functionality**

Purpose of the Component
The Pollution Functionality models the spread of pollution originating from Industrial Zones across the simulation grid. Pollution impacts the growth of nearby cells, particularly Residential Zones, by decreasing their livability and growth potential.
Each Industrial cell generates pollution proportional to its population, which then spreads outward in all directions, decreasing in intensity with distance. This component ensures that the environmental consequences of industrial activity are realistically simulated, creating a balance between economic growth and urban livability.

**Data Storage and Maintenance** 

Pollution Representation
Pollution is stored as an attribute within the Cell class for every cell in the grid:
pollution (int):
Represents the pollution level of a cell.
Initialized to 0 for all cells.
Updated dynamically during the simulation based on nearby industrial activity.
Region Grid
The grid structure managed by the Region class stores all cells, including their pollution levels. Pollution is spread using a Breadth-First Search (BFS) approach to ensure efficient propagation across the grid.
Grid Implementation:
2D Vector of Cell*:
Each cell is represented as a pointer to a polymorphic object (Residential, Industrial, etc.).
Enables pollution values to be updated for any cell type.
Utility Functions: The Region class provides the following functions for managing pollution:
getCell(int x, int y):
Retrieves a cell at the specified coordinates.
getRows() and getCols():
Provide the grid dimensions to ensure pollution does not spread out of bounds.

**Functionality** 

Core Logic
Pollution originates from Industrial cells, with the initial pollution value equal to the cell’s population. Pollution spreads outward to all adjacent cells, decreasing by 1 for each step away from the source. The process continues until the pollution value reaches 0.
Pollution Spread
Pollution is propagated using a BFS algorithm, ensuring that each layer of cells is processed sequentially. This approach ensures that pollution decreases correctly as it moves further from the source.
Steps:
Initialization:
Start from the Industrial cell’s position with an initial pollution value equal to its population.
Add the starting cell and its pollution value to a queue.
Propagation:
For each cell in the queue:
Update its pollution level if the new value is higher than the existing value.
Add its neighbors to the queue with a pollution value decreased by 1.
Termination:
Stop propagation when the pollution value reaches 0.

Code Implementation
Pollution Spread Function (in Industrial.cpp):

`cpp
Copy code
void Industrial::spreadPollution() {
    int maxPollution = this->population;
    if (maxPollution <= 0) return; // No pollution to spread

    const int directions[8][2] = {
        {-1, 0}, {1, 0}, {0, -1}, {0, 1}, // Cardinal directions
        {-1, -1}, {-1, 1}, {1, -1}, {1, 1} // Diagonal directions
    };

    // BFS setup
    std::queue<std::pair<int, int>> cellQueue;
    std::queue<int> pollutionQueue;
    cellQueue.push({x, y});
    pollutionQueue.push(maxPollution);

    while (!cellQueue.empty()) {
        // Get the current cell and its pollution value
        int currentX = cellQueue.front().first;
        int currentY = cellQueue.front().second;
        cellQueue.pop();
        int currentPollution = pollutionQueue.front();
        pollutionQueue.pop();

        // Update pollution level of the current cell
        Cell* cell = region->getCell(currentX, currentY);
        if (cell && cell->pollution < currentPollution) {
            cell->pollution = currentPollution;
        }

        // Spread pollution to neighbors
        if (currentPollution > 1) {
            for (const auto& [dx, dy] : directions) {
                int newX = currentX + dx;
                int newY = currentY + dy;

                if (region->isValidCell(newX, newY)) {
                    Cell* neighborCell = region->getCell(newX, newY);
                    if (neighborCell && neighborCell->pollution < currentPollution - 1) {
                        cellQueue.push({newX, newY});
                        pollutionQueue.push(currentPollution - 1);
                    }
                }
            }
        }
    }
}
`

**Environmental Impact**

The pollution functionality interacts with other components in the following ways:
Residential Zones:
Pollution negatively affects the growth of nearby Residential zones, making them less livable.
High pollution levels can prevent population growth entirely in affected Residential cells.
Industrial Zones:
Pollution originates only from Industrial zones, with intensity proportional to the population of the source cell.
Region Management:
The Region class ensures pollution values are correctly updated across the grid.
Pollution impacts are displayed during each simulation step, reflecting changes in the environment.

Short Example
Here’s a simplified example of how pollution spreads:
Scenario:
An Industrial cell at (2,2) with a population of 3.
Grid dimensions: 5x5.
Initial State: 

 0  0  0  0  0 

 0  0  0  0  0 

 0  0  3  0  0 

 0  0  0  0  0 

 0  0  0  0  0


**Pollution Spread: **


 1  1  1  1  1 

 1  2  2  2  1 

 1  2  3  2  1 

 1  2  2  2  1 

 1  1  1  1  1


**Logic:** 

Pollution decreases by 1 for each layer outward.
Cells farther than the pollution’s initial value (3) remain unaffected.

**Conclusion** 

The Pollution functionality is critical to balancing the simulation, ensuring that Industrial zones contribute both positively (through goods production) and negatively (through environmental damage). The BFS-based implementation provides efficient propagation of pollution, accurately reflecting its effects on nearby zones. This functionality encourages strategic planning for zone placement, adding depth and realism to the simulation.
For more details, visit the "High-Level Description of the Entire System".