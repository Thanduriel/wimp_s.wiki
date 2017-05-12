naming:
* functions and types in CamelCase (capital letter)
* variables in camelCase (begin is small)
* protected or private member variables have prefix m_
* function parameters start with _
* file endings: ".cpp" and ".hpp"

structure:
* braces for scopes generally in a new line
* use sensible namespaces, usually corresponding to the file structure
* function definitions in source files, one liners (get,set,...) can be inline
* use const where applicable (especially for parameters(const&) and functions!)
* if possible use predeclarations instead of #include in headers to keep compile times low
* tabs for indentation