Linked list notes:

linked lists are a data structure that uses objects (Nodes) or what other languages might refer to as structs (basically an object). Each one of these Nodes sets aside a portion of memory for whatever data they might hold and they also set aside a portion of memory that holds the address of the next node in the list, which is stored in the Node variable next.

next is like any other variable, it is a register in memory that we are giving a name, so when we traverse the list and we say the next is = to current.next. we are saying that next is equal to a different register of memory which is the lovation of the next nod.

To traverse a linked list it is a good idea to use a while loop, and for each iteration set current = current.next. This is a step that I often forget and i will cause an infinite loop.

the while loop will look something like this:

let current = this.head  //givs current the same memory address of head

while (current.next){    //this will be true and iterate until current.next === null which is the end of the list

//check something typically current.value === supplied value

current = current.next //set location in memory to the next node in the list.

Each node is made up of two parts. the data it holds and a refrence to the next node (in a doubly linke list it would also hold a refrence to the previous node.

The first node in a list is called the head. 
The last node in a list is called the tail.

There are multiple types of linke list:
single
	Each node points to the next node
Doubly Linked
	Each nod points to both the next node and previous node.
Circular Linked 
	The head is the start of the list, but th tail points back to the location of the head.  
