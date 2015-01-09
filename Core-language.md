The core language is designed based on untyped [lambda calculus](Lambda-calculus) with small extensions.
This means a functional paradigm, but imperative programming is possible.

There are no modules/packages/namespaces. The whole program is a single expression. The interpreter reads the expression and evaluates it. The most important thing to understand in lamb is that expression is itself a value. Expressions, terms and values are all the same thing in lamb.

When the interpreter reads an expression from source code, it holds a value that encodes that expression. We will call that value a *term* from now on. The computation step itself is then facilitated by *reducing* the term into a different term according to a specific reduction strategy.

The lamb expression is one of the following:

* **Name**
    
        name ::= {name-character}
    
    Name is the most elementary expression. It is just a word consisting of any characters except whitespace, backslash ("\"), bang ("!"), parentheses ("(", ")"), single or double quote ("'", """), semicolon (";"), and it must not start with a decimal digit.
    
    Name is a term onto itself, and there are two ways in which it is used:
    * It can be [substituted](Substitution) for another term.
    * It can be reduced to another term according to a global mapping (see [define](External-functions#define).

* **Lambda abstraction**

        lambda ::= \name term

    Lambda abstraction is a way to create functions in lamb. A function is a term that can be applied to another term. Therefore, a function is a value.
    
    A function is created by prefixing a name with a backslash (like, for example, "\name"), followed by whitespace, followed by the body of the function. Everything up to the first unmatched closing parenthesis is considered to be part of the body. Here, the backslash-prefixed name binds to any free (not already bound by another lambda) occurence of the name it specifies.

    All functions have a single argument. Functions with multiple arguments can be written as a function whose body (and consequently result) is another function. E.g.

        \x \y \f f x y

    The above is a function which takes three arguments and the result is the third argument applied to the first two. Here, the result of providing only two arguments is a function that takes one argument and applies it to two constants.

* **Function application**

         application ::= term term

    Function application is simply written as two terms separated by whitespace. The first term is being applied to the second. Application is left-associative, i.e. `term1 term2 term3` is the same as `((term1 term2) term3)` and means "result of applying term1 to term2, applied to term3".


Now, those three are all there need to be for basic untyped lambda calculus. However, to make lamb a little more useful and interesting, there are a couple more built-in constructs.

* **Integer literals**

    A sequence of decimal digits is interpreted as an integer value.

    However, there are no operators in the language. Instead, basic operations are implemented as external functions and bound to their conventional operator symbol. Instead of writing `1 + 2 * c`, you would write `+ 1 (* 2 c)`.

* **String literals**

    String literals can be written in the usual C format. E.g.

        "This is a string literal with a line terminator at the end.\n"

    Currently, they are not much useful apart from textual print output.

* **Sequencing (or reduce-and-forget)**

        sequence ::= term1; term2

    When a sequence is being evaluated, the term1 is guaranteed to fully reduce before term2 starts to be reduced. The result of a whole sequence is the last term (technically, `term;` evaluates to an identity function). 

* **Strict evaluation bracket**

         strict_term ::= !(term)

    lamb defaults to lazy evaluation strategy. This means that when a function application is evaluated, the function is applied to the unreduced argument term. This means that terms are only reduced (evaluated) when it is necessary. On one hand, this allows for some pretty interesting magic tricks, such as infinite lists. On the other hand, with external functions which have side effects, sometimes you need to force an argument to reduce before it is used in a function.

    Strict evaluation bracket wraps a term in such a way that whenever a function is being applied to it, it is reduced as far as possible before it is substituted into a function. See [reduction rules](Reduction-rules) for details.

* **Strict lambda**

        strict_lambda ::= \!name term

    Strict lambda is the same as regular lambda, except that it behaves as if the term was a strict term. This means that the following two terms behave the same:

        (\x \y  x; y) (print "second") !(print "first")
        (\x \!y x; y) (print "second") (print "first")

    I.e. "first" would be printed first, then "second". If there was no '!', the order would be swapped.