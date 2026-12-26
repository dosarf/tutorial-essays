# Managing resources

In here I mean OS (operating system) resources, such as

- (dynamic memory

  - i.e. all the book-keeping the OS performs to make
    a chunk of (dynamic) memory available to the program at run-time
    (dynamic memory: think of the C `malloc()` or the C++ `new` operator)

- an open file handle

  - i.e. all the book-keeping the OS performs to manage the necessary
    I/O aspects of reading or writing to a file system, e.g. buffers
    and such-like

- an open socket or database connection

- a thread

- a mutex

and so on.

## Why bother?

Resource _leaking_ can make a program to fail. Leaking occurs when a resource
was acquired successfully, but after use, it was not released _and_ the
program has no way of releasing it any more.

For instance a _memory leak_ would look like this in C:

```
void bad_example() {
    int * ptr = malloc( 1000000 * sizeof(int) );

    // use ptr locally ...
    // ... without calling free()
}
```

Each `bad_example()` invocation allocates a piece of dynamic memory large enough
to accomodate an array of million integers, which it fails to free.
Once the function returns, that memory address `ptr` holds is lost
to the process - it will not be able to call `free(ptr)`. However,
the OS still regards that chunk of memory as something that's
in use by the process.

Invoke this function a sufficient number of times, and the dynamic
memory earmarked for that process will grow to the point where the OS
will have to keep swapping more and more pages between disk and
memory (virtual memory) making the run of the process and the entire
system slower. Invoke it even more and the OS will run out of memory
to assign to _any_ process.

But can also leak open file handles, and it can also make a process
fail. The number of open file handles is limited, and while it can
be a large number, a process can still exhaust it.

Client socket connections to a server may cause resource allocated
on the server side. For instance, a single database connection to
a Postgresql database server causes an entire worker process to be
assigned for that connection on the server side. Even if a database
server has a more modern architecture, a long-standing database
_transaction_ - as a result of failing to _commit_ (or _roll back_)
the transaction at the end of a row update - may cause other,
parallel database operations to hang, or may fail parallel database
queries with weird looking _transaction isolation_ errors.

> **Memory bloat vs memory leak** Some people colloquially refer
> to _memory bloat_ as leak. They are not the same thing.
>
> For instance, imagine a program that keeps reading some measurement
> every 0.1 second, and stores it in memory
> so that it can calculate averages quickly, or plot a diagram
> at any point in time.
>
> This program, after running for 30 minutes, 24 hours, or, say,
> 30 days will have stored 18000, 864000, and 25920000 measurements,
> respectively.
>
> Clearly, all of these measurements are still known to the
> program, it has access to the ever growing number of blocks of dynamic
> memory, because it needs all the time series data for averages
> or plotting. _Technically_, all of those memory blocks could be reclaimed.
> Therefore this is not a _leak_ - for a leak, the process must lose
> all knowledge of the resource acquired, so that it cannot possibly
> release it afterwards.
>
> Such _bloat_ is, however, a problem, since the process or the entire OS
> may still run out of memory all the same. In a sense, it's a
> more problematic one: a _leak_ is often a simple bug that needs a simple
> fix. A _bloat_, on the other hand, is a design flaw, one that usually takes 
> more discussion and some implementation to deal with. In our example above:
>
> - Rarely does a measurement tracker monitor program need a feature
>   for "averaging _all_ historical data", or "plotting _all_ historical
>   data". For instance, plotting 2 years worth of time series data
>   would make the last 30 minutes unreadable on a
>   monitor of any width, rendering the plotting feature
>   practically useless. In monitoring applications
>   you need the most fresh data of a limited period.
>
> - Even if there is a call to use older historical data, a well-designed
>   solution would make sure to write all data to a database and load
>   older data from there, if ever needed. And even then, a data retention
>   policy for persisted data would be defined.
>
> Implementing a memory bloat sounds silly ("who does that?"), but it happens
> often. Any time you see a variable called `cache` of a dictionary, or
> hashmap type you should be on high alert: is it guaranteed that the collection
> will only hold a limited number of items? Usually the answer is not only "no",
> but one finds that this question was not even considered. 
> Implementing a real (non-bloating, efficient) cache is very difficult.


# C++ style resource management: RAII

Any function using local variables needs to make sure all resources, if any,
acquired within the funciton body are released. This may be already
a challenge with deeply nested control flows (so don't do deeply
nested control flows), but an added complication is the presence of
exceptions. Exception can fly out from any call, and the rest of the
function body (or inner block) will not be executed.

The essential response to this problem is C++ makes sure to invoke
the destructors of all local variables, regardless of how that block
was exited - normally, or exceptionally.

Around this idea of invoking the destructor of all
local objects ending their lifetime grew the paradigm of [RAII](https://www.geeksforgeeks.org/cpp/resource-acquisition-is-initialization/), which stands for Resource Acquisition Is Initialization.

In this paradigm

- A constructor call must return successfully only if the necessary resource
was acquired successfully: by the time the program attempts to use that
object, it is guaranteed, that the object has secured all the resources it
needs - or else there would have been an exception interrupting the
control flow.

- The destructor call is to clean up.

- Whenever an _local_ object goes out of scope, its destructor is invoked
  to make sure all resources held by the object is freed.

- The destructor of primitive types (`int`, `char`, `bool`, ...) is a _NOP_
  (no operation), that is, nothing is done.

  - This is also true to pointers (`int *`, `char *`, ...), a simple,
    bare-foot pointer will not have anything done to it when its lifetime
    is ended. After all, it may not even point to dynamic memory, or even
    if it does, it may not be the _owner_ with the responsibility of
    freeing it.

- If your custom class holds any resources (pointers to dynamic
  memory owned by the object, file handle, ...) then it must define
  a custom destructor where those resources are freed.

> For _value-types_ (like `int`, where you fully expect
> an expression like `a = b` to work, e.g. an object representing
> a complex number, a vector, or a matrix, but even a vector,
> a string, a list, etc ... ) you will want to implement, in addition
> to the constructor, the following three methods:
> 
> - the destructor (`A::~A()`)
> - the copy-constructor (`A::A(const A&)`)
> - the assignment operator `A& operator=(const A&)`
>
> regardless whether you choose naive full-duplication of resources or
> COW (copy-on-write) implementation. This is because the default
> copy-constructor and assignment operator will mess up stuff.
>
> Not all objects are to behave like value-types, e.g. a
> database connection. In these cases it's good practice to 
> _declare_ the copy-constructor and assignment operator _private_
> without actually _defining_ them. This way expressions like
> `DbConn second(first);`, `DbConn second = first`, or `second = first`
> will be invalid. In such a case, only the constructor and the
> destructor are to be defined.
>
> (C++11 even provides a way to declare a copy operator
> as `deleted`, or explicitly `default`).

- The default destructor of objects behaves the same as clearing up
  local objects of a function: primitives have a NOP destructor, objects
  have their destructors (either custom or default), applied recursively.

  - I.e., a `delete pA;` operation for a variable `a` of type `class A`
    without a custom destructor defined will free up the dynamic memory
    pointed to by `pA`, and then will proceed to invoke the destructors
    for all the members of `A`, which, in turn, may or may not be NOP.

The entire C++ shebang is way more convoluted, but sticking
to these basics will suffice.

> Note: a `new` invocation must be paired with a `delete` invocation,
> a `new[]` (array) invocation must be paired with a `delete[]` invocation.

> In modern C++, one is either using standard library types or
> smart / auto pointers to manage both local variables and
> member variables. If you find yourself
> writing some bare-feet code like `A * pA = new A(...);` you should
> take a step back and re-consider.


# C# resource management

C#, Java and Python are _garbage collected_. This means that resources
are split into two distinct categories

- memory,
- versus everthing else.

Garbage collection fully takes care of freeing memory resources: as long
as your objects only refer to ints, floats, string (objects), or
recursively objects that are similar in nature, garbage collection
will reclaim memory. No more memory leaks.

In these languages, (almost all) local variables are merely references
to objects allocated on the heap (dynamic memory). Assigning a variable
to another simply means that now two variables refer to the same object.

> C# structure types do not behave this way, they are more like
> an ordinary `int` variable in C++.

The garbage collector, when it kicks in, tries to determine what
objects are still available to the program: those that are directly
or indirectly reachable from global and local variables. In a sense,
you constantly leak memory and the garbage collector cleans up
after you.

But the time of the GC kicking in is not pre-determined.

> At least in some earlier Java standard, it was not guaranteed to ever
> kick in.

Also, variables can, and often do refer to the same object, and
these variables could be an item in a global collection, a local
variable, or an argument passed to a function. This is aliasing. But
this paradigm diffuses the strong connection between the scope
of a variable within a block and the lifetime of that variable, the
way C++ has it.

So freeing up other kinds of resources are, and must be unrelated
to garbage collection in these languages. Classes in these languages
do _not_ have destructors. Non-memory resources need therefore some explicit
management.

Since the problematic context for resource managers is the
presence of exceptions, Java, C#, and Python all used to
handle resources with a pseudo-code like this

```
resource = acquire_resource(...);

try:
    ... make use of resource
finally:
    release_resource(resource);
```

It does not matter whether the block using the resource exits
normally or prematurely due to an exception, the finally
clause is guaranteed to be executed.

Any resource other than memory used to be managed by a
`try` - `finally` block like above in all 3 languages.

However, all 3 languages introduced a more readable, explicit
infrastructure for this purpose.

First, there is a way an object tells the executing runtime that
its instances have (non-)memory resources to release.

- In C#, the way to tell the .NET Common Language Runtime (CLR)
  is by implementing the interface `IDisposable`.

- In Java, the way to tell the Java Virtual Machine (JVM) is by
  implementing the interface `AutoClosable`.

- In Python, one implements the _context manager protocol_, the
  simplest way of doing this is to implement a funtion
  `yield`-ing a resource, and cleaning it up in a `finally` clause,
  while _decorting_ that function with `@contextmanager`
  decorator. (Python is weird, takes longer to describe it,
  it's convenient though.)

Okay, now you have a class implementing an interface (or, in
the case of Python, something that implements the context
manager protocol), and it tells the respective system that objects
of this kind have resources to clean up.

Then, in all three languages, there is a syntactic sugar
making use of such classes / objects with resources nicer.

In C#

```
using (resource = Resource(...)) {
    ... make use of resource
}
```

where the C# class `Resource` implements `IDisposable` interface,
and the interface method `IDisposable.Dispose()` does the
clean up. The CLR.NET machinery behaves as if there was
a `try` - `finally` clause, the `Resource.Dispose()`
being called in the `finally` block.

Similarly, in Java

```
try (resource = Resource(...)) {
    ... make use of resource
}
```

where the Java class `Resource` implements `AutoClosable`
interface. The JVM treats this syntax similarly: this
is equivalen to a `try` - `finally` clause, the
`Resource.close()` being called in the `finally` block.

In Python, this looks like

```
with acquire_resource(...) as resource:
    ... make use of resource
```

where the function `acquire_resource()` implements
the context manager protocol, therefore there is a bit of
that function body concerning itself with cleaning
up resources. (Will not give that example here.) But
Python will make sure to call that piece of clean-up
code when the block is exited.

> Code examples on the internet (e.g. StackOverflow)
> often give examples involving resources without
> considering correct resource management, especially
> in Python. For instance, one often finds examples
> of object serialization as
>
> ```
> # horrible example
> import pickle
> f = open("output.pkl", "wb")
> pickle.dump(some_object, f)
> ```
>
> instead of the correct
>
> ```
> with open("output.pkl", "wb") as f:
>     pickle.dump(some_object, f)
> ```
>
> Watch out of classes implementing the necessary
> infrastructure for resources, and make sure
> you always properly handle them, even in
> example or test code - people copy those, too.



# References

- RAII: https://www.geeksforgeeks.org/cpp/resource-acquisition-is-initialization/

- C# structure types: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct

- C#.NET `using`: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using

- Java `AutoClosable`: https://docs.oracle.com/javase/7/docs/api/java/lang/AutoCloseable.html

- Java try-with-resources: https://www.baeldung.com/java-try-with-resources

- Python context manager: https://docs.python.org/3/library/contextlib.html

