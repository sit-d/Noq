# Noq

Not [Coq](https://coq.inria.fr/). Simple expression transformer that is not Coq.

## Quick Start

Run a checked-in script:

```console
$ cargo run -- examples/der-square.noq
```

Start the interactive REPL by omitting the script path:

```console
$ cargo run
noq> load "./std/std.noq"
noq> der(square) {
1>   der_def | 0
1> }
```

Additional examples are available under [`examples/`](examples/), and reusable standard rules are in [`std/std.noq`](std/std.noq).

## Main Idea

The main idea is being able to define transformation rules of symbolic algebraic expressions and sequentially apply them.

## Expression

Current expression syntax can be defined roughly like this:

```
<expression> ::= <operator-0>
<operator-0> ::= <operator-1> ((`+` | `-`) <operator-0>)*
<operator-1> ::= <operator-2> ((`*` | `/`) <operator-1>)*
<operator-2> ::= <primary> (`^` <operator-2>)*
<primary> ::= (`(` <expression> `)`) | <application-chain> | <symbol> | <variable>
<application-chain> ::= (<symbol> | <variable>) (<fun-args>)+
<symbol> ::= [a-z0-9][_a-zA-Z0-9]*
<variable> ::= [_A-Z][_a-zA-Z0-9]*
<fun-args> ::= `(` (<expression>),* `)`
```

## Rules and Shapes

The two main entities of the language are rules and shapes. A rule defines a pattern (head) and its corresponding substitution (body). The rule definition has the following syntax:

```
<name:symbol> :: <head:expression> = <body:expression>
```

Here is an example of a rule that swaps elements of a pair:

```
swap :: swap(pair(A, B)) = pair(B, A)
```

Shaping is a process of sequential applying of rules to an expression transforming it into a different expression. Shaping has the following syntax:

```
<expression> {
  ... sequence of rule applications ...
}
```

For example here is how you shape expression `swap(pair(f(a), g(b)))` with the `swap` rule defined above:

```
swap(pair(f(a), g(b))) {
  swap | all
}
```

The result of this shaping is `pair(g(b), f(a))`.

Rule applications use a strategy after `|`:

- `all` applies at every matching position at the current traversal level.
- `first` applies at the first match.
- `deep` keeps descending after each match.
- A zero-based number such as `0` or `2` applies at that match index.

Prefix the strategy with `!` to apply a named rule in reverse, for example `swap |! first`.

### Anonymous rules

You don't have to define a rule to use it in shaping:

```
swap(pair(f(a), g(b))) {
  swap(pair(A, B)) = pair(B, A) | all
}
```
