
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/1f222ace-8473-4eb9-9ec5-c64c33c6fa44)

# ## In buffer overflow,we overflow the stack and replace malicious code address in place of return address. This is possible on executable stack,but if we set the stack to be nonexecutable this attack is no more posssible . So we could overflow the program thats already in the library. These set of programs that already exists in memory is called libc , which is a dynamic library.
# ##            One of such function is System() function which takes string as argument and executes it as command. So after overflowing buffer we dont have to run sheel script instead we could call system() function with "/bin/sh".


## 2 Environment Setup

### 2.2 Turning off countermeasures

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/f7f4cae2-ef02-4ab9-814b-62ba08239fc7)
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/5b9a83ef-bbed-4531-9d67-c7c92e99d6d1)

### Find the Address of the system () Function 
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/56c6a893-1404-4ec3-856c-eff9d71bd458)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/13ac6b98-7210-4822-8bac-30a9f5239ffc)

### Find the Address of the String "/bin/sh"

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/b7f4733b-15d0-41f6-b0c0-36724223426c)



## TASK 3


SYSTEM - 0xf7e0a370
EXIT - 0xf7dfced0
/bin/sh - ffffe3f0


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/682a3437-fc67-4cfe-846e-15dbd83c36dc)

**Instead of function return address we replace it with system() function address and inside the sh address and the shell gets invoked.**

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/1d375e87-bad1-4061-8271-48f1e13a0cfa)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/425f2a07-181a-40fb-bb5a-ef1a62a51d7a)

**Distance calculation between ebp and buffer**

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/728f4466-e267-4cd4-923d-a46dc9c87bf7)


Copying the address into the exploit file
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/b3f7cb1d-5645-46a6-a4e7-5e4c87aeb69d)



***


After editing the exploit.py, we construct the badfile and execute the ./retlib program

### Attack variation 1:

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/a0d44d48-1369-406f-959e-efe568cbec6f)


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/255fca71-33a3-4960-9f27-81be0e2d06e0)

### Attack variation 2:

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/06faab47-300d-4be1-af37-21a4297aad59)


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/f8fcae80-5635-4409-879e-976bd3b2a92f)

When length of the program name is changed the offsets for the /bin/sh calculated and constructed in the badfile gets changed and hence when the program tries to move to the particular instruction, it shows command not found message.