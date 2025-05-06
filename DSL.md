# REST'nGO DSL Interface

The DSL interface is an alternative to the ```builder``` package, for those who want to avoid the tree builder pattern and would like something more declarative.



## Syntax

The DSL's syntax models that of a simple recursive function call. It prioritizes clarity and type safety over flexibility. The syntax doesn't exactly model the internal behavior or structure of the test tree, but contains enough information for users to understand written tests quickly. Its function-call style syntax also means that many code editors can format it without issues.

### Node Syntax

```text
<node name>("ID", HTTPMethod, "URL", <variadic list of constraints>, <variadic list of child nodes>)

<constraint name>(<list of parameters that depend on the constraint>)


StaticNode(
  "T_1", GET, "https://httpbin.org/json",
  ExistConstraint("object.array[12]", FLOAT),
  MatchConstraint("object.array[12]", FLOAT, 15.5),
  StaticNode(
    "T_1", GET, "https://httpbin.org/json",
    ExistConstraint("object.array[12]", FLOAT),
    MatchConstraint("object.array[12]", FLOAT, 15.5),
    StaticNode(
      "T_1", GET, "https://httpbin.org/json",
      ExistConstraint("object.array[12]", FLOAT),
      MatchConstraint("object.array[12]", FLOAT, 15.5)
    )
  )
)
