# Data-structure-program-20
#include<stdio.h>
#include<stdlib.h>
Struct node{
 Int data;
 Struct node *left,*right;
};
Struct node* create(int val){
 Struct node* 
newnode=(struct 
node*)malloc(sizeof(struct 
node));
 Newnode->data=val;
 Newnode->left=newnode-
>right=NULL;
 Return newnode;
}
Struct node* insert(struct 
node* root,int val){
 If(root==NULL)
 Return create(val);
>If(val < root->data)
 Root->left=insert(root-
>left,val);
 Else
 Root->right=insert(root-
>right,val);
 Return root;
}
Struct node* search(struct 
node* root,int key){
 If(root==NULL || root-
>data==key)
 Return root;
 If(key < root->data)
 Return search(root-
>left,key);
 Else
 Return search(root-
>right,key);
}
Void inorder(struct node* 
root){
 If(root!=NULL){
 Inorder(root->left);
 Printf(“%d “,root->data);
>Student Roll Numbers:
20 30 40 50 70
Roll number 40 found
