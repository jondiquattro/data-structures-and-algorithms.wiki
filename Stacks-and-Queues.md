A stack is a data structure that can utilizes a Last in first out (LIFO) order, this is very useful for holding values temporarily so that you can immediately access them, and instance of this would be using a stack to revers and array.
You can Loop through the string like this:
let str = 'hello';
for (let i in str){
stack.push(i);
} 
let newStr = '';
for (let i = 0; i<str.length; i++){
new str += stack.pop()
}

By pushing each letter on the stack and then popping them off you would reverse the string, this has many more applications like reversing an array, or creating a call stack.

