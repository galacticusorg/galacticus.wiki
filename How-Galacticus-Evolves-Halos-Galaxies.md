Galacticus evolves halos and galaxies using its "evolver engine", which works by applying various "operators" to the "components" which make up a halo/galaxy system. Here's a schematic - click[^1] on any item for more details.
[^1]: You may have to middle-click to make this work.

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
  click Engine href "http:/www.github.com" "Applies operators to components to evolve them forward in time"
  click Operators callback "Processes that act on components"
  click Functions callback "Define the functional forms of processes"
```
