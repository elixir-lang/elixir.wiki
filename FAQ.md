### 1. What are the main problem domains Elixir is suitable for?

In short: data processing, network related tasks (from plain sockets to web servers and frameworks), writing reliable, distributed, and highly available software.

### 2. Can Elixir be used to write programs that rely heavily on fast numerical computations?

Elixir will most likely show worse performance compared to a compiled imperative language when performing a strictly sequential (CPU) or uniformly parallel (GPU) computation. However, there are lots of use-cases where Erlang's concurrency features (that Elixir takes full advantage of) might be put to good use in mathematical computation contexts.

Here are a few resources on the subject that describe technical computing in Erlang (applies to Elixir as well).

* From Telecom Networks to Neural Networks; Erlang, as the unintentional Neural Network Programming Language [[video](http://www.erlang-factory.com/conference/SFBay2011/speakers/GeneSher)]
* High-performance Technical Computing with Erlang [[slides](http://www.erlang.org/workshop/2008/Sess23.pdf)]
* When does Erlang's parallelism overcome its weaknesses in numeric computing? [[stackoverflow.com](http://stackoverflow.com/questions/1308527/when-does-erlangs-parallelism-overcome-its-weaknesses-in-numeric-computing)]
* Go, F# and Erlang -- implementation of matrix multiplication and prime number test in each of the three languages [[paper](http://www.csc.kth.se/utbildning/kth/kurser/DD143X/dkand12/Group6Alexander/anders_jarleberg_kim_nilsson.rapport.pdf)]

### 3. How do I start a shell (IEx) with my project and all its dependencies loaded and started?

`iex -S mix` inside your project's directory.

### 4. Why is my list of integers is printed as a string?

For example,

```
iex(1)> [27, 35, 51]
'\e#3'
```

Pretty-printing of lists is done by using Erlang's native function, it is designed to print lists as strings when all elements of the list are valid ASCII codes.

You can avoid this by appending 0 to your list, or by using `:io.format`:

```
iex(2)> [27, 35, 51] ++ [0]
[27, 35, 51, 0]

iex(3)> :io.format('~w~n', [[27,35,51]])
[27,35,51]
```