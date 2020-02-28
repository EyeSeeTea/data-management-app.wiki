# Data elements

## Metadata

- Type1: global | sub | custom (like sub, visible for all users, only selectable for admins)
- Type2: benefit | people. Benefit -> [paired element] -> People

Table rows:

```
  Benefit                                 global | sub    benefit   counting1  externals1
  [paired on the same sector] People DE                   people    counting2  externals2
  [...] more paired 
```

## Selection Tests

```
Livelihood -> P020100 (global/people/202) -> NONE
```

```
Agriculture B010201 (sub/benefit/102)
  -> [global same series] B010200 (global/benefit/102)
```

```
Agriculture B010300 (global/benefit/103/paired:P010400)
  -> paired:P010400 (global/people/104)
```

```
Agriculture -> B010301 (sub/benefit/103/paired:P010401)
  -> [global-of-same-series] B010300 (global/benefit/103/paired:P010400) 
     -> [paired] P010400 (global/people/104)
  -> [paired] P010401 (sub/people/104) 
     -> [global-of-same-series] P010400 (global/people/104)
```

Cross-sectorial:

```
Agriculture -> P020105 (sub/people/101)
  -> [global-same-series] P010100 (global/benefit/101)
```

```
Protection -> B100500 (global/benefit/1005)
  -> [paired] P100701 (sub/people/1007)
    -> [global-same-series] P100700 (global/people/1007)
```

```
Protection -> B100500 (global/benefit/1005)
  -> [paired] P100701 (sub/people/1007)
    -> [global-same-series] P100700 (global/people/1007)
```

```
Nutrition: B050102 (sub/benefit/501)
   -> [paired] P050202
     -> [global-same-series] P040100
```

```
Food: B050102 (sub/benefit/501)
   -> [paired] P050202
     -> [global-same-series] B050100
       -> [paired] P050200
```