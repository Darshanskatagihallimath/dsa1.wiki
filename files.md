1.

~~~#include<stdio.h>
#include<stdlib.h>
 
void write_file(FILE *f)
{
    char c;
    f = fopen("w_r.txt", "w");
    if(f == NULL)
    {
        printf("File not created.");
        exit(0);
    }
    printf("Enter the data : \n");
    while((c=getchar()) != EOF)
        fputc(c, f);
    fclose(f);
}
 
void read_file(FILE *f)
{
    char c;
    f = fopen("w_r.txt", "r");
    while((c=fgetc(f)) != EOF)
        putchar(c);
    fclose(f);
}
 
void main()
{
    FILE *fptr;
    write_file(fptr);
    read_file(fptr);
}
~~~
2.
~~~#include<stdio.h>
#include<stdlib.h>
 
int add(int n);
 
void main()
{
    int n, sum;
    printf("Enter the value of n : ");
    scanf("%d", &n);
    FILE *fptr;
    fptr = fopen("data.txt", "w");
    if(fptr == NULL)
    {
        printf("File is not created.");
        exit(0);
    }
    sum = add(n);
    fprintf(fptr, "%d", sum);
    fclose(fptr);
    printf("File has been successfully written.");
}
 
int add(int n)
{
    int sum;
    sum = (n*(n+1))/2;
    return sum;
}
~~~
3.
~~~#include<stdio.h>
#include<stdlib.h>
 
typedef struct student
{
    int marks;
    char name[20];
}s;
 
void read_data(s a[50], int n)
{
    printf("Enter student's name and marks : \n");
    for(int i=0; i<n; i++)
        scanf("%s %d", a[i].name, &a[i].marks);
}
 
void save(s a[50], int n, FILE *f)
{
    fprintf(f,"Name\tMarks\n");
    for(int i=0; i<n; i++)
    {
        fprintf(f, "%s\t%d\n", a[i].name, a[i].marks);
    }
    printf("Date has been saved successfully.");
}
 
void main()
{
    int n;
    s a[50];
    FILE *f;
    printf("Enter the no. of students : ");
    scanf("%d", &n);
    read_data(a,n);
    f = fopen("student.txt", "w");
    if(f==NULL)
    {
        printf("File has not been created.");
        exit(0);
    }
    save(a,n,f);
    fclose(f);
}
~~~