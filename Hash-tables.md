Double hashing is the same as probing but uses another hash, for instance if there is an item in the index, the data structure in the index is also a hash.

Probing is when you keep hashing until you find an empty index.

A hash table is a way of storing things in an array and it uses the read and write speed of O(1) because that is the read and write of an array, hashing uses a function to convert a string key into an integer and then stores he key and value pair in that place in the array.

A collision is when two items end up with te same hash and is typically handled through chaining which links the new item to the item already in the index


add()
Calls the getHash method
checks the returned location in the array for an item
if index is empty add a node 
if index has an item iterate through and add the new key/value pair to the data structure

find()
gets a hash value for item being searched
locates the index in the array and iterates the bucket looking for the item
if it exists return the value

contains()
accepts a key calls the gethash and checks for item
returns a boolean

getHash()
accepts a key as a string and returns the index where item should be placed