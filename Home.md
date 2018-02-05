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
