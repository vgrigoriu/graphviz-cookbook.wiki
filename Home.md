# Graphviz Cookbook

## Simple Graph

```
graph G {
  a -- b
  b -- c
  b -- d
}
```

![simple graph](./SimpleGraph.png)

## Simple Digraph

```
digraph G {
  a -> b
  b -> c
  b -> d
}
```

![simple digraph](./SimpleDigraph.png)

## Draw left to right

```
digraph G {
  // left to right
  // other values: TB (top to bottom, default), BT, RL
  rankdir = LR

  a -> b
  b -> c
  b -> d
}
```

![left to right](./LeftToRight.png)
