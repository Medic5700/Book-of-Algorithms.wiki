An implementation of a Meta CPU simulator Engine to allow a better and standardized way to create a customized CPU and ISA to illustrate bitwise instructions in lowlevel algorithms.
This project is geared towards demonstrating algorithms, and therefor generalizes a lot of details. EX: bitLength is settable, instruction words are one memory element big, etc

IE: I want to try and directly compare different assembly algorithms with a custom instruction set, and a specific memory layout.

Development Stack:
    Python 3.8 or greater (required for variable annotations support)
    A terminal that supports ANSI (IE: default Ubuntu Terminal or the "Windows Terminal" app for Windows)

Goals:
    A CPU simulator that can simulate CPU instructions and architectures at a high level (performance/speed/effeiency is sacrificed)
    Allows for creating and testing a CPU 'instruction set' at a high level.
    There is enough functionality to be a teaching tool.
        Allow easy creation of instruction sets for teaching/documentation/instructional purposes. 
            IE: this is everything this specific CPU instruction does and interacts with in these 15 lines of source code
        Includes a customizable (if unstable) parser to allow for parsing multiple different low level assembly languages.
            This allows for simulating old CPUs, like the 6502 with native source code.
            Holy Hell this is very outside the box compared to how parsers should work.
    Allow for meaningful comparisons between various low level algorithms on the same architectures using various metrics (memory accesses, energy usage, etc)
    Allow for meaningful comparisons between various architectures running the same algorithms using various metrics (energy usage, execution cycles, etc)
    A modular simulator where various things can be swapped in and out. IE: swapping in a different instruction set, different 'displays', different memory configurations, etc.