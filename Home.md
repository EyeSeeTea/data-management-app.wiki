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

In Indiactors Selection table show:

- Benefit                                                 global | sub    benefit   counting1  externals1
  [if existining on the same sector] Paired People DE                     people    counting2  externals2
  [...] more paired people DE2 (example: cross-sectorial: B050102 - Paired: P050200, P050202)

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

No dependencies:

```
Livelihood -> P020100 (global/people/202) -> NONE
```

Paired and global-on-same-series dependencies (recursive):

```
LiveLihood -> B020201 (sub/benefit/202/paired:P020301)
  -> [global same series] B020200 (global/benefit/202/paired:P020300) 
     -> [paired] P020300 (global/people/203)
  -> [paired] P020301 (sub/people/203) 
     -> [global same series] P020300 (global/people/203)
```
