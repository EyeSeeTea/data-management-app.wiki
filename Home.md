# Data elements

## Metadata

- Code

- Type1: 
  - global: 
  - sub
  - custom (it's like a sub, visible for all users, only selectable for admins)

- Type2:
  - Benefit
  - People

Benefit -> [paired element] -> People

In Indicators Selection table show:

```
  Benefit                                                 global | sub    benefit   counting1  externals1
  [if existining on the same sector] Paired People DE                     people    counting2  externals2
  [...] more paired people DE2 (example: cross-sectorial: B050102 - Paired: P050200, P050202)
```

- Series

- Cross-sectorial DEs

## Selection

Recursive selection:

- from a DE -> select Paired (recursive)
- from selection of a sub -> select global in series

Example (v2): B020201, sub 202 -> select also its paired (P020301).

- P020301 -> sub 203 -> select its global 203
- Select global 202 -> B020200 - Paired P020300
-> P020300 

Example (v3): 

- Protection: B100500 -> global 1005 -> paired P100701 -> sub 1007 -> global 1007

Selection of cross-sectorial DEs is independent.

## Selection Tests

Global people:

```
Livelihood -> P020100 (global/people/202) -> NONE
```

Sub Benefit unpaired:

```
Agriculture B010201 (sub/benefit/102)
  -> [global same series] B010200 (global/benefit/102)

Paired and global-on-same-series dependencies (recursive):
```

Global benefit paired:

```
Agriculture B010300 (global/benefit/103/paired:P010400)
  -> paired:P010400 (global/people/104)
```

Sub benefit paired:

```
Agriculture -> B010301 (sub/benefit/103/paired:P010401)
  -> [global-of-same-series] B010300 (global/benefit/103/paired:P010400) 
     -> [paired] P010400 (global/people/104)
  -> [paired] P010401 (sub/people/104) 
     -> [global-of-same-series] P010400 (global/people/104)
```

Sub benefit paired cross-sectorial:

```
Food -> B050102 (sub/benefit/501:paired:P050200,P050202)
  -> [global-same-series] B050100 (global/benefit/501:paired:P050200)
  -> [paired] P050200 (global/benefit/501:paired:P050200)
    -> P050200 (global/people/502)
  -> [paired] P050202 (sub/people/502)
    -> P050200 (global/people/502)
```