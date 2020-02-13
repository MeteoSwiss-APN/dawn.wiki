# Splitting

Proposed on: 2020/02/13

Problem: gtclang can write sir, but if we only have that, there’s no executable to consume it, instead, custom code has to be written
Furthermore, the interfaces (and where they are) between gtclang and dawn, and the back ends are difficult to find and not documented

Steps in epic:
1. Define extra executables built along with gtclang:
    - gtclang-frontend (front end to sir)
    - dawn-opt (sir or iir to optimized iir)
    - dawn-backends (iir to codegen).
Options will be split between the three parts of the projects.

2. Split dawn into dawn-opt and dawn-codegen projects with dawn-codegen relying on dawn-opt

3. Split the SIR and IIR into a separate project, called dawn-irs. Then, gtclang and dawn-codegen will depend only on dawn-irs for the protobuf and c++ data structures.