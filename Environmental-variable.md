2.1 Task 1: Manipulating Environment Variables

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/aa2367d2-5b78-42ab-a2d3-24f9d3aab824)
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/59be859c-36ee-4d04-a5f5-5a40f1b8535d)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/0decb12f-841f-461e-835b-e4b3cb546916)


2.2 Task 2: Passing Environment Variables from Parent Process to Child Process

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/490c1311-a0bf-4944-83a2-dd5086a67fc4)
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/1471f9aa-3436-4eb3-b13f-5106c494fe2c)

Now comment out the printenv() statement in the child process case (Line ➀), and uncomment
the printenv() statement in the parent process case (Line ➁).

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/0980bf8d-d286-4f85-91ca-9f01820f9662)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/b9e18ee7-81fc-4f6b-92fc-44116cd8102d)

environmental variables of parent process nad child process is saved as envop1 and envop2 files and output is compared using 
diff
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/08a34912-a7a9-4b3a-bd30-405abd6041e7)

2.3 Task 3: Environment Variables and execve()

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/c6253ddc-31ab-4ce9-8224-13d4cdcf2e72)

2.4 Task 4: Environment Variables and system()

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/4e471759-3203-4cac-9a24-1da1263b2ee7)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/0c5be6b4-e71b-4a0f-8d96-32e52e04abfa)

2.5 Task 5: Environment Variable and Set-UID Programs

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/aefa95a7-8f4f-44fb-a821-0cbc636c1036)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/01ab4f08-dd71-4540-a157-1983a4f16dd9)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/11bc4555-2aa7-4692-bec1-6596f8acaac9)

2.6 Task 6: The PATH Environment Variable and Set-UID Programs

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/23397007-6644-48b1-acd0-b608bd3562e5)


when the program is compiled,  system(ls) is executed as it is a setuid program the default /bin/sh will point to /bin/dash which recognizes the setuid id program and changes its euid and the program loses its privileges thus preventing out attack so we soft-linking(-s)  forcefully(-f) to /bin/zsh(our shell) therefore the euid will not be changed.And we will able to run the program and view the files in the home directory.

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/e3dc0a24-f56e-484e-b025-64e56a6cb549)

### Task 7: The LD_PRELOAD environment variable and Set-UID Programs

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/cab65217-ef83-4d2f-bd5b-a17d8dba706c)


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/228f967c-70f4-4c3d-884f-4a4ebac7bbeb)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/2b6cf069-b51d-4125-acf4-78542b8200c1)


* Make myprog a regular program, and run it as a normal user.

   When myprog executed as normal program it prints "i am not sleeping"

• Make myprog a Set-UID root program, and run it as a normal user.

   when myprog is changed as setuid program and executed as normal user it doesnt print anything 

• Make myprog a Set-UID root program, export the LD PRELOAD environment variable again in
the root account and run it.

   when myprog executed as root user  program it prints "i am not sleeping"
   
• Make myprog a Set-UID user1 program (i.e., the owner is user1, which is another user account),
export the LD PRELOAD environment variable again in a different user’s account (not-root user) and
run it
   when myprog executed as arch user  program it prints "i am not sleeping"

## Task 8: Invoking External Programs Using system() versus execve()


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/ee8e660a-6397-4eec-8d0c-e88fff1b1e11)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/379512d2-0262-459c-b086-ad8de3501585)


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/172f3ec8-f70e-474c-9faa-8ef0372d6ec1)


Task 9: Capability Leaking


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/d888a958-ed79-4ebd-8746-f3549738f6df)

