### The Python Data Model
* A Pythonic Card Deck
* How Special Methods Are Used
* Overview of Special Methods
* Why len Is Not a Method
* Data Structures

### An Array of Sequences
* Overview of Built-In Sequences
* List Comprehensions and Generator Expressions
* Tuples Are Not Just Immutable Lists
* Slicing
* Using + and * with Sequences
* Augmented Assignment with Sequences
* list.sort and the sorted Built-In Function
* Managing Ordered Sequences with bisect
* When a List Is Not the Answer

### Dictionaries and Sets
* Generic Mapping Types
* dict Comprehensions
* Overview of Common Mapping Methods
* Mappings with Flexible Key Lookup
* Variations of dict
* Subclassing UserDict
* Immutable Mappings
* Set Theory
* dict and set Under the Hood

### Text versus Bytes
* Character Issues
* Byte Essentials
* Basic Encoders/Decoders
* Understanding Encode/Decode Problems
* Handling Text Files
* Normalizing Unicode for Saner Comparisons
* Sorting Unicode Text
* The Unicode Database
* Dual-Mode str and bytes APIs
* Functions as Objects

### First-Class Functions
* Treating a Function Like an Object
* Higher-Order Functions
* Anonymous Functions
* The Seven Flavors of Callable Objects
* User-Defined Callable Types
* Function Introspection
* From Positional to Keyword-Only Parameters
* Retrieving Information About Parameters
* Function Annotations
* Packages for Functional Programming

### Function Decorators and Closures
* Decorators 101
* When Python Executes Decorators
* Decorator-Enhanced Strategy Pattern
* Variable Scope Rules
* Closures
* The nonlocal Declaration
* Implementing a Simple Decorator
* Decorators in the Standard Library
* Stacked Decorators
* Parameterized Decorators

### Object References, Mutability, and Recycling
* Variables Are Not Boxes
* Identity, Equality, and Aliases
* Copies Are Shallow by Default
* Function Parameters as References
* del and Garbage Collection
* Weak References
* Tricks Python Plays with Immutables

### A Pythonic Object
* Object Representations
* Vector Class Redux
* An Alternative Constructor
* classmethod Versus staticmethod
* Formatted Displays
* A Hashable Vector2d
* Private and “Protected” Attributes in Python
* Saving Space with the __slots__ Class Attribute
* Overriding Class Attributes

### Sequence Hacking, Hashing, and Slicing
* Vector: A User-Defined Sequence Type
* Vector Take #1: Vector2d Compatible
* Protocols and Duck Typing
* Vector Take #2: A Sliceable Sequence
* Vector Take #3: Dynamic Attribute Access
* Vector Take #4: Hashing and a Faster ==
* Vector Take #5: Formatting

### Interfaces: From Protocols to ABCs
* Interfaces and Protocols in Python Culture
* Python Digs Sequences
* Monkey-Patching to Implement a Protocol at Runtime
* Alex Martelli’s Waterfowl
* Subclassing an ABC
* ABCs in the Standard Library
* Defining and Using an ABC
* How the Tombola Subclasses Were Tested
* Usage of register in Practice
* Geese Can Behave as Ducks

### Inheritance: For Good or For Worse
* Subclassing Built-In Types Is Tricky
* Multiple Inheritance and Method Resolution Order
* Multiple Inheritance in the Real World
* Coping with Multiple Inheritance
* A Modern Example: Mixins in Django Generic Views

### Operator Overloading: Doing It Right
* Operator Overloading 101
* Unary Operators
* Overloading + for Vector Addition
* Overloading * for Scalar Multiplication
* Rich Comparison Operators
* Augmented Assignment Operators
* Control Flow

### Iterables, Iterators, and Generators
* Sentence Take #1: A Sequence of Words
* Iterables Versus Iterators
* Sentence Take #2: A Classic Interior
* Sentence Take #3: A Generator Function
* Sentence Take #4: A Lazy Implementation
* Sentence Take #5: A Generator Expression
* Generator Expressions: When to Use Them
* Another Example: Arithmetic Progression Generator
* Generator Functions in the Standard Library
* New Syntax in Python 3.3: yield from
* Iterable Reducing Functions
* A Closer Look at the iter Function
* Case Study: Generators in a Database Conversion Utility
* Generators as Coroutines

### Context Managers and else Blocks
* Do This, Then That: else Blocks Beyond if
* Context Managers and with Blocks
* The contextlib Utilities
* Using @contextmanager

### Coroutines
* How Coroutines Evolved from Generators
* Basic Behavior of a Generator Used as a Coroutine
* Example: Coroutine to Compute a Running Average
* Decorators for Coroutine Priming
* Coroutine Termination and Exception Handling
* Returning a Value from a Coroutine
* Using yield from
* The Meaning of yield from
* Use Case: Coroutines for Discrete Event Simulation

### Concurrency with Futures
* Example: Web Downloads in Three Styles
* Blocking I/O and the GIL
* Launching Processes with concurrent.futures
* Experimenting with Executor.map
* Downloads with Progress Display and Error Handling

### Concurrency with asyncio
* Thread Versus Coroutine: A Comparison
* Downloading with asyncio and aiohttp
* Running Circling Around Blocking Calls
* Enhancing the asyncio downloader Script
* From Callbacks to Futures and Coroutines
* Writing asyncio Servers


### Metaprogramming
* Dynamic Attributes and Properties
* Data Wrangling with Dynamic Attributes
* Using a Property for Attribute Validation
* A Proper Look at Properties
* Coding a Property Factory
* Handling Attribute Deletion
* Essential Attributes and Functions for Attribute Handling

### Attribute   Descriptors
* Descriptor Example: Attribute Validation
* Overriding Versus Nonoverriding Descriptors
* Methods Are Descriptors
* Descriptor Usage Tips
* Descriptor docstring and Overriding Deletion

### Class Metaprogramming
* A Class Factory
* A Class Decorator for Customizing Descriptors
* What Happens When: Import Time Versus Runtime
* Metaclasses 101
* A Metaclass for Customizing Descriptors
* The Metaclass __prepare__ Special Method
* Classes as Objects
