## References

- [The DOT language](https://graphviz.gitlab.io/_pages/doc/info/lang.html)
- [Node, Edge and Graph Attributes](https://graphviz.gitlab.io/_pages/doc/info/attrs.html)
- [Node shapes](https://graphviz.gitlab.io/_pages/doc/info/shapes.html) and [source](https://gitlab.com/graphviz/graphviz/blob/master/lib/common/shapes.c#L233)
- [HTML-Like Labels](https://graphviz.gitlab.io/_pages/doc/info/shapes.html#html)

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

## Legend

(Still needs some work to make it look good.)

```
digraph G {
  {
    // same attributes for multiple nodes
    // note: this must come before the edges
    node [ fontcolor = "blue" shape="box"]
    a1
    a2
    a_legend
  }

  {
    node [ fontcolor = "green" shape="diamond" ]
    b1
    b_legend
  }

  {
    node [ fontcolor = "red" ]
    c1
    c2
    c_legend
  }

  {
    node [ fontcolor = "orange" ]
    d1
    d_legend
  }

  a1 -> b1
  b1 -> c1 -> d1
  a1 -> a2 -> b1 -> c2 -> a2

  subgraph cluster_legend {
    label = "Legend"
    // hide labels
    edge [ style = "invis" ]
    a_legend ->
    b_legend ->
    c_legend ->
    d_legend
  }
}
```

![legend](./Legend.png)

## Node Shapes

```
graph {
    a [label="box" shape="box"] // or rectangle
    b [label="polygon" shape="polygon" sides=7]
    c [label="ellipse" shape="ellipse"]
    d [label="oval" shape="oval"]
    e [label="circle" shape="circle"]
    f [label="point" shape="point"]
    g [label="egg" shape="egg"]
    h [label="triangle" shape="triangle"]
    i [label="plaintext" shape="plaintext"]
    j [label="diamond" shape="diamond"]
    k [label="trapezium" shape="trapezium"]
    l [label="parallelogram" shape="parallelogram"]
    m [label="house" shape="house"]
    n [label="pentagon" shape="pentagon"]
    o [label="hexagon" shape="hexagon"]
    p [label="septagon" shape="septagon"]
    q [label="octagon" shape="octagon"]
    r [label="double circle" shape="doublecircle"]
    s [label="double octagon" shape="doubleoctagon"]
    t [label="triple octagon" shape="tripleoctagon"]
    u [label="invtriangle" shape="invtriangle"]
    v [label="invtrapezium" shape="invtrapezium"]
    w [label="invhouse" shape="invhouse"]
    x [label="Mdiamond" shape="Mdiamond"]
    y [label="Msquare" shape="Msquare"]
    z [label="Mcircle" shape="Mcircle"]
    aa [label="square" shape="square"]
    bb [label="star" shape="star"]
    cc [label="none" shape="none"]
    dd [label="note" shape="note"]
    ee [label="tab" shape="tab"]
    ff [label="folder" shape="folder"]
    gg [label="cylinder" shape="cylinder"]
    hh [label="rarrow" shape="rarrow"]
    ii [label="cds" shape="cds"]
    jj [label="and may other exotic shapes"]

    a -- {b c d e}
    c -- {f g h}
    f -- i
    g -- {j k l}
    k -- {m n o p}
    n -- {q r s t}
    s -- {u v w}
    v -- {x y z}
    y -- {aa bb cc}
    bb -- {dd ee ff}
    ee -- {gg hh ii}
    hh -- jj
}
```

![node shapes](./NodeShapes.png)
