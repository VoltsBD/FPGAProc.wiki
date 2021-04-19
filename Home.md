Welcome to the FPGAProc wiki!

**# Project Objective:**

The objective of this project was to create a basic softcore processor that can be played with by students and hobbyists that wanted to use Verilog but didn't like nor cared for the IP restrictions on using processors made by using the intellectual property that is still monitored and administered by private companies.

The project name used is Marie but this is just a namesake to the java app that the author used in his studies in computer architecture classes from decades ago.

The processor has different versions the most basic one is inside the Marie.v file. Its block diagram is as follows

           ------------
rst ----->-|     Port A| <-- 7:0----
clk--------|>    Port B| -----7:0-->
           |         PC| -----7:0-->
           |     datain| <--15:0----
           |-----------| 
            Marie Processor