### 21.Gray Code problem
after observing output for some n,we can observe the pattern that graycode(n) is graycode(n-1)+reverse(graycode(n-1))+2**(n-1)) for each elm in reverse. we can do this by calculating graycode for n-1 and then adding other part after the operation.
other part include reversing graycode of n-1 and then adding 2**(n-1) to each elm of that list.

### 22.pair of diff=k problem
we are using dict hashing since avg time complexity for accessing elm in dict is o(1) idea is check if there is any elm in dict equal to  x+-B. we check this condition for every elm in set using iteration if we din't find any such elm then we add that elm to dict with key equal to elm and value true/false. 