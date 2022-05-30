1.C Program to Find the Number of Nodes in a Binary Tree
~~~#include <stdio.h>
#include <stdlib.h>
struct node
{
    int info;
    struct node *left, *right;
};
struct node *createnode(int key)
{
    struct node *newnode = (struct node*)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}
static int count = 0;
int countnodes(struct node *root)
{
    if(root != NULL)
    {
        countnodes(root->left);
        count++;
        countnodes(root->right);
    }
    return count;
}
int main()
{
    struct node *newnode = createnode(25);
    newnode->left = createnode(27);
    newnode->right = createnode(19);
    newnode->left->left = createnode(17);
    newnode->left->right = createnode(91);
    newnode->right->left = createnode(13);
    newnode->right->right = createnode(55);

    printf("Number of nodes in tree 1 = %d ",countnodes(newnode));
    printf("\n");
    count = 0;

    struct node *node = createnode(1);
    node->right = createnode(2);
    node->right->right = createnode(3);
    node->right->right->right = createnode(4);
    node->right->right->right->right = createnode(5);

    printf("Number of nodes in tree 2 = %d ",countnodes(node));
    printf("\n");
    count = 0;

    struct node *root = createnode(15);

    printf("Number of nodes in tree 3 = %d",countnodes(root));
    return 0;
}
~~~

2.C Program to Find the Sum of All Nodes in a Binary Tree
~~~#include <stdio.h>
#include <stdlib.h>

struct btnode
{
    int value;
    struct btnode *l;
    struct btnode *r;
}*root = NULL, *ptr, *temp;


int find_depth(struct btnode *);
int modify_tree(struct btnode *);
void printout(struct btnode *);
struct btnode* newnode(int);

void main()
{
    int d;

    root  =  newnode(50);
    root->l  =  newnode(20);
    root->r  =  newnode(30);
    root->l->l  =  newnode(70);
    root->l->r  =  newnode(80);
    root->l->r->r  =  newnode(60);
    root->l->l->l  =  newnode(10);
    root->l->l->r  =  newnode(40);
    printout(root);
    ptr = root;
    d = find_depth(ptr);
    printf("Depth of tree is %d\n",d);
    printf("tree elements after modification are ----\n");
    modify_tree(ptr);
    printout(ptr);
}


struct btnode* newnode(int value)
{
    struct btnode* node  =  (struct btnode*)malloc(sizeof(struct btnode));
    node->value  =  value;
    node->l  =  NULL;
    node->r  =  NULL;
    return(node);
}


int find_depth(struct btnode* tree)
{
    int ldepth, rdepth;

    if (tree == NULL)
        return 0;
    else
    {
        ldepth = find_depth(tree->l);
        rdepth = find_depth(tree->r);
        if (ldepth > rdepth)
            return ldepth + 1;
        else
            return rdepth + 1;
    }
}


int modify_tree(struct btnode *tree)
{
    int i, original;

    if (tree == NULL)
        return 0;
    original = tree->value;
    tree->value = modify_tree(tree->l) + modify_tree(tree->r);
    return tree->value + original;
}


void printout(struct btnode *tree)
{
    if (tree->l)
        printout(tree->l);
    printf("%d\n", tree->value);
    if (tree->r)
        printout(tree->r);
}
~~~
3.C Program to Print Height and Depth of given Binary Tree
~~~#include <stdio.h>
#include <stdlib.h>

struct node {
	int data;
	struct node* left;
	struct node* right;
};

int maxDepth(struct node* node)
{
	if (node == NULL)
		return -1;
	else {

		int lDepth = maxDepth(node->left);
		int rDepth = maxDepth(node->right);

		if (lDepth > rDepth)
			return (lDepth + 1);
		else
			return (rDepth + 1);
	}
}
struct node* newNode(int data)
{
	struct node* node
		= (struct node*)malloc(sizeof(struct node));
	node->data = data;
	node->left = NULL;
	node->right = NULL;

	return (node);
}

int main()
{
	struct node* root = newNode(1);

	root->left = newNode(2);
	root->right = newNode(3);
	root->left->left = newNode(4);
	root->left->right = newNode(5);

	printf("Height of tree is %d", maxDepth(root));

	getchar();
	return 0;
}
~~~
4.C Program to Construct a Balanced Binary Tree using Sorted Array
~~~#include <stdio.h>

    #include <stdlib.h>

    struct btnode

    {

        int value;

        struct btnode *l;

        struct btnode *r;

    };

    typedef struct btnode N;

    N* bst(int arr[], int first, int last);

    N* new(int val);

    void display(N *temp);

    int main()

    {

        int arr[] = {10, 20, 30, 40, 60, 80, 90};

        N *root = (N*)malloc(sizeof(N));

        int n = sizeof(arr) / sizeof(arr[0]), x;

        printf("Given sorted array is\n");

        for (x = 0;x < n;x++)

            printf("%d\t", arr[x]);

        root = bst(arr, 0, n - 1);

        printf("\n The preorder traversal of binary search tree is as follows\n");

        display(root);

        printf("\n");

        return 0;

    }

    N* new(int val)

    {

        N* node = (N*)malloc(sizeof(N));

        node->value = val;

        node->l = NULL;

        node->r  =  NULL;

        return node;

    }

    N* bst(int arr[], int first, int last)

    {

        int mid;

        N* temp = (N*)malloc(sizeof(N));

        if (first > last)

            return NULL;

        mid = (first + last) / 2;

        temp = new(arr[mid]);

        temp->l = bst(arr, first, mid - 1);

        temp->r = bst(arr, mid + 1, last);

        return temp;

    }

    void display(N *temp)

    {

        printf("%d->", temp->value);

        if (temp->l != NULL)

            display(temp->l);

        if (temp->r != NULL)

            display(temp->r);

    }
~~~
