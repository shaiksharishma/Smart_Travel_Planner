#Smart Travel Planner (C Project)


##  Project Overview

The Smart Travel Planner is a console-based application written in C that helps users find the shortest route between two locations using Dijkstra’s Algorithm.

It demonstrates core concepts of:

* Graph theory
* Shortest path algorithms
* Data structures in C

---

##  Key Features

*  Finds shortest path between cities
*  Displays route clearly (step-by-step)
*  Calculates minimum distance
*  Handles invalid inputs
*  Simple and clean console UI

##  Locations Supported

```
0 → New York
1 → Boston
2 → Philadelphia
3 → Washington DC
4 → Baltimore
5 → Richmond


##  Algorithm Used

### Dijkstra’s Algorithm

* Works on weighted graphs
* Finds shortest distance from source to destination
* Uses greedy approach


##  Project Structure

cccproject/
│── travel_planner.c      # Main program
│── travel_planner.exe    # Executable (optional)
│── README.md             # Documentation
│── .vscode/              # Editor settings




## Installation & Setup

###  Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/cccproject.git
cd cccproject
```

###  Step 2: Compile

```bash
gcc travel_planner.c -o travel_planner
```

###  Step 3: Run

```bash
./travel_planner
```

*(Windows users: run `travel_planner.exe`)*

---

##  Sample Run

```
=== Smart Travel Planner ===

Enter source: 0
Enter destination: 5

Shortest Path:
New York → Philadelphia → Baltimore → Richmond

Distance: 9 units
```

---

##  Limitations

* Fixed number of cities
* Hardcoded graph (no dynamic input)
* No graphical interface

---

## Future Enhancements

*  Add real-world map integration
*  Load data from files or database
*  Build GUI using Python/Java
*  Convert to mobile/web app