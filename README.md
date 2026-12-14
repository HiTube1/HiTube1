

    

### About

Systems programmer focused on **compilers, native x86-64 code generation, custom programming languages, and low-level game engineering**.  
Building fast, deterministic, zero-bloat native software in **Rust** and **C++**.

### Featured Project

| Project | Description | Stack | Repository |
| :--- | :--- | :--- | :--- |
| **Doom Console Edition** | Classic DOOM-inspired 3D/raycasting rendering right in the terminal | `C++` / `Terminal` | [HiTube1/Doom-console-edition](https://github.com/HiTube1/Doom-console-edition) |

### Core Stack & Architecture

```text
Languages   : Rust, C++20/23, x86-64 Assembly, Python
Compilers   : Lexer -> Pratt AST -> Sema -> SSA IR -> Linear Scan -> x86-64
Binaries    : Native PE32+ (.exe), ELF64 (Linux), Bare-Metal Flatbin
Platforms   : Windows (Win64 ABI) • Linux (SysV ABI) • Terminal / Console
```

### Engineering Principles

- **Zero hidden magic:** explicit memory layout, predictable ABI, deterministic builds.
- **Native performance:** lightweight binaries with minimal dependencies and tight memory budgets.
- **Clean architecture:** modular crates, strict compiler lints, automated end-to-end verification.

### Currently Building

- Designing a new **cleanroom systems programming language in Rust** with a native x86-64 backend and zero external C compiler dependencies.


