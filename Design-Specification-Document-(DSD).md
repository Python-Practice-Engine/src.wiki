# Design Specificattion Document
## Likely Changes

## Unlikley Changes

## Concepts

## Modules
### Module Secrets
| Modules     |    Secrets    |  Traceability |
|-------------|:-------------:|------:|
| IDE         | Provides a bridge connection between the Python code relevant modules and the front-end/UI modules.  | [TODO](https://github.com/Python-Practice-Engine/src/wiki/SRS) |
| Skulpt      | Compiles Python code into Javascript while also providing a suitable runtime environment for the code execution. | [TODO](https://github.com/Python-Practice-Engine/src/wiki/SRS) |
| Code Mirror | Provides UI standard elements for the code editor portion of the IDE, elements such as a number line, Python syntax highlighting, etc. |    [TODO](https://github.com/Python-Practice-Engine/src/wiki/SRS) |

### Modules Interface Specification (MIS)

### Skulpt Module

#### Template Module 
Skulpt

#### Uses
None

#### Syntax
#### Exported Constants
None

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| Skulpt |  | Skulpt |  |
#### Semantics
#### State Variables
document: *DOM Object*

codeInput: *string*

codeOutput: *string*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new Skulpt():
 - output: out := self
 - transitions: codeInput, codeOutput, document

componentDidMount():
 - transition: document := Inserts third-party plugin *Skulpt* for the creation of a Python interpreter.

componentDidMount():
 - transition: document := Unloads third-party plugin *Skulpt*, used for cleanup of the method.

render():
 - output: out := Front-end html constituting the code editor protion of the IDE Interface Module.

interpreter():
 - transition: codeOutput := Compiles Python code into Javascript which is then executed using the internal run-time environment provided by the third-party plugin.

getElementById(*string*: id):
 - output: out := First *Object* with the specified ID.

outf(*string*: text):
 - transition: codeOutput := Appends *text* to the pre element constituting the *output* of the Python code execution.
 
builtinRead(x):
 - output: out := Configuration of code editor input for Python.

## SRS Changes

## Dependencies 

## Significant Design 