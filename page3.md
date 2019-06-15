### 21.Gray Code problem
after observing output for some n,we can observe the pattern that graycode(n) is graycode(n-1)+reverse(graycode(n-1))+2**(n-1)) for each elm in reverse. we can do this by calculating graycode for n-1 and then adding other part after the operation.
other part include reversing graycode of n-1 and then adding 2**(n-1) to each elm of that list.