
ASGarD has a built-in build support for a few different methods of profiling.
Each method will be explained in its own section below.

## GNU gprof

[GNU gprof]() is a sampling-based profiler that is widely available on many
systems, usually coming as part of binutils. It depends on the GCC compiler.

Check out the [GNU gprof documentation](https://ftp.gnu.org/old-gnu/Manuals/gprof-2.9.1/html_chapter/gprof_toc.html)
for all of the details about its usage. A simple but useful case is explained
below.

For many cases, this simple recipe is sufficient to get some good info about
where time is spent in the executable. There are three main steps, shown here
using the main `asgard` executable:

1. Build and link the code using the `-pg` option. This is done for you during
   the make process when the cmake option `-DASGARD_PROFILE_GPROF=1` option is
   set.
2. Run the executable to be profiled. This produces a `gmon.out` file in the
   current working directory when the executable was run.

   `$ ./asgard -p continuity_6 -l 8 -d 3`
3. Process the output file using `gprof`

   `$ gprof asgard gmon.out > [output-file.txt]`
4. (Optional) Produce a weighted call graph using `gprof2dot`. This is a python
   script that depends on `dot` from graphviz. Both are automatically installed
   into the `contrib` directory if not already found.

   `$ gprof asgard gmon.out | ../contrib/gprof2dot/bin/gprof2dot.py | ../contrib/graphviz/bin/dot -Tpdf -o asgard-profile.pdf`

   The graph can be trimmed of smaller contributors using some options to
   `gprof2dot.py`:

   `$ gprof asgard gmon.out | ../contrib/gprof2dot/bin/gprof2dot.py -n 2 -e 1 | ../contrib/graphviz/bin/dot -Tpdf -o asgard-profile.pdf`

## LLVM XRAY

## gperftools

## Valgrind
