**Overview of Configuration**

The Config::loadConfig function reads a configuration file and extracts key-value pairs for initializing configuration parameters. The extracted keys are used to set:

- **Region Layout**: File name for the region layout.
- **Time Limit**: An integer specifying the simulation time limit.
- **Refresh Rate**: An integer specifying the rate at which the simulation refreshes.

**Function Details**

Function Signature:
![Screenshot_2024-12-01_at_3.21.53_PM](uploads/071921b41e69263252ff194a2ad31c1a/Screenshot_2024-12-01_at_3.21.53_PM.png)
**Implementation Steps**:
1. Open the configuration file specified by **fileName**.
2. Read each line from the file.
3. Parse the line to extract a key and value separated by a colon (:).
4. Process the key-value pairs:
- If the key is "Region Layout", assign the value to **regionFile**.
- If the key is "Time Limit", convert the value to an integer and assign it to **timeLimit**.
- If the key is "Refresh Rate", convert the value to an integer and assign it to **refreshRate**.

**Key Components**
- **File Handling**:
     - Uses std::if stream to open and read the file.
     - Handles errors when the file doesn't open or opens incorrectly.

- **String Parsing**:
     - Used std::get line with std::istringstream to split each line        into key-value pairs.

- **Data Conversion**:
     - Converts strings to integers for numerical parameters (Time Limit and Refresh Rate) using std::stoi

**Example of Configuration file**

![Screenshot_2024-12-01_at_3.36.46_PM](uploads/f22ee84bccd859015207a2026b9ed1c9/Screenshot_2024-12-01_at_3.36.46_PM.png)

**Flow Chart showing steps**:

![1](uploads/6b55112261cbd910f3a1751166ca1697/1.png)

![2](uploads/6e1b4a442d4ea54a3286dc7bf25ee2d4/2.png)

![3](uploads/4e3a81b858d955ea2022e5ec31e29eb6/3.png)

**Region**

**Purpose**:

- The Constructor initializes a Region object with a specified number of rows and columns, creating a 2D grid of Cell Objects.

**Input Parameters**:

- **rows**: The number of rows in the grid.
- **cols**: The number of columns in the grid.

**Grid Initializing**:

- A 2D vector grid is created, where each element is a Cell object initialized with a default zoneType.

**Implementation Details**:

- The Constructer uses the std::vector container to manage the 2D Grid dynamically.
- Each cell in the grid is constructed using the Cell class constructer.

![Region](uploads/4027ae2846482d40900dcb3f498e3e19/Region.png)

**Example Usage**

**Key Notes**:

- Ensures that the rows and cols parameters are positive integers
- The grid can be accessed or manipulated through additional member functions of the Region class.

![Screenshot_2024-12-01_at_5.19.10_PM](uploads/4aebb19a54b36f0f78ca99309e916943/Screenshot_2024-12-01_at_5.19.10_PM.png)

**loadRegion Function**

**Purpose**:

- The loadRegion function reads data from a CSV file and initializes the Region's grid with Cell objects corresponding to the file's data.

**Key Components**

- **File Handling**:

     - Opens CSV file using std::ifstream.
     - Validates if the file is successfully opened.
     - Handles errors when the file cannot be accessed.

- **Data Parsing**:

     - Reads each line of the file using std::getline.
     - Splits each line into values based on commas using std::stringstream.

- **Grid Population**:

     - Creates Cell objects for each parsed value using the first character of the value.
     - Fills the grid with Cell objects row by row.

**Implementing Details**

- **Looping through the File**:

     - Outer loop reads line for each row in the grid.
     - Inner loop processes each comma-separated value for columns.

- **Error Handling**:

     - Prints an error message and terminates gracefully if the file cannot be reached or opened.

- **Grid Assignment**:

     - Ensures that the grid is populated up to the specified number of rows and columns.

**Code usage & implementation**

![Screenshot_2024-12-01_at_5.57.46_PM](uploads/d0542e0f0dc68fc78d7aaa2e8ef80111/Screenshot_2024-12-01_at_5.57.46_PM.png)


**Notes**

- Ensure the CSV file matches the expected dimensions of the grid (rows and columns).
- The first character of each value in the CSV file is used to initialize the Cell object.
- Additional validation can be implemented to check file formatting or unexpected values.


![LoadRegion](uploads/ef468f0d27526a794340ff96558d1a45/LoadRegion.png)



**getRegionSize**

**Purpose**:

- The getRegionSize function determines the dimensions (number of rows and columns) of the region by analyzing the provided CSV file.


**Key components**

- **File Handling**:
     
     - Opens the file using std::ifstream.
     - Validates if the file is successfully opened.
     - Handles errors when the file cannot be accessed.

- **Row Counting**:

     - Iterates through each line of the file to count the total number of rows.

- **Column counting**:

     - Parses the first line of the file to determine the number of comma-separated values (columns).

**Implementing Details**

- **Looping Through the File**:

     - Reads each line using std::getline.
     - Increments a rows counter for every line read.

- **Parsing for Columns**:

     - Uses std::stringstream to split the first line into values, counting each value to determine the number of columns.

- **Error Handling**:

     - Prints an error message and terminates gracefully if the file cannot be opened or reached.

- **Setting Values**:

     - Assigns the computed rows and cols to the output parameters.


![Screenshot_2024-12-02_at_11.28.33_AM](uploads/d4f09da3e5c8e471721472d48d5085c5/Screenshot_2024-12-02_at_11.28.33_AM.png)


**Key Notes**

- Ensure the CSV file has a consistent structure (same number of values per row).
- The function reads the entire file to count rows but only parses the first line for column count.
- Additional validation can be implemented to handle empty files or malformed data.


**Flow Chart for getSizeRegion**

![getRegionSize](uploads/b2fd13a980f71e60bec9b45ccc28286d/getRegionSize.png)