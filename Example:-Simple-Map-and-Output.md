# Example: Simple Map and ASP Output
<img src="https://github.com/warfiaUni/RailwayScheduling/blob/cb4a64a8e57913c558f4f8876aead8f7d9189e39/media/simple-switch.png?raw=true" width="400" />

### Generated Instance:
Description of the map for the encoding
```
limit(5).

% (agentID,start,target,starting-orientation, earliest-departure)
schedule(0,(1, 0),(0, 2),1,0). %agent starts with East Orientation

%grid definition cell((Y,X),train orientation, (possible directions))
cell((0,1),0,(1)).
cell((0,1),3,(2)).
cell((0,2),3,(3)).
cell((0,2),1,(3)).
cell((1,0),1,(1)).
cell((1,0),3,(1)).
cell((1,1),1,(0;1)).
cell((1,1),2,(3)).
cell((1,1),3,(3)).
cell((1,2),3,(3)).
cell((1,2),1,(3)).

% define differences to calculate adjacent cells
diff(0, -1, 0). % North
diff(1, 0, 1).  % East
diff(2, 1, 0).  % South
diff(3, 0, -1). % West
```

### Minimized Output:

```
%path
trans(0,(1,0),(1,1),1,0) 
trans(0,(1,1),(0,1),0,1)
trans(0,(0,1),(0,2),1,2) 

%translation for Flatland
agent_action(0,2,0) % agent starts with east orientation, so forward
agent_action(0,1,1) % left turn
agent_action(0,2,2) % forward
```