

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
