# Dawn Toolchain Components

In many aspects, the Dawn toolchain code organization is designed to follow the component structure in LLVM. There are frontends that write to a stencil intermediate representation (SIR), an optimizer that lowers this to a internal parallel intermediate representation (IIR) and runs optimization pass groups, then code generation backends that take this internal intermediate representation and generate code that can be understood by system compilers.

As far as possible, dawn provides multiple ways of accessing its features: a C++ library with documented public interface, python bindings, and command line tools to access each toolchain component.

## Frontend

The GT4Py frontend (not part of this repository), can write out the SIR that the Dawn toolchain consumes. However, the Dawn toolchain comes with one built-in embedded C++ frontend called GTClang. While originally a research project, this remains here mostly a proof of concept for ease of debugging. There are two methods to use this frontend:

1. C++ library:
```
std::shared_ptr<dawn::SIR>
gtclang::run(const std::string& fileName, const gtclang::ParseOptions& options = {})
```
This takes a C++ file (`fileName`) and parsing options, and emits SIR.

2. From the command line:

a. Parsing utility
```
$ gtclang/bin/gtc-parse
```
This takes a C++ DSL file and writes SIR to file (if `-o outfile.sir`) or stdout.

b. End-to-end executable (**deprecated**)
```
$ gtclang/bin/gtclang
```
This is the end-to-end embedded C++ compiler using the GTClang DSL language.

## Optimizer

This is the core of the Dawn toolchain, and contains passes that lower from SIR to IIR, and optimize the IIR, e.g. reordering statements and fusing loops.

1. C++ library:
