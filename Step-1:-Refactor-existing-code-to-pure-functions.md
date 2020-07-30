The first step in the method is refactoring existing code to pure functions. 

We start from an arbitrary piece of code, and we make small changes aimed at obtaining immutability and static functions. These changes end up in a separation of pure code from impure code, trying to maximize the pure code as much as possible.

# The fundamental technique

The fundamental steps are the following:

NB: needs review for various programming languages. Works in C++ as detailed, Java or Groovy with small adjustments
NB: needs more structure; in reality many of these steps get intertwined; perhaps split it into steps for immutability and steps for context-free?

* pick a piece of the code
* extract it to a method using automated refactoring
* make the method static. The compiler or IDE should show you the dependencies.
* if the code doesn't work anymore, undo make static
* extract each dependency as a parameter
* make the method static again; now it should work
* make each parameter const (or find the parameters that change)
* refactor to avoid state change (described in the following)
* extract the pure function
* double check that the function is pure

# The catalog of techniques

## Extract I/O

Whenever we encounter an I/O operation, we extract the smallest scope possible into a static function. We cannot avoid mutation due to the I/O operations being mutable by their nature, but we can still ensure that the function is free of context as much as possible.

Another consequence of the nature of I/O operations is that the functions might not return a value.

The canonical example is printing to the console:

TBD

## Refactor value assignment

TBD

## Refactor if/else blocks

TBD

## Refactor if blocks

TBD
