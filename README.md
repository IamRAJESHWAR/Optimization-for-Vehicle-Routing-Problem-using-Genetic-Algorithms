# Genetic Algorithm Applications

This repository contains two implementations of genetic algorithms for solving different problems:

1. Maze Solver using Genetic Algorithm
2. Vehicle Routing Problem (VRP) Solution

## 1. Genetic Algorithm Maze Solver

### Overview

This project demonstrates how genetic algorithms can be used to find paths through a maze. The algorithm evolves a population of potential paths, selecting and breeding the best candidates to find an optimal solution.

### How It Works

- **Maze Representation**: The maze is represented as a 2D grid where 0 represents an open path and 1 represents a wall.
- **Genetic Representation**: Each individual in the population is a sequence of moves (Up, Down, Left, Right).
- **Fitness Function**: Individuals are evaluated based on how close they get to the exit. The Manhattan distance to the exit is used as the fitness score.
- **Evolution Process**: The genetic algorithm uses tournament selection, uniform crossover, and custom mutation to evolve better paths over generations.

### Features

- Visualization of the maze and the paths at different generations
- Custom mutation operator that ensures diversity in the population
- Handles wall collisions and boundary conditions
- Tracks and displays the best path found at specific generations

### How to Use

1. Run the notebook cells in order
2. The `run_ga()` function executes the genetic algorithm and displays the best path at generations 2, 10, 50, 100, 500, and the final generation
3. You can modify the maze structure, start/end points, or genetic algorithm parameters to experiment with different scenarios

## 2. Vehicle Routing Problem (VRP) Solution

### Overview

This project uses genetic algorithms to solve the Vehicle Routing Problem - optimizing routes for multiple vehicles to visit a set of locations while minimizing total distance traveled and balancing workload among vehicles.

### How It Works

- **Problem Representation**:

  - Multiple vehicles based at a central depot need to visit a set of locations
  - The goal is to find routes that minimize total travel distance while balancing the workload among vehicles

- **Genetic Representation**:

  - Each individual represents a permutation of locations
  - The permutation is divided among vehicles by assigning locations in a round-robin fashion

- **Fitness Function**:

  - Multi-objective fitness that considers:
    1. Total distance traveled by all vehicles
    2. Balance penalty (standard deviation of distances traveled by each vehicle)

- **Evolution Process**:
  - Uses partially matched crossover (PMX) suitable for permutation problems
  - Employs shuffle mutation to maintain diversity
  - Tournament selection for choosing parents

### Features

- Visualization of optimal routes for each vehicle
- Multi-objective optimization balancing total distance and workload
- Hall of Fame tracking to preserve the best solution found
- Statistical tracking of population performance

### How to Use

1. Run the notebook cells in order
2. Adjust parameters like `num_locations` and `num_vehicles` to experiment with different problem sizes
3. The visualization shows the final optimized routes with:
   - Blue dots representing locations to visit
   - Red square representing the depot
   - Colored lines representing routes for each vehicle

## Requirements

Both projects require the following Python libraries:

- matplotlib
- deap (Distributed Evolutionary Algorithms in Python)
- numpy

Install them using:

```bash
pip install matplotlib deap numpy
```
