Code Conventions

__Renaming of serialized variables:__
- Use [FormerlySerializedAs(“AlterVariablenName”)] attribute

__Name conventions for classes__
- abstract classes:
  - Prefix: A 
  - Example: ANameOfClass
- Interfaces:
  - Prefix: I 
  - Example: INameOfInterface
- Own prefixe: 
  - Related classes of a system may have their own prefixes, separated by "_".
  - Example: KI-System: AI_ANode, AI_ATree, AI_Info, AI_IFoo, …

__Methoden__

- Method names: 
  - Camel-Case
  - Shall be written as verb expression

- Order of the methods in classes: 
  1. Unity function
  2. Public method
  3. Protected method
  4. Private method

- Method length: 
  - Max 42 lines. Signature is not included


__Formatting of brackets:__

- No line breaks for related if-else if-else blocks -> block belongs together
- ALWAYS put brackets, even with single-line source code
- Brackets start in the next line

__Comments:__

Documentation:
Methods for interfaces should be documented
Documentation for public methods is mandatory


__Variables in classes:__

- Variables are at the top of the class
- Private and protected variables start with an underscore. e.g. _actor

__Variable initializations:__

- float initialization with .f at the end
- double initializations with .d at the end

__? and ?? and ?. operators__

- ?. may only be used once in a line




