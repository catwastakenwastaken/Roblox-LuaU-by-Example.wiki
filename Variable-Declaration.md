In Lua(U), you can declare a variable a few different ways:
- Locally -> Stored locally within the file, and cannot be accessed in other files
- Globally -> Stored globally, and can be accessed in other files
- In _G -> Stored in the _G table (global table), and can be accessed by any file using _G.VariableName
- In a Table (similar to _G) -> Stored as a Key-Value pair in a table (see Arrays & Dictionaries)

e.g.
```luau
local foo = "foo" -- Local variable declaration

bar = "bar" -- Global variable declaration

_G.ReallyBigNumber = 12509815 -- Variable declaration in _G

local exampleTable = {
    VariableInTable = "Hello, world!", -- Variable declaration within another variable (see Arrays & Dictionaries)
}
```

By default, variable types are dynamic and inferred by the Lua(U) interpreter at runtime.