# 💡 Compiled vs Interpreted vs JIT Compilation

> **TL;DR:** Compiled code runs directly on hardware, interpreted code is executed line‑by‑line, and JIT blends both by turning hot bytecode into native machine code at runtime.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine you have a recipe. With a compiled language, you write the recipe once, then a master chef pre‑cooks everything into a ready‑to‑eat dish that you can serve instantly – no extra work when guests arrive. With an interpreted language, you hand the raw recipe to a kitchen helper who reads each step aloud and does the cooking right then, so the meal takes longer to appear but you can change the recipe on the fly. JIT is like having a smart sous‑chef who watches which dishes are ordered most often; for those popular orders, he quickly learns the best shortcuts and starts pre‑preparing parts of the dish while still being able to adjust the recipe for the occasional special request.

So, compiled is “cook once, serve many,” interpreted is “cook as you read,” and JIT is “cook as you read, but speed up the repeats.” This lets developers pick the right style for speed, flexibility, or a mix of both, just like choosing between a frozen pizza, a fresh‑made salad, or a kitchen that learns your favorite orders.

---

## 🔍 The Technical Deep-Dive

At the OS level, an AOT (Ahead‑of‑Time) compiler translates source code into machine instructions, emitting an ELF/PE executable that the loader maps into memory, resolves symbols, and hands control to the entry point. The CPU executes these instructions directly, benefiting from static optimizations like inlining, constant folding, and register allocation performed during compilation. No runtime translation overhead exists, but the binary is tied to a specific ISA and often to a particular OS ABI.

Interpreted execution starts with a source parser that builds an abstract syntax tree (AST). The interpreter walks the AST or a bytecode stream, dispatching each operation via a switch‑case or threaded code. Each dispatch incurs a branch misprediction cost and prevents the CPU from seeing long instruction streams, limiting instruction‑level parallelism. Memory usage is higher because the interpreter must retain the AST/bytecode and runtime data structures. However, the same bytecode can run on any platform that hosts the interpreter, providing maximal portability.

JIT (Just‑In‑Time) compilation sits between the two. Source is first compiled to an intermediate representation (IR) or bytecode (e.g., Java class files, V8's Ignition bytecode). The VM’s interpreter executes this IR while a profiling subsystem records execution frequencies, branch outcomes, and type feedback. When a method or loop crosses a hot‑code threshold, the JIT compiler (e.g., HotSpot C2, V8 TurboFan) re‑optimizes that region: it performs aggressive inlining, escape analysis, and speculative optimizations based on the collected type profiles. The generated native code is placed in an executable memory region (often via mmap with PROT_EXEC) and patched into the call site. If later assumptions are invalidated (e.g., a previously monomorphic call becomes polymorphic), a de‑optimization stub reverts execution back to the interpreter, preserving correctness. JIT thus trades a modest warm‑up latency for peak performance that can rival AOT‑compiled code while retaining the flexibility of a VM.

Across all models, the OS contributes page‑fault handling, memory protection, and scheduling. AOT binaries benefit from static linking or dynamic linking via the loader, while VMs allocate executable heaps and must manage code cache eviction. Profiling data in JIT systems is often stored in per‑thread buffers to avoid contention, and the VM may emit machine code using a platform‑specific assembler backend that respects calling conventions and SIMD extensions. The overall pipeline—source → (AOT compile | bytecode compile) → (interpreter ↔ JIT) → native execution—defines the trade‑offs in latency, throughput, and portability.

### 📊 Comparison Matrix

| Feature | Compiled (AOT) | Interpreted | JIT |
|---|---|---|---|
| Execution Model | Direct native execution | Walks AST/bytecode at runtime | Starts interpreted, hot paths become native |
| Startup Time | Fast (binary load) | Slow (parsing & interpretation) | Moderate (initial interpretation, then warm‑up) |
| Peak Performance | High (static optimizations) | Low (dispatch overhead) | High (runtime profiling + aggressive optimizations) |
| Memory Overhead | Binary + static libs | Interpreter + bytecode + runtime data | Interpreter + bytecode + JIT code cache |
| Portability | Platform‑specific binary | Highly portable bytecode | Portable bytecode, but JIT may need platform‑specific backends |
| Typical Use Cases | System software, games, embedded | Scripting, rapid prototyping | Large‑scale services, web apps, JVM languages |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph LR
    A[Source Code] -->|AOT Compiler| B[Native Binary]
    A -->|Bytecode Compiler| C[Bytecode]
    C --> D[Interpreter Loop]
    D -->|Profiling Hot Code| E[JIT Compiler]
    E --> F[Optimized Native Code]
    F -->|Patch Call Site| D
    B --> G[OS Loader & Execution]
    F --> G
```

---

## 🛠️ Real-World Production Scenarios

1. **High‑Frequency Trading Engine (C++)**: Latency in microseconds matters; firms compile C++ with aggressive AOT flags, link statically, and pin the binary to a specific CPU architecture. The deterministic execution path and lack of runtime overhead give the edge needed for market‑making.
2. **Data Science Notebook (Python)**: Analysts write exploratory scripts that change frequently. The Python interpreter provides instant feedback without a compile step, and the ecosystem (NumPy, pandas) offers C‑extensions for heavy lifting, making pure interpretation the most productive choice.
3. **Scalable Web Service (Java on HotSpot or Node.js on V8)**: The service starts with interpreted bytecode, but as request patterns stabilize, the JIT compiles hot request handlers into optimized machine code, delivering throughput comparable to native while retaining cross‑platform deployment and rapid iteration.

---

## ⚠️ Common Myths & Gotchas

1. **"Interpreted languages are always slower than compiled ones"** – Modern JITs can produce code that rivals hand‑written C++ for many workloads; the slowdown is often in start‑up or non‑hot paths.
2. **"AOT eliminates all runtime overhead"** – Even compiled binaries incur OS‑level costs (loading, relocation, page faults) and may still use runtime libraries for memory management.
3. **"JIT only exists for Java"** – JIT techniques are employed in many runtimes: V8 (JavaScript), PyPy (Python), .NET Core, LuaJIT, and even ahead‑of‑time compiled languages can embed a small JIT for dynamic features.

---

## 🔗 Authoritative References & RFCs

- https://openjdk.org/jeps/165  
- https://v8.dev/blog/turbo-fan  
- https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html  
- https://docs.python.org/3/library/dis.html
