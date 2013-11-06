Various topics related to Elixir's implementation. Open for participation to anyone interested.

## Compiling Elixir to Core Erlang

Currently, Elixir is compiled to Erlang Abstract Format. Writing a separate compiler from Elixir to [Core](http://www.it.uu.se/research/group/hipe/cerl/) would yield the following benefits:

* support for recursive anonymous functions (although this maybe introduced in one of the future Erlang versions)
* extended list comprehensions, with support for traversing any enumerable, not just lists

However, there's a number of challenges to overcome:

* [dialyzer](http://www.erlang.org/doc/man/dialyzer.html), [lint](http://www.erlang.org/doc/man/erl_lint.html), [cover](http://www.erlang.org/doc/man/cover.html) do not currently work with Core