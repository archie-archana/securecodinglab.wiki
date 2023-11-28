# FORMAT STRING

int printf (const char *format, ... ) ; 
In the argument list, the function specifies one concrete argument format, followed by 3 
dots ( . .. ). These dots indicate that zero or more optional arguments can be provided when the 
function is invoked

whenever a printf() arguments are given its stored in va_list() array in reverse order ad upon encountering a format specifier the value gets printed from the pointer address , but when the format specifiers is given incorrectly the stack pointer exceed its own stack limit. This vulnerability is exploited.

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/eeb613b7-6819-4aff-ac15-0a465dd3014e)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/9b62114e-b43a-447a-a7cd-681d4100d539)


## Task 1: Crashing the Program
When %s is given the printf() function searched for string and when not encountered it pushed the stack to print the address,cNot all addresses in stack frame are valid. Sometimes null addresses ,addresses that not not yet mapped into physical addresses etc these type of null addresses will cause to crash the program.

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/5942d703-3134-4f31-bda7-5ff66168c8a7)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/a51bf439-9266-46b8-95b2-0065bb5ebbc8)
## Task 2: Printing Out the Server Program’s Memory
Task 2.A: Stack Data

When printf () sees an %x, it prints 
out the integer value pointed to by the va_list pointer, and advances va_list by four bytes



![image](https://github.com/archie-archana/securecodinglab/assets/140914702/ec74a9eb-a0ed-4a0e-869b-f4171fb87ff2)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/6b320ad5-526f-4b15-81dd-4b80c9200baa)

Task 2.B: Heap Data


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/3cc505e9-e660-4e0f-962d-6495e5b38ecd)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/27586eb9-aa91-497f-9fdb-2d98584cc4a8)

Task 3: Modifying the Server Program’s Memory
Task 3.A: Change the value to a different value.
From the server printout, we get the address of the target variable as 0x080e5086. Similar to the previous task we place this address in the intial position of the stack. Then instead of printing the value of the current position of the va_list pointer, we reaplace the %s with %n, so that the number of characters printed so far by the printf statement would be updated. Changing the value to a different value.

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/d1546765-dff7-420a-b83e-a818dadab877)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/574707e0-5969-498f-8af9-6e8f5253eeac)

