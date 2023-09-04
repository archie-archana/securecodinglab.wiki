#include <stdarg.h>
#include <stdio.h>
int my_printf(const char *format, ...)
{
    va_list args;
    va_start(args, format);

    int i = 0;
    while (format[i])
    {
        if (format[i] == '%')
        {
            i++;
            switch (format[i])
            {
                case 'd':
                {
                    int x = va_arg(args, int);
                    printf("%d", x);
                    break;
                }
                case 'f':
                {
                    double x = va_arg(args, double);
                    printf("%f", x);
                    break;
                }
                case 'c':
                {
                    int x = va_arg(args, int);
                    printf("%c", x);
                    break;
                }
                case 's':
                {
                    char *x = va_arg(args, char*);
                    printf("%s", x);
                    break;
                }
                case 'x':
                case 'X':
                {
                    int x = va_arg(args, int);
                    printf("%x", x);
                    break;
                }
                case 'p':
                {
                    void *x = va_arg(args, void*);
                    printf("%p", x);
                    break;
                }
                case '%':
                    putchar('%');
                    break;
                default:
                    putchar(format[i]);
                    break;
            }
        }
        else
        {
            putchar(format[i]);
        }
        i++;
    }

    va_end(args);
    return 0;
}
int main()
{
    int x = 5;
    double y = 3.14;
    char c = 'a';
    char *str = "Hello World!";
    my_printf("The value of x is %d, y is %f, c is %c, str is %s", x, y, c, str);
    return 0;
}


OUTPUT:

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/2eda8388-3b2c-4a50-b180-b595262f9dbc)




FIleMerging

#include <stdio.h>
#include <stdlib.h>

void main()
{
	FILE *fold1, *fold2, *fnew;
	char ch, fname1[20], fname2[20], fname3[30];

	printf("\n\n Merge two files and write it in a new file :\n");
	printf("-------------------------------------------------\n"); 	
	
	printf(" Input the 1st file name : ");
	scanf("%s",fname1);
	printf(" Input the 2nd file name : ");
	scanf("%s",fname2);
	printf(" Input the new file name where to merge the above two files : ");
	scanf("%s",fname3);
	fold1=fopen(fname1, "r");
	fold2=fopen(fname2, "r");
	if(fold1==NULL || fold2==NULL)
	{
//		perror("Error Message ");
		printf(" File does not exist or error in opening...!!\n");
		exit(EXIT_FAILURE);
	}
	fnew=fopen(fname3, "w");
	if(fnew==NULL)
	{
//		perror("Error Message ");
		printf(" File does not exist or error in opening...!!\n");
		exit(EXIT_FAILURE);
	}
	while((ch=fgetc(fold1))!=EOF)
	{
		fputc(ch, fnew);
	}
	while((ch=fgetc(fold2))!=EOF)
	{
		fputc(ch, fnew);
	}
	printf(" The two files merged into %s file successfully..!!\n\n", fname3);
	fclose(fold1);
	fclose(fold2);
	fclose(fnew);
}

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/34fb9e0e-7f21-48c5-bc61-d6dfc52a59f2)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/87a3ddd7-50af-4bfd-aeee-aff75eae6be2)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/c3f65773-d913-4a6d-a797-4a2bac5db8a4)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/c48c433c-04bd-4e4b-9f10-2c7d522cb4d2)

Displaying file 

#include <stdio.h>
#include <dirent.h>

int main(void)
{
	struct dirent *de;

	
	DIR *dr = opendir(".");

	if (dr == NULL) // opendir returns NULL if couldn't open directory
	{
		printf("Could not open current directory" );
		return 0;
	}

	
	while ((de = readdir(dr)) != NULL)
			printf("%s\n", de->d_name);

	closedir(dr);	
	return 0;
}



![image](https://github.com/archie-archana/securecodinglab/assets/140914702/a56c6016-8b6d-4318-a704-017f580797c5)


4.
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <dirent.h>
char dirnames[100][100][100]={0}; 
int tree(const char *path, int level) {
int k=1;
struct dirent *dp;
DIR *dir = opendir(path);
if (!dir)
return 0;
while((dp = readdir(dir)) != NULL)
{
if (strcmp(dp->d_name, ".") != 0 && strcmp(dp->d_name, "..")
!= 0)
strcpy(dirnames[level][k++], dp->d_name);
}
closedir(dir);
return k;
}
int main()
{
static int k=0, arr[100];
struct dirent *dp;
int ch;
char dirnm[10]={0}, filenm[10]={0}, command[50]={0}; do
{
printf("\nChoose an option\n\n");
printf("1. Listing Files & Directories in tree view\n"); 
printf("2. Remove Duplicate files\n");
printf("3. Exit\n\n");
printf("Enter the choice: ");
scanf("%d", &ch);
if(ch == 1)
{
system("tree -D");
}
if(ch == 2)
{
system("tree -D");
DIR *dir = opendir(".");
if(!dir)
return 0;
while((dp = readdir(dir)) != NULL)
{
char *ptr1=strtok(dp->d_name, ".");
char *ptr2=strtok(NULL, ".");
if (strcmp(dp->d_name, ".") != 0 && strcmp(dp->d_name, "..")
!= 0 && ptr2==NULL)
{
strcpy(dirnames[k++][0], dp->d_name);
}
}
for(int i=0; i<k; i++)
arr[i] = tree(dirnames[i][0], i);
for(int i=0; i<k-1; i++)
{
for(int j=1; j<arr[i]; j++)
{
for(int x=i+1; x<k; x++)
{
for(int y=1; y<arr[x]; y++)
{
if(strcmp(dirnames[i][j], dirnames[x][y])==0)
printf("%s %s have duplicate files in %s\n", dirnames[i][0], dirnames[x][0], dirnames[i][j]);
}
}
}
}
int flag=1;
printf("\nEnter the directory name of duplicate file: "); scanf("%s", dirnm);
printf("\nEnter the filename: ");
scanf("%s", filenm);
for(int i=0; i<k; i++)
{
if(strcmp(dirnames[i][0], dirnm)==0)
{
flag=0;
break;
}
}
if(flag)

{
printf("Directory not found\n");
exit(0);
}
for(int i=0; i<k; i++)
{
for(int j=1; j<arr[i]; j++)
{
if(strcmp(dirnames[i][j], filenm)==0)
{
flag=0;
break;
}
}
}
if(flag)
{
printf("File not found\n");
exit(0);
}
else
{
char temp[100]={0};
strcpy(command, "rm ");
strcat(temp, dirnm);
strcat(temp, "/");
strcat(temp, filenm);
strcat(command, temp);
int stat = system(command);
if(!stat)
printf("%s from %s successfully removed..!\n", filenm, dirnm); }
}
if(ch == 3)
{
exit(0); }
}while(ch<3); return 0;
}


![image](https://github.com/archie-archana/securecodinglab/assets/140914702/bdde4724-243d-4869-b28e-3ddb37fd8206)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/98e714c8-cc5b-4fbb-a10f-61514daf78d6)


#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <dirent.h>
#include <sys/stat.h>
#include <time.h>

// Structure to hold file information
struct FileInfo {
    char filename[256];
    char folderPath[256];
    time_t creationTime;
};

void findDuplicateFiles(const char *folderPath, struct FileInfo *files, int *fileCount) {
    DIR *dir;
    struct dirent *entry;

    dir = opendir(folderPath);
    if (!dir) {
        perror("Error opening directory");
        return;
    }

    while ((entry = readdir(dir)) != NULL) {
        if (strcmp(entry->d_name, ".") == 0 || strcmp(entry->d_name, "..") == 0) {
            continue;
        }

        char filePath[256];
        snprintf(filePath, sizeof(filePath), "%s/%s", folderPath, entry->d_name);

        struct stat fileStat;
        if (stat(filePath, &fileStat) == -1) {
            perror("Error getting file information");
            continue;
        }

        if (S_ISREG(fileStat.st_mode)) {
            int i;
            for (i = 0; i < *fileCount; ++i) {
                if (strcmp(files[i].filename, entry->d_name) == 0) {
                    printf("Duplicate found: %s\n", entry->d_name);
                    printf("  Folder: %s\n", files[i].folderPath);
                    printf("  Created: %s", ctime(&files[i].creationTime));
                    break;
                }
            }

            if (i == *fileCount) {
                strcpy(files[*fileCount].filename, entry->d_name);
                strcpy(files[*fileCount].folderPath, folderPath);
                files[*fileCount].creationTime = fileStat.st_ctime;
                (*fileCount)++;
            }
        } else if (S_ISDIR(fileStat.st_mode)) {
            char subfolderPath[256];
            snprintf(subfolderPath, sizeof(subfolderPath), "%s/%s", folderPath, entry->d_name);
            findDuplicateFiles(subfolderPath, files, fileCount);
        }
    }

    closedir(dir);
}

void removeDuplicates(struct FileInfo *files, int fileCount) {
    printf("\nDo you want to keep or delete each duplicate?\n");
    for (int i = 0; i < fileCount; ++i) {
        char choice;
        printf("\nDuplicate: %s\n", files[i].filename);
        printf("  Folder: %s\n", files[i].folderPath);
        printf("  Created: %s", ctime(&files[i].creationTime));
        printf("  Keep? (y/n): ");
        scanf(" %c", &choice);

        if (choice == 'n' || choice == 'N') {
            char filePath[256];
            snprintf(filePath, sizeof(filePath), "%s/%s", files[i].folderPath, files[i].filename);
            if (remove(filePath) == 0) {
                printf("Deleted %s\n", filePath);
            } else {
                perror("Error deleting file");
            }
        }
    }
}

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <folder_path>\n", argv[0]);
        return 1;
    }

    const char *folderPath = argv[1];
    struct FileInfo files[100];
    int fileCount = 0;

    findDuplicateFiles(folderPath, files, &fileCount);

    removeDuplicates(files, fileCount);

    return 0;
}


STrace

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/47bf71c6-03bc-4f76-af2b-f92d76203939)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/2d261cf5-ea11-4b7c-bd06-540881f256f9)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/2864db26-f934-4f56-a0c0-78ad3d66ad85)

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/00d573e4-c0d6-445f-ad51-ef06648efadc)


trace -t

![image](https://github.com/archie-archana/securecodinglab/assets/140914702/14bd559b-2c98-4560-b170-e250d060cef6)

trace -T
![image](https://github.com/archie-archana/securecodinglab/assets/140914702/4d833d72-7541-4a23-ae3b-b56f9a65d109)


