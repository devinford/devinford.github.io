---
layout: series-post
title: "Reversible Programming Primer: Functions"
date: "2026-12-19 11:00:00 -0400"
categories: post
tags: reversible-computing reversible-primer programming
description: "The seventh post of the Reversible Programming Primer, covering the unique problems of functions in reversible computing."
excerpt_separator: <!--more-->
series: reversible-primer
series_name: "Reversible Programming Primer"
---

So far, in our discussions of reversible programming, we have examined a
variety of programming patterns and algorithms; however, these demonstrations
have all been written as inline code. Functions are critical to writing
well-factored and comprehensible code, but come with some unique constraints in
reversible programming languages. In this seventh post on reversible programming,
we will examine these constraints, and discuss conceptual and syntactical models
for navigating the unique features of reversible functions.
<!--more-->

<div markdown="1" data-nosnippet>

#### A Disclaimer on Syntax

The code examples in this series use C-like imperative pseudocode. New
reversible programming primitives will be given distinct syntax and keywords
from the non-reversible primitives that they displace, even if their
functionality is nearly identical, because the existing non-reversible
primitives are still used throughout these posts to provide contrasting examples
or to make the behavior of reversible primitives explicit by giving concrete
implementations.

This syntax is also distinct from the syntax of existing reversible programming
languages, which often choose to reuse the syntax and keywords of non-reversible
programming languages for corresponding-but-not-equivalent concepts.

</div>

## Reversible Functions

At a high level, functions in reversible programming languages are largely
the same as functions in non-reversible programming languages; a function
accepts some number of arguments, and then processes those arguments according
to a set of instructions. And, when the function completes, it may or may not
produce a "return value" that will be passed back to the calling site. The
differences are mostly in the nuances of each of these features:

- The arguments that are passed into a function still need to be cleaned up
  after the call, but since they can't be discarded, there needs to be a
  deterministic process through which the arguments will be uncomputed;
  depending on how the argument is being used, this cleanup may need to be
  handled by either the function itself or the callsite.
- Any local variables computed within the function also need to be explicitly
  cleaned up before the function exits to ensure that future function calls can
  receive a clean stack frame.
- The distinction between functions that do and do not produce return values
  becomes a more hardline distinction, because a callsite cannot simply throw
  away a return value that it doesn't want.

That's quite a few new considerations for reversible functions, but the proper
methods of managing these new considerations fall fairly naturally out of the
reversible semantics that we've already discussed. We can address each of these
one-by-one, but let's start off with just checking out what functions look like.

## Basic Structure of a Reversible Function

As with functions in non-reversible programming languages, a reversible function
has:

- A name.
- An argument list.
- A body containing its instructions.

A basic declaration for a function might look something like this:

```rust
function function_name(arguments) {
  // body
}
```

Here, `function` is just used as a keyword to declare the function, and
`arguments` is a placeholder for an argument list. We'll discuss more about
arguments later, but for now, we can just consider functions without arguments
or return values.

A function with no arguments or return values, basically just serves as a way to
package a sequence of statements under a name, so that they can potentially be
invoked multiple times.

```rust
function print_hello_world() {
  print("Hello World!\n");
}

print_hello_world();
// Prints "Hello World!\n".
print_hello_world();
// Prints "Hello World!\n" again.
```

However, if our declaration can only contain a name and a body, then we're very
limited in the kinds of functions we can write. We can only really write
functions that have generic side-effects in either I/O or in modifying global
variables. If we want functions that can have more targeted effects, we need to
introduce argument passing.

### Argument Passing and INOUT Arguments

One basic element of how programming languages work that is generally completely
hidden from programmers in higher-level programming languages is the entire
problem of how the arguments passed into a function are populated before a
function call and cleaned up afterwards. In reversible programming languages,
this obviously becomes even more critical, as we can't even rely on the idea
that the language will just automatically clean things up for us; we have to
know (and sometimes *decide*) how the cleanup will occur.

Typically, in non-reversible programming languages, the cleanup for the
arguments to a function may be handled by either the calling site or the
function itself, according to the function's [calling convention](https://en.wikipedia.org/wiki/Calling_convention).
However, since reversible programming languages cannot throw away data they
don't need, the cases where the function itself can clean up its own arguments
are significantly more constrained. The more common cases are arguments that are
cleaned up by the calling site, which we can call "INOUT" arguments.

INOUT arguments are arguments that are passed "in" to the function on the stack,
and then returned "out" to the calling site still on the stack, with the calling
site providing uninitialization logic to clean them off the stack again. Since
it would be difficult for the callsite to clean up the arguments if they were
modified inside of the function call (since you need to know what the value of
an argument is in order to clean it up), INOUT arguments are typically
immutable.

For example, we can parameterize our previous "hello world" example, by making
the text to be printed an argument to the function:

```rust
function printline(string text) {
  print(text);
  print("\n");
}

printline("Hello World!");
// Prints "Hello World!\n"

printline("This is another string with a newline added automatically!");
// Prints "This is another string with a newline added automatically!\n"
```

This gives us a reusable function that we can use to print a string and then
move to a new line, but let's examine how the population and cleanup of the
arguments for a single call would have to work for a reversible programming
language.

```rust
function printline(string text) {
  print(text);
  print("\n");
}

// 1. Push a pointer to the string "Hello World!" onto the stack as an argument.

// 2. Invoke `printline` with the pushed arguments.
printline("Hello World!");
// Prints "Hello World!\n"

// 3. Uncopy the pointer to the "Hello World!" string off the stack.
```

If multiple arguments are passed, they will be evaluated as arguments from left
to right, and then unevaluated from right to left.

```rust
function print_n_times(string text, int count) {
  int i <- 0;
  for(i == 0 => i == count) {
    print(text);
    print("\n");
    i @+ 1;
  }
  i -> count;
}

// 1. Push a pointer to the string "Hello World!" onto the stack as an argument.
// 2. Push the numerical value 5 onto the stack as an argument.

// 3. Invoke `printline` with the pushed arguments.
print_n_times("Hello World!", 5);
// Prints "Hello World!\nHello World!\nHello World!\nHello World!\nHello World!\n"

// 4. Uncopy the numerical value 5 off the stack.
// 5. Uncopy the pointer to the "Hello World!" string off the stack.
```

The reasoning for this is that if any of the expressions evaluated as arguments
had side effects, such as mutating a local variable, they could only be
successfully rolled back if they were rolled back in the inverse order that they
were initially evaluated. This is effectively the [Lecerf-Bennett Reversal](/post/2025/08/19/reversible-primer-introduction/#lecerf-bennett-reversal)
process that we have discussed several times throughout the series: compute,
use, uncompute (or, in this case, "push", use, "pop"). In the case of argument
passing, this process will generally be implemented automatically by the
language, but using it manually can greatly simplify another major requirement
for writing useful functions: cleaning up local variables.

## Local Variables

Within the body of a function, you can declare local variables that can be used
to store temporary values that are only used during the evaluation of that
particular call to the function.

```rust
function print_square(int x) {
  int x_squared <- x * x;
  print("x squared is {}", x_squared);
}
```

Here, `x_squared` is a local variable. It cannot be accessed from outside of
the function, and, in the case of recursive functions or functions running in
a concurrent context, each invocation of a function gets its own set of local
variables.

If you recall from [a discussion in a previous post](/post/2025/09/26/reversible-primer-assignment/#variables-going-out-of-scope-and-uninitialization),
variables in reversible programming languages must be explicitly cleaned up
before their scope closes, since their values cannot be thrown away in the same
way that they are in non-reversible programming languages. Function bodies act
as scopes, so any local variable that is initialized within a function body
also needs to be cleaned up within that function's body. We can use an
uninitialization statement like an `uncopy` (`->`) to clean up the variable
before the end of the function:

```rust
function print_square(int x) {
  int x_squared <- x * x;
  print("x squared is {}", x_squared);

  x_squared -> x * x;
  // `x_squared` has been successfully uninitialized, so the stack is
  // clear, and we can pop the stackframe.
}
```

However, in this case, since the setup and teardown are symmetrical, we can
actually use a [`flash` block](/post/2025/11/24/reversible-primer-control-backtrack/#flash)
to reduce the redundancy:

```rust
function print_square(int x) {
  flash {
    int x_squared <- x * x;

    expose {
      print("x squared is {}", x_squared);
    }
  }
}
```

Wrapping most of the interior of a function in a `flash` block can be a fairly
useful pattern, because it automates a large chunk of the cleanup. However,
there are circumstances where you may not want to, or may not be able to put
certain local variable initializations in a flash block. The biggest example
would be one we saw in the previous section: if you are looping within a
function body:

```rust
function print_n_times(string text, int count) {
  int i <- 0;
  for(i == 0 => i == count) {
    print(text);
    print("\n");
    i @+ 1;
  }
  i -> count;
}
```

In our `print_n_times` example, by the time the function exits, the loop counter
variable, `i` has a different value than it did when the function started. This
necessitates manually cleaning up the variable, by making a logical deduction of
what its value will be when the function completes: since the loop ends when
`i == count`, we know we need to uncopy `count` out of the variable to clean it
up. It is technically possible to perform this cleanup with a `flash` block, but
the results are not ideal:

```rust
function print_n_times(string text, int count) {
  flash {
    int i <- 0;
    for(i == 0 => i == count) {
      expose {
        print(text);
        print("\n");
      }
      i @+ 1;
    }
  }
}
```

After printing the text `count` times, the loop would roll backwards, doing
nothing in each iteration of the loop a total of `count` times to clean up the
counter variable. This works, and for this simple loop, it's a pretty minor
problem, but with a more complicated function, this kind of useless redundant
work can potentially add up. However, in practice, these are a lot of the same
considerations we were making back when `flash` blocks were first introduced;
it's just that, before, when running our code at global scope, we didn't have a
specific reason that we needed to clean up after our code. But when defining a
function, we do.

## Functions With or Without Return Values

So far, we've talked about passing arguments to a function, but not about
returning values from a function. The presence or absence of return values for a
function is a much more critical distinction in reversible programming languages
than in traditional non-reversible programming languages. The sort of
archetypical example of this distinction is a "pop" function for a stack data
structure. Traditionally, in non-reversible programming languages, the `pop`
method of a stack will remove the last element of the stack, and then return
that element. This method can be used in one of two ways:

```rust
// If we want to use the value after popping it, we can store the value:

int popped_value = stack.pop();

// Or, if we don't care about what the popped value was, we can just invoke the
// function without storing the value anywhere:

stack.pop();
```

It is a somewhat common pattern for functions to have "optional" return
values, which can be convenient in some circumstances, but which do not actually
need to be used (one extremely prevalent such pattern is discussed in the extra
section on [fluent interfaces](#extra-fluent-interfaces)).

However, in reversible programming languages, since you cannot throw data away,
there are no "optional" return values. Anything that a function returns must be
either stored or cleaned up. This means that functions that return values and
those that do not are really fundamentally different. They cannot generally be
called in the same ways, and their calls have different basic semantics.

Functions that do not have return values can only be called as statements,
meaning that they cannot be included as a nested subexpression of another
expression. Functions called as statements are executed exactly once, in the
direction that code was executing when they were called.

Functions that do have return values can only be called as subexpressions of
another expression or statement; they can be called as the righthand side of an
assignment, or an argument to another function call or operator, or anywhere
else that a nested expression can appear. Because the arguments passed to an
expression will generally need to be cleaned up, functions called as expressions
will typically be called **twice**: once to calculate their return value which
is passed on to their parent expression, and then again to uncompute that return
value once the parent expression is done with it.

The process of evaluating and cleaning up subexpressions can once again be seen
as an example of Lecerf-Bennett reversal as discussed in [the section above](#argument-passing-and-inout-arguments).
More detail on exactly how the process is applied for deeply-nested expressions
and a exact description of the semantics of expression evaluation will be
provided in a follow-up post about that topic. However, as we will be sticking
with relatively shallow expression trees for this post, so just knowing that
each nested expression in an expression tree will be evaluated once forward for
its return value and once backward for cleanup should be enough to follow the
discussion.

More important right now are the ways in which those very return values are
different in a reversible programming language compared to a non-reversible one,
as there are a few basic tweaks that can make working with return values much
more ergonomic.

### OUT Arguments

"OUT" arguments are arguments that are returned from a function rather than
provided to it; these are usually called "return values" in other languages, but
I find it helpful to think of them as a form of arguments. And to further
emphasize this, let's introduce a syntax for declaring our OUT arguments, with
names, in the argument list for the function.

```rust
function sum_of_squares(int result <- int a, int b) {
  int a_squared <- a * a;
  int b_squared <- b * b;

  result <- a_squared + b_squared;

  b_squared -> b * b;
  a_squared -> a * a;
}

int summed_value <- sum_of_squares(4, 5);
printline(summed_value);
// Prints "41".
```

Here, if a function has an OUT argument, it is written to the left of the main
INOUT argument list, separated by a ["copy" (`<-`) symbol](/post/2025/09/26/reversible-primer-assignment/#copy----uncopy--).
This visually gives the impression that this is the location where something
will be written to, as it directly resembles the `int summed_value <- sum_of_squares(4, 5);`
initialization syntax that appears at the callsite.

If a function only had OUT arguments and no INOUT arguments, the argument list
would simply have a copy symbol to its right side. For example, a simple random
number generator:

```rust
function get_random_number(int result <-) {
  // chosen by fair dice roll.
  // guaranteed to be random.
  result <- 4;
}
```

*Or at least, [I've been told that's how random number generators work](https://xkcd.com/221/).
(Don't worry random number superfans; real pseudorandom number generators will
be discussed in a future post on in-place multiplication.)*

Whereas in most programming languages, return values are produced by invoking a
"`return` statement", under this syntax, OUT arguments are populated by
assigning a value to them, and they are automatically returned when the function finishes executing. This is similar
to the general concept of a "named return value", which is used in a number of
programming languages that allow for multiple return values. However, in a
reversible programming language, making the OUT argument into a named return
value serves some more pragmatic purposes.

Unlike in a non-reversible programming language, in general, it is not possible
for the calculation of the return value to be the final operation that a
reversible function performs. Since calculating any non-trivial result will
require declaring and calculating values for temporary local variables, it will
always be necessary to uncalculate those temporary local variables after
computing the return value. If we imagine a hypothetical world where a
reversible programming language had an early return statement instead of named
OUT arguments, the problem becomes clear:

```rust
function sum_of_squares(int <- int a, int b) {
  int a_squared <- a * a;
  int b_squared <- b * b;

  return a_squared + b_squared;
  // error: `a_squared` and `b_squared` have not yet been uninitialized, so the
  // stack is left corrupted.
}
```

Even if we make use of [`flash` blocks](/post/2025/11/24/reversible-primer-control-backtrack/#flash)
to automate the cleanup, we need a place to copy the return value to while the
`flash` block rolls back the calculation. A named return value just fits much
more naturally into the entire Lecerf-Bennett Reversal paradigm of reversible
cleanup.

```rust
function sum_of_squares(int result <- int a, int b) {
  flash {
    int a_squared <- a * a;
    int b_squared <- b * b;

    expose {
      result <- a_squared + b_squared;
    }
  }
}
```

More discussion of the applications of early `return` statements and what
techniques can be used as substitutes for these applications in reversible
programming languages can be found in an [extra section at the end of this post](#extra-lack-of-early-returns).

Beyond logistical necessity, named OUT arguments are also valuable due to the
degree of control they offer for initialization of the return value.

For example, rather than *copying* a computed result into the OUT argument,
there may be circumstances where it makes more sense to *move* a computed result
into the OUT argument, to avoid having to redundantly clean up the OUT argument
within the body of the function. With traditional statement-based return values,
this nuance would be more difficult to express.

On the flip side, as mentioned previously, functions that return values will
automatically be called in reverse to uncompute their return values. While the
forward call to the function executes a process of initializing the return
value, a reverse call to the function must execute a process of uninitializing
the return value, and this process is much easier to understand when it is just
a sequence of reversed initialization calls, rather than reversed versions of an
entirely bespoke, specialized return statement.

Based on the discussion so far, it might seem tempting to interpret the
distinction between functions with return values and those without as: functions
with return values will be called once forward and once in reverse, while
functions without return values will always be evaluated once forward. However,
it's not exactly true that functions without return values will always be called
forwards. We just haven't yet introduced the syntax to make any other option
clear.

## Reverse Function Calls as Statements

Thinking about how to clean up your arguments and local variables, as well as
managing which functions do and do not have OUT arguments adds a lot to think
about when writing functions. However, as has been the case in past posts, the
reward for the added explicitness required for reversibility is the ability to
do something brand new that does not exist without reversibility. In the case of
functions, this reward is one of the most iconic features of reversible
programming languages, dating all the way back to [Janus](https://en.wikipedia.org/wiki/Janus_(reversible_computing_programming_language)),
the first reversible programming language: the ability to call functions in
reverse.

As we've discussed in [a previous post](/post/2025/11/24/reversible-primer-control-backtrack/),
reversible programming languages introduce the ability to run code in reverse,
so it stands to reason that calling functions in reverse would also be possible.
In fact, in most reversible programming languages that already exist, calling
functions in reverse is the primary, if not only, way to directly run code in
reverse; the `undo` and `turn` statements and "toggle reflectors" discussed in
that earlier post are not standard features of most reversible programming
languages. However, these features give us the ability to implement reverse
function calls without too much trouble.

All we have to do is wrap a function call in an `undo` block:

```rust
undo {
  function(args);
}
```

Since an `undo` statement executes the reverse version of each of its
instructions in reverse order, this snippet executes the reverse version of the
call to `function`. However, this is a little bit clunky to use an entire block
to reverse just one function call, especially since function calls are so
common. In fact, even in the first reversible programming language ever designed,
Janus, there was an explicit syntax for reverse function calls: prefixing the
function call with the keyword `uncall`.

So, I'd like to propose a more compact syntax to serve as syntactic sugar for
writing a function call in an `undo` statement: placing a question mark after
the function name:

```rust
function?(args);
```

This is visually distinct and easy to parse, meaning that it would also be easy
to incorporate into how functions are highlighted in text editors (suggestions
on syntax highlighting conventions for reversible programming languages will be
addressed in the six-hundred forty-seventh post in this series; please look
forward to it). And mnemonically, I think the question mark as a symbol for
inverses makes a lot of sense. Fundamentally, a call to the inverse of a
function is asking the question: what was the state of the program before this
function was called?

And, although doing so is not strictly necessary, I think it also makes sense to
include an explicit marker for forward function calls as well, for a few
reasons. Being explicit is always valuable in programming, and having the
compiler complain if there is no direction indicator on a function call would
be valuable for detecting typos where a programmer simply forgot to write the
question mark. Additionally, like the reverse calls, an explicit marker for
forward function calls would make them visually distinct (and suitable for
syntax higlighting), and could add visual clarity if you are making a forward
function call to a method of an object that is grabbed via a large complicated
expression. In such an expression, it might be difficult to distinguish at a
glance which function calls are part of the expression tree and which one is the
statement-level method invocation; with an explicit marker for statement-level
forward function calls, you only have to look at the call itself to determine if
it is a statement or a call that is part of a subexpression.

So, when writing a statement-level function call, we can use a question mark
(`?`) to indicate a reverse call, and an exclamation mark (`!`) to indicate a
forward call.

```rust
// Forward Call
function!(args);

// Reverse Call
function?(args);
```

Going forward, I will be using this syntax for all statement-level function and
method calls to distinguish the intended direction of the call.

## "IN" Arguments

Functions with OUT arguments are allowed to "create" values, but this creates
a bit of a problem. If functions can create values but cannot "uncreate" them,
then the only way to get rid of values is to call functions backwards. This can
lead to very awkward code when doing things like converting a value from one
type to another. For example, unsigned and signed integers contain exactly the
same amount of information, so we should be able to convert one to another
without leaving behind any garbage data. However, doing so with only the tools
we have so far would require us to call the conversion function forward, and
then call the inverse conversion function in reverse:

```rust
uint unsigned_value <- 5;

// Copy the unsigned value into a signed variable.
int signed_value <- copy_uint_to_int(unsigned_value);

printline!("`signed_value` = {}", signed_value);
// Prints "`signed_value` = 5"
printline!("`unsigned_value` = {}", unsigned_value);
// Prints "`unsigned_value` = 5"

// Uncopy the signed value out of the unsigned variable.
unsigned_value -> copy_int_to_uint(signed_value);

printline!("`unsigned_value` = {}", unsigned_value);
// Prints "`unsigned_value` = 0"
```

Ideally, what we would want is a version of `copy_uint_to_int` that is able to
"consume" the value of its argument, with the function itself uninitializing
`unsigned_value` to `0` when it performs the conversion.

One conventional way to handle this might be to pass in the value that is to be
converted as a [reference argument](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_reference).
In a C++-like reference parameter syntax, we might write something like:

```rust
function copy_uint_to_int_and_clear(int signed_result <- uint& unsigned_input) {
  signed_result <- copy_uint_to_int(unsigned_input);
  unsigned_input -> copy_int_to_uint(signed_result);
}


uint unsigned_value <- 5;
int signed_value -< uint_to_int(&unsigned_value);

printline!("`signed_value` = {}", signed_value);
// Prints "`signed_value` = 5"
printline!("`unsigned_value` = {}", unsigned_value);
// Prints "`unsigned_value` = 0"
```

However, this has a few problems on both the caller and callee side. From the
callee's perspective, the language does not know that it is supposed to enforce
the outcome that `unsigned_input` must become blank by the end of the function
call. And thus, since the uninitialization of the unsigned argument is not
guaranteed at the language level, the calling site has no way to statically know
that `unsigned_value` is guaranteed to already be uninitialized if the function
completes successfully. Reversible programming languages feature a lot of
redundancy in the structure of their initialization and uninitialization, so I
think it would be good for a reversible language to provide programmers with
ways to reduce that redundancy where possible, and for that, we can introduce a
third type of argument.

OUT arguments are arguments that are generated by a function, so it seems
natural to introduce a sort of dual notion of "IN" arguments, which are
consumed by a function. Just like OUT arguments, IN arguments are mutable;
during a forward call, the IN argument will begin with an assigned value, and
must be made blank by the time the function exits. During a reverse call, the IN
argument begins blank and should be assigned a value by the time the function
exits.

We separated INOUT arguments from OUT arguments by putting the OUT arguments on
the left side of a copy (`<-`) symbol in the argument list, and this acted as
a mnemonic that the OUT arguments were written to by the function. So, it seems
appropriate to use a ["move" (`-<`) symbol](/post/2025/09/26/reversible-primer-assignment/#move----unmove--)
as a separator for IN arguments. With the IN arguments on the righthand side of
a move operator, it gives the impression that the IN arguments' values are
"moved" into the function and do not return to the calling site.

For example, all of the tedious "push and then clean up" logic that we've done
every time we've interacted with lists can now be pulled into a helper method
that "moves" the item into the list.

```rust
function move_push(List<int> list -< int item) {
  // Push a copy of `item` into the last slot of `list`.
  list.push(item);
  // Uncopy the value in the last slot of `list` out of the IN argument `item`.
  item -> list.last();
}

List<int> some_list = new List<int>();

int some_value = 5;

printline!("`some_value` = {}", some_value);
// Prints "`some_value` = 5"

// The move operator is also used as a separator in the parameter list.
// Since reversible languages draw a hard distinction between statements and
// expressions, this doesn't introduce ambiguity.
move_push(some_list -< some_value)

printline!("`some_value` = {}", some_value);
// Prints "`some_value` = 0"

printline!("`some_list.last()` = {}", some_list.last());
// Prints "`some_list.last()` = 5"
```

Now in actually, obviously, we've only really stuck with the clunky form of
pushing for so long because there are only so many new concepts you can
introduce in a single post, and it hasn't been a huge point of friction.
But some improved forms of reversible data structure manipulation will be
covered much more extensively in a future post, and some nicer patterns that are
better suited to reversible computing will be introduced. But we're getting a
little off topic.

With IN arguments in our toolbelt, we can return to our original unsigned to
signed integer conversion function problem, as we can now pass the unsigned
value to be converted as an IN argument and return the converted signed value
as an OUT argument. This is actually a distinct case where there are both IN and
OUT arguments, but no INOUT arguments. In this case, the `copy` symbol for the
OUT arguments and the `move` symbol for the IN arguments can be smushed
together, creating the appearance of a single arrow directing the IN arguments
straight to the OUT arguments:

```rust
function uint_to_int(int signed_result <--< int unsigned_input) {
  signed_result <- copy_uint_to_int(unsigned_input);
  unsigned_input -> copy_int_to_uint(signed_result);
}

uint unsigned_value <- 5;
int signed_value -< uint_to_int(-< unsigned_value);

printline!("`signed_value` = {}", signed_value);
// Prints "`signed_value` = 5"
printline!("`unsigned_value` = {}", unsigned_value);
// Prints "`unsigned_value` = 0"
```

IN arguments are likely to be the least commonly-used argument type, but they
serve a purpose in allowing functions to encapsulate otherwise predictable
cleanup rather than forcing it to fall on every single calling site of the
function.

### L-Values vs R-Values for IN and OUT Arguments

Because functions consume their IN arguments and clear the values of the
locations where they were originally stored, the expressions passed as IN
arguments must be [L-Values](https://en.wikipedia.org/wiki/Value_(computer_science)#lrvalue).
This means that the expression must evaluate to a storage location (a variable,
a slot in an array, a derefenced memory address, etc.), rather than only
evaluating to a computed value. Despite the difference in syntax in how these
arguments are passed, this makes them similar to OUT arguments, and contributes
further to their duality.

It's possible that, similar to the way that "readonly/const reference" arguments
are handled in some languages, a reversible language could smooth over this
L-value requirement a little bit, especially when a constant value was provided
to something like a type conversion function. If an R-value was provided for an
IN argument, a language might be specified to implicitly declare a variable to
temporarily store the value so that it can be passed into the function
correctly. Using the `uint_to_int` function from above:

```rust
int signed_value -< uint_to_int(5u);

// Could be equivalent to:

uint __hidden_unsigned_temporary_variable <- 5u;
int signed_value -< uint_to_int(__hidden_unsigned_temporary_variable);
```

## Wrapping Up

At their core, reversible functions are not really very conceptually different
from non-reversible functions. However, a lot of what is taken for granted about
argument passing and stack cleanup in traditional programming languages needs to
be reexamined and clarified, and taken into consideration when actually writing
reversible functions.

While this post covers how the values of the arguments for a function call are
passed to the function, it has glossed over providing a more detailed
explanation of how the arguments themselves are actually evaluated into values.
The next post in this series will be a direct follow up on this problem,
covering the semantics of expression evaluation in reversible programming
languages.

<!--nav-->

---

#### Extra: Lack of Early Returns

Programming languages typically allow the programmer to terminate a function
early, using an early `return` statement. An early `return` statement causes the
function to skip the remainder of its logic and immediately complete.

Early return statements can be used to skip the body of a function if certain
prerequisites are not met, or if it's able to be determined that no work needs
to be done. For example, it's fairly common to use a "`dirty`" flag to signal
whether or not a function needs to run its update logic, and early return if it
is not set.

```c
void some_function(ExpensiveToUpdateThing* thing) {
  // If the dataset has not been changed since the last call, return early.
  if(!thing->dirty) return;

  // Otherwise, do the expensive update, and mark the dataset as no longer dirty.
  thing->do_expensive_update!();
  thing->dirty = false;
}
```

If the function has a return value, the early `return` statement will also
accept a value to return. This allows them to be used for concise
implementations of recursive functions, such as the factorial:

```c
int factorial(int x) {
  // If we've hit our base case, return immediately.
  if(x == 0) return 1;

  // Otherwise continue recursing.
  return x * factorial(x - 1);
}
```

However, we need to reconsider the concept of early `return` statements in
reversible programming languages.

In a [previous post](/post/2025/10/24/reversible-primer-control-basic/#extra-the-lack-of-continue-and-break),
we went over the lack of early `break` statements for loops in reversible
programming languages. For similar reasons, reversible programming languages
typically cannot include early `return` statements without significant
complication. Early `return` statements give a function multiple exit points,
which means that the function would also have multiple entrypoints when executed
in reverse, and those entrypoints could have complex conditions associated with
them. It would also be unclear how the stack should be cleaned up when an
early `return` statement is encountered.

Similar to loops, functions can use `flash`/`shut` as a substitute for early
`return`s. However, in this simple case of a `factorial` implementation, this is
almost certainly overkill:

```rust
function factorial(int result <- int x) {
  flash {
    given(x == 0) {
      expose {
        result <- 1;
      }
      shut;
    }

    expose {
      result <- x * factorial(x - 1);
    }
  }
}
```

Alternatively, functions can simply create exhaustive conditional cases rather
than having early returns at all:

```rust
function factorial(int result <- int x) {
  given(x == 0) {
    result <- 1;
  } else {
    result <- x * factorial(x - 1);
  }
}
```

Picking which of these options to use will largely come down to the complexity
of the logic of the function, and whether or not the function already benefits
from use of a `flash` statement.

#### Extra: Provenance Semantics

As discussed in [a previous post](/post/2025/09/26/reversible-primer-assignment/#variables-going-out-of-scope-and-uninitialization)
in the series, when we are done with a variable, we need to clean it up, and
we typically do this by "uncopying" the variable. However, as we start to
deal with more complex types of values, we need to get a little more precise
about the scope of uncopying. What kinds of values are we able to uncopy,
and how are we able to uncopy them?

In general, in a reversible programming language, the notion of "equality" of
two objects coincides exactly with the ability of those objects to be used to
uncopy one another. There are a number of traditional notions of object equality
that are valid for this purpose.

If we consider a "value semantics" perspective on equality, then two objects are
equal if and only if they have the same contents. This is the sense in which two
integers with the same value are considered equal. We are able to use one object
to uncopy the other by bitwise `XOR`ing one object into the other, which will
reduce the other object into a blank "zero" state.

If we consider a "reference semantics" perspective on equality, then two objects
are equal if and only if they exist at the same location. This is the sense in
which two different references to the same heap-allocated object are considered
"equal". Here, we are able to use one reference to uncopy the other because we
can use one pointer to uncopy the other pointer using bitwise `XOR`. Under
reference semantics, two pointers to two different heap-allocated objects that
have the same contents would not be considered equal, because the pointers to
those objects are not equal. At first, this appears to be a simple case of
reference semantics on the heap and value semantics on the stack, but the
relationship becomes more nuanced when it comes to garbage-collected immutable
heap objects, which can be specified to use value semantics instead of reference
semantics; this will likely be covered in a future post about reversible pointer
types.

When it comes to objects representing functions in particular, though, we need
to think carefully about what type of equality semantics make the most sense for
things like [closures](https://en.wikipedia.org/wiki/Closure_(computer_programming)).
A closure is a little object representing a function that is able to "capture"
fields from the scope that it was constructed in. Programming languages use
closures as a limited way to allow programmers to construct functions at
runtime. For example, using the common "arrow function" syntax, we can define
a function that takes an argument and constructs a closure that has the effect
of just returning the value that was originally passed in as an argument:

```rust
function create_closure(Closure result_closure <- int number) {
  // `create_closure` returns a function.
  result_closure <- (int result <-) => {
    // The returned function takes no arguments and simply returns the original
    // argument to `create_closure`.
    result <- number;
  }
}
```

Closures are very useful, but we have to be careful about their equality
semantics. In an ideal world, it might seem as if ["extensional equivalence"](https://en.wikipedia.org/wiki/Extensionality)
would be considered the best form of equality semantics for closures. Two
functions are considered "extensionally equivalent" if they always compute the
same output given the same input; intuitively, we would say that they "compute
the same function". However, there are two problems with extensional equivalence
as a form of equality semantics for reversible programming languages.

Firstly, the problem of determining whether or not two functions are
extensionally equivalent is an undecidable problem in the general case. It's not
possible to write an algorithm that accepts two functions as inputs and
determines if they compute the same results.

But, secondly, even if verifying extensional equivalence were possible, it still
doesn't solve the core problem that we have in reversible computing: the notion
of equality must coincide with a specific method of uncopying the pair of equal
values. Simply knowing that two closures compute the same function does not give
us any method to clean up the memory occupied by one of the two closures. If the
functions are potentially implemented differently, then that means that there is
unique structural information in each of the two implementations that we would
not be able to recover from the *other* implementation, meaning that we cannot
uncopy either of them. A better approach might be to start from considering how
the closure is represented in memory.

Closures are generally represented as a function pointer plus a small data
struct containing its captured fields. Closures themselves are often allocated
on the heap, and referenced by a pointer. This would all be fairly easy to
uncopy. As long as two closures were referencing the same function pointer
and their capture data structs had identical contents, we could uncopy the
two using bitwise `XOR`. This is closer to what is sometimes called
"intensional" equality in opposition to "extensional equality". Two functions
are "extensionally equivalent" if they have the same behavior, but are
"intensionally equivalent" if their implementations are identical.

However, we may still need to get more specific than just intensional equality.
And the reason for this is: optimization. Imagine that we had two functions that
constructed identical closures. For example, imagine that we had an exact
duplicate of our `create_closure` method from above:

```rust
function create_closure(Closure result_closure <- int number) {
  result_closure <- (int result <-) => {
    result <- number;
  }
}

// A second identical function
function create_closure2(Closure result_closure <- int number) {
  result_closure <- (int result <-) => {
    result <- number;
  }
}
```

In a traditional programming language, a smart compiler might identify that
these two closure construction sites are constructing exactly equivalent
closures, and might ultimately decide to merge the underlying functions that are
called to perform the closure's behavior. If this optimization occurred, it
would result in some strange behavior. For example, you might be able to use one
of these two methods to clean up a closure constructed by the other method:

```rust
// We construct a closure using one method.
Closure some_closure <- create_closure(5);

// [... Imagine whatever code you like making use of the closure here.]

// Finally, we unconstruct the closure using the other method.
some_closure -> create_closure2(5);
```

Whether or not this code successfully uncopies the closure at runtime would
ultimately depend on what kinds of optimizations the language applies while
compiling or interpreting the code. However, even if we assumed that this
optimization process was ironclad and would always do what you want, it still
wouldn't resolve all of the issues.

For example, say that we decided to change the way that `create_closure2`
constructs its closure:

```rust
function create_closure2(Closure result_closure <- int number) {
  result_closure <- (int result <-) => {
    result <- number * 2;
  }
}
```

Now the closure always returns double the captured integer. Even though this was
an entirely internal change, any reverse callsites that were passing in an
instance of the closure created by `create_closure` would now begin producing
errors, because the two functions no longer construct identical closures, and
thus can no longer deconstruct the other function's closures. And this is the
correct behavior. If we're going to call anything a problem, it was really that
the language would have ever allowed a closure constructed by one function be
cleaned up by a different function in the first place.

To that end, we can define an alternative form of equality semantics that you
might call "provenance semantics". Under provenance semantics, two objects are
equal if and only if they were constructed at the same code location with the
same parameters. With closures specified to use provenance semantics, the
implementation of a language would be forced to adopt a rule that this
optimization of merging the definitions of two closures defined at different
locations simply cannot happen.

#### Extra: Fluent Interfaces

[Fluent interfaces](https://en.wikipedia.org/wiki/Fluent_interface) are a
somewhat common pattern in programming API design. In a fluent interface,
objects have methods that mutate the object, and then return a reference to that
object. This allows for multiple mutations to be chained in sequence, until the
object is fully configured, or a final method for evaluating some result from
the configured object is called.

For example, in ASP.NET, you might add a number of services to your application
at once by just chaining calls to methods that add services one after the other:

```cs
builder.Services.AddSingleton<ILobbyService, LobbyService>()
                .AddSingleton<IMatchmakingService, MatchmakingService>()
                .AddHostedService<CleanupBackgroundService>()
                .AddHostedService<MatchmakingBackgroundService>();
```

Each of these methods adds a service, but then returns the same service
collection object that it was invoked on, which is what allows this chaining to
work. However, there's an obvious problem for reversible programming languages.
The last call to `AddHostedService` here *still* returns a reference to the
service collection object. In a reversible programming language, we would not be
able to simply ignore this final return value, and would be forced to store it:

```rust
IServiceCollection services <- builder.Services.AddSingleton<ILobbyService, LobbyService>()
                                               .AddSingleton<IMatchmakingService, MatchmakingService>()
                                               .AddHostedService<CleanupBackgroundService>()
                                               .AddHostedService<MatchmakingBackgroundService>();
```

And, since we need to clean up the stack frame, we would also need to clean up
this variable:

```rust
IServiceCollection services <- builder.Services.AddSingleton<ILobbyService, LobbyService>()
                                               .AddSingleton<IMatchmakingService, MatchmakingService>()
                                               .AddHostedService<CleanupBackgroundService>()
                                               .AddHostedService<MatchmakingBackgroundService>();
services -> builder.Services;
```

But, this kind of clunky boilerplate clashes with value proposition of fluent
interfaces in the first place, which is to not have to actually reference the
collection multiple times. So, fluent interfaces just don't work quite as well
in reversible programming languages.

Personally, I've always felt that the existence of fluent interfaces as a
recurring pattern across so many different languages was really a sign of a
fundamental language feature that was just missing from the modern programming
language design toolkit. Investigating reversible programming language design,
where fluent interfaces literally cannot exist, has given me an opportunity to
consider what kind of missing language features might fill that void. This isn't
the only option, but, similar to the [nesting discussion in a previous post](/post/2025/11/24/reversible-primer-control-backtrack/#extra-inverted-flash-blocks),
I think that considering these types of ergonomics problems specific to
reversible programs is important to coming up with programming language designs
that are well-suited to reversible programming specifically.

One idea that I think would be promising would be the idea of allowing the
creation of blocks that are "scoped" to a particular object.

```py
builder.Services.{
  ^AddSingleton<ILobbyService, LobbyService>();
  ^AddSingleton<IMatchmakingService, MatchmakingService>();
  ^AddHostedService<CleanupBackgroundService>();
  ^AddHostedService<MatchmakingBackgroundService>();
}
```

In this example, we open an object-scoped block by following the object with a
dot, followed by the opening of the block (`.{`). Within this block, any
identifier that is prefixed with a caret (`^`) is treated as a member being
accessed on the object.

In this model of fluent interfaces, none of these service-adding methods would
have an optional return value; they wouldn't have a return value at all.

This kind of syntactical feature could help preserve some practices from
non-reversible programming languages in a mostly unchanged form, while also
providing greater clarity, by making it clear which calls are fluent calls being
routed to the builder object and which calls are chained method calls on an
actual return value.
