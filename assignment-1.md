QUESTION NUMBER: 01
QUESTION: Read an array of numbers with size n and count frequency of positive/negative numbers
~~~#include <stdio.h>
int countPositiveNumbers(int* arr, int n)
{
        int pos_count = 0;
        int i;
        for (i = 0; i < n; i++) {
                 if (arr[i] > 0)
                         pos_count++;
        }
        return pos_count;
}
int countNegativeNumbers(int* arr, int n)
{
        int neg_count = 0;
        int i;
        for (i = 0; i < n; i++) {
                 if (arr[i] < 0)
                         neg_count++;
        }
        return neg_count;
}
void printArray(int* arr, int n)
{
        int i;
 
        printf("Array: ");
        for (i = 0; i < n; i++) {
                 printf("%d ", arr[i]);
        }
        printf("\n");
}
int main()
{
        int arr[] = { 2, -1, 5, 6, 0, -3 };
        int n;
        n = sizeof(arr) / sizeof(arr[0]);
 
        printArray(arr, n);
 
        printf("Count of Positive elements = %d\n",
                 countPositiveNumbers(arr, n));
        printf("Count of Negative elements = %d\n",
                 countNegativeNumbers(arr, n));
 
        return 0;
}
~~~
QUESTION NUMBER: 02
QUESTION: Read an array of n numbers. Input the number from keyboard (consider it as a key number) and check whether the key number is present in the array or not, also display the index at which the key number is present
~~~#include<stdio.h>
void index(int a[10], int n, int key);
void read_array(int a[10], int n);
 
void main()
{
    int a[10], n, key;
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_array(a,n);
    printf("Enter the element to be searched : ");
    scanf("%d", &key);
    index(a,n,key);
}
void read_array(int a[10], int n)
{
    printf("Enter %d numbers : ", n);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}
 
void index(int a[10], int n, int key)
{
    int flag = 0, i = 0;
    for(i=0; i<n; i++)
    {
        if(a[i]==key)
        {
            flag = 1;
            break;
        }
    }
    if(flag)
        printf("%d is present in the array and it's index = %d", key, i);
    else
        printf("%d was not found.", key);
}
~~~
QUESTION NUMBER: 03
QUESTION: There is a company NI Infotech which has N number of employees working in it. NI Infotech gives bonus to its employees according to the following terms and conditions.
~~~#include<stdio.h>
#include<stdlib.h>
main()
{
int experience;
float BS,total_bonus;
printf("enter the Basic salary and experience of an employee\n");
scanf("%f%d",&BS,&experience);
if(experience<=0||BS<=0)
{
printf("invalid input entered by the user\n");
exit(0);
}
else if(experience>=5&&experience<=7)
total_bonus=(0.1)*BS;
else if(experience>=8&&experience<=10)
total_bonus=(0.2)*BS;
else
total_bonus=(0.3)*BS;
printf("total_bonus of an employee=%f\n",total_bonus);
}
~~~
QUESTION NUMBER: 04
QUESTION: In a class there are 10 students. Course teacher of “DS with Applications ” wants to calculate the class average and also count total number of students who scored above and below class average. Most of the students IQ is very high. Help course teacher to solve the above problem.
~~~#include<stdio.h>
typedef struct student
{
    int id, marks;
}s;
 
void read(s a[10], int n)
{
    printf("Enter student id and marks : \n");
    for(int i=0; i<n; i++)
        scanf("%d %d", &a[i].id, &a[i].marks);
}
 
void compute(s a[10], int n)
{
    int above_avg = 0, below_avg = 0, sum = 0;
    float avg;
    for(int i=0; i<n; i++)
        sum = sum + a[i].marks;
    avg = (float)sum/n;
    for(int i=0; i<n; i++)
    {
        if(a[i].marks<avg)
            below_avg++;
        else
            above_avg++;
    }
    printf("Class Average = %f\nNo. of students above class avg = %d\nNo. of students below class avg = %d",avg,above_avg,below_avg);
}
 
void main()
{
    s a[10];
    int n;
    printf("Enter the number of students : ");
    scanf("%d", &n);
    read(a,n);
    compute(a,n);
}
~~~

QUESTION NUMBER: 05
QUESTION: KLE Technological University is a well know university for its academic excellence and Innovations. It provides a well structured LIBRARY facility for its students. Students can avail book facility of the LIBRARY. A student can take a book for a period of maximum of 15 days. If returned after the deadline, a student has to pay penalty of Rs 2.0/day.
In the month of January 2021, there are N students who returned the book late. For each student, read the number of days after the deadline, he/she is returning the book. calculate the followings. i) Calculate the average penalty collected. ii) Calculate the Maximum penalty paid by a student. iii) Calculate the minimum penalty paid by a student. iv) Calculate the total penalty collected.

~~~#include<stdio.h>
typedef struct student
{
    int id, no_days, penalty;
}s;
void read(s a[50], int n);
void compute(s a[50], int n);
void main()
{
    int n;
    s a[50];
    printf("Enter the number of students : ");
    scanf("%d", &n);
    read(a,n);
    compute(a,n);
}
void read(s a[50], int n)
{
    printf("Enter student's id and no. of days after the deadline :\n");
    for(int i=0; i<n; i++)
        scanf("%d %d", &a[i].id, &a[i].no_days);
}
 
void compute(s a[50], int n)
{
    int i=0, total_p = 0, max_p, min_p;
    float avg_penalty;
    for(i=0; i<n; i++)
    {
        a[i].penalty = 2*a[i].no_days;
        total_p = total_p + a[i].penalty;
    }
    avg_penalty = (float)total_p/n;
    max_p = a[0].penalty;
    min_p = a[0].penalty;
    for(i=1; i<n; i++)
    {
        if(a[i].penalty>max_p)
            max_p = a[i].penalty;
        if(a[i].penalty<min_p)
            min_p = a[i].penalty;
    }
    printf("Average Penalty = %f\n", avg_penalty);
    printf("Max Penalty = %d\nMin Penalty = %d\n", max_p, min_p);
    printf("Total Penalty = %d\n", total_p);
}
~~~

QUESTION NUMBER: 07
QUESTION: 7) Income tax department will collect the tax from the tax payers all around the Nation. For the financial year 2019-20, assume that the Income tax department has collected the tax from N number of tax payers. Help the Income tax department to do the followings.
i) Calculate the total number of tax payers who paid tax more than 2.5lakhs. ii) Calculate the total number of tax payers who paid tax between 50000 rupees to 150000rupees. iii) Calculated the average tax collected.

~~~#include<stdio.h>
void read(int a[50], int n);
void calculation(int a[50], int n);
void main()
{
    int n, a[50];
    printf("Enter the no. tax payers : ");
    scanf("%d", &n);
    read(a,n);
    calculation(a,n);
}
void read(int a[50], int n)
{
    printf("Enter the tax paid by : \n");
    for(int i=0; i<n; i++)
    {
        printf("Tax payer %d : ", i+1);
        scanf("%d", &a[i]);
    }
}
 
void calculation(int a[50], int n)
{
    int c1 = 0, c2 = 0, sum = 0;
    float avg;
    for(int i=0; i<n; i++)
    {
        if(a[i]>250000)
            c1++;
        if(a[i]>50000 && a[i]<150000)
            c2++;
        sum = sum + a[i];
    }
    avg = sum/n;
    printf("Total number of tax payers who paid tax more than 2.5 lakhs : %d\n", c1);
    printf("Total number of tax payers who paid tax between 50000 rupees to 150000 rupees : %d\n", c2);
    printf("Average tax collected = %f", avg);
}
~~~

QUESTION NUMBER: 08
QUESTION: A middle class family would always like to spend the money wisely, because of their financial status. They can’t afford to purchase the luxurious items unlike the Rich Class family. Even if they do, they do it very occasionally. In order to keep track of the expenditure of the entire year, the middle class family maintains a record of how much they spent every month of that year.
Assume that for the year 2020, the family maintains a record of expenditure for each month. At the end of the year, the family would like to know followings about their expenditure. i) Which month of the year they spent more (display month number) ii) Which month of the year they spent less(display month number) iii) Which are the months they spent more than 35000 rupees?(display month number) iv) Calculate the average expenditure of the family for the year.

~~~#include<stdio.h>
typedef struct expenditure
{
    int month_no, exp;
}e;
void read(e a[12]);
void compute(e a[12]);
void main()
{
    e a[12];
    read(a);
    compute(a);
}
void read(e a[12])
{
    printf("Enter month no. and corresponding expenditure : \n");
    for(int i=0; i<12; i++)
        scanf("%d %d", &a[i].month_no, &a[i].exp);
}
void compute(e a[12])
{
    float avg;
    int total_exp, max_exp, min_exp, max = 0, min = 0;
    max_exp = a[0].exp;
    min_exp = a[0].exp;
    total_exp = a[0].exp;
    printf("The months they spent more than 35000 rupees : ");
    if(a[0].exp>35000)
        printf("%d ", a[0].month_no);
    for(int i=1; i<12; i++)
    {
        total_exp += a[i].exp;
        if(a[i].exp>max_exp)
        {
            max_exp = a[i].exp;
            max = i;
        }
        if(a[i].exp<min_exp)
        {
            min_exp = a[i].exp;
            min = i;
        }
        if(a[i].exp>35000)
            printf("%d ", a[i].month_no);
    }
    avg = (float)total_exp/12;
    printf("\nMonth of the year they spent more : %d\n", a[max].month_no);
    printf("Month of the year they spent less : %d\n", a[min].month_no);
    printf("Average Expenditure = %f", avg);
}
~~~

QUESTION NUMBER: 09
QUESTION: C programming for problem solving is a course offered to first semester students of KLE Technological University. The course conducts POST TESTs to students for a maximum of 10 marks. Once all the POST TESTS are conducted, the marks scored by each student will be announced. Help the course teacher to do the followings.
i) How many students scored EVEN marks? ii) How many students scored ODD marks? iii) Find, if any student scored 100% marks? Display appropriate message. iv) How many students scored 100% marks?

~~~#include<stdio.h>
void read_data(int a[50], int n);
void compute(int a[50], int n);
void main()
{
    int n, a[50];
    printf("Enter the number of students : " );
    scanf("%d", &n);
    read_data(a,n);
    compute(a,n);
}
void read_data(int a[50], int n)
{
    printf("Enter the marks of %d students : ");
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}
 
void compute(int a[50], int n)
{
    int even = 0, odd = 0, max_count = 0;
    for(int i=0; i<n; i++)
    {
        if(a[i]%2 == 0)
            even++;
        else
            odd++;
        if(a[i]==100)
            max_count++;
    }
    printf("No. of students with even marks - %d\n", even);
    printf("No. of students with odd marks - %d\n", odd);
    if(max_count>0)
        printf("Students have scored 100% marks.\nNo. of students who scored 100% marks - %d\n", max_count);
    else
        printf("No student has scored 100% marks.");
}
~~~
QUESTION NUMBER: 10
QUESTION: Ashish is studying in 3RD standard in KENDRIYA VIDYALA, Hubballi. He is writing the Mathematics Test in the school.
One of the questions was to find the PRIME NUMBERS among a set of N numbers. Help Ashish to find the PRIME numbers.

~~~#include<stdio.h>
void read_no(int a[50], int n);
void prime_no(int n);
 
void main()
{
    int n, a[50];
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_no(a,n);
    printf("Prime numbers in the array are : \n");
    for(int i=0; i<n; i++)
        prime_no(a[i]);
}
void read_no(int a[50], int n)
{
    printf("Enter %d numbers : ", n);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}
 
void prime_no(int n)
{
    int flag = 1;
    if(n==0 || n==1)
        flag = 0;
   else
    {
        for(int i=2; i<(n/2); i++)
        {
            if(n%i==0)
            {
                flag = 0;
                break;
            }
        }
    }
    if(flag==1)
        printf("%d\n",n);
}
~~~