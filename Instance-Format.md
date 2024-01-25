In order to solve Flatland environments with Answer Set Programming, all parameters relevant for solving have to be translated into an ASP instance.

### Grid

The main structure of any Flatland environment is the grid of cells. Each cell defines its own transition rules depending on the orientation of the agent.

```
cell((Y,X),O,(D)).
```
| attribute | description       |
| --------- | ----------------  |
|   `(Y,X)`   | position of cell |
|   `O`       | orientation of train [0..3] |
|   `(D)`     | possible directions the train can move towards [0..3] |
<details>
<summary>Examples</summary>

```python
#cell((1,4),north,(east))
cell((1,4),0,(1)).
```

Represents the cell that is 2nd from the top and 5th from the left. The cell allows an agent that is oriented northward to only move east (turn right).

```python
#cell((3,2),east,(east;south))
cell((3,2),1,(1;2)).
```
Cells can also have multiple possible directions, here east and south, the agent can move towards.

</details>

### Schedule

Schedules define the start and end configurations of agents.

```
schedule(ID,(start),(target),orientation,earliest-departure).

```
| attribute | description       |
| --------- | ----------------  |
|    `ID`              | unique identifier of the agent
|    `start`                | (Y,X) initial position of agent
|    `target`               | (Y,X) target of agent
|    `orientation` | orientation of the agent before departure
|    `earliest-departure`   | timestep at which agent departs
<details>
<summary>Examples</summary>

```
schedule(1,(1,1),(4,2),e).
```

Represents the schedule of the agent with id 1. It starts at (1,1) with an eastward orientation and has to reach its target at (4,2).

</details>

## Difference

To move in a specific direction the difference between current position and new position has to be known.

```
diff(0, -1, 0). % North 
diff(1, 0, 1).  % East
diff(2, 1, 0).  % South
diff(3, 0, -1). % West
```

These are the four possible position differences. The application of them to a current position results in the new position.

## Limit

A limit should be applied in order to reduce excessive searches, the right limit depends on the environment. More precisely, it has to be sufficiently higher than the optimal solution of the environment requires.

```
limit(L).
```

<details>
<summary>Examples</summary>

```
limit(20).
```

Represents a limit of 20 time steps

</details>