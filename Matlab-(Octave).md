### **Introduction**

![MATLAB-Symbol](https://user-images.githubusercontent.com/43451030/143500018-647ce644-ffb9-4af3-947f-d14d50010345.jpg)


***
The following journal entry is organized as follows:
> 1. Variables
> 2. Arithmetic
> 3. Syntax
> 4. Conditional Statements
> 5. Loops
> 6. Graphing
> 7. Built-In Functions/Packages
> 8. Memory Management
> 9. Personal Take
> 10. Helpful Learning Resources
> 11. References

### Variables
***
https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html

Pass by reference.

### Arithmetic
***
https://www.mathworks.com/help/matlab/arithmetic.html


### Syntax
***
https://www.tutorialspoint.com/matlab/matlab_syntax.htm


### Conditional Statements
***
https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html


### Loops
***
https://www.uwyo.edu/ceas/resources/current-students/classes/esig%20help/Windows%20Help%20Files/MatLab/Loop%20Types.pdf

 

### Graphing
***
https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.html



### Built-In Functions/Packages
***
MATLAB does provide some useful built-in functions. To name a few: 
* length - to give the length of an array 
* isempty - determines if an array is empty
* sortrows - sorts rows of a matrix/table
* join - combines strings
* convertCharsToStrings - converts character arrays to string arrays
* contains - determines if a pattern is in a string

You can access the extended list of built-in functions [here](https://www.mathworks.com/help/matlab/referencelist.html?type=function&category=index&s_tid=CRUX_lftnav_function_index).


### Memory Management
***
Memory for Arrays: MATLAB allocates a contiguous block of memory and stores the array within that block. MATLAB expends the array according to the alterations made as the program goes on. When copying an array to make a duplicate, MATLAB copies the reference to the original array as oppose to creating a whole new one.

The memory requirements differ for MATLAB data types. [Here](https://www.mathworks.com/help/matlab/matlab_prog/strategies-for-efficient-use-of-memory.html#:~:text=It%20is%20more%20memory%20efficient,requiring%20temporary%20storage%20in%20memory.) is a list of ways you can be more memory efficient when coding in MATLAB.

Working with larger data sets in MATLAB can be dangerous as you may run out of memory. One practice to do to help minimize this risk is to look into [preallocation](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html) when it comes to your arrays  .


### Personal Take
***



### Helpful Learning Resources
***
https://www.mathworks.com/videos/using-basic-plotting-functions-69018.html


### References
***
[Variables](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html)

[Arithmetic](https://www.mathworks.com/help/matlab/arithmetic.html)

[Syntax](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)

[Conditional Statements](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html)

[Loops](https://www.uwyo.edu/ceas/resources/current-students/classes/esig%20help/Windows%20Help%20Files/MatLab/Loop%20Types.pdf)

[Plotting Graphs](https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.html)

[Built-in Functions](https://www.mathworks.com/help/matlab/referencelist.html?type=function&category=index&s_tid=CRUX_lftnav_function_index)

[Memory Allocation](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

[Preallocation](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html) 

[Efficient Use of Memory](https://www.mathworks.com/help/matlab/matlab_prog/strategies-for-efficient-use-of-memory.html#:~:text=It%20is%20more%20memory%20efficient,requiring%20temporary%20storage%20in%20memory.)