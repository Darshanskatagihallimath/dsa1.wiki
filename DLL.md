1.  Reverse in Groups (100 Marks) You will be provided with N Numbers and an Integer K. You have to create a doubly linked list and then insert the given numbers into it. After Insertion, You have to reverse the newly formed Doubly Linked List in the Groups of Size 'K'. N will always be an Integral Multiple of K. Explanation First Group = (10, 20) -> (20, 10)

Second Group = (30, 40) -> (40, 30) Third Group = (50, 60) -> (60, 50)

~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE reverse_in_groups(NODE head, int k)
{
    if(head==NULL)
        return head;
    int c = 0;
    NODE cur = head, nxt = NULL, p = NULL;
    while(cur!=NULL && c<k)             //Only next link is updated like a singly linked list
    {
        nxt  = cur->next;
        cur->next = p;
        p = cur;
        cur = nxt;
        c++;
    }
    if (nxt !=  NULL)
       head->next = reverse_in_groups(nxt, k);
    return p;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}



int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int n, k, d;
    scanf("%d %d", &n, &k);
    for(int i=0;i<n;i++)
    {
        scanf("%d", &d);
        head = insert_end(head, d);
    }
    head = reverse_in_groups(head, k);
    display(head);
    return 0;
}
~~~

2. You’re given a doubly-linked list with N nodes, where each node deviates at max K position from its position in the sorted list. Your task is to sort this given doubly linked list. For Example : Let us consider K is 3, an element at position 4 in the sorted doubly linked list, can be at positions 1, 2, 3, 4, 5, 6, 7 in the given linked list because the absolute difference of all these indices with 4 is at most 3. Note : All elements are distinct.

A doubly linked list is a type of linked list that is bidirectional, that is, it can be traversed in both directions, forward and backward.


~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE sort(NODE head, int k)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE temp1, temp2, temp3;
    for(NODE i = head->next; i!=NULL; i=i->next)
    {
        NODE j = i;
        while(j->prev!=NULL && j->prev->data>j->data)
        {
            temp1 = j->prev->prev;
            temp2 = j->prev;
            temp3 = j->next;
            j->prev->next = temp3;
            j->prev->prev = j;
            j->prev = temp1;
            j->next = temp2;
            if(temp1 != NULL)
                temp1->next = j;
            if(temp3 != NULL)
                temp3->prev = temp2;
        }
        if(j->prev == NULL)  //resetting the head if j->prev = NULL
            head = j;
    }
    return head;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("%d", -1);
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int t, k;
    signed int d;
    scanf("%d", &t);
    scanf("%d", &k);
    while(1)
    {
        scanf("%d", &d);
        if(d==-1)
            break;
        head = insert_end(head,d);
    }
    head = sort(head,k);
    display(head);
    return 0;
}
~~~

3. You are given a doubly-linked list with 'N' nodes, rotate the linked list counter-clockwise by 'K' nodes. 'K' is a positive integer and is smaller than the number of nodes in the linked list, that is 'N'.

~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE rotate(NODE head)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = head;
    head->prev = cur;
    head = head->next;
    head->prev->next = NULL;
    head->prev = NULL;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head[50] = {NULL};
    int t, k[50];
    signed int d;
    scanf("%d", &t);
    for(int i=0; i<t; i++)
    {
        while(1)
        {
             scanf("%d", &d);
             if(d==-1)
                break;
             head[i] = insert_end(head[i], d);
        }
        scanf("%d", &k[i]);
    }
    for(int i=0; i<t; i++)
    {
        for(int j=0; j<k[i]; j++)
            head[i] = rotate(head[i]);
        display(head[i]);
    }
    return 0;
}
~~~


4. Delete the node at a given position in a linked list and return a reference to the head node. The head is at position 0. The list may be empty after you delete the node. In that case, return a null value.

~~~SinglyLinkedListNode* deleteNode(SinglyLinkedListNode* llist, int pos)
{
    SinglyLinkedListNode* cur = llist;
    if(0==pos)
    {
        cur = llist;
        llist = llist->next;
        free(cur);
        return llist;
    }
    SinglyLinkedListNode* prev = llist;
    int i=0, flag=0;
    while(cur != NULL)
    {
        if(i==pos)
        {
            flag = 1;
            break;
        }
        prev = cur;
        cur = cur->next;
        i++;
    }
    if(flag)
    {
        prev->next = cur->next;
        free(cur);
    }
    return llist;
}
~~~

5. You are given the pointer to the head node of a sorted linked list, where the data in the nodes is in ascending order. Delete nodes and return a sorted list with each distinct value in the original list. The given head pointer may be null indicating that the list is empty.

~~~SinglyLinkedListNode* removeDuplicates(SinglyLinkedListNode* llist)
{
    SinglyLinkedListNode* cur = llist;
    SinglyLinkedListNode* cur1;
    SinglyLinkedListNode* duplicate;
    while(cur!=NULL && cur->next!=NULL)
    {
        cur1 = cur;
        while(cur1->next != NULL)
        {
            if(cur->data == cur1->next->data)
            {
                duplicate = cur1->next;
                cur1->next = cur1->next->next;
                free(duplicate);
            }
            else
                cur1 = cur1->next;
        }
        cur = cur->next;
    }
    return llist;
}
~~~

6. You have two strings of lowercase English letters. You can perform two types of operations on the first string:

Append a lowercase English letter to the end of the string.
Delete the last character of the string. Performing this operation on an empty string results in an empty string.
Given an integer, , and two strings,  and , determine whether or not you can convert  to  by performing exactly  of the above operations on . If it's possible, print Yes. Otherwise, print No.

~~~#include <math.h>
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <assert.h>
#include <limits.h>
#include <stdbool.h>

int main(){
    char* s = (char *)malloc(512000 * sizeof(char));
    scanf("%s",s);
    int len_s = strlen(s);
    char* t = (char *)malloc(512000 * sizeof(char));
    scanf("%s",t);
    int len_t = strlen(t);
    int k;
    scanf("%d",&k);
    
    int pref_length = 0;
    
    while (s[pref_length] == t[pref_length] && pref_length < len_s && pref_length < len_t) {
        pref_length++;
    }
    
    int diff = k - len_s - len_t + 2*pref_length;
    if (diff < 0) {
        printf("No\n");
    } else if (k >= len_s + len_t) {
        printf("Yes\n");
    } else if (diff % 2 == 0) {
        printf("Yes\n");
    } else {
        printf("No\n");
    }
    return 0;
}
~~~

7.  Given the pointer to the head node of a linked list, change the next pointers of the nodes so that their order is reversed. The head pointer given may be null meaning that the initial list is empty.

~~~SinglyLinkedListNode* reverse(SinglyLinkedListNode* llist)
{
    if((llist == NULL)||(llist->next == NULL))
        return llist;
    else
    {
        SinglyLinkedListNode* prev = llist;
        SinglyLinkedListNode* cur = llist->next;
        llist->next = NULL;
        while(cur!=NULL)
        {
            SinglyLinkedListNode* next = cur->next;
            cur->next = prev;
            prev = cur;
            cur = next;
        }
        return prev;
    }
}
~~~