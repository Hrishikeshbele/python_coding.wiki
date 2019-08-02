### 21.Gray Code problem
after observing output for some n,we can observe the pattern that graycode(n) is graycode(n-1)+reverse(graycode(n-1))+2**(n-1)) for each elm in reverse. we can do this by calculating graycode for n-1 and then adding other part after the operation.
other part include reversing graycode of n-1 and then adding 2**(n-1) to each elm of that list.

### 22.pair of diff=k problem
we are using dict hashing since avg time complexity for accessing elm in dict is o(1) idea is to check if there is any elm in dict equal to  x+-B. we check this condition for every elm in a set using iteration if we didn't find any such elm then we add that elm to dict with key equal to elm and value true/false.

### 23.Anagrams
here the idea is to maintain a dict with key as sorted string or ascii sum of string and their value as their index.we check for every string if there is already string with the same character then we add an index of curr string to value of the string in dict else we add that str to dict as key and index as value and finally return the values of keys.

### 24.max Points on the Straight Line problem
here idea is to maintain a dictionary of all slopes, vertical line pts, horizontal line pts and also keep eye on no of duplicates.we iterate for every elm in a list, if we found duplicates then increase duplicate count, same for vertical and horizontal pts.every iteration we find max and then clear the dict.


### 25.Balanced Binary Tree
to check whether tree is balanced or not we check 3 properties of tree:
1.right subtree is balanced, 2.left subtree is balanced,3.diff betwn height of right and left subtree is less than equal to 1.here we write one helper function to calculate the height of binary tree.and check above if above 3 properties hold or not with the base condition.


### 26.Identical Binary Trees
here we write 2 base condition of if both trees are empty we return 1 and other when one of them is empty here we return 0. then we check recursively value at the perticular node for both trees is equal or not. if we satisfy 3 of the above condition then we return 1.

### 27.Sorted Array To Balanced BST
idea here is to Get the Middle of the array and make it root.then Recursively do same for left half and right half,Get the middle of left half and make it left child of the root created in step 1, Get the middle of right half and make it right child of the root created in step 1.

### 28.Highest product problem
It is always max of(smallest two negative digits and biggest positive or last three big positive numbers.)
Sort the given array in ascending order and you have to take the maximum of these cases to get the answer.
product of last 3 numbers in sorted array
Product of first two and last number in the sorted array.

### 29.Assigh Mice to Hole problem
the idea here is to sort both arrays mice and hole and take diff of each corresponding elm's in arrays so that we assign hole to mice s.t distance betwn them is minimized.
Proof of correctness:
Let i1 < i2 be the positions of two mice and let j1 < j2 be the positions of two holes. It suffices to show via case analysis that
max(|i1-j1|, |i2-j2|) <= max(|i1-j2|, |i2-j1|), 
   where '|a - b|' represent absolute value of (a - b)

### 30.spiral order matrix
following is the approach I followed:
Here's how the matrix changes by always extracting the first row and rotating the remaining matrix counter-clockwise:

    |1 2 3|      |6 9|      |8 7|      |4|  =>  |5|  =>  ||
    |4 5 6|  =>  |5 8|  =>  |5 4|  =>  |5|
    |7 8 9|      |4 7|
Now look at the first rows we extracted:

    |1 2 3|      |6 9|      |8 7|      |4|      |5|
Those concatenated are the desired result.