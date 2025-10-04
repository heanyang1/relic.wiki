Relic used to be a interpreter that can be compiled to WASM and be run in the browser. It also had a function that can display the whole environment as a graph. However, I abandoned it for some reasons:
1. The interpreter becomes redundant after a JIT compiler was added.
2. I haven't find a way to run everything (compiler, runtime, debugger, packages) on the web.
3. The code gets ugly when I have to consider both WASM and x86 targets.

You can checkout the `interpreter` and follow the instruction to build the web interpreter.