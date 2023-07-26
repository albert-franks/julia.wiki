
![Julia_Programming_Language_Logo svg](https://github.com/albert-franks/julia/assets/131367497/5b1bb608-a875-4c5d-b150-55cd8edb8de8)

# **Repository Overview**

This repository contains several programs that I have written while learning the Julia programming language. 

* /juliaacademy: this folder contains programs that I wrote to replicate and expand the contents of various courses offered by Julia Academy ( https://juliaacademy.com/).

# **About Julia**

The official Julia documentation offers the following presentation:

Scientific computing has traditionally required the highest performance, yet domain experts have largely moved to slower dynamic languages for daily work. We believe there are many good reasons to prefer dynamic languages for these applications, and we do not expect their use to diminish. Fortunately, modern language design and compiler techniques make it possible to mostly eliminate the performance trade-off and provide a single environment productive enough for prototyping and efficient enough for deploying performance-intensive applications. The Julia programming language fills this role: it is a flexible dynamic language, appropriate for scientific and numerical computing, with performance comparable to traditional statically-typed languages.

Because Julia's compiler is different from the interpreters used for languages like Python or R, you may find that Julia's performance is unintuitive at first. If you find that something is slow, we highly recommend reading through the [Performance Tips](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-tips) section before trying anything else. Once you understand how Julia works, it's easy to write code that's nearly as fast as C.

Julia features optional typing, multiple dispatch, and good performance, achieved using type inference and [just-in-time (JIT) compilation](https://en.wikipedia.org/wiki/Just-in-time_compilation) (and [optional ahead-of-time compilation](https://github.com/JuliaLang/PackageCompiler.jl)), implemented using [LLVM](https://en.wikipedia.org/wiki/Low_Level_Virtual_Machine). It is multi-paradigm, combining features of imperative, functional, and object-oriented programming. Julia provides ease and expressiveness for high-level numerical computing, in the same way as languages such as R, MATLAB, and Python, but also supports general programming. To achieve this, Julia builds upon the lineage of mathematical programming languages, but also borrows much from popular dynamic languages, including [Lisp](https://en.wikipedia.org/wiki/Lisp_(programming_language)), [Perl](https://en.wikipedia.org/wiki/Perl_(programming_language)), [Python](https://en.wikipedia.org/wiki/Python_(programming_language)), [Lua](https://en.wikipedia.org/wiki/Lua_(programming_language)), and [Ruby](https://en.wikipedia.org/wiki/Ruby_(programming_language)).

The most significant departures of Julia from typical dynamic languages are:

* The core language imposes very little; Julia Base and the standard library are written in Julia itself, including primitive operations like integer arithmetic.
* A rich language of types for constructing and describing objects, that can also optionally be used to make type declarations.
* The ability to define function behavior across many combinations of argument types via [multiple dispatch](https://en.wikipedia.org/wiki/Multiple_dispatch).
* Automatic generation of efficient, specialized code for different argument types.
* Good performance, approaching that of statically-compiled languages like C.
* Although one sometimes speaks of dynamic languages as being "typeless", they are definitely not: every object, whether primitive or user-defined, has a type. The lack of type declarations in most dynamic languages, however, means that one cannot instruct the compiler about the types of values, and often cannot explicitly talk about types at all. In static languages, on the other hand, while one can – and usually must – annotate types for the compiler, types exist only at compile time and cannot be manipulated or expressed at run time. In Julia, types are themselves run-time objects, and can also be used to convey information to the compiler.

While the casual programmer need not explicitly use types or multiple dispatch, they are the core unifying features of Julia: functions are defined on different combinations of argument types, and applied by dispatching to the most specific matching definition. This model is a good fit for mathematical programming, where it is unnatural for the first argument to "own" an operation as in traditional object-oriented dispatch. Operators are just functions with special notation – to extend addition to new user-defined data types, you define new methods for the + function. Existing code then seamlessly applies to the new data types.

Partly because of run-time type inference (augmented by optional type annotations), and partly because of a strong focus on performance from the inception of the project, Julia's computational efficiency exceeds that of other dynamic languages, and even rivals that of statically-compiled languages. For large scale numerical problems, speed always has been, continues to be, and probably always will be crucial: the amount of data being processed has easily kept pace with Moore's Law over the past decades.

Julia aims to create an unprecedented combination of ease-of-use, power, and efficiency in a single language. In addition to the above, some advantages of Julia over comparable systems include:

* Free and open source ([MIT licensed](https://github.com/JuliaLang/julia/blob/master/LICENSE.md)).
* User-defined types are as fast and compact as built-ins.
* No need to vectorize code for performance; devectorized code is fast.
* Designed for parallelism and distributed computation.
* Lightweight "green" threading ([coroutines](https://en.wikipedia.org/wiki/Coroutine)).
* Unobtrusive yet powerful type system.
* Elegant and extensible conversions and promotions for numeric and other types.
* Efficient support for [Unicode](https://en.wikipedia.org/wiki/Unicode), including but not limited to [UTF-8](https://en.wikipedia.org/wiki/UTF-8).
* Call C functions directly (no wrappers or special APIs needed).
* Powerful shell-like capabilities for managing other processes.
* Lisp-like macros and other metaprogramming facilities.

Source: https://docs.julialang.org/en/v1/

# **Julia vs. Python**

![Capture](https://github.com/albert-franks/julia/assets/131367497/ba6acc48-0a52-46e4-86dd-b1c81dab295f)

Python is an interpreted, object-oriented, high-level and multi-paradigm programming language with dynamic semantics. 

* **Interpreted:** a programming language that cannot be translated directly by the machine. Instead, it must be read and executed by another program known as the interpreter. 
* **Object-oriented:** along with other well known programming languages, it relies on objects containing data and code, such as lists, classes, tuples etc. 
* **High-level:** Python simplifies the programming experience as the language makes abundant use of natural language keywords and limits the programmer's exposure to certain technical areas of the computing process, such as memory management. Furthermore, Python is well known for its high-level built-in data structures that makes it an excellent choice for rapid application development and data analytics.
* **Multi-paradigm:** Python supports multiple programming paradigms, i.e., approaches/styles to solve problems. Three typical paradigms that can be used when writing Python programs are: imperative, object-oriented and functional. 
* **Dynamic semantics:** in programming languages like C variables can be imagined as memory slots where the programmer "puts" a value, e.g., `int j = 1`. In Python, variables can be seen as pointers to other slots where the programmer "puts" values. In this environment, the programmer is not forced to declare the variable itself and the "target", i.e., where the variable is pointing, can be dynamically updated, e.g., `j = 3` (line 10) and `j = "hello"` (line 20).

Python was created in 1991 by Guido van Rossum as a successor to his previous language ABC. 

Julia was founded in 2009 and launched in 2012. Like Python, this younger programming language belong to the high-level languages family and relies on dynamic semantics. However, one of the key differences between Julia and Python lies on the fact that Julia is a compiled language that attains performances comparable to those of flagship statically typed languages like C++.

* **Compiled:** a programming language that does not required an interpreter program. Instead, the code is converted into a machine readable code that can be executed by the processor.
* **High-performance:** a programming language that is capable of processing large datasets and solve complex problems at high speed when compared to alternative languages.

As stated by the leaders of the team behind Julia, this programming language was created to resolve the inadequacies of other programming languages while also integrating the unique and desirable features of the same languages, i.e., high level and dynamic nature of Python while achieving performances that can compete with those of C++.
Unsurprisingly, Julia excels in scientific computing. The language uses multiple dispatches as its central programming paradigm and supports parallelism in three primary levels, namely: Julia co-routines (green threading), multi-threading, and multi-core or distributed processing.

* **Multiple dispatches:** in this programming paradigm the programmer can define a function with multiple associated methods, each one covering a different combination of argument types. By building on this paradigm, Julia allows the programmer to obtain a high degree of abstraction, i.e., a function can be easily re-used in different circumstances, while maintaining a simple syntax with respect to other languages.
* **Co-routines:** co-routines provides a clean and simple path for defining one or more tasks that can be executed through the program. A target function, e.g., an iterator-like that updates the value of an object, is wrapped in the `Task()` method which is later executed one or multiple times individually, i.e., via the `consume()` method, or through a standard loop.
* **Multi-threading:**
* **Distributed processing:**


Sources: 

https://devathon.com/blog/julia-vs-python-which-programming-language-is-better/

https://medium.com/pathtoai/what-makes-python-so-special-e458a185e2b8

# **Useful Sources**

Official website: https://julialang.org/

Official documentation: https://docs.julialang.org/en/v1/

Official blog: https://julialang.org/blog/

Official community: https://julialang.org/community/

Julia academy: https://juliaacademy.com/
