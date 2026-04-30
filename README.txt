Smart Travel Planner

A C-based console application that finds the shortest path between locations using Dijkstra’s algorithm.

Algorithms Used

 Dijkstra’s Algorithm → Finds shortest distance between source and destination
 Graph Representation → Adjacency matrix to store distances

Project Structure

cccproject/
├── travel_planner.c      ← Main source code
├── travel_planner.exe    ← Executable file
└── .vscode/              ← VS Code configuration


How to Run in VS Code

Step 1: Open the folder in VS Code


File → Open Folder → select cccproject/


Step 2: Compile the program
gcc travel_planner.c -o travel_planner

Step 3: Run the program

./travel_planner


(Windows users: run `travel_planner.exe`)

Usage

1. View the list of available locations
2. Enter source location index
3. Enter destination location index
4. The program displays:

   * Shortest path
   * Minimum distance

Available Locations

* 0 → New York
* 1 → Boston
* 2 → Philadelphia
* 3 → Washington DC
* 4 → Baltimore
* 5 → Richmond

Output

* Displays the shortest path between selected locations
* Shows total distance

