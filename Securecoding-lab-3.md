SYSCALL,GETPID
#include <syscall.h> 
#include <unistd.h> 
#include <stdio.h> 
#include <sys/types.h> 
int main(void) {
long ID1, ID2;

ID1 = syscall(SYS_getpid);
printf ("syscall(SYS_getpid)=%ld\n",ID1);
/* "libc" wrapped system call */ /* SYS_getpid (Func No. is 20) */ 
ID2 = getpid();
printf ("getpid()=%ld\n", ID2); return(0);
}

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/730e41f3-6ad3-463c-a3d1-6646ef8182ae)

## FORK

#include <syscall.h> 
#include <unistd.h> 
#include <stdio.h> 
#include <sys/types.h>
main()
{
int return_value;
printf("Forking process\n");
return_value = fork();
printf("The process id is %d and return value is %d\n", getpid(), return_value);
printf("This line is not printed\n");
}
 
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/51b1aa6d-b415-49ad-8243-59419b1d1fdf)

EXEC

#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
int main(int argc, char *argv[])
{ 
{
printf("PID = %d\n", getpid());
char *args[] = {"Hello", "C", "Programming", NULL};
execv("./hello", args);
printf("Back to exec.c - This line will not be executed");
return 0; 
}
}

//hello file


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/71230556-4d2e-4ccc-845a-1a5b7092f371)

#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
int main(int argc, char *argv[])
{
  printf("We are in Hello.c\n");
printf("PID of hello.c = %d\n", getpid()); 
return 0;
 
}


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/fbd4be75-efd0-4844-8588-dc3c0aa71714)
