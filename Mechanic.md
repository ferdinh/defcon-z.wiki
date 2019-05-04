Mechanic outlines how the game performs its calculation. From determining how much casualties taken to how much science points are gathered. We focus mainly on using additive modifiers (percentage). Modifiers should not result in negative value unless stated otherwise. Therefore, if calculation results in negative value, assume the modifiers to be zero.

Game’s core mechanic is divided into two main part. Resource Points and Science. Faction controller utilizes these components to attempt in defeating the opposition. Combat is highly dependent to Resource. When the game starts, each faction is given a kickoff value to each of the components. Calculation can be found in the documentation.

## Kickoff Value

Kickoff resources are:
```
Start Resource = (0.3 + difficulty modifier + RAND(0.05,0.1)) × Max Resource
Level Modifier = 0
```
Note: starting value modifier should be more than 0 and less than equal to 1.
