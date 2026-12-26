# Interface vs class vs object

It's important to understand
the concepts of _interface_, _class_, and _object_
and to be able to distinguish between these.

The exact specifics of these depend on the programming
language. Some languages supporting object-oriented
programming (OOP) do not even have all the keywords,
plus the distinction can be fuzzy and confusing at
times.

In my opinion to gain a clear picture of these
concepts, more than one OOP languages should be used for
demonstration, like C++, Java, C# and Python, because
the concepts can be best understood by contrasting them.

> I will not go into details of OOP intricacies of any
> of those languages, just present the basic commonalities
> and the basic differences.


## Objects

An _object_ is a bunch of data grouped
together, residing at a certain
memory location at run-time, endowed with some
operations it can perform.

- The pieces of data are called _fields_ (or
  member variables in C++), e.g. `object.field`,

- and the operations are called _methods_ (or
  member functions in C++), e.g. `object.method(...)`.

> Originally, Alan Kay, a pioneer of OOP,
> envisioned objects as autonomous
> entities associated with _algebras_, with the ability to react to
> _message tokens_. Today one would call this (micro-)
> Service Oriented Architecture (SOA). Today, by _objects_,
> people do not mean autonomous entities that can process
> such message tokens in parallel, nor do they
> talk in terms of message tokens at all. People today think
> of an object as a record of data fields rerepresenting its
> state and  with some methods to change that state consistently.


> A piece of data without any operations can be thought
> of a primitive object, e.g C has no language support for
> objects, all it supports is a `struct`.

> There is also C# structures, which are very simple objects
> behaving like _value-types_.
>
> - Value type: `a = b` means a copy, any modifation on `a`
>   afterwards will not affect `b`.
>
> - Reference type: `a = b` means that two variables refer
>   to the same object, any modification on `a` afterwards
>   is observable on `b`, too - since they are really the
>   same object.

In many languages supporting OOP style one has the possibility
to hide data fields, i.e. preventing _direct_ access to them.
The operations of objects are the only way to access internal
data of the object. This is called object _encapsulation_.

The important aspect of objects is that they are run-time
entities in any language.

## Classes

Objects have types. The type of an object is called its _class_.

> For instance, Jane and John both belong to the class
> of humans, while Kitty Cat belongs to the class
> of cats.

Is a class a compile-time entity, or is it a run-time
entity like objects themselves? The answer depends greatly
on the language

### C++ classes

C++ classes are compile-time entities. That is, the C++
compiler tracks the types and performs whether member variable
accesses, or member function invocations are correct syntactically.

There is very little of a C++ class that is available
at run-time:

- the name of a type (see `typeof` operator)

- some basic type info (see `typeid` operator)

- in the case of class hierarchies, pointers (and references) to
  classes can be safely converted from one to another (`dynamic_cast`)

> There is some growing support in C++ to make more class information
> available at run-time,
> but even then, but it's nowhere near as complete as in Java, C#
> or Python.

### Java, C# classes

For these 2 higher level languages, the compiler certainly tracks
classes and enforces correct interaction with objects of
a class at compile-time, just like in C++.

But pretty much all information about a class (its fields,
methods, and a lot of other stuff) are available at _run-time_.

Such language feature is called _reflection_, because it enables a program to
observe itself, like a person observes their reflection in a mirror
while combing their hair.

A C# example for reflection:

```
class ExampleClass { ... };

...

FieldInfo[] myFieldInfo;
Type myType = typeof(ExampleClass);

// Get the type and fields of ExampleClass.
myFieldInfo = myType.GetFields(
    BindingFlags.NonPublic
    | BindingFlags.Instance
    | BindingFlags.Public);

Console.WriteLine("\nThe fields of ExampleClass are \n");

for(int i = 0; i < myFieldInfo.Length; i++)
{
    Console.WriteLine("\nName            : {0}", myFieldInfo[i].Name);
    Console.WriteLine("Declaring Type  : {0}", myFieldInfo[i].DeclaringType);
    Console.WriteLine("IsPublic        : {0}", myFieldInfo[i].IsPublic);
    Console.WriteLine("MemberType      : {0}", myFieldInfo[i].MemberType);
    Console.WriteLine("FieldType       : {0}", myFieldInfo[i].FieldType);
    Console.WriteLine("IsFamily        : {0}", myFieldInfo[i].IsFamily);
}
```

..., and, similarly, you can figure out about methods, properties and more,
all at run-time.

> A class is available as an object at run-time? Wuh?! Wasn't a class
> merely an object type?
>
> In the example code above, `FieldInfo` is the type of the objects
> that will describe a field of `ExampleClass` to you. The collection `myFieldInfo`
> contains _objects_ of type `FieldInfo`, and these field info objects
> can provide you the name (`.Name`), and other info about it.
>
> That is, a reflection API uses an object to represent compile-time
> concepts like a _field_.


> Why is reflection needed? Doesn't the program - or the programmer - know
> already what fields a class has?
>
> - Well, no. Sometimes it does not, and _should not_. Successful SW systems
>   are like (successful) conspiracy organizations:
>   the less a conspirator knows about fellow conspirators, the better.
>   This goal in SW is called "low-coupling", i.e. different parts of a program
>   should be as independent of each other as possible, and all inter-dependencies
>   should be minimal and explicitly expressed (via _interfaces_). More
>   of this later.
>
> - But as a practical example, think of a generic utility that converts
>   an object to a JSON content. In C# and Java, you can easily write
>   a utility that enumerates all public fields of an object at _run-time_,
>   by name and value pairs, and for each such pair, produces a JSON-fragment
>   like `"<NAME>": <VALUE>`, all using _reflection_. Now, such utility
>   will work with objects that are written in the future, by another
>   team, or even company, even if they did _nothing_ to make this object
>   JSON serializable. In C++, on other hand, someone
>   will almost certainly have to author some glue code to make that happen.
>
> - Reflection made all generic, non-verbose logging frameworks, test-frameworks and
>   dependency-injection / application frameworks possible. These frameworks
>   figure out most everything about parts of a program, with very little
>   being required from the programmer. Be warned that reflection can be
>   easily abused, too smart frameworks end up being deep magic with
>   steep learning curves, defeating the purpose of such advanced framework.

### Python

Python is another high-level language, it's similar in reflexive power to
C# and Java. The only reason to list it separatly is that Python is
an _interpreted_ language, not a _compiled_ one. Therefore one cannot even
talk about information being present _at compile_ time. Pretty much all
run-time information
about anything is represented as an object.

> E.g. when you write `object.method(5)` in Python, the interpreter will check
> for the syntax and will determine it being a function call. The exact type
> of an object may not even be available to check for method `method(...)` and
> its signature. Generally, only the object at runtime will tell the
> executing system if such call is OK or not. So the executing system has
> to have access to all meta-information about object in order to make that
> invocation. In a sense, what looks like an ordinary method call in Python
> is a run-time resolved, reflection operations.

It even feels weird to talk about "reflection API" in Python's context.

## Polymorphism

Jane and John are both humans, let's have a class `Human`.
Kitty Cat is a cat (class `Cat`). Let's also
make another class for mammals (class `Mammal`), because then we can say that
there are some features shared across all mammals (like self-regulated
body-temperature), which is not shared by other objects like a tree.

Functions with a `Mammal` argument shall work for Kitty Cat, Jane, and John too,
but a strongly-typed compiler would reject calling it with a tree or a shark.

I just described class _hieararchies_, and _polymorphism_: a class being
a sub-type of another (e.g. class `Human` is a sub-type of class `Mammal`), and how
functions can make use of said polymorphism in the name of code-reuse. For instance,

```
void take_temperature_of(Mammal mammal) {
    ... take the temperature of a mammal
}
```

would work for humans, cats and dogs.

A sub-class of a super-class will inherit the fields and operations of the
super-class. I will not get into virtual or abstract methods here, etc.

## Interfaces

In an n-sided polygon there are $\frac{n(n-1)}{2}$ possible unique
edges connecting any two nodes of that polygon. So within
a team of n people there are $\mathcal{O}(n^2)$ possible communication
pathways. That's a sad news for SW business:

- One could establish a team of one person, where time spent on communicating
  between team members is zero, but then time-to-market is too long.

- Or one could keep adding more and more people, but the time spent
  on communicating grows proportional to the square of the number
  of people.

  - Worse, this argument even assumes that tasks are infinitely
    divisible, which they are not, see Brook's law: "while it takes
    one woman nine months to make one baby, nine women can't make
    a baby in one month"

This seems to suggest that there is an ideal SW team size (the
consensus is around 5-11, depending on the project).

Still, what if the SW system is too big, the number of planned
features too great for a team of 11-ish? Can there be some way
to cut the time-to-market? The answer, as usual in SW industry,
is _divide and conquer_:

- If the SW system is big, then surely it has identifiable parts:
  call these _modules_.

- Assign teams of reasonable size to such modules.

- Design the SW interaction _between_ modules as simple,
  minimal, and complete.

  - Complete here means the interaction can do the job done,
    and minimal means nothing else provided.

- Formalize these interactions between modules, these contracts.
  A module shall use the services of another only based on these
  formal contracts, no undocumented behaviour can be used, no
  implicit assumptions can be made.

- Since the interactions, contracts are minimal in size, the
  communication _between_ teams assigned to these modules are also
  less frequent, and can be done by representatives of teams.
  While the communication paths between teams still
  grow as $\mathcal{O}(t^2)$ as a function of $t$ teams,
  the number of teams is limited.

- Interactions within teams, again, still abey the same square
  law, but by limiting team sizes, we now have an upper bound
  to the number of all communication pathways within a team.

This is essentially _modular_ programming. The contracts are
called _interfaces_ in general. Larger, more complex contracts are called
application programming interfaces (APIs).

In OOP, an _interface_ is a small-scale contract that an
object implements.

> For instance, you have a graph and you ended up writing a
> recursive function to find a certain node. Then someone sitting
> next to you also writes another recursive function printing some
> debug information from all the nodes visited.
>
> Then you realize that both recursive functions are doing a
> so called _depth-search_. Great, now you decide to implement
> a utility function for deapth-search, and agree on an interface
> for an action what to do with nodes found. One specific _use_
> _case_ would look for a matching node and tell the search to
> stop. The other specific _use case_ prints some info about all nodes
> of the graph.
>
> Great, now you've reduced the code-base size: instead of two recursive
> functions with very similar structure but different actions,
> you have only one generic implementation for _graph traversal_,
> used for two different purposes.
>
> - The generic graph traversal implementation can have its own
>   tests. Most likely more thorough test suite than two ad-hoc
>   inline implementations.
>
> If you even think of finding a generic _graph_ library with
> depth-search, breadth-search, etc other services, you may even
> consider taking
> that library into use, a possible further reduction of your
> code base.
>
> But in either case, you just _separated the concerns_ of
>
> - traversing correctly in a representation of a graph
>
> - and performing some useful action given a node found.
>
> You have de-coupled two places of spaghetti-code into
> graph-algorithm service and graph usages.

### Interfaces in C#, Java

C# and Java has the keyword `interface`, e.g. a C# interface
declaration is

```
interface ISampleInterface
{
    void SampleMethod(int someInt, bool someBool);
}
```

In its purest, basic form, an interface lacks fields and implementations for
interface methods. Only methods (operations) are declared, by their names,
signatures and their documentation about their semantics.

An object that implements that interface must perform the service on
invocations of `SomeMethod()`. That implementation
is provided in the _class_ (type) of an object:

```
class ImplementationClass : ISampleInterface
{
    void ISampleInterface.SampleMethod(int someInt, bool someBool)
    {
        // Method implementation.
    }
}
```

Object instances of a class provide an implementation
of all the interface methods of its interface(s), in this
case only `SomeMethod()` is to be implemented in `ImplementationClass`.

The point is that there could be other classes implementing the
same interface, with slighly different behaviour, but still obeying
the contracct to the letter. A client code using an object that implements
`ISampleInterface` does not have to (and should _not_) know the exact
type of the object, it just knows that it can invoke `SampleMethod()`.

### C++ interface

There is no standard C++ keyword for interfaces. Interfaces can be expressed
as a pure virtual class. Concrete (implementation) classes
_extending_ such a pure virtual class are regarded as _implementing_
that (runtime) interface.

### Python interface

There is no keyword for (runtime) interfaces either in Python, you can
declare a class extending class `ABC` (abstract base class) plus decorate methods
with the `@abstractmethod` decorator. This is the closest thing
to formal interfaces, but it's not prevalent practice in Python to
bother with these contracts, unless you are a library vendor.

## Testing for interfaces at run-time

Above I used the term _runtime interface_. This is because all these
languages provide a way to test if an object implements a runtime interface
at, well, run-time. For instance, in C#:

```
Object someObject = ... ;

if (someObject is ISampleInterface si) {
    // use interface method
    si.SomeMethod(5, false);
}
```

In the scenario above, the compiler does not (necessarily) know if `someObject` implements
the interface `ISampleInterface` or not. The `is` operator performs that check, at run-time,
and initializes variable `si`. Within that nested code block, the compiler treats variable `si`
as an `ISampleInterface`.

- The concrete type class is _not_ known to the program, it could be `ImplementationClass`,
  or some other implementation class.

Using `si` as an `ISampleInterface` is allowed by the C# compiler. If `someObject`
is not an `ISampleInterface` implementation, the conditional branch will not
be executed.

There is an older, equivalent way of performing the task above:

```
Object someObject = ... ;

ISampleInterface si = someObject as ISampleInterface;
if (si != null) {
    // use interface method
    si.SomeMethod(5, false);
}
```

here, the operator `as` casts an object reference to a type, if it can. If it
cannot, the cast returns `null`.

Beware, that a syntax like this

```
ISampleInterface si = (ISampleInterface)someObject;
si.SomeMethod(5, false);
```

is _not_ equivalent to the examples above, although this is also
a form of run-time type check. If `someObject` cannot be cast to interface
type `ISampleInterface`, it will throw an exception. Use this style when
you know, at that point of the control flow, that `someObject` _must be_
a `ISampleInterface`, and if it's not, then there is a bug. You _assert_
the interface `someObject` must implement and proceed to use it as such.

> Above, all examples are about testing an object for an _interface_.
> C# (and the other languages) allow testing an object for a _class_ type, too.
> However, this practice is _not_ recommended, more on this later.
> Rule of thumb, for now:
>
> - Testing for an interface - most likely correct.
>
> - Testing for concrete implementation class - most likely incorrect, please
>   avoid.


## Static (compile-time) interfaces

Consider the following C declaration of `find_int` that purports to find
an integer in an array, based on a _predicate_ function handed over
as an argument:

```
int find_int(const int* array, int size, int (*predicate)(int));
```

The predicate function is of type `int (*)(int)`, that is, it takes
a single integer argument, and must return an integer, 0 if the integer
value in question is not matching some criteria, and a non-zero if it
is matching.

> Predicates are functions taking a single argument (the item to
> check) and return a boolean value, whether it's a match or not.
> C does not have the `bool` type, `int` is used instead, by timeless custom.
>
> Okay, C23 now has a core data type `bool`.

That predicate could be matching even integers. Or odd integers.
Or prime integers. Or negative integers.

In a sense, such a function is an _interface_:, and it even has a
formal definition of its signature: `int (*)(int)`:

- In typed languages the compiler enforces this contract defined
  by that signature: a client code will not be able to make a call
  to `find_int()` with the wrong type of function, e.g.
  a string predicate (`int (*)(const char*)`) will _not_ do.

- The author of the function of `find_int()` has no idea what that
  predicate function does exactly. That predicate function often
  is written by someone else, possibly in a different team or
  even different company. The author of `find_int()` cannot know
  the details of that predicate, and must not make any assumptions
  about it.

Okay, so the function type `int (*)(int)` feels like
an interface, but it's not a run-time interface, it is a static, compile-tie
interface.

Or consider the following C++ _template_ function definition:

```
template <typename T> T myMax(T x, T y){
    return (x > y) ? x : y;
}
```

The only requirement for type `T` is that it supports the greater-than
operator (`>`). It could be `int`, `char`, `float`, or a custom
type with an overloaded `operator>(..)`. That service of comparability
from type `T` is the only requirement to be able to use the
template function `myMax()`, so it is an interface. (In C++ template
metaprogramming, such static, compile time interfaces were used to be
called _concepts_, apparently C++20 even has a keyword `concept` as well
as the library `<concepts>`.)


## Python interfaces - revisited

I made the point above that Python does _not_ have a keyword for `interface`,
but you can extend the class `ABC` and use the function decorator
`@abstractmethod`, and the fact that this is not very common practice.

It's ducktyping in Python: if an object seems to have an operator `>`
defined and behaves like it, then it's good to go. E.g.

```
>>> def my_max(first, second):
...     return first if first > second else second
... 
>>> my_max(4, 5)
5
>>> my_max(41, 5)
41
>>> my_max("41", "5")
'5'
>>> my_max("61", "511")
'61'
```

arguments `first` and `second` could be of any type as long as during
execution at run-time, the expression `first > second` is defined. For
integers it's defined, and it's the conventional greater-than relation.
It's also defined for strings, in which case it's _lexicographical_
ordering.

Such interface is called _protocol_ in Python if it enables some
Python syntactic service for the programmer. For instance,
to implement an _iterator_, one needs to implement the _iterator protocol_,
which consists of implementing two special methods on an object:

- `.__iter__(self)` and

- `.__next__(self)`

methods with the pre-defined semantics. Once you do that, your object
can be used in the usual `for` loop and _comprehension_ syntax, like

```
for item in some_iterator:
    print(item)
```

In this case the contract is between the library author developing
an iterator class, the contract is called _iterator protocol_, and the
entity checking for that protocol and using it in the interpreted code
is the Python execution system itself. Now Python allows the usual
iteration syntaxes (loops, comprehension) for that object.

> Rarely does one actually implement an iterator protocol manually
> like above in Python, in most cases there are simpler, more
> readable constructs.


## Interface recap

We have all three terms defined, let's recap

- An _object_ is a runtime thing: data + operations.

- An object has a type (in typed languages like C++, C#, Java and Python),
  this is its _class_.
  
  - The rule of thumb is to know as little as possible
    about the specific type / class of an object. If you find yourself
    writing code that tests the class, take a step back and
    consider what you are about. Likely you are using knowledge
    that you should not know. (It may also be a valid use, especially
    if the class is a value-type of a public API, like e.g. string
    type, etc.)

- The _class_ of an object may implement zero, one of more
  (runtime) _interfaces_, in which case the objects instances of that class
  all provide the operations defined in those interfaces, with the
  defined semantics and guarantees.

  - If you find yourself testing for an interface of an object,
    you are likely on the correct path. You are making an official
    inquiry whether an object provides a certain service or not.

Knowing everything about an object, including its concrete class is _not_
desirable, that's likely high-level of coupling between modules.

Defining an interface is a balancing act:

- which details of an object's implementation are harmful to share, therefore
  are considered class / implementation details

- and which details of an object's operation are essential to write down
  in a contract of an interface.

Or, to rephrase, the two goals of a good interface, _minimal_ and _complete_,
are always in conflict.

Interfaces enable to seperate concerns, separate modules
and separate their respective teams from another.

> One confusion we saw is that in some languages, objects
> represent fields, methods, types and interfaces in a Reflection API.
> An object representing a class? An object representing an interface?
> Yes, that is how reflection APIs (must) work.
>
> Another confusion is having a base class in Java and C# called
> `Object`. In both languages, all objects are supposed to be equipped
> with some basic facilities, like equality comparison, hash code generation,
> and string representation. To provide a default
> implementation for _all_ objects, both Java and C# has a base class.
> Since this base class is the base type of _all_ objects,
> this class is called  `Object`. But it's _not_ a run-time object,
> it's a class for all objects.


# On OOP (Object Oriented Programming)

OOP has been a major paradigm for 3+ decades now.

It takes a lot of reading up on OOP and active practice before one
arrives at the conclusion that the less OOP one employs, the better. I have yet
to meet a seasoned developer who did not have a deep suspicion for most
of OOP. Some are downright hostile to anything OOP.

However, OOP is here to stay, so let this chapter here provide some
quick intro to common pitfalls.

> Unfortunataly there are exceptions to pretty much all statements I am
> about to make.

First of all, I am not sure it's possible to give a definition of OOP
style. For instance, Alan Kay, who coined the term, had something else
in mind. So I will mostly comment on what seems to be practiced as
OOP style.

## Liskov substitution principle, interfaces, and abstraction

A very important rule is to follow Liskov substitution principle.

> This principle is the letter _L_ in the acronym _SOLID_, which is
> regarded the most important set of principles of OOP style programming.

Subtype Requirement: Let $\phi (x)$ be a property provable objects
$x$ of type $T$. Then $\phi (y)$ should be true for objects $y$
of type $S$ where $S$ is a sub-type of $T$.

In plain english, whatever is true of objects of type T, it should
be also true for objects of T's sub-type S.

- This does not mean the syntax of operations (e.g. method names
  and their signatures on objects), but also their semantics,
  how those operations work.

- Note that this statement talks about types. The principle is
  meant for both implementation classes as well as interfaces.

In a sense, this requirement should be common-sense, yet it was
a non-trivial achievement to state it. Surely, any client code written
to work with objects of type $T$ should be honored by authors of
any $S$ subtype of $T$.

Yet, class hierarchies end up violating this rule. The deeper
the class hierarcheis are, the worse it gets.

In fact, following 100% the Liskov substitution principle is next
to impossible, in practice. And it's not because developers forget
about different parts of the system, or because they make human errors,
although that's also true.

It's because an interface - a collection of property $\phi$-s, is
an abstraction, and a good abstraction is but a _tool_ to a specific problem.

Defining an abstraction is a form of lossy information compaction:
what are the essentials and what are the non-essentials? I mentioned
about the inherent conflict of the two main goals of an interface:
being minimal and being complete.

Sadly, there is no such thing as an abstraction fit for whatever
purpose in whatever context.

> For instance, you are developing some banking software, and you represent
> money with some decimal type (please do _not_ use floating-point
> arithmetics for currency, ever). Well, it's a value type: a 5€ is always
> a 5€, in any account, no difference between two 5€, they are equal in value as
> well as identical in every sense. Until some national security
> anti-money-laundering requirement comes along and you have to identify
> bank notes. Oops, now money is an _entity_, since it
> has an _identity_, not a value-type at all. This 5€ banknote has this ID printed on it, while
> that other one has some other ID. They are equal in value, but not
> identical anymore.
>
> One may think to start out with the more complex model,
> the one where fiscal values is not a value-type, but a collection
> of bank note entities with identity.
>
> But that's a profound mistake to do. There are next to infinite number
> of directions your models, your abstraction _may_ evolve. Additional
> complexity take additional resources to implement - and the correlation
> is not even linear (SW industry has it that an extra 25% increase
> in additional features requirements brings 100% complexity to implementation.)
>
> So a team _must_ start with the simplest model, and then see what changes
> are necessary, if ever. A piece of SW first has to survive the first
> release in order to be successful. _Future proofing_ - as such run-away
> practice is called - is strictly forbidden.

## Class hieararchies

Since an abstraction is fit for only a given context, the
properties objects need to have are derived from that context, solving
a particular problem at hand.

Therefore a class hierarchy (with the properties of classes and how they
define taxonomy) where Liskov substitution
is observed is also task dependent of that context.

- That is, an entire, deep class hierarchy depends on flimsy things
  like requirements from a user, given at a specific time.

- Such requirements _will_ change. Class hierarchies, with all the
  pieces of codes written using those super type $T£-s and
  sub-type $S$-es are all aligning with that class hierarchy, will
  have difficulty following up on those changes.

Most of the time new user requirements are not accomodated by
a complete re-write, but by twisting, tweaking, hacking. And there goes
Liskov substitution principle, soon logic here and there have to
test for specific classes ... 

Best to avoid class hieararchies.

## Abstract base classes

Even if some OOP authors recommend worthy practices to the OO community,
some folks manage to dream up strange designs indeed, and call it OOP.
E.g. imagine that instead of defining a find-integer utility as a
function, a programmer would write this C# class:

```
abstract class BaseFindInt {
    public abstract bool predicate(int i);

    public int find_int(List<int> integers);
}
```

... and then you'd be forced to implement class `FindEvenInt`,
class `FindOddInt`, class `FindPrimeInt`. A lot of recommendation
by OOP authors is using abstract base classes, like the one above.
An abstract base class forces you to subtype it, which, in languages
that do not allow extending multiple base classes, makes it clunky.

Abstract base classes are almost always a device to re-use cose
via sub-typing, in the worst way: to figure out what's going on,
one must follow up on a base class, and perhaps the base class of that too,
with taking the private member fields, private methods in those base
classes into account, which are usually poorly documented. (They are
private, why should be documented, right?) Abstract base classes
do not enforce clean separation of interface and implementation,
do not enforce documentation at the most helpful locations.

Maintaining class hierarchies with abstract base classes
forces one to navigate a lot, read a lot of code, and trying
to figure out what fraction of that lot is relevant to the problem
at hand. So the signal to noise ratio is very low, making reading
that sort of code very frustrating.

And then, of course, there will be a lot of infra in abstract
base classes that should not be relevant, but happen to be.
All you wanted is a banana, but now you got a gorilla holding
that banana with a jungle that the gorialla is in. Now you
are thinking of taking away the banana without the gorilla attacking
you are starving to death.

Designs with abstract base classes seem to optimize for typing
less the first implementation, not for reading it, modifying it,
maintaining it later. It optimizes the wrong thing entirely.

> One rule of thumb is reading code is twice as hard than writing it.
> One consequence is that when you write the smartest code you
> can ever write, you are, by that rule, not smart enough to
> understand it later.
>
> Also, another unintuitive fact is that the cost of the _first_ development
> of a _successful_ software system is only 20% - 40% of all the cost
> during the entire cost of that software during its entire lifetime.
> More effort goes into maintaining a _successful_ software system than
> developing it first release.

In my experience, abstract base classes are a major red flag, even if
many design patterns recommend using it. For instance, that
`BaseFindInt` abstract base class is crazy, yet, on consideration, not
very different to _Template Method_ design pattern. I do think that
Template Method _couples_, in its abstract base class, an implementation
(the template method itself) and an interface (the interface for
primitives to plug in to that template method).

Not all class hierarchies are evil.

- A (not too deep) hierarchy of _immutable_, pure data structures without
  non-trivial operations on them I have found useful.

  - Basic operations like equality check, hash code generation, and representation
    string generation, required by a language like Java or C# are OK, they
    are just part of what an object is, in such languages. These are trivial
    operations of being an object in those languages. By non-trivial
    operations I mean other operations.

  - A (not too deep) hierarchy of exception classes is common, and is useful.

- Interface $S$ sub-typing interface $T$ is ok, often desirable.

  - Okay, we are talking about class hierarchies, why am I talking about interface
    hierarchies. Because in C++, an interface is a pure virtual class, for one.
    Also, technically, in language implementations, classes and interfaces
    are similar beasts.

- Classes implementing an interface is just another Tuesday.

  - The confusing part is that the syntax of a class implementing an
    an interface looks eerily similar to a class sub-typing another,
    e.g. in C++. However, the intention is usually clear. One is OK,
    the other is not recommended.

That is, in my experience, some level of type hierarchy where the type
is either purely about data or purely about operations, seems to be
menageable:

- Pure data types:

  - Data classes, pure structures without custom operations.

  - I regard exception classes also pure data types. They don't do anything,
    they just carry information, most importantly, in their types. And
    exception clauses catch them by type, too. Pretty useful.

- Pure operation type: an interface. Only defines an operation syntax
  (interface method name and its signature), but not even implementation of
  interface methods, and certainly no member variables.

True OO classes with data + logic encapsulated are better not be members
of hierarchies, let alone (deep) class hierarchies. Weirdly, the
practice of creating class hierarchies with classes encapsulating data
+ logic _is_ what people think of when OOP is mentioned. In other
words, what people regard as true OOP is possibly the worst
OOP style.


### Default implementation of interfaces, vs abstract base classes

The boundary between implementation classes and interfaces is blurred,
because nothing is simple.

For instance, Java has a way to provide _default_ implementation for interface
methods, as a way to avoid code duplication, as well as to avoid
such abstract base classes. As long as such default implementations
are simple _and do not use the interface methods_, this language feature
is OK, because it can _reduce_ class hierarchy size. If one gets too
smart and implements a template method with an interface with
default methods, one is back essentially to using abstract base classes.

# Case Study #1: C# properties

C# has a feature called _properties_, e.g.

```
public class Person
{
    public string? FirstName 
    { 
        get;
        set => field = value.Trim(); 
    }

    // Omitted for brevity.
}
```

If object `person` is of type `Person`, then one can read or
write that field via the syntax `person.FirstName`. However, when
_setting_ the property, a little setter logic called _accessor_ is invoked,
in this case the provided value is trimmed, e.g. `person.FirstName = " John "`
and `person.FirstName = "John"` have the exact same result.

Personally, I don't see a very good reason for this language feature, in OOP
programming one is supposed to access only operations, never fields anyway.

- There are some minor reasons, like a read-only calculated property, but
  that could be also a method call.

This feature diffuses the boundary between data and operations.

In fact, getting carried away with such novel language features may
cause serious problems later.

> Recently I've heard of a real case where a program was getting slower and slower.
> Instead of milliseconds, a part of a program took serious minutes.
>
> It took some serious debugging to figure out what the culprit was.
>
> A C# class had a static property. It had a logic of checking a table in
> a relational database and (most of the time) creating a new row and added it
> there. That DB table was ever growing, so the check was taking longer and
> longer to execute.
>
> That static property was accessed in the constructor of the class.
>
> So an innocent looking client code constructs an instance of a class.
> The constructor of that class reads an innocent looking class (static)
> property.

The problem with OOP is that it promotes a paradigm where this sort of
programming style is normal: most programmers think that "nice"
classes have getters and setters and maybe some operations.

But in fact, there are several circumstances that call for a method name
other than `getX()`.

- If it's a simple read of a data that's already present in an object, `get` is fine.

- If it's a very fast calculation based on data that's already present in an object
  `get` is still fine.

- If it's a longer calculation based on data that's already present in an object,
  use `calculateX()`

- If you don't have the data, and you have to read it from file, use `loadX()`.

- If you don't have the data, and it's an _entity_ to load by an ID, then use `findX(id)`.

- Other database-backed methods may be called `findByX()`, or `query(...)`.

- If you need to fetch a request from a service, use `fetchX()`.

- If it's a bigger chunk of data to be downloaded from a servicem, use `downloadX()`.

To use always `getX()`, as many OO programmers end up doing, or worse, to make it look like
a simple property read (`object.X`), is just asking for trouble.

One could argue that how and where an object is obtained, is an implementation
detail. That is incorrect. We already saw that abstraction is a tool
that must fit the use. If an abstraction becomes a performance bottleneck due to
performance reasons, then clearly that was the _wrong_ abstraction, period.

> I would tend to agree that a `loadX()` operation may load from CSV, TSV, XML,
> or JSON file, and that _may be_ an implementation detail, as long as it's clearly
> indicated by the name of the (interface) method that `X` is being _loaded_
> from disk and this operation is also documented to that effect.
>
> Acquiring a piece of data within tens of milliseconds under normal load
> can, and often has to be regarded, as a property of a type.

This is why most abstractions (interfaces) can be criticized based on involving
either too many implementation details or not enough. This is a form of art,
similar to music compression algorithms: what compression ratio and loss of fidelity
of sound trade-off one is willing to accept?

Abstraction has this problem for libraries with flat type hierarchies already.
But with deep class hierarchies, with abstractions depending on other
abstractions, the whole edifice is more shaky.

# Case Study #2: class inheritance exercise

Here is a task to test your understanding of OOP design.

Your team is developing a graphical tool, where shapes like circles, ellipses,
squares, rectangles etc need to be manipulated in a canvas: create, move,
resize, align horizontally, align vertically, delete, copy, etc ...

Alice recommends to have squares be all rectangles, that is, `Square`
sub-typeing `Rectangle`, based on arguments from geometry:

```
+--------------+
+   Rectangle  |
+--------------+
+ width        |
+ height       |
+--------------+
       ^
       |
+--------------+
+    Square    |
+--------------+
```

Bernadette says that's silly, since a square needs only one measure, why would
an instance of a square end up having both fields?
Also possibly confusing, which property of a square should one use? Its width or its
heigh? She says this is the correct solution:

```
+--------------+
+    Square    |
+--------------+
+ width        |
+--------------+
       ^
       |
+--------------+
+   Rectangle  |
+--------------+
+ height       |
+--------------+
```

so that squares would have a single measure, and rectangles another one, in addition
to the one it inherits from squares. Now no one is confused which property of a square
matters: there is only its width.

What do you think? Who has the better design, Alice or Bernadette?

## Solution

Neither.

- Alice is wrong, because a rectangle can be resized _arbitrarily_, while a square
  only _proportionally_. So a property (arbitrary resizability) is true for
  rectangles, and false for squares. Imagine creating a `Square` object, and handing it
  over to an operation that expects a `Rectangle`. This should be a valid operation,
  since according to Alice - and Euclides, too -, a square is a rentangle. But
  now that code can handle those objects as rectangles, and should be able to resize
  them arbitrarily. Well now that object is not a square anymore.
  Therefore squares should not be regarded as rectangles - sadly, this is not geometry.

  - This may come as a surprise to those who thought "SW is just applied math".
    But these are not static, immutable polygons like in geometry, these are objects that supposed to
    provide the necessary operations for mutating them.

- Bernadette is also wrong, because aligning the bottom of two shapes now becomes something
  of a hassle.

  - For rectangles, one should figure out the height of the object, add it to the horizontal
    lines Y coordinate, and that's the Y coordinate for the top-left corner of the rectangle
    object.

  - But squares do not have heights, this design specifically avoided them. It does have width.
    Or you may have called it _size_. So the bottom-aligner logic now has to _test_
    for concrete class type: is this a `Rectangle` or is this a `Square`? 
  
  - And now it's apparent why testing for a concrete class type is a bad idea. When someone
    else, possibly a constractor or even a 3rd party plug-in author intends to add support
    for ellipses and circles, this bottom-aligner logic will be incomplete or possibly
    even broken. To support ellipses and circles, that bottom aligner logic needs to
    be modified. That is a sign of failure to separate concerns, to modularize design.

What is then, a workable solution? I would define couple of interfaces

- `IShape` for basic behaviour like drawing the shape on the canvas, getting the
   size of its bounding rectangle, getting or setting its
   position (e.g. the top-left coordinate of its bounding rectangle)).

- `IProportionallyResizable` for resizing something proportionally, its
  interface method would accept a single coefficient.

- `IArbitraryResizable` for reszing a shape arbitrarily, its interface method
  would accept a pair of coefficients, one to scale in horizontal direction,
  the other to scale vertically.

Then, the concrete classes would implement the following interfaces:

- class `Rectangle` would implement all 3 interfaces,

- class `Square` would implement only `IShape` and `IArbitraryResizable`.

The graphical tool app would _never_ test for implementation class. It would
only test for interfaces, and behave accordingly.

- To be fair, Alice's design feels somewhat closer to this. So geometry is not
  completely out.

- However, for object layout reasons (these objects often come from a DB) and code-reuse
  reasons, teams very often end up doing something like Bernadette's version.

  - Code reuse is important. Or rather the principle of DRY (Don't Repeat Yourself)
    is important. But often it's quoted almost as nothing else would be important,
    and has a propensity for misapplication.

By the way, the argument between Alice and Bernadette stems from three facts:

- They both wanted to use class hierarchy,

- they both were thinking in terms of concrete classes instead of interfaces,

- they both were thinking in terms of _objects_ as data+operation bundles.


# The slice of OOP that's safe to handle

I personally believe that OOP's main tenet, namely, to

 > _bundle data with respective operations together in pretty much any code construct_
  
is fundamentally wrong, as it's contrary to the goal of separating concerns. If you
are a library vendor, often, the best vehicle to deliver features of your API is
indeed an OOP library (with objects and all), but the paradigm that any bunch of
data should be regarded as an object, or, anything at all should be expressed
as an object - which is what Java did - is just shoehorning.

If you think of Alice and Bernadette above:

- They both wanted class hierarchies,

  - because OO programmers regard, incorrectly, class hierarchies as recommended OOP style,

- they both were thinking in terms of concrete classes, instead of interfaces

  - that's just a n00b mistake, happens to the best of us,

- they both were thinking in terms of data+operations bundled together, reasoning about
  both at the same time, just _as OOP instructs us to do_.

For this reason I think the safest is to strife for either pure operation
types (i.e. interfaces) or pure (preferably immutable) data structures. If you need to implement
a class at all.

Perhaps the most important OOP principle is _not_ SOLID after all,
maybe it's the KISS (Keep It Simple, Stupid) principle.


# References

- C# `List.Find()`: https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1.find?view=net-10.0

- Alan Kay on OOP: http://xahlee.info/comp/Alan_Kay_on_object_oriented_programing.html

- C# properties: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties

- C# structures: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct

- C# reflection API: https://learn.microsoft.com/en-us/dotnet/fundamentals/reflection/overview

- C# reflection API example (field): https://learn.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=net-10.0

- Monty Python, Putting things on top of other things: https://www.youtube.com/watch?v=LFrdqQZ8FFc

- Brook's law: https://en.wikipedia.org/wiki/Brooks%27s_law

- Design Patterns: https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612

- SOLID principles: https://simple.wikipedia.org/wiki/SOLID_(object-oriented_design)

- Liskov substitution principle: https://en.wikipedia.org/wiki/Liskov_substitution_principle

- KISS principle: https://en.wikipedia.org/wiki/KISS_principle
