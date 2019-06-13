**Welcome to the python_coding wiki!**


***
### 1.**roman to integer problem:**
   
the idea here is Take symbol one by one from starting from index 0. If the current value of a symbol is greater than or equal to the value of the next symbol, then add this value to the running total. else subtract this value by adding the value of the next symbol to the running total.

***

### 2. no of 1 bit's problem:
the idea here is to convert int into its binary form and then check it for every bit.
***
### 3.Intersection Of Sorted Arrays
the idea here is to create 2 pointers and use them. increment both pointers by 1 if elements in both lists are equal else compare both elements if A[i]>B[j] increase the j by 1 and likewise.
***


### 4.Reverse Bits int problem
here first we converted int to its 32-bit binary form using bin() and zfill() builtin function and reversed it using slicing and then returned its int value.
***


### 5.linked list cycle first elm detection problem
here we initialize 2 pointer i,j to head node A and then increment them until we found situation s.t j==i, if we found this situation then we break out of the loop and conclude that loop is present in the linked list otherwise return none.
to find the first elm of the cycle we initialize slow var to head node A and j to its curr position we increment both slow and j until we found slow==j which is a position of first cycle elm. 
***


### 6.insertion sort linked list
we use same idea here as insertion sort.we created two pointers one to iterate through sorted linked list i.e point and second for key(elm we compare)i.e A itself.first we point A to second node and point to head of A.then we iterated through point until we find A that is unsorted list each time when we find elm > key we exchange that with key else increment point.after each while iteration we assign point variable to head to iterate through unsorted list and increment A by one node.
***


### 7.checking parentheses problem
algo is to iterate through given string if current elm is opening symbol push it into a stack else if clossing symbol and top of stack have an opening of same type then continue and after iterating through each elm check if len of the stack is 0 then return true otherwise false.
***


### 8.Evaluate Expression in Reverse Polish Notation
first, we created stack for performing mathematical operations and storing results and each int value. then created dict to turn string operator into a mathematical operator using operator module in python. then iterate through the list and when we found the operator then take out last 2 elms and perform the operation on them and store value in ans else store value to the stack.
***

### 9.Min Stack
the idea here is to maintain 2 stacks one to keep track of min elm in stack and other is the main stack.in push operation we check if a minstack stack is empty we append elm x to both stacks otherwise we append min of x and minstack top elm to minstack and x to stack.in pop operation we pop elm from both the stack so if min elm is removed from main stack it wil be removed from minstack also. for getmin, we return the top elm of the stack. other operations remain the same.

***

### 10.all possible subsets with duplicates
idea here is to use prev calculated list elms. first, we initialize list with empty list as first elm then we sort given list to since our solution is based on sorted list of comparing last elm with curr elm.then if curr elm is the first elm of list or if last elm is not equal to curr elm then assign len of res list to k var.k var will play important role here every time if consecutive elms are not equal we start from start of res list and will add curr elm to each elm of list this will give us all subset for curr elm and if consecutive elm are equal then we just take elm corresponding last elm and add curr elm in them, in this case k value will be len of last res list or will point to first elm of elms corresponding last elm.

