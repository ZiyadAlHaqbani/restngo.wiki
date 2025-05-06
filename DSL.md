# REST'nGO contains a DSL interface for those who wish to avoid the test builder.
## Syntax:
The DSL's syntax models that of a simple recursive function call, it prioritizes clarity and type safety over flexibility, the snytax doesn't excatly model the internal behavior/structure of the test tree, but contains enough information for users to understand written tests quickly, and its function call style syntax means that many code editors can format it without issues.
the syntax for nodes is of form:
<node name>("ID", HTTPMethod, "URL", <variadic list of constraints of any type>, <variadic list of child nodes of any type>)

and for constraints:
<constraint name>(<a list of parametrs that depend on the constraint>)

example:
<ndoe name> = StaticNode
"ID" = "T_1"
HTTPMethod = GET
"URL" = "https://httpbin.org/json"
<variadic list of constraints of any type> = ExistConstraint("object.array[12]", FLOAT), MatchConstraint("object.array[12]", FLOAT, 15.5)
<variadic list of child nodes of any type> = has the same syntax as the original node, and a node can have several child nodes, who in turn have children of their own, nodes must be the last parameter in a node.
we will repeat the same node twice to show a 3 nodes long test list.

final result = StaticNode("T_1", GET, "https://httpbin.org/json", ExistConstraint("object.array[12]", FLOAT), MatchConstraint("object.array[12]", FLOAT, 15.5), 
)