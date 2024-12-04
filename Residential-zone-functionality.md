![Residential](uploads/f22c87e33b7247164111d682369a1729/Residential.png)
# Brief Description
The Residential Zone component dynamically grows its population based on cell adjacency rules. The residential zones provide workers for both the commercial and industrial zones, demonstrating how population growth drives development in SimCity.

# Data Storage

For Data Storage, we used a 2D vector of ```Cell*``` objects, storing references to Cell objects for memory management, faster compilation times, and flexibility. Specifically, for the residential class, we used inheritance to allow it to use the ```Cell ``` and ```Region``` class' helper functions, a residential constructor that stored the region information, and an override grow function. The residential constructor includes:
- *Zone Type (```char```):** This is always set to 'R' for the residential class, and identifies what zone it's in.
- **Position (```x``` and ```y```):** Shows a cells position on the grid
- **population:** Tracks the population of each individual cell
- **Region pointer (```Region *region```):** Links the cell to a specific region, also allowing it to share resources. In this case, the residential is sharing workers.

# Description of the functionalities
Utilizing the helper functions ```adjToPowerline(), getCountPopulatedCell(), and getAvailableWorkers()```, the residential class uses them to grow the population accordingly.

## The grow() function
In the residential class, the primary functionality is the grow() function, where population growth is defined. In Residential when the population is equal to zero, we use the ```adjToPowerline()``` and the ```getCountPopulatedCell()``` function. We check whether a cell is adjacent to a powerline or if its adjacent cells have a population of at least one, and at least the number of cells with that population is 1. The most important thing of the residential class is to provide workers to the ```Commerical``` and ```Industrial``` so we use the ModifyAvailableWorkers() function to update workers as the population grows in our SimCity.

### Short Code Example
These methods/variables store our helper functions so the Residential class can grow accordingly:

```int population;
    bool nearPowerline = region->adjToPowerline(x,y); // funct. to check adj to powerline for initial population growth
    int nearbyPopulatedCells = region->getCountPopulatedAdjCell(x,y,population); // funct. to check populated cells 
    int availableWorkers = region->getAvailableWorkers(); // a way where I can update available workers based on population
```

This is how you can check if a cell is qualified to grow in population:

```if (nearPowerline || nearbyPopulatedCells >= 1) { // If cell is near a powerline or nearbypopulatedcells >= 2```

The above example is for if a cell's population is equal to zero.