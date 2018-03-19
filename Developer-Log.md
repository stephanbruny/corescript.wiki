## March

I decided to implement JIT-compilation, due to weak performance of AST-interpretation.  
It took many tries to figure out the right direction to go.  
First, I experimented with MSIL-generation via `System.Reflection.Emit`, which turned out to be really hard for a dynamic language.  
It's fairly hard to debug at runtime, and documentation is a bit lacking.  
So instead, I took a few other steps, by writing an s-expression-transpiler as an exercise.  
This may be a good base for implementing a WebAssembly-backend later on.  
However, now I'm making quiet of a progress, using `System.Linq.Expressions`.
JIT-Compilation is just a few lines away...