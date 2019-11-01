### Student ID : 24 : Madhuri Sarode


# Apache Spark Practice 

***


## 1)Merge Sort Algorithm

***
Merge sort is a divide-and-conquer algorithm based on the idea of breaking down a list into several sub-lists until each sublist consists of a single element and merging those sublists in a manner that results into a sorted list.

### **Algorithm:**

Divide the unsorted list into  sublists, each containing  element.
Take adjacent pairs of two singleton lists and merge them to form a list of 2 elements.  will now convert into  lists of size 2.
Repeat the process till a single sorted list of obtained.
While comparing two sublists for merging, the first element of both lists is taken into consideration. While sorting in ascending order, the element that is of a lesser value becomes a new element of the sorted list. This procedure is repeated until both the smaller sublists are empty and the new combined sublist comprises all the elements of both the sublists.

The merge sort algorithm program is as follows.[MergeSort.scala](https://github.com/MadhuriSarode/BDP/blob/master/ICP9/Code/WordCount_Latest/src/main/scala/MergeSort.scala)

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP9/Screenshots/File%201.png)
The output shows that the input array is sorted.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP9/Screenshots/File%203.png)

## 2)DepthFirst Search


***

The DFS algorithm is a recursive algorithm that uses the idea of backtracking. It involves exhaustive searches of all the nodes by going ahead, if possible, else by backtracking.

Here, the word backtrack means that when you are moving forward and there are no more nodes along the current path, you move backwards on the same path to find nodes to traverse. All the nodes will be visited on the current path till all the unvisited nodes have been traversed after which the next path will be selected.

This recursive nature of DFS can be implemented using stacks. The basic idea is as follows:
Pick a starting node and push all its adjacent nodes into a stack.
Pop a node from stack to select the next node to visit and push all its adjacent nodes into a stack.
Repeat this process until the stack is empty. However, ensure that the nodes that are visited are marked. This will prevent you from visiting the same node more than once. If you do not mark the nodes that are visited and you visit the same node more than once, you may end up in an infinite loop.


The program for depth first search is as follows.[DepthFirstSearch.scala](https://github.com/MadhuriSarode/BDP/blob/master/ICP9/Code/WordCount_Latest/src/main/scala/Bfs.scala)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP9/Screenshots/File%202.png)

The output is as shown below
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP9/Screenshots/File%204.png)