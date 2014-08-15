### Public Service Announcement

Elixir's [v0.13.0 release](http://elixir-lang.org/blog/2014/04/21/elixir-v0-13-0-released/) in April 2014 introduced [hex.pm](https://hex.pm) which is a hosting service for Elixir libraries. It is tightly integrated with mix and is destined to obsolete [expm.co](http://expm.co) and some of the projects on this wiki page. If you are a library author, consider pushing your project to [hex.pm](https://hex.pm).

This wiki pages remains a suitable place for projects that are not supposed to be used as libraries (like build tools or programming languages).

### Projects

On this page, we will keep a list of projects built with Elixir. You will find not only "libraries" that other developers can use in their existing applications, but also sample "applications" that other developers can read, use, and study to learn more about Elixir.

The only requirement for adding new projects is that such projects contain a README page with installation instructions and examples. We recommend for those projects to be well documented and tested too, which helps code reusability in the community!

When adding a new entry, keep them in alphabetic order under its respective category. Also if you are adding a "library", consider pushing it to [expm.co](http://expm.co) where you can find a wider range of projects in Erlang and Elixir.

### Build Tools

* [ExMake](https://github.com/lycus/exmake) - A modern Make-style build tool with Elixir scripting
* [protobuff](https://github.com/azukiapp/elixir-protobuf) - Defines records of a .proto file
* [protobuff compiler](https://github.com/taybin/mix_protobuffs) - Protocol Buffer plugin for mix
* [rebar_elixir_plugin](https://github.com/yrashk/rebar_elixir_plugin) — Elixir plugin for [rebar](https://github.com/basho/rebar)

### Databases

* [amnesia](https://github.com/meh/amnesia) - a complete mnesia wrapper
* [Couch Normalize](https://github.com/datahogs/couch_normalizer) - Data migration appliance that works inside a CouchDB
* [Couch Gears](https://github.com/datahogs/couch_gears) - An in-progress framework for adding custom behavior to CouchDB
* [Genomu](https://github.com/genomu/genomu) - A concurrency-oriented K/V database
* [Postgrex](https://github.com/ericmj/postgrex) - PostgreSQL driver
* [Rethinkdb](https://github.com/azukiapp/elixir-rethinkdb) - Rethinkdb driver
* [exredis](https://github.com/artemeff/exredis) - Redis client
* [Riak](https://github.com/drewkerrigan/riak-elixir-client) - Riak Client

### Docs

* [ExDoc](https://github.com/elixir-lang/ex_doc) - Generates documentation for your Elixir projects

### Finance

* [Bitcoin Arbitrage](https://github.com/ekosz/bitcoin_arbitrage) - An application for finding arbitrage opportunities in Bitcoin markets
* [decimex](https://github.com/meh/decimex) - [decimal](https://github.com/tim/erlang-decimal) wrapper
* [Decimal](https://github.com/ericmj/decimal) - Arbitrary precision decimal arithmetic

### Net/APIs

* [BertrpcEx](https://github.com/edgurgel/bertrpcex) - A pool of BERT-RPC clients
* [reagent](https://github.com/meh/reagent) - an acceptor pool like ranch, but more Elixirish
* [socket](https://github.com/meh/elixir-socket) - wrapper around the various `gen_*` socket modules (also implements websockets)
* [Tirexs](https://github.com/datahogs/tirexs) - A DSL convenience for managing the ElasticSearch related stuff such as indexes/mappings/facets and so on
* [ExIrc](https://github.com/bitwalker/exirc) - An IRC client library for Elixir.
* [HTTPotion](https://github.com/myfreeweb/httpotion) - An HTTP client based on ibrowse.
* [HTTPoison](https://github.com/edgurgel/httpoison) - An HTTP client based on HTTPotion, but using [hackney](https://github.com/benoitc/hackney).

### OTP-related

* [derp](https://github.com/meh/derp) - Elixir aware TTY error_logger
* [ex2ms](https://github.com/ericmj/ex2ms) - `:ets.fun2ms` for Elixir, translate functions to match specifications
* [exts](https://github.com/meh/exts) - an ETS wrapper which also provides a Dict
* [ExActor](https://github.com/sasa1977/exactor) — Helpers for easier implementation of actors in Elixir
* [ExLager](https://github.com/khia/exlager) — Basho's [Lager](https://github.com/basho/lager) binding for Elixir
* [GenX](https://github.com/yrashk/genx) — Elixir-style library for most important OTP functionality
* [Lagerex](https://github.com/yrashk/lagerex) — Minimalistic Basho's [Lager](https://github.com/basho/lager) binding for Elixir (logging)
* [Properex](https://github.com/yrashk/properex) — Basic [PropEr](https://github.com/manopapad/proper) harness for Elixir

### Programming Languages

* [Flect](https://github.com/lycus/flect) - A pragmatic, functional systems programming language (compiler and related tooling implemented in Elixir)
* [Lisir](https://github.com/mrshankly/lisir) - A simple lisp interpreter

### Serialization

* [bertex](https://github.com/edgurgel/bertex) - Elixir BERT encoder/decoder
* [cesso](https://github.com/meh/cesso) - lazy CSV parser
* [exmsgpack](https://github.com/yrashk/exmsgpack) - Message Pack bindings for Elixir
* [elixir-json](https://github.com/cblage/elixir-json) - JSON encoder and (eventually) decoder
* [jazz](https://github.com/meh/jazz) - JSON encoder/decoder with a nice API
* [exjson](https://github.com/guedes/exjson) - Encode and decode JSON.

### Testing

* [Amrita](http://amrita.io) - Polite testing framework
* [dialyxir](https://github.com/jeremyjh/dialyxir) - Mix tasks to simplify use of [Dialyzer](http://www.erlang.org/doc/man/dialyzer.html)

### Version Management Tools

* [elixir-build](https://github.com/mururu/elixir-build) - An exenv plugin to compile and install Elixir inspired by [ruby-build](https://github.com/sstephenson/ruby-build)
* [exenv](https://github.com/mururu/exenv) - A version management tool for Elixir inspired by [rbenv](https://github.com/sstephenson/rbenv/) 

### Web

* [cauldron](https://github.com/meh/cauldron) - a web server in Elixir
* [comptool.tf](https://github.com/nickmeharry/comptool.tf) - A webapp for competitive TF2 tools
* [Dynamo](https://github.com/elixir-lang/dynamo) — An in-progress web framework for Elixir
* [Elixir Cowboy Examples](https://github.com/joshrotenberg/elixir_cowboy_examples) - Elixir analogs of [Cowboy](https://github.com/extend/cowboy) examples.
* [Exboard](https://github.com/mrshankly/exboard) - A FEN viewer made with Elixir and Dynamo
* [Poxa](https://github.com/edgurgel/poxa) - Open Pusher server implementation compatible with Pusher libraries
* [tryelixir](https://github.com/tryelixir/tryelixir) - a webapp to help expose Elixir to new users (uses [Dynamo](https://github.com/elixir-lang/dynamo))
* [urna](https://github.com/meh/urna) - a REST DSL for cauldron
* [Weber](https://github.com/0xAX/weber) - MVC Web framework for Elixir
* [HTTParrot](https://github.com/edgurgel/httparrot) - HTTP Request & Response service 'clone' of [httpbin](https://github.com/kennethreitz/httpbin)

### Logger
* [raven](https://github.com/vishnevskiy/raven-elixir) - Raven is an Elixir client for [Sentry](https://www.getsentry.com)
* [syslog](https://github.com/smpallen99/syslog) - Syslog is an Elixir port of the erlang Twig logger. It is an Elixir logger backend providing UDP support to a syslog server.


### Miscellaneous

* [timex](https://github.com/bitwalker/timex) - Date and Time modules.
* [datastructures](https://github.com/meh/elixir-datastructures) - sane protocols, implementations and wrappers for various datastructures
* [exquisite](https://github.com/meh/exquisite) - query language to generate match_specs, useful for mnesia, ets and dets
* [finalizer](https://github.com/meh/elixir-finalizer) - a wrapper around [resource](https://github.com/tonyrog/resource)
* [managed_process](https://github.com/meh/elixir-managed_process) - garbage collected processes
* [nested](https://github.com/jeremyjh/nested) - a small library to ease manipulation of nested data structures; based on Clojure's assoc-in/update-in functions.
* [mambo](https://github.com/mrshankly/mambo) - extensible irc-style teamspeak 3 bot
