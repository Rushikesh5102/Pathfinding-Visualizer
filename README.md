# 🎨 Pathfinding Visualizer

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](https://opensource.org/licenses/ISC)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D%2014.0.0-brightgreen.svg)](https://nodejs.org/)
[![Algorithms](https://img.shields.io/badge/Algorithms-8%20Implemented-orange.svg)](#meet-the-algorithms)
[![Maze Generation](https://img.shields.io/badge/Mazes-4%20Patterns-purple.svg)](#maze-generation-algorithms)

Welcome to the **Pathfinding Visualizer**! This interactive web application is designed to visualize various pathfinding algorithms and maze generation techniques in real-time. Whether you are a computer science student learning about graph theory or a developer curious about how search heuristics operate, this tool provides an intuitive, hands-on visual playground.

![Visualizer Screenshot](screenshot.png)

---

## 🚀 Live Demo & Access

You can run the project locally or explore a similar live version of it. 
> [!TIP]
> This application is highly interactive and optimized for **Google Chrome** for the best rendering and animation performance.

---

## ✨ Features

- **Interactive Board Grid**: Click and drag to draw walls or place weights directly onto the grid.
- **Drag-and-Drop Nodes**: Adjust the starting point (blue node), the target point (red/pink target node), and even add intermediate targets like a **Bomb node**.
- **Real-Time Visualizations**: Watch algorithms expand outward, exploring visited cells before rendering the optimal shortest path.
- **Speed Control**: Adjust the visualization speed between **Slow**, **Average**, and **Fast** to study how nodes are evaluated step-by-step.
- **Interactive Tutorial**: A step-by-step introduction modal designed to walk new users through the dashboard's features.
- **Custom Maze Generators**: Automatically build complex walls and weighted fields using programmatic maze algorithms.

---

## 🧠 Meet the Algorithms

The visualizer supports both **weighted** and **unweighted** algorithms, with different behaviors regarding shortest-path guarantees:

### Weighted Algorithms
These algorithms take grid cell weights (obstacles or terrain cost) into account.

1. **Dijkstra's Algorithm**
   - *Type:* Weighted
   - *Shortest Path Guaranteed:* **Yes**
   - *About:* The absolute father of pathfinding algorithms; explores systematically in all directions.
2. **A\* Search**
   - *Type:* Weighted
   - *Shortest Path Guaranteed:* **Yes**
   - *About:* Arguably the best algorithm; uses heuristics (distance estimates) to find the shortest path significantly faster than Dijkstra.
3. **Greedy Best-First Search**
   - *Type:* Weighted
   - *Shortest Path Guaranteed:* **No**
   - *About:* A heuristic-heavy, aggressive version of A* that moves directly towards the target, sacrificing accuracy for speed.
4. **Swarm Algorithm**
   - *Type:* Weighted
   - *Shortest Path Guaranteed:* **No**
   - *About:* A custom hybrid blending Dijkstra's systematic search and A*'s heuristic-driven focus (see details below).
5. **Convergent Swarm Algorithm**
   - *Type:* Weighted
   - *Shortest Path Guaranteed:* **No**
   - *About:* A faster, more heuristic-driven variation of the Swarm algorithm.
6. **Bidirectional Swarm Algorithm**
   - *Type:* Weighted
   - *Shortest Path Guaranteed:* **No**
   - *About:* The Swarm algorithm running simultaneously from both the start and target nodes.

### Unweighted Algorithms
These algorithms treat all cells as having equal cost, ignoring custom weights.

7. **Breadth-First Search (BFS)**
   - *Type:* Unweighted
   - *Shortest Path Guaranteed:* **Yes**
   - *About:* Explores neighbors layer-by-layer; perfect for finding the shortest path on unweighted graphs.
8. **Depth-First Search (DFS)**
   - *Type:* Unweighted
   - *Shortest Path Guaranteed:* **No**
   - *About:* Explores deep along each branch before backtracking; highly inefficient for pathfinding but fascinating to visualize.

---

## 🌀 Maze & Pattern Generation Algorithms

Instead of manually drawing walls, use the built-in maze engines:

- **Recursive Division**: A divide-and-conquer algorithm that systematically splits the grid with walls, leaving passages.
  - Supports **Vertical Skew** (vertical-biased maze partitions).
  - Supports **Horizontal Skew** (horizontal-biased maze partitions).
- **Basic Random Maze**: Generates a random scattering of walls across the board.
- **Basic Weight Maze**: Places weighted cells randomly, perfect for testing weighted algorithm behavior.
- **Simple Stair Pattern**: Draws a simple diagonal stair wall pattern.

---

## 🔬 Behind the Custom "Swarm" Algorithm

Presumably co-developed by the project's creator alongside colleague Hussein Farah, the **Swarm Algorithm** is a unique combination of Dijkstra's Algorithm and A* Search. 

While it converges towards the target node (similar to A*), it still explores nearby neighbors of the start node (similar to Dijkstra). It achieves this by dynamically updating a node's distance from the start while factoring in its estimated distance to the target, balancing the total distance difference. 

The name "Swarm" comes from its potential application in video game AI: a boss with high priority (target node) is tracked while simultaneously monitoring and managing a "swarm" of neighboring enemies close to the player (start node).

---

## 🛠️ Local Development & Setup

Follow these steps to run the application locally on your machine:

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed (v14.0.0 or higher recommended).

### 1. Clone the Repository
```bash
git clone https://github.com/Rushikesh5102/Pathfinding-Visualizer.git
cd Pathfinding-Visualizer
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start the Server
Run the Express server using the NPM start script:
```bash
npm start
```
*Note: If you don't have `nodemon` installed globally, you can also run `node server.js` directly.*

### 4. Access the Application
Open your browser and navigate to:
```
http://localhost:1337
```

### 5. Build/Watch Scripts
For modifying browser files and compilation, you can watch Javascript files:
```bash
npm run watch
```

---

## 📂 Project Architecture

```
Pathfinding-Visualizer/
├── public/
│   ├── browser/
│   │   ├── animations/          # Visual animations for visited/path nodes
│   │   ├── mazeAlgorithms/      # Recursive division and random maze logic
│   │   ├── pathfindingAlgorithms/# Graph traversal logic (Dijkstra, A*, BFS, DFS)
│   │   ├── board.js             # Core board rendering and event handlers
│   │   ├── bundle.js            # Compiled bundle for browser distribution
│   │   └── node.js              # Grid cell element model
│   └── styling/
│       ├── cssBasic.css         # Visual styles, animations, theme variables
│       └── [assets]             # UI icons and tutorial images
├── index.html                   # Visualizer layout and control panel
├── server.js                    # Node/Express server configuration
├── package.json                 # Project manifest & build tasks
└── README.md                    # Project documentation
```

---

## 💳 Credits & Acknowledgments

This visualizer is built on the core logic and visual design originally conceived by **Clement Mihailescu**.
- Original repository: [clementmihailescu/Pathfinding-Visualizer](https://github.com/clementmihailescu/Pathfinding-Visualizer)
