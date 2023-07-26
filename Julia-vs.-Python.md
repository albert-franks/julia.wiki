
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
* **Co-routines:** co-routines provide a clean and simple path for defining one or more tasks that can be executed through the program. A target function, e.g., an iterator-like that updates the value of an object, is wrapped in the `Task()` method which is later executed one or multiple times individually, i.e., via the `consume()` method, or through a standard loop.
* **Multi-threading:** multithreading is the ability of a single core in a multi-core processor to provide multiple threads of execution concurrently.
* **Distributed processing:** a specific task can be broken up into functions, and the functions are dispersed across two or more interconnected processors.


Sources: 

https://devathon.com/blog/julia-vs-python-which-programming-language-is-better/

https://medium.com/pathtoai/what-makes-python-so-special-e458a185e2b8

https://en.wikipedia.org/wiki/Multithreading_(computer_architecture)

https://www.ibm.com/docs/en/zvm/7.2?topic=considerations-distributed-processing
