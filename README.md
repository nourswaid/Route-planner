# Prolog Route Planner

A Prolog-based route optimization system that finds the fastest (minimum time) and most cost-effective routes between US cities.

## Features

- **Dual optimization**: Find either the fastest route (minimum travel time) or cheapest route (minimum cost)
- **Interactive interface**: User-friendly prompts for start and destination cities
- **Complete path details**: Displays full route, total cost, and total time
- **Undirected graph**: All paths are bidirectional
- **Extensible**: Easy to add new cities and routes

## Installation

1. Ensure you have SWI-Prolog installed:
   ```bash
   # On Ubuntu/Debian
   sudo apt-get install swi-prolog
   
   # On macOS with Homebrew
   brew install swi-prolog
