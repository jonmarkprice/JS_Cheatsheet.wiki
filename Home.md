Welcome to the JS_Cheatsheet wiki!

# Array
`.concat(a2 [, ...])`
Joins two or more arrays, and returns a copy of the joined arrays

.concat(array2, array3,..., arrayX)
```js
var hege = ["Cecilie", "Lone"];
var stale = ["Emil", "Tobias", "Linus"];
var children = hege.concat(stale);
```

`.filter(callback, this)`
items in array that meet requirement

.indexOf(value)
Search the array for an element and returns its position

array.join(delimiter::string)
Joins all elements of an array into a string

.lastIndexOf(value)
Search the array for an element, starting at the end, and returns its position

.pop()
Removes the last element of an array, and returns that element

.push(elem1, ...)
Adds new elements to the end of an array, and returns the new length

.reduce(callback, init)
reduce to one value callback(prev, curr, index, arr)

.reverse()
Reverses the order of the elements in an array

.shift()
Removes the first element of an array, and returns that element

.slice(begin, end)
Selects a part of an array, and returns the new array

.sort(callback)
Sorts the elements of an array

.splice()
Adds/Removes elements from an array

.toString()
Converts an array to a string, and returns the result

.unshift(elem1, ...)

Adds new elements to the beginning of an array, and returns the new length

.valueOf()
Returns the primitive value of an array
