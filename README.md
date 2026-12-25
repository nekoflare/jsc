# jsc

An ahead-of-time compiler from JavaScript to C. It's what
[TypeScriptOS](https://github.com/nekoflare/typescript-os) is built with: the
system's TypeScript, its npm packages included, goes through `tsc` and esbuild,
then through `jsc`, and becomes a kernel.

It compiles JavaScript as it's specified (modules, strict mode), not a typed
subset of it: closures, classes, generators, async functions, destructuring,
`import()`, BigInt, exceptions. What V8 does is right, its error messages
included. The C it writes is GNU C11, for GCC and Clang.

**It isn't a program's whole way to an executable.** The C calls a runtime (the
garbage collector, objects, strings, the built-ins, promises):
[jsc-freestnd-env](https://github.com/nekoflare/jsc-freestnd-env), which needs no C
library and no operating system, and has one for Linux to try it with. The two go
together, version by version; TypeScriptOS has both as submodules, and the tests of
the language (`tests/` there: programs whose output is compared with node's, more
than 170, and test262). Where a comment here names a file in `kernel/runtime/`, it's
the runtime's, and in the rest of `kernel/`, or in `packages/`, TypeScriptOS's.

## Using it

It takes a Node.js that runs TypeScript as it is (26 is what it's tested with):

```sh
npm install
node src/main.ts hello.js -o hello.c
```

What becomes of `hello.c` then is in
[the runtime's README](https://github.com/nekoflare/jsc-freestnd-env#using-it).

The rest of its options is at the top of [src/main.ts](src/main.ts): a program's
modules compiled one at a time (`--module-id`), the architecture (`--arch`:
x86-64, aarch64, riscv64, loongarch64), debug information that leads back to the
TypeScript (`-g`), and a TypeScriptOS driver of its own (`--sdk`).

## How it's made

It parses with oxc's parser (`oxc-parser`), resolves names itself, and writes C as
text. Values are NaN-boxed.

| | |
|---|---|
| `main.ts` | the command line |
| `ast.ts`, `scope.ts` | the syntax tree, and whose each name is |
| `codegen.ts`, `stmt.ts`, `expr.ts` | modules and functions, statements, expressions |
| `cbuild.ts`, `value.ts` | the C's text, and how values look in it |
| `numeric.ts`, `typed.ts`, `inline.ts`, `purity.ts`, `constant.ts` | what makes it fast: numbers in registers, typed arrays indexed directly, small functions inlined, constants folded |
| `asm.ts` | inline assembly, an intrinsic with GNU's extended asm's meaning |
| `interface.ts`, `late.ts` | what modules know of each other, and those that are linked in while the program runs |
| `debug.ts`, `sdk.ts`, `arch.ts` | source maps, drivers, architectures |

## Licence

MIT.
