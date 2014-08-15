An assortment of techniques, current and concept, for C interoperability.  The content of this page is mostly concerned with NIF's; for working with ports, consider [Porcelain](https://github.com/alco/porcelain).

## Makefile(.win)

Currently, the most feasible way of working with C NIF's in your project is to create Makefiles which get called as Mix compile tasks.

For example, in [devinus/markdown](https://github.com/devinus/markdown), we define `Mix.Tasks.Compile.Hoedown` in [mix.exs](https://github.com/devinus/markdown/blob/master/mix.exs):

```elixir
defmodule Mix.Tasks.Compile.Hoedown do
  @shortdoc "Compiles Hoedown"

  def run(_) do
    if match? {:win32, _}, :os.type do
      {result, _error_code} = System.cmd("nmake", ["/F", "Makefile.win", "priv\\markdown.dll"], stderr_to_stdout: true)
      Mix.shell.info result
    else
      {result, _error_code} = System.cmd("make", ["priv/markdown.so"], stderr_to_stdout: true)
      Mix.shell.info result
    end
  end
end
```

Then, we create [Makefile](https://github.com/devinus/markdown/blob/master/Makefile) and [Makefile.win](https://github.com/devinus/markdown/blob/master/Makefile.win), which, in the case of devinus/markdown, compiles the NIF defined in [src/markdown.c](https://github.com/devinus/markdown/blob/master/src/markdown.c).

The resulting procedure goes something like this:

1. `mix deps.compile` will call `make` for Hoedown (or `nmake /F Makefile.win` if on Windows).
2. `mix compile.hoedown` will call `make` for the Markdown NIF (or `nmake /F Makefile.win` if on Windows), as defined above.
3. The NIF is ready to be compiled into the rest of the project.

Evidently, step (1) only applies to the situation where the C code that is required by the Erlang NIF interface is specificed as a dependency.

The biggest drawback to this method is writing Makefile.win, which due to `nmake`'s limited features makes certain tasks non-trivial.  For example, in a standard Makefile, [this line](https://github.com/devinus/markdown/blob/master/Makefile#L4):

```
ERLANG_PATH = $(shell erl -eval 'io:format("~s", [lists:concat([code:root_dir(), "/erts-", erlang:system_info(version), "/include"])])' -s init stop -noshell)
```

gets us the path to the ERTS include path.  However, `nmake` can't capture standard output as a macro definition.  Instead, we can first define a `Makefile.auto.win` target:

```
Makefile.auto.win:
	echo # Auto-generated as part of Makefile.win, do not modify. > $@
	erl -eval "io:format(\"~s~n\", [lists:concat([\"ERTS_INCLUDE_PATH=\", code:root_dir(), \"/erts-\", erlang:system_info(version), \"/include\"])])" -s init stop -noshell >> $@
```

Then, for the target(s) which require the macro value, we define a recursive version of the task for when the macro isn't yet defined:

```
!IFDEF ERTS_INCLUDE_PATH
priv\markdown.dll: hoedown.dll
	$(CC) $(CFLAGS) /I"$(ERTS_INCLUDE_PATH)" /LD /MD /Fe$@ $(HOEDOWN_SRC) src\markdown.c
!ELSE
priv\markdown.dll: Makefile.auto.win
	$(NMAKE) /F Makefile.win priv\markdown.dll
!ENDIF
```

Finally, `Makefile.win` includes `Makefile.auto.win` if it exists:

```
!IF [where /Q Makefile.auto.win]
# The file doesn't exist, so don't include it.
!ELSE
!INCLUDE Makefile.auto.win
!ENDIF
```

## (Concept) Mix task for emitting Makefiles

In this method, we would invoke a Mix task, such as `makefile.emit`, which produces the Makefiles, or at least templates thereof, similar to the Makefiles given in the example above.  Mainly this would rely on maintaining certain conventions for the project file structure.  For example, we can set up the structure as:

```
deps/
  cool_c_lib/
    src/
	  cool.c
lib/
  awesome.ex
src/
  awesome_nif.c
priv/
  awesome_nif.(so/dll)
mix.exs
```

Then, the task would emit a makefile with targets such as:

```
priv/awesome_nif.so:
    $(CC) $(CFLAGS) -o $@ src/awesome_nif.c
```

In particular, the macro for the Erlang include path, which is always required for any NIF, can be emitted directly into the Makefile, rather than defined in terms of a command to `erl`:

```
ERLANG_PATH = /path/to/erlang/erts-X.Y/include
```

However, it's unclear (at least to me) what to do about the scenario where `awesome_nif.c` includes files in `cool_c_lib`.  Do we:

* Provide an argument to the task specifying `cool_c_lib` as a dependency, and have the Makefile compile all objects for `cool_c_lib`?
* Derive which objects to compile by traversing the `#include` directives and the file structure of `deps/`?
* Leave it to the user to define additional targets within the Makefile?

We can look to [mkmf.rb](http://www.ruby-doc.org/stdlib-2.1.2/libdoc/mkmf/rdoc/MakeMakefile.html) for inspiration.

## (Concept) Define `nifs` in mix.exs

In this method, we bind `nifs` in mix.exs to a map which maps an Elixir module defined as a NIF to a tuple consisting of its corresponding source file and the source file's includes.  For example, given the same structure as with the above concept:

```
deps/
  cool_c_lib/
    src/
	  cool.c
lib/
  awesome.ex
src/
  awesome_nif.c
priv/
  awesome_nif.(so/dll)
mix.exs
```

we would have portions of our mix.exs look something like:

```
def project do
  [...
   nifs: nifs]
end

defp nifs do
  %{:awesome => {"src/awesome_nif.c", ["deps/cool_c_lib/src/cool.c"]}}
end
```

The motivation with this method is that we avoid using Makefiles altogether, and instead have Mix itself drive the compilation.  For this to be feasible, we would probably also need a mechanism for specifying `CC`, `CFLAGS` and friends.

This method is inspired by Rebar port specs (see "Building" section of [this post](http://www.struct.cc/blog/2012/11/19/a-generic-linked-in-driver-for-interfacing-erlang-and-c/)).
