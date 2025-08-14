Relic used to be a interpreter that can be compiled to WASM and be run in the browser. It also had a function that can display the whole environment as a graph. However, I abandoned it since the interpreter becomes redundant after a JIT compiler was added, and I haven't find a way to run everything (compiler, runtime, packages) on the web.

You can checkout one of the early version of Relic and run the web interpreter:
```sh
git checkout 48298b3f
cargo install wasm-pack
wasm-pack build --target web
npm start # or whatever HTTP server
```

> [!Warning]
> The interpreter is abandoned. I will NOT fix any issue related to it.
