# Data elements

## Metadata

- Code

- Type1: global | sub | custom (like sub, visible for all users, only selectable for admins)

- Type2: benefit | people. Benefit -> [paired element] -> People

Table rows:

```
  Benefit                                                 global | sub    benefit   counting1  externals1
  [paired on the same sector] People DE                   people    counting2  externals2
  [...] more paired people DE2 (example: cross-sectorial: B050102 - Paired: P050200, P050202)
```

## Selection Tests

Global people:

```
Livelihood -> P020100 (global/people/202) -> NONE
```

Sub Benefit unpaired:

```
Agriculture B010201 (sub/benefit/102)
  -> [global same series] B010200 (global/benefit/102)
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
Agriculture -> P020105 (sub/people/101)
  -> [global-same-series] P010100 (global/benefit/101)
```

Indicator with paired sub that has a global:

```
Protection -> B100500 (global/benefit/1005)
  -> [paired] P100701 (sub/people/1007)
    -> [global-same-series] P100700 (global/people/1007)
```