## How I use Stabber to get mixed C++ and Assembly listings

Sometimes it is useful to get a mixed C and Assembly list file as a reference when debugging. Since the gcc6809 didn't get me the output I wanted I wrote a small text processor called 'stabber' to interpret the debug information in the assembly output and insert lines of source code from the C/C++ file.

Now this can sound easy but with gcc optimizations turned on the result can be confusing at first, code blocks are moved around and the code path jumps between functions to save a few bytes of output. First you need to build 'stabber'