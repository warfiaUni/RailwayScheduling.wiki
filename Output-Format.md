Since the train simulation in [Flatland](https://www.flatland-association.org/) works with agent actions, all encodings should provide these as output in order to streamline the process.

## Actions
| ID | Name| Description |
|-|-|-|
| 0 | `No-Op` | Perform the previous action (not used) |
| 1 | `Left` | Initiate a left turn on a switch
| 2 | `Forward` | Move in the direction of the agent's orientation.<br>This **includes** moving along curves. |
| 3 | `Right` | Initiate a right turn on a switch |
| 4 | `Halt` | Wait for one time step at the current location |

## ASP Format
```
agent_action(ID,A,T).
```
| attribute | description       |
| --------- | ----------------  |
| `ID`      | Agent ID          |
| `A`       | Action ID         |
| `T`       | Time step         |

<details>
<summary>Examples</summary>

```
agent_action(3,4,15).
```
Agent `1` halts (`4`) at time step `15`.

</details>