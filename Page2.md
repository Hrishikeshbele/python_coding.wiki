### 11.Zigzag String problem:
the idea here is to use direction indicator we used a boolean variable down and row variable for it. if we are going down we set it True and vice-versa.after appending every character check whether the row is first or last in each case set down variable to True and False respectively. if the direction is down do row++ else row--.

### 12.Min XOR value
the trick here is to sort the array which reduces our computation from o(n^2) to o(n).then take the XOR of the consecutive array elements to find the min of them because of (B XOR C) < (A XOR B) if A,B,C such as A <= C <= B, you can find proof of it by googling it.

### 13.intersection of link lists
the trick here is point the head of both linked list to the same distance from the end and then iterate while checking for equality of any element in A to any element in B.

### 14.reversing the linked list
the idea here is to maintain three variable that keeps track of prev, curr and next element. first we store the address of next element in next var then we assign prev elm as our next element as this will point in reverse direction then we assign curr elm to prev var to be used in next iteration and finally next elm to curr var to move forward and as we know prev hold address for head node of new list.

### 15. Remove Duplicates from a sorted linked list
the idea is use curr variable to keep track of curr elm and use curr.next to terminate loop.in the loop we check for the 
condition if curr value is equal to next value then to assign the address of next to next value to curr node this will delete the duplicates else we increment curr variable to next element.

### 16. Swap List Nodes in pairs
idea here is to swap curr and next element and then increment curr elm by two until while condition satisfies. 

### 17.Reorder linked List
the idea here is to find the midpoint of the linked list and then break the linked list into two lists left and right and then inserting element of the right list after each left elm.

### 18.Nearest Smaller Element
the naive approach would be for every elm of list check for min in lelf of curr elm.we can reduce the search by removing smaller elm from the left of curr elm which are smaller than curr elm since they are not any use to us as curr will be smaller than them. the idea here is to maintain the stack of such elm and every time iterate through the stack to find min elm if none of elm is smaller than curr stack would be empty and we will append -1.and add curr elem every time to stack.

### 19.Generate all Parentheses
to solve this problem we maintain the stack each element containing set of 3 var x-curr parth pair, l-no of opening bracket,r-no of closing bracket. then we iterate while stack becomes empty at each iteration we first assign values to x,l,r by poping the elm from stack then we check if elm of this stack violate rule of fair pair i.e l<r,r>n if all condition satisfied then we check if l=r=n if they are equal then it means curr pair is fair pair and we append it to our solution. if not we add closing or opening parth and increase corresponding count value.

### 20.generate all possible permutations.
we are solving this problem using recursion so our main task is to find a base case and recursive equation. our base case would be where there is no elm so in this case, we return null list. after looking at results of some test cases we can find that for each elm in a list we are just adding all possible permutation of other elms after that elm.so we are calling permute function on elm other than curr.then we get all permutation of other elms so we just add curr elm to starting of it.