# Graphviz Cookbook

## References

- [The DOT language](https://graphviz.gitlab.io/_pages/doc/info/lang.html)
- [Node, Edge and Graph Attributes](https://graphviz.gitlab.io/_pages/doc/info/attrs.html)

All images were generated using
```
dot SomeGraph.gv -Tpng -o SomeGraph.png
```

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

## Left to Right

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

## Same Rank

```
digraph G {
  a -> b
  b -> c
  b -> d

  subgraph {
    rank = same
    b c
  }
}
```

![same rank](./SameRank.png)

## Labels

```
digraph G {
  // labels can use "text" or <a limited subset of HTML>
  a [ label = <Elisabeth <font color="red">II</font>> ]
  b [ label = "Philip" ]
  c [ label = "Charles" ]
  a -> c [ label = "mother of" ]
  b -> c [ label = "father of" ]
}
```

![labels](./Labels.png)