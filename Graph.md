```mermaid
graph TD;
    A---B;
    A---C;
    B---D;
    C---D;
```

# Algebraic Graph

- `Overlay` + is commutative and associative
- `Connect` * is associative
- The `Empty` graph ε is the identity of `Connect` *
- `Connect` * distributes over `Overlay` +
- Decomposition: x * y * z = x * y + x * z + y * z

[[`elm`] Functional Graph datatype that satisfies these axioms ](https://github.com/alexandrepiveteau/elm-algebraic-graph/blob/1.0.0/src/AlgebraicGraph/Graph.elm)

```elm
type Graph a
    = Empty
    | Vertex a
    | Overlay (Graph a) (Graph a)
    | Intersect (Graph a) (Graph a)
```

[[`pdf`] Original Paper by Andrey Mokhov](https://github.com/snowleopard/alga-paper)

As noted [in @snowleopard's Alga readme](https://github.com/snowleopard/alga#main-idea), an edge-labeled graph can be represented as:

```elm
type Graph e a 
    = Empty
    | Vertex a
    | Connect e (Graph e a) (Graph e a)
```
> If e is a monoid (<+>, zero) then graph overlay can be recovered as Connect zero, and <+> corresponds to parallel composition of edge labels.
