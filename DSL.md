# REST'nGO contains a DSL interface for those who wish to avoid the test builder.
## Syntax:
The DSL's syntax models that of a simple recursive function call, it prioritizes clarity and type safety over flexibility, the snytax doesn't excatly model the internal behavior/structure of the test tree, but contains enough information for users to understand written tests quickly, and its function call style syntax means that many code editors can format it without issues.
the syntax for nodes is of form:
<node name>("ID", HTTPMethod, "URL", <variadic list of constraints of any type>, <variadic list of child nodes of any type>)

an example would be:
<ndoe name> = StaticNode
"ID" = "T_1"
HTTPMethod = GET
"URL" = "https://httpbin.org/json"
<variadic list of constraints of any type> = ExistConstraint()