---
_edit_last: "1"
_jd_style_this: enable
_jetpack_related_posts_cache:
  8f6677c9d6b0f903e98ad32ec61f8deb:
    expires: 1730844069
    payload:
      - id: 278
      - id: 232
      - id: 250
_publicize_twitter_user: '@srodrigoDev'
_syntaxhighlighter_encoded: "1"
_wpas_done_all: "1"
author: srodrigo
categories:
  - functional-programming
date: "2017-12-14T18:05:39+00:00"
dsq_thread_id: "6349282331"
guid: http://srodrigo.me/?p=258
parent_post_id: null
post_id: "258"
title: Lambda Calculus in Clojure (Part 1)
url: /lambda-calculus-in-clojure-part-1/

---
Lambda Calculus is the smallest programming language. As we saw on my [previous post](/lambda-calculus-for-mortal-developers/), the only building blocks available are functions, variables and expressions. There are no built-in primitive values or operations. How can we then solve real-world problems using Lambda Calculus?

In this post, we are going to create a set of building blocks, using lambda expressions, to calculate boolean expressions. For this, we are going to use [Clojure](https://clojure.org/), which is a dynamic functional language based on Lambda Calculus.

## Church Encoding

A mathematician called [Alonzo Church](https://en.wikipedia.org/wiki/Alonzo_Church) was able to encode data and operators in Lambda Calculus. **Church encoding** is the name of this way of building primitive terms and operations, converting them into [higher-order functions](https://en.wikipedia.org/wiki/Higher-order_function) that can be combined to create more complex expressions.

There are a few different primitives that can be constructed in Church Encoding:

- Booleans
- Integers
- Pairs
- Lists
- Tagged unions

Each of these primitives have their own operators, that can be built in a similar way to the primitives. This gives us the basic building blocks for writing programs in Lambda Calculus. For the rest of this post, we are going to focus on Church booleans.

### Church booleans

In boolean logic, there are only two possible values, `true` and `false`. As we saw previously, Lambda Calculus doesn’t provide any primitive values, but we can define them in Church Encoding. Given a lambda function with two parameters, we define `true` and `false` as following:

\[python\]
true = λa.λb.a
false = λa.λb.b
\[/python\]

Looking at this definition, we can see that `true` is a function of two parameters that returns the first one. Similarly, `false` returns the second parameter.

Apart from primitive values, we need some operators in order to complete a boolean algebra and write programs. We can define the boolean operators based on the definitions for `true` and `false` above:

\[python\]
and = λp.λq.p q p
or = λp.λq.p p q
\[/python\]

`and` returns **q** if **p** is `true`; otherwise, returns **p**, which equals to `false`. We can use the definition of `true` and `false` above to see the substitution in detail:

When **p** is true:

\[python\]
p = true = λa.λb.a
and = λp.λq.p q p = λp.λq.((λa.λb.a)(q p)) = λp.λq.q = q
\[/python\]

When **p** is false:

\[python\]
p = false = λa.λb.b
and = λp.λq.p q p = λp.λq.((λa.λb.b)(q p)) = λp.λq.p = p = false
\[/python\]

`or` works in a similar way.

\[python\]
not = λp.p false true
\[/python\]

Applying the same reasoning, `not` just inverts the value of **p**, returning false if **p** is `true`, and returning `true` otherwise.

The last operator is [Exclusive OR](https://en.wikipedia.org/wiki/Exclusive_or):

\[python\]
xor = λa.λb.a (not b) b
\[/python\]

which follows the same rules as the previous operators.

It’s also possible to define an `if` predicate, similar to the ones we use in most programming languages:

\[python\]
if = λp.λa.λb.p a b
\[/python\]

The predicate **p** is applied to the arguments **a** and **b**, returning **a** if the predicate evaluates to `true`, and **b** if the predicate evaluates to `false`.

## Creating the building blocks

After defining the boolean algebra in Church Encoding, we are ready to start building it in Clojure.

### Lambdas

Clojure has built-in anonymous functions, which can be used to simulate functions in Lambda Calculus. For example, the identity function would look like this:

\[python\]
(fn \[x\] x)
\[/python\]

- `fn` is the anonymous function definition.
- `[x]` is the parameter of the function.
- `x` is the body of the function.

Does this look familiar? We could rewrite this expression in Lambda Calculus:

\[python\]
(λx.x)
\[/python\]

Both expressions look quite similar. This is because Clojure is based on Lambda Calculus. But, what if we could add some syntactic sugar to the recipe and make Clojure’s anonymous functions even closer to their Lambda Calculus counterparts?

### Defining a λ-macro

 [Macros in Clojure](https://clojure.org/reference/macros) are extremely powerful. They are used to extend the language. Let’s redefine the anonymous function as a λ function:

\[python\]
(defmacro λ
\[args &amp; body\]
\`(fn \[~args\] ~@body))
\[/python\]

This macro will take the first element after λ and make it the single argument of an anonymous function, which will take the rest of the form as the body. This allows us to rewrite the original identity function `(fn [x] x)` as `(λ x x)`, which is very close to the Lambda Calculus syntax `(λx.x)`.

Now, we can start building the boolean algebra using our new shiny syntax.

### Booleans

Let’s start with `true` and `false`. As they are reserved words in Clojure, we are going to rename them to `T` and `F`:

\[python\]
; true = λa.λb.a
(def T
(λ a (λ b a)))

; false = λa.λb.b
(def F
(λ a (λ b b)))
\[/python\]

Notice that we are using `def` instead of `defn`, to define the term, which is a higher-order function (returning a function, in this case). The difference between them is that `defn` will be evaluated every time it’s called, whereas `def` will only be evaluated once. This is not strictly necessary for our purposes, but doing so, we can reinforce the idea that lambda expressions always return the same result when evaluated.

The boolean operators implementation follows a similar idea to `true` and `false`:

\[python\]
; and = λp.λq.p q p
(def And
(λ p (λ q ((p q) p))))

; or = λp.λq.p p q
(def Or
(λ p (λ q ((p p) q))))

; not = λp.λa.λb.p false true
(def Not
(λ p ((p F) T)))

; xor = λa.λb.a (not b) b
(def Xor
(λ a (λ b ((a (Not b)) b))))

; if = λp.λa.λb.p a b
(def If
(λ p (λ a (λ b ((p a) b)))))
\[/python\]

## A boolean calculator

Now that we have implemented our boolean algebra, we can start evaluating boolean expressions. In order to help us check the results, we can add a function to convert a λ-boolean into a Clojure boolean:

\[python\]
(def toBoolean
(λ f ((f true) false)))
\[/python\]

Let’s try to evaluate a few expressions:

\[python\]
; true AND true
=&gt; (toBoolean ((And T) T))
true
\[/python\]

Similarly,

\[python\]
; true AND false
=&gt; (toBoolean ((And T) F))
false
\[/python\]

To evaluate more complex expressions, we just need to nest boolean expressions:

\[python\]
(deftest λ-booleans
(testing "Boolean expressions"
;T AND T AND F OR T
(is (= (toBoolean ((And T) ((And T) ((Or F) T))))
true))

;T AND F AND F OR T AND T
(is (= (toBoolean ((And T) ((And F) ((Or F) ((And T) T)))))
false))

;T OR (F AND F OR T AND T)
(is (= (toBoolean ((Or T) ((And F) ((Or F) ((And T) T)))))
true))

;F OR (F AND F OR F AND T)
(is (= (toBoolean ((Or F) ((And F) ((Or F) ((And F) T)))))
false))

;F OR F AND F OR T AND T
(is (= (toBoolean ((And ((Or F) F)) ((And T) ((Or F) T))))
false))

;T OR F AND F OR T AND T
(is (= (toBoolean ((And ((Or T) F)) ((And T) ((Or F) T))))
true))))
\[/python\]

You can find the source code [here](https://github.com/srodrigo/lambda-calculus-in-clojure).

## Conclusion

The [Church-Turing Thesis](https://en.wikipedia.org/wiki/Church%E2%80%93Turing_thesis) states that any computation that is Turing computable can be represented using Church encoding. We’ve seen how to do this for boolean expressions. In [part 2](/lambda-calculus-in-clojure-part-2/), we will implement a numerals algebra.

## References

 [Church Encoding](https://en.wikipedia.org/wiki/Church_encoding) [http://blog.errstr.com/2012/01/14/church-encoding/](http://blog.errstr.com/2012/01/14/church-encoding/) [Church-Turing Thesis](http://mathworld.wolfram.com/Church-TuringThesis.html) [Programming With Nothing by Tom Stuart](https://github.com/tomstuart/nothing)
