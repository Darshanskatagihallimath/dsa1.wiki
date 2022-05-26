1. Binary search tree no. of nodes

~~~#include<stdio.h>
#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int left_height(tree root)
{
    int ht = 0;
    while(root)
    {
        ht++;
        root = root->left;
    }
    return ht;
}

int right_height(tree root)
{
    int ht = 0;
    while(root)
    {
        ht++;
        root = root->right;
    }
    return ht;
}

int no_of_nodes(tree root)
{
    if(root==NULL)
        return 0;
    int lh = left_height(root);
    int rh = right_height(root);
    if(rh==lh)
        return (1<<lh)-1;
    return (1 + no_of_nodes(root->left) + no_of_nodes(root->right));
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, n_nodes;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nIn Order Display\n");
    display_inorder(root);
    n_nodes = no_of_nodes(root);
    printf("\n\nTotal No. Of Nodes = %d\n", n_nodes);
    return 0;
}
~~~

2.  AVL trees

~~~#include<stdio.h>
#include<stdlib.h>

typedef struct avl_tree
{
    int data;
    int height;
    struct avl_tree *left;
    struct avl_tree *right;
}*tree;

int height(tree node)
{
    if(node==NULL)
        return 0;
    return 1+max(height(node->left), height(node->right));
}

int max(int a, int b)
{
    return(a > b)? a : b;
}

int getBalanceFactor(tree n)
{
    if(n==NULL)
        return 0;
    return (height(n->left) - height(n->right));
}

tree leftRotate(tree x)
{
    tree y = x->right;
    tree z = y->left;
    y->left = x;
    x->right = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree rightRotate(tree x)
{
    tree y = x->left;
    tree z = y->right;
    y->right = x;
    x->left = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree newnode(int value)
{
    tree node = (tree)malloc(sizeof(struct avl_tree));
    node->data = value;
    node->height = 0;
    node->left = node->right = NULL;
    return node;
}

tree insert(tree root, int value)
{
    tree node = newnode(value);
    if(root==NULL)
        return node;
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
        root->right = insert(root->right, value);
    else
        return root;

    root->height = height(root);
    int bFactor = getBalanceFactor(root);

    if(bFactor>1 && value<root->left->data)
        return rightRotate(root);
    if(bFactor<-1 && value>root->right->data)
        return leftRotate(root);
    if(bFactor>1 && value>root->left->data)
    {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }
    if(bFactor<-1 && value<root->right->data)
    {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }
    return root;
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    return 0;
}
~~~

3.  binary tree 1

~~~#include<stdio.h>
#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

void search(tree root, int value)
{
    if(root==NULL)
        return;
    if(value==root->data)
        printf("The node with data = %d was found.", root->data);
    else if(value<root->data)
            search(root->left, value);
    else if(value>root->data)
            search(root->right, value);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

void display_postorder(tree root)
{
    if(root==NULL)
        return;
    display_postorder(root->left);
    display_postorder(root->right);
    printf("%d\t", root->data);
}

void delete_tree(tree root)
{
    if(root!=NULL)
    {
        delete_tree(root->left);
        delete_tree(root->right);
        free(root);
    }
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    printf("\n\nPost Order Display\n");
    display_postorder(root);
    printf("\n\nEnter the search element : ");
    scanf("%d", &d);
    search(root,d);
    delete_tree(root);
    return 0;
}
~~~

4. binary tree 2

~~~#include <stdio.h>
#include <stdlib.h>

struct node {
  int key;
  struct node *left, *right;
};

struct node *newNode(int item)
{
  struct node *temp = (struct node *)malloc(sizeof(struct node));
  temp->key = item;
  temp->left = temp->right = NULL;
  return temp;
}

void inorder(struct node *root)
{
    if(root != NULL)
    {
      inorder(root->left);
      printf("%d -> ", root->key);
      inorder(root->right);
    }
}

struct node *insert(struct node *node, int key)
{
  if (node == NULL)
    return newNode(key);
  if (key < node->key)
    node->left = insert(node->left, key);
  else
    node->right = insert(node->right, key);
  return node;
}

struct node *minValueNode(struct node *node)
{
  struct node *current = node;
  while (current && current->left != NULL)
    current = current->left;
  return current;
}

struct node *deleteNode(struct node *root, int key)
{
  if (root == NULL)
    return root;
  if (key < root->key)
    root->left = deleteNode(root->left, key);
  else if (key > root->key)
    root->right = deleteNode(root->right, key);
  else
  {
    if (root->left == NULL)
    {
      struct node *temp = root->right;
      free(root);
      return temp;
    }
    else if (root->right == NULL)
    {
      struct node *temp = root->left;
      free(root);
      return temp;
    }
    struct node *temp = minValueNode(root->right);
    root->key = temp->key;
    root->right = deleteNode(root->right, temp->key);
  }
  return root;
}


int main() {
  struct node *root = NULL;
  int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
  printf("Inorder traversal: ");
  inorder(root);
  printf("\nAfter deleting 10\n");
  root = deleteNode(root, d);
  printf("Inorder traversal: ");
  inorder(root);
}
~~~
