# Dawn Toolchain Components

In many aspects, the Dawn toolchain code organization is designed to follow the component structure in LLVM. Dawn accepts a stencil intermediate representation (SIR) that frontends output, an optimizer that lowers this to a internal parallel intermediate representation (IIR) and runs optimization pass groups, then code generation backends that take this internal intermediate representation and generate code that can be understood by system compilers.

As far as possible, Dawn provides multiple ways of accessing its features: a C++ library with documented public interface, python bindings, and command line tools to access each toolchain component.

## Frontend

The GT4Py frontend (not part of this repository), can write out the SIR that the Dawn toolchain consumes. However, the Dawn toolchain comes with one built-in embedded C++ frontend called GTClang. While originally a research project, it remains here mostly a proof of concept for ease of debugging. There are two methods to use this frontend:

1. C++ library:
```
std::shared_ptr<dawn::SIR>
gtclang::run(const std::string& fileName, const gtclang::ParseOptions& options = {})
```
This takes a C++ file (`fileName`) and parsing options, and emits SIR.

2. Command line interface:

a. Parsing utility
```
$ gtclang/bin/gtc-parse
```
This takes a C++ DSL file and writes SIR to file, if `-o outfile.sir`, or stdout.

b. End-to-end executable (**deprecated**)
```
$ gtclang/bin/gtclang
```
This is the end-to-end embedded C++ compiler using the GTClang DSL language that runs the frontend, optimizer, and when not given the `-fnocodegen` flag, the backend code generator. The backend may be selected by `-backend=<backend>` where `<backend>` is one of the code generation backends.

## Optimizer

This is the core of the Dawn toolchain, and contains passes that lower from SIR to IIR, and optimize the IIR, e.g. reordering statements and fusing loops. Methods to access this are:

1. C++ library:
a. Lower from SIR to IIR, and optimize IIR
```
/// @brief Lower to IIR and run groups
std::map<std::string, std::shared_ptr<iir::StencilInstantiation>>
run(const std::shared_ptr<SIR>& stencilIR, const std::list<PassGroup>& groups,
    const Options& options = {});

/// @brief Use strings in place of C++ structures
std::map<std::string, std::string> run(const std::string& sir,
                                       SIRSerializer::Format format = SIRSerializer::Format::Json,
                                       const std::list<dawn::PassGroup>& groups = {},
                                       const Options& options = {});
```

b. Optimize IIR
```
/// @brief Run groups
std::map<std::string, std::shared_ptr<iir::StencilInstantiation>>
run(const std::map<std::string, std::shared_ptr<iir::StencilInstantiation>>&
        stencilInstantiationMap,
    const std::list<PassGroup>& groups, const Options& options = {});

/// @brief Use strings in place of C++ structures
std::map<std::string, std::string>
run(const std::map<std::string, std::string>& stencilInstantiationMap,
    IIRSerializer::Format format = IIRSerializer::Format::Json,
    const std::list<dawn::PassGroup>& groups = {}, const Options& options = {});
```

## Code Generation

```
/// @brief Compile SIR to a translation unit
std::unique_ptr<codegen::TranslationUnit>
compile(const std::shared_ptr<SIR>& stencilIR,
        const std::list<PassGroup>& passGroups = defaultPassGroups(),
        const Options& optimizerOptions = {},
        codegen::Backend backend = codegen::Backend::GridTools,
        const codegen::Options& codegenOptions = {});

std::string compile(const std::string& sir,
                    SIRSerializer::Format format = SIRSerializer::Format::Json,
                    const std::list<PassGroup>& passGroups = defaultPassGroups(),
                    const Options& optimizerOptions = {},
                    codegen::Backend backend = codegen::Backend::GridTools,
                    const codegen::Options& codegenOptions = {});
```