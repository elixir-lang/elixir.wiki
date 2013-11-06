Various topics related to Elixir's implementation. Open for participation to anyone interested.

## Compiling Elixir to Erlang Core

Currently, Elixir is compiled to Erlang Abstract Format. Writing a separate transpiler from Elixir to Erlang Core would yield the following benefits:

* support for recursive anonymous functions (although this maybe introduced in one of the future Erlang versions)
* extended list comprehensions, with support for traversing any enumerable, not just lists

However, there's a number of challenges to overcome:

* dialyzer, lint, cover do not currently work with Core