# Coding Style
* Tabs are 4 spaces. No tab characters
* C++ code is preferred, but if C code is required, strictly use [K&R style](https://en.wikipedia.org/wiki/Indent_style#K.26R_style) along with all_lowercase_naming for functions to indicate C code
* For C++, strictly use [Allman style](https://en.wikipedia.org/wiki/Indent_style#Allman_style) and use CamelCaseNaming for functions and methods
* Preferred column length is 80, but this is optional

# Coding Guidelines
* **Don't reinvent the wheel and maintain multiplatform compatibility** - If a structure or functionality is in the STL or Boost, use it, unless it needs to be in the main emulation loop and is so heavy that the performance takes a huge hit as shown by profiling. Only as a last option should custom code be written, and it should be written in a way that is compatible with or serves multiple platforms.
* **Keep the architecture modular** - Components should be easily interchangeable regardless of implementation details, as long as the interface for that particular component is fulfilled. Don't worry about the cost of vtables.