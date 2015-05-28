## How I use Stabber to get mixed C/C++ and Assembly listings

Sometimes it is useful to get a mixed C and Assembly list file as a reference when debugging. Since the gcc6809 didn't get me the output I wanted I wrote a small text processor called 'stabber' to interpret the debug information in the assembly output and insert lines of source code from the C/C++ file.

Now this can sound easy but with gcc optimizations turned on the result can be confusing at first, code blocks are moved around and the code path jumps between functions to save a few bytes of output. First you need to build 'stabber'. Checkout its Git hub repo: https://github.com/JoakimLarsson/Stabber.git and install it under /usr/local/bin or whatever suits you.

The stabber repo includes an example but every example in this tutorial produces a number of interesting files when the -g flag is applied to gcc and -l to as6809 and -u to aslink, which is default in the Makefile. This produces .STABS debug info in the assembler output file, the list file and the updated list file.

### Output files

In the bouncer4.s file you find the main() function and it looks like this:

           .globl _main
    _main:
    ;       .stabd  68,0,202
    LFBB8:
            pshs    y,u
            leas    -33,s
    ;       .stabd  68,0,202
            leay    9,s
            leax    3,y
            leau    36,s

As you can see there are two debug directives inside comments starting with .stabd. The same section in the bouncer4.lst looks like this:

                                379         .globl _main
       016B                     380 _main:
                                381 ;       .stabd  68,0,202
       016B                     382 LFBB8:
       016B 34 60         [ 7]  383         pshs    y,u
       016D 32 E8 DF      [ 5]  384         leas    -33,s
                                385 ;       .stabd  68,0,202
       0170 31 69         [ 5]  386         leay    9,s
       0172 30 23         [ 5]  387         leax    3,y
       0174 33 E8 24      [ 5]  388         leau    36,s

A bit more helpful with the generated machine code, addresses and line numbers. All we need, or what additional info can we possibly get from the bouncer4.rst file?

                                379         .globl _main
       0199                     380 _main:
                                381 ;       .stabd  68,0,202
       0199                     382 LFBB8:
       0199 34 60         [ 7]  383         pshs    y,u
       019B 32 E8 DF      [ 5]  384         leas    -33,s
                                385 ;       .stabd  68,0,202
       019E 31 69         [ 5]  386         leay    9,s
       01A0 30 23         [ 5]  387         leax    3,y
       01A2 33 E8 24      [ 5]  388         leau    36,s

As you can see the addresses are different but the rest is the same. The .rst file is a copy of the .lst file with absolute addresses, updated by the linker from their relative value. This means that we can use the addresses from the .rst file for debugging, setting breakpoint and watch variables. Still no source code though...

### Stabber

By 'piping' the output files through stabber the translation occurs and a mixed output is produced

    cat bouncer4.rst | stabber | less
    ...<snip>...
                                379         .globl _main
       0199                     380 _main:
    ; main()
       0199                     382 LFBB8:
       0199 34 60         [ 7]  383         pshs    y,u
       019B 32 E8 DF      [ 5]  384         leas    -33,s
    ; main()
       019E 31 69         [ 5]  386         leay    9,s
       01A0 30 23         [ 5]  387         leax    3,y
       01A2 33 E8 24      [ 5]  388         leau    36,s
   
As you can see there seems to be two main() functions but it is really just the way gcc produces debug info.

A call to a Vectrex BIOS function looks like this:

       0122                     275 LBB23:
    ;     Moveto_d(ox, oy);
                                277 ;----- asm -----
                                278 ;  161 "bouncer4.cpp" 1
       0122 A6 23         [ 5]  279         lda 3,y
       0124 E6 22         [ 5]  280         ldb 2,y
       0126 BD F3 12      [ 8]  281         jsr 0xF312
                                282         

Much easier to understand when the name of the BIOS call pops up instead of just the rather cryptic `jsr 0xF312`, don't you think? However the mixed listening is not for the faint-hearted, real high level debuggers make a much better job to disguise the effects of compiler optimizations. Still useful I think

Enjoy!

Joakim   