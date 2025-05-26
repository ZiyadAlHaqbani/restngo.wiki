
# REST'nGO DSL Interface

The DSL interface is an alternative to the ```builder``` package, for those who want to avoid the tree builder pattern and would like something more declarative.



## Syntax

The DSL's syntax models that of a simple recursive function call. It prioritizes clarity and type safety over flexibility. The syntax doesn't exactly model the internal behavior or structure of the test tree, but contains enough information for users to understand written tests quickly. Its function-call style syntax also means that many code editors can format it without issues.
variadic parameter lists MUST support trailing commas.

### Tokens
#### ID
ID is a string literal that represents the ID of the enclosing node, its used for visualization and for...

#### HTTP Method
HTTP Method represents the http method used to perform the request, the current options are: ```GET, SET```.

#### URL
URL is a string literal that represents the target URL for the enclosing node, note that for the use of query builder, we don't support URLs that already include '?' queries, like: ```https://google.com?q=test```.

#### Field
Field is simply a string literal, it represents the location of the field relative to the response JSON object, for example: ```[12].users[0]``` would mean first finding the 12th entry in the response array, then accessing the users field of the 12th object, and finally getting the first elements in the users array.

#### Type
Type refers to the 5 JSON types and can be: ```BOOL, FLOAT, STRING, ARRAY, OBJECT```.

#### Value
Value is a polymorphic token, as it can be one of the 5 JSON types, and each has a specific form, for example ```BOOL``` values can be: ```true, false```, ```FLOAT``` are just number literals like: ```534.34```,  ```STRING``` is the simplest and is just a string literal like: ```"TEST"```, ```ARRAY, OBJECT``` are JSON representation, which means that users will have to inline entire JSON objects/arrays if they want to use their values in a test, this is why [include](###Include) exists, to import entire ```.json``` files in user tests.

### Constraints
Constraints are a condition that applies to the node response bodies/headers, it can check if a specific field exists in the JSON response, like in [ExistConstraint](####ExistConstraint), or even check if a that field has a specific value like in [MatchConstraint](####MatchConstraint)...

#### ExistConstraint
ExistConstraint([Field](####Field), [Expected Type](####Type))

#### MatchConstraint
MatchConstraint([Field](####Field), [Expected Type](####Type), [Expected Value](####Value))

### Nodes
A node represents the smallest test possible, it includes all the details of the http request, and can includes a list of [constraints](###constraints) that must be satisfied for the test to pass.
nodes can also include child nodes, a test can be a simple sequential list of nodes or a tree of test nodes, (TODO: if a node fails only its branch fails, and other branches can continue).
#### StaticNode
StaticNode([ID](####ID), [HTTP Method](####http-method), [URL](####url), <variadic list of [constraints](###constraints)\>)


### Example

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
