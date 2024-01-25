This section describes the first encoding of this project.

## General Concept
In each cell let the agent choose a direction of the next valid move, then create a transition that describes the movement from one cell to the next in the chosen direction. Ultimately the sequence of transitions from start

### Direction

At each time step one possible direction is chosen. If the train halts, the direction at this time step is not specified.
```
direction(ID,D,T).
```
| attribute | description       |
| --------- | ----------------  |
| `ID`      | Agent ID          |
| `D`       | Direction to go   |
| `T`       | Time step         |


<details>
<summary>Examples</summary>

```
direction(0,1,0).
direction(0,2,2).
```
Agent `0` goes easterly `1` at time step `0`.
Agent `0` waits at time step `1`.
Agent `0` goes southerly at time step `2`.
</details>

### Transition

The possible path is build from `trans`. The transition from cell A to cell B is defined for every time step.
```
trans(ID,(Y,X),(Y2,X2),O,T).
```
| attribute | description       |
| --------- | ----------------  |
| `ID`      | Agent ID          |
| `(Y,X)`   | From cell A       |
| `(Y2,X2)` | To cell B         |
| `D`       | Orientation of train   |
| `T`       | Time step         |

<details>
<summary>Examples</summary>

```
trans(3,(0,0),(0,1),1,5).
trans(3,(0,1),(1,1),2,6).
```
Agent `3` goes from cell `(0,0)` to cell `(0,1)` which is easterly `1` at time step `5`.
Agent `3` goes from cell `(0,1)` to cell `(1,1)` which is southerly `2` at time step `6`.

</details>

### Done
```
done(ID,T).
    ID      - agent ID
    T       - time step
```
Time step at which agent reached its goal and is `done`.

### Transformation Into Flatland Actions

```
agent_action(ID, 4,T)
```
`agent_action` represents the flatland action that the agent is taking at every time step. This is needed, so the solution can be fed into Flatland for evaluation.

##### Flatland Actions:
- no_op = 0
- left = 1
- forward = 2
- right = 3
- halt = 4

These actions are relative to the agent's orientation.

---
If the agent has no choice other than to take a right turn in a cell, it is a Forward action. So we introduce `count`. Right or Left actions are only used to choose between paths.
`count` represents the amount of choices `C` an agent has for every cell `(Y,X)` and orientation `O`.
```
count((Y,X),O,C).
    (Y,X)   - cell
    O       - orientation of agent
    C       - amount of choices
```
<details>
<summary>Examples</summary>

```
count((1,3),0,2).
```
Cell `(1,3)` has `2` choices when a train enters the cell with north `0` orientation

</details>
