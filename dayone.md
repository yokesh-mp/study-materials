Python: Compile Time vs Run Time, Execution Model and Garbage Collection
1. Basics

Compile time vs run time

Compile time: the stage before the program runs, when the code is checked and translated. Syntax errors are caught here.
Run time: the stage while the program is executing. Errors such as division by zero happen here.
Memory aid: compile time is checking the bicycle before the ride, and run time is the ride itself.
	Compile time	Run time
When	Before execution	During execution
What happens	Code is checked and translated	Instructions are executed
Typical errors	Syntax errors	Division by zero, bad input, missing file

Three forms of code

Source code is what you write (.py, .java, .c).
Bytecode is an intermediate form that a virtual machine executes. It is not machine code.
Machine code is the binary instructions the CPU runs directly.

How each language runs

	C	Java	Python (CPython)
Compile step	Separate (gcc main.c -o main)	Separate (javac Main.java)	Automatic when you run
Output of compile	Machine code (executable)	Bytecode (.class)	Bytecode (in memory, .pyc when cached)
Executed by	OS and CPU directly	JVM	PVM (Python Virtual Machine)

Key terms

Interpreter: a program that executes code written in a language.
PVM: the part of CPython that executes Python bytecode.
JVM: the Java Virtual Machine, which executes Java bytecode.
CPython: the standard Python implementation, written mainly in C. It is what you get from python.org.
JIT (Just-In-Time) compiler: compiles frequently used bytecode into native machine code while the program runs.
Garbage collection (GC): automatically reclaiming memory of objects that are no longer used.
2. Interview-Level Depth
2.1 Linking it to your typing doubt

Static vs dynamic typing is about when types are checked.

Static (Java, C): types are checked at compile time. int x = "hello"; fails before the program runs.
Dynamic (Python): types are checked at run time. x = "hello" is fine, and an error only appears when an operation is actually invalid, like "5" + 3.

Strong vs weak typing is about how freely the language converts types implicitly.

Strong (Python, Java): no silent mixing of unrelated types. "5" + 3 raises TypeError in Python.
Weak (C, JavaScript): implicit conversions are common. In JavaScript, "5" + 3 gives "53".
Language	Static or dynamic	Strong or weak
Python	Dynamic	Strong
Java	Static	Strong
C	Static	Weak (implicit conversions, void*, casts)
JavaScript	Dynamic	Weak

The two axes are independent. "Dynamic" does not mean "weak".

2.2 What really happens when you run Python
Compile: CPython parses your source and compiles it to bytecode.
Execute: the PVM runs the bytecode instruction by instruction in its evaluation loop.
Cache: bytecode for imported modules is cached as .pyc files in __pycache__, to speed up later imports. The main script you run directly is compiled each time and not cached.

You can inspect the bytecode:

python
import dis

def add(a, b):
    return a + b

dis.dis(add)

Python is not purely "interpreted".
Saying "Python is interpreted" is a simplification. CPython compiles to bytecode and then interprets the bytecode. Compiled vs interpreted is a property of the implementation, not the language. Other implementations are PyPy (with JIT), Jython (runs on the JVM) and IronPython (runs on .NET).

Syntax errors vs runtime errors in Python

python
print("start")
print("Hello"      # missing )

Nothing prints, not even "start". The whole file is compiled first, so the SyntaxError is raised before execution begins.

python
print("start")
print(undefined_name)

This prints "start" and then raises NameError. That error only exists at run time, because Python resolves names when the line executes.

So even in Python, "compile time" errors exist, but they are limited to syntax. Type and name errors are found at run time.

2.3 Java execution and JIT
javac compiles .java to .class (bytecode) before execution.
The java command starts the JVM, which first interprets the bytecode.
The JVM watches for hot spots, code that runs very frequently, and the JIT compiler compiles them to native machine code.
Same bytecode does not mean same machine code. The JIT output depends on the CPU architecture and OS, and the JVM may optimise differently based on runtime profiling.

javac vs JIT

javac	JIT
Runs before execution	Runs during execution
.java → bytecode	Hot bytecode → machine code
Produces .class files	Produces machine code in memory

Why JIT is a trade-off

It costs CPU time and memory at run time (compilation plus profiling data).
It pays off for long-running programs that execute the same code repeatedly, like a server.
It gives little benefit to short scripts that finish in seconds.
Warm-up: a JVM is slower at first (cold) and reaches peak speed after hot code is compiled (warm).
JIT is not Java-only. JavaScript (V8), C# (.NET) and PyPy also use it.

Does CPython have a JIT?
Traditionally no. Python 3.13 added an experimental JIT that is off by default. Treat it as experimental when answering interviews.

2.4 Platform independence: Python vs Java

Both run on Windows, Linux and macOS, but the design differs.

Java: you compile once to bytecode, then any platform's JVM can run the same .class file. This is "Write Once, Run Anywhere".
Python: you ship the same source, and each platform has its own CPython build that compiles and runs it.
Python code can still break across platforms if it uses OS-specific features or incompatible dependencies.
2.5 Garbage collection in Python

CPython uses two mechanisms together:

Reference counting (primary). Every object keeps a count of how many references point to it. When the count drops to zero, the object is freed immediately.
Cyclic garbage collector (secondary). It finds groups of objects that reference only each other and are unreachable from the program, which reference counting alone can never free.
python
a = [10, 20, 30]
b = a
c = a
a = [40, 50]   # original list: 2 references left (b, c)
b = None       # 1 reference left (c)
c = None       # 0 references, freed immediately

Circular reference example

python
a = []
b = []
a.append(b)
b.append(a)

a = None
b = None
# Each list still holds a reference to the other (count never reaches 0),
# so reference counting cannot free them. The cyclic GC detects and frees them.

Useful facts

The cyclic GC is generational, with three generations. New objects start in the young generation, and survivors move to older ones that are checked less often.
gc.collect() forces a collection, gc.disable() turns the cyclic GC off, and sys.getrefcount(obj) shows the reference count (it is always one higher than you expect, because the call itself holds a reference).
del x removes the name, not the object. The object is freed only if that was the last reference.
Timing: reference counting is deterministic (freed the moment the count hits zero). Cyclic collection happens at unpredictable times.
Gotcha: string literals and small ints are cached or held by the code object, so name = "Rahul" followed by name = "Arun" will not visibly free "Rahul". When you demonstrate GC, use lists or custom objects.
Weak references (weakref) refer to an object without increasing its reference count.
2.6 Python GC vs Java GC (brief)
	CPython	Java (JVM)
Main approach	Reference counting	Tracing (reachability from GC roots)
Circular references	Needs a separate cyclic GC	Handled naturally, since unreachable means collectable
When memory is freed	Immediately at zero references (for non-cyclic objects)	At GC cycles, not immediately
Pauses	Minimal	Possible "stop-the-world" pauses, reduced by modern collectors such as G1 and ZGC
Control	gc module	System.gc() is only a hint, and the JVM decides
3. Interview Q&A

Q1. What is the difference between compile time and run time?
Compile time is before execution, when the code is checked and translated, and syntax errors are caught. Run time is during execution, when errors like division by zero or invalid input occur.

Q2. Does Python have a compile step?
Yes. CPython compiles source to bytecode automatically when you run the program. You just don't run a separate compile command.

Q3. Is Python interpreted or compiled?
Both. CPython compiles source to bytecode, then the PVM interprets that bytecode. Compiled or interpreted is a property of the implementation, not the language.

Q4. What is bytecode, and how is it different from machine code?
Bytecode is a platform-independent intermediate instruction set executed by a virtual machine (PVM or JVM). Machine code is binary for a specific CPU and runs directly on it.

Q5. What is a .pyc file?
It is cached bytecode stored in __pycache__. It speeds up importing modules by skipping recompilation if the source hasn't changed. It does not make the program run faster once loaded.

Q6. What is CPython? What other implementations exist?
CPython is the reference implementation of Python, written mainly in C. Others include PyPy (JIT), Jython (JVM) and IronPython (.NET).

Q7. What is the PVM?
The Python Virtual Machine is the execution engine in CPython that runs bytecode. It is part of the implementation, not a separate universal machine.

Q8. What is the difference between the JVM and the PVM?
The JVM executes Java bytecode and normally uses JIT compilation. The PVM executes Python bytecode and traditionally has no JIT. The bytecode formats are different and not interchangeable.

Q9. Why is Java called "Write Once, Run Anywhere"?
javac produces platform-independent bytecode, and every platform has its own JVM that can run it. The same .class file works everywhere.

Q10. Python also runs on Windows, Linux and macOS. So what's special about the JVM?
Python is portable because each OS has its own CPython that runs the same source. Java compiles once to bytecode and distributes that bytecode, while the platform-specific part is the JVM. Both are portable, and the design differs.

Q11. What is javac and what does the java command do?
javac compiles .java source to .class bytecode. java starts the JVM and runs the program.

Q12. What is JIT compilation?
The JVM compiles frequently executed ("hot") bytecode into native machine code at run time, so repeated execution is faster.

Q13. What is the difference between javac and JIT?
javac runs before execution and produces bytecode. JIT runs during execution and produces machine code in memory.

Q14. If bytecode is already portable, why does Java need JIT?
Bytecode gives portability, and JIT gives performance. They solve different problems. Interpreting bytecode is slow, so JIT compiles hot code to native code.

Q15. Why doesn't every language use JIT?
JIT has costs: compile time at run time, extra memory, and added complexity. Short programs don't benefit. Some languages prefer ahead-of-time (AOT) compilation, like C.

Q16. Will JIT-generated machine code be identical on Windows and Linux?
Not necessarily. Same bytecode does not mean same machine code. It depends on the CPU architecture, OS and the JVM's runtime profiling.

Q17. What is JVM warm-up?
When the JVM starts it runs "cold" (interpreting). As it identifies hot code and JIT-compiles it, performance improves ("warm"). This matters for benchmarking and for short-lived programs.

Q18. Which program benefits more from JIT: a 2-second calculator or a 24-hour banking service?
The banking service. It runs long enough and repeats the same code often enough to repay the JIT's initial cost.

Q19. What is the difference between static and dynamic typing? Between strong and weak?
Static and dynamic describe when types are checked (compile time vs run time). Strong and weak describe how much implicit type conversion is allowed. Python is dynamic and strong, Java is static and strong, C is static and weak, JavaScript is dynamic and weak.

Q20. How does garbage collection work in Python?
CPython uses reference counting, so an object is freed the instant its count reaches zero. A generational cyclic garbage collector handles reference cycles that counting can't.

Q21. What is a circular reference, and why is it a problem?
Two or more objects that reference each other, so their reference counts never reach zero even when nothing else uses them. Reference counting alone would leak them, so Python's cyclic GC detects and frees such unreachable groups.

Q22. What does del x do?
It deletes the name x, not necessarily the object. The object is freed only if no other references remain.

Q23. How does Java's GC differ from Python's?
Java uses tracing: objects not reachable from GC roots are collectable, so cycles are handled naturally. Memory is reclaimed at GC cycles rather than immediately, and collectors may pause the application briefly.

Q24. Can you force garbage collection?
In Python, gc.collect() forces a cyclic collection. In Java, System.gc() is only a hint that the JVM may ignore.

Q25. What is a weak reference?
A reference that does not increase an object's reference count, so it doesn't keep the object alive. Python provides weakref. It is useful for caches and avoiding cycles.

4. Practice Questions
In C, a missing semicolon is a ___ error, and division by zero is a ___ error.
Answer: compile-time, run-time.
In Python, when is each of these detected: print("Hello" and print(1/0)?
Answer: the first is a SyntaxError found when compiling, before any line runs. The second is a ZeroDivisionError found at run time.
What happens here?
python
print("start")
x = 10
y = "5"
print(x + y)

Answer: it prints start, then raises TypeError at run time. This shows dynamic typing (checked at run time) and strong typing (no implicit conversion).

Can the original list be freed after these lines?
python
a = [10, 20, 30]
b = a
c = a
a = [40, 50]
b = None

Answer: no, c still references it. It is freed only after c = None as well.

Two objects reference each other and both become unreachable. What happens in CPython?
Answer: reference counts never reach zero, so the cyclic GC detects and reclaims them.
True or false: "The same Java bytecode always produces the same machine code on every JVM."
Answer: false. Machine code depends on the JVM, OS, CPU architecture and runtime profiling.
Classify Python, Java, C and JavaScript on both typing axes.
Answer: Python is dynamic and strong, Java is static and strong, C is static and weak, JavaScript is dynamic and weak.

Two small corrections to what you pasted, so your revision notes stay accurate:

The chat described the .pyc as part of the normal run, but only imported modules are cached. The script you run directly is not.
The "Rahul"/"Arun" string example is fine for explaining references, but strings like these are often cached or held by the code object, so they won't be freed visibly. Lists and custom objects are the safer demo.





Python: Variables, Naming Rules, Conventions and Comments
1. Basics
A variable is a name that refers to a value. You create it by assignment: name = 'John Doe'.
There is no separate declaration step and no type keyword. Python creates the variable the first time you assign to it.
The assignment operator is =. The name goes on the left and the value on the right.
python
name = 'John Doe'   # str
age = 25            # int

Naming rules (violating these gives a SyntaxError):

A name must start with a letter or an underscore, never a digit.
It can contain letters, digits and underscores only.
Names are case-sensitive, so age, Age and AGE are three different variables.
It cannot be a reserved keyword such as if, class, def, True or None.
python
5variable_name = 5
# SyntaxError: invalid decimal literal   (Python 3.10+; older versions say "invalid syntax")

Naming conventions (PEP 8):

Use snake_case: lowercase words separated by underscores, e.g. my_variable_name.
Use descriptive names: user_age is better than age, and much better than ua.
Avoid single-letter names such as x, except for loop counters (i, j) or short math formulas.

Comments:

# starts a comment, and Python ignores everything after it on that line.
There is no true multi-line comment. Use several # lines.
Comments should explain why the code does something, not what a variable is. Good names explain the what.
python
# Retry limit set by the payment gateway's SLA
MAX_RETRIES = 3
2. Interview-Level Depth

Variables are names bound to objects, not boxes
The "labeled box" analogy is fine for beginners, but it is not how Python works. A variable is a reference (name) pointing to an object in memory. Assignment binds a name to an object. It does not copy the value into a container.

python
a = [1, 2]
b = a            # b points to the SAME list, no copy
b.append(3)
print(a)         # [1, 2, 3]
print(a is b)    # True

Dynamic vs strong typing

Dynamically typed: the type belongs to the object, not the variable. The same name can be rebound to a different type: x = 5 then x = "hi".
Strongly typed: Python does not silently coerce unrelated types. "1" + 1 raises TypeError.
Compare with Java or C, where the variable has a fixed declared type (static typing).

Useful tools

python
x = 10
id(x)          # identity (memory address in CPython)
type(x)        # <class 'int'>
isinstance(x, int)   # True

import keyword
keyword.kwlist       # list of all reserved keywords

Multiple assignment and swapping

python
a, b = 1, 2          # tuple unpacking
a, b = b, a          # swap with no temp variable
x = y = 0            # chained assignment (both bind to the same object)

Gotcha: a = b = [] makes both names point to the same list.

Underscore conventions

Form	Meaning
_x	"Internal use" by convention. Not enforced, and skipped by from module import *.
x_	Used to avoid clashing with a keyword, e.g. class_.
__x	Inside a class, triggers name mangling (becomes _ClassName__x).
__x__	"Dunder" names reserved for Python, e.g. __init__. Don't invent your own.
_	Throwaway or "unused" variable, e.g. for _ in range(3).

Constants
Python has no real constants. By convention, write them in UPPER_SNAKE_CASE (MAX_RETRIES = 3) and treat them as read-only.

Shadowing built-ins
Built-in names such as list, str, id, type and sum are not keywords. You can overwrite them, and that causes bugs:

python
list = [1, 2, 3]
list("abc")      # TypeError: 'list' object is not callable

Other points

Identifiers can contain Unicode letters (café = 1 is valid), but stick to ASCII for portability.
print is not a keyword in Python 3. True, False and None are keywords.
Type hints are optional and not enforced at runtime: age: int = 25.
del x removes the name binding, not necessarily the object. The object is freed only when its reference count drops to zero.
Comments vs docstrings: a triple-quoted string is not a comment. It is a string expression. If it is the first statement in a function, class or module, it becomes a docstring and is available via __doc__.
3. Interview Q&A

Q1. How do you declare a variable in Python?
You don't declare it separately. You assign a value with =, and Python creates the variable and infers the type from the value: age = 25.

Q2. What are the rules for naming variables?

It must start with a letter or an underscore.
It can contain letters, digits and underscores.
It is case-sensitive.
It cannot be a reserved keyword.

Q3. Is Python statically or dynamically typed? Strongly or weakly?
Dynamically and strongly typed. The type is attached to the object, so one name can be rebound to different types, but Python won't implicitly mix incompatible types ("1" + 1 gives TypeError).

Q4. What is the naming convention for variables, functions and constants?
Per PEP 8: variables and functions use snake_case, constants use UPPER_SNAKE_CASE, and classes use PascalCase.

Q5. Why avoid single-letter variable names?
They don't communicate purpose, which hurts readability and maintainability in team codebases. They are acceptable for loop indices or conventional math notation.

Q6. What actually happens when you write a = 10?
Python creates an int object with value 10 (or reuses an existing one) and binds the name a to it. The variable is a reference, not a memory slot holding the value.

Q7. What is the difference between is and ==?
== compares values (equality). is compares identity, meaning whether both names point to the same object. Use is for None checks (if x is None), not for comparing values.

Q8. What does this print?

python
a = [1, 2]
b = a
b.append(3)
print(a)

[1, 2, 3]. Both names reference the same list, so mutating it through b is visible through a. To copy, use b = a.copy() or a[:].

Q9. How do you swap two variables in Python?
a, b = b, a. The right side is evaluated into a tuple first, then unpacked, so no temporary variable is needed.

Q10. Does Python have constants?
No enforced constants. By convention you use UPPER_CASE names and don't reassign them. For stronger guarantees you can use typing.Final (checked by type checkers, not at runtime) or enum.Enum.

Q11. What does a single leading underscore (_x) mean vs a double (__x)?
_x is a convention for "internal use" with no enforcement. __x inside a class triggers name mangling to _ClassName__x, which helps avoid accidental name clashes in subclasses. It is not true privacy.

Q12. What happens if you name a variable list or str?
It shadows the built-in in that scope, so later calls like list("abc") fail with TypeError. It is legal but a classic bug source. Linters flag it.

Q13. How do you write multi-line comments in Python?
Python has no multi-line comment syntax. Use consecutive # lines. Triple-quoted strings are sometimes used, but they are string literals, not comments (apart from docstrings).

Q14. Should you use comments to explain variable names?
No. If a name needs a comment to explain it, rename the variable. Comments should explain why, not what.

Q15. (Quiz answers from the lesson)

Correct way to declare a variable: age = 25
Not a naming rule: "Variable names are case-insensitive". Names are case-sensitive.
Why avoid single-letter names: they don't communicate the variable's purpose.
4. Practice Questions
Which of these are valid variable names? _count, 2nd_place, first-name, class, total_2, Total
Answer: _count, total_2 and Total are valid. 2nd_place starts with a digit, first-name contains a hyphen, and class is a keyword.
What is the output?
python
x = 5
X = 10
print(x)

Answer: 5. Names are case-sensitive, so x and X are different variables.

What is the output?
python
a = b = []
a.append(1)
print(b)

Answer: [1]. Both names point to the same list.

What is the output?
python
x = "5"
y = 3
print(x + y)

Answer: TypeError. Python is strongly typed and won't add a str and an int.

Rewrite for readability: x = 56  # user's age
Answer: user_age = 56. The name now carries the meaning, so the comment is unnecessary.
