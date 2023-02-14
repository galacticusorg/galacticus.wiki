Galacticus evolves halos and galaxies using its "evolver engine", which works by applying various "operators" to the "components" which make up a halo/galaxy system. Here's a schematic - click (you may have to middle-click to make this work) on any item for more details.

```mermaid
flowchart LR
  Components([Components])
  Operators
  Functions
  Engine[[Engine]]
  Engine --> Components
  Components --> Engine
  Operators --> Engine
  Functions --> Operators
  click Components callback "Things that make up a galaxy (disk, spheroid, etc.)"
  click Engine href "https://github.com/galacticusorg/galacticus/wiki/How-Galacticus-Evolves-Halos-Galaxies#engine" "Applies operators to components to evolve them forward in time"
  click Operators callback "Processes that act on components"
  click Functions callback "Define the functional forms of processes"
```

# Engine

# Components

# Operators

# Functions
