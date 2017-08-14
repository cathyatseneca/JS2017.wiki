JavaScript is programming language originally designed for client side web (front-end).  It is very popular and very much in use (and in demand).  It is powerful and it is available on pretty much every platform.  Today JS is not only used for client side web but also making its way into server side applications with node.  It is a language worth learning.

This workshop will introduce (re-introduce?) JavaScript as a programming language and look at parts of the language that make it very different from languages like Java and C/C++.  It will look at JavaScript as a language that does more than things like form validation


### JavaScript is...

* Also Known as ECMAScript, LiveScript, JScript...
* NOT based on Java, common C syntax.  Name similarity was marketing thing.
* Functional, like Lisp... but with C syntax
* Loosely typed
* Object Oriented (but doesn't need classes to create them, very different from C/C++ and Java)

### Types:

Variables in JS are not explicitly typed (you don't say what it is when you declare it).  However values do have types.

* Simple types:
    * numbers  (internally 64 bit floating point).  There isn't a distinction between integer and floating point types.  Both are numbers 
    * strings
    * booleans (true or false)
    * null
    * undefined
* All other values are objects
    * mutable key collection (think hash table with key-value pairs)

### Truthy and Falsey

expressions that evaluate to false are:
  * false  (boolean value)
  * null
  * undefined
  * '' (empty string)
  * 0
  * NaN (not a number)

Everything else is truthy

### Scoping

In JavaScript, variables have function scope and not block scope as you would expect.


