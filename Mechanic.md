Mechanic outlines how the game performs its calculation. From determining how much damage is taken/given to how much resource points are gathered. We focus mainly on using additive modifiers (percentage). Modifiers should not result in negative value unless stated otherwise. Therefore, if calculation results in negative value, assume the modifiers to be zero.

Game’s core mechanic is divided into two main part. Resource Points and Science. Faction controller utilizes these components to attempt in defeating the opposition. Combat is highly dependent to Resource. When the game starts, each faction is given a kickoff value to each of the components. Calculation can be found in the documentation.

## Kickoff Value

Kickoff resources are:
```
Start Resource = (0.3 + difficulty modifier + RAND(0.05,0.1)) × Max Resource
Level Modifier = 0
```
Note: starting value modifier should be more than 0 and less than equal to 1.

## Resource Point
Resource point is a crucial component of the game. It is used to recruit and maintain units. Without resource point, a faction cannot recruit additional unit nor are able to replenish damaged unit. 

Resource point has the value of

|Type|Amount|
|---|---|
|Base|10,000|
|Zone|500|

```
Maximum Resource point is calculated as (1 + difficulty modifier + level modifier) × (Base resource point + SUM(Zone resource point)

Zone resource point = (1 + SUM(zone event modifiers) × zone base manpower
```

### Recovery Rate
Resource point base recovery rate is at 33.33%. Taking the base of 3 years (1095 days) to replenish from zero to maximum manpower.

```
base resource point increase = maximum resource point / 1095
```

Resource point replenishes daily until maximum resource point is reached. Its daily recovery rate is:

```
resource daily recovery rate = base resource point increase × (1 + level modifier + difficulty modifier + level modifier)