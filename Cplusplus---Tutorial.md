### Concepts that I think are useful

* Pointers, 
* Classes and object oriented programming concepts (i.e Inheritance / Polymorphism)
* Data structures
* vectors, hash tables, maps, sets, stacks/queues/lists
* Algorithms ( not so much to implement from scratch but which algorithm to use in different scenarios)
* sorting
* binary search
* merge
* modifying sequence operations ( rotate) 

TODO: why these are important

Resources:
* https://classroom.udacity.com/courses/ud210

Best [IDE](http://www.cyberprogrammers.net/2015/11/top-9-best-cc-ides-for-windowsmac-os.html) for C++

Concepts I've learned so far. Best way might be to show it.
a) Have to build first before can run problem.
b) Tutorial to 
* i) create header file. [Header](https://github.com/david-woo-instacart/self-driving-cars/blob/master/cplusplus_tutorials/src/functions.hpp) file contains definitions of user defined functions. Keeps code organized and group functions logically. This typically ends in hpp.
* ii) [Main](https://github.com/david-woo-instacart/self-driving-cars/blob/master/cplusplus_tutorials/src/tutorials.cpp). header file how to do a task. Main says what task to do.
* iii) Also learn about pointers. the gist is (Address) &a << (Name) a << (Value) 54. Something like in real life, i have a name, address and my age.

Tutorial on how to sort in c++
* Why sort? Sort occurs in many applications: search rankings, listing, information retrieval. Utility is in more efficient information retrieval.
* Types of sort
    * Sequential searches. iterate each element one by one and sort them. i.e a teacher going down a line of students and ordering them by height
    * Divide and conquer searches. divide the list into sub list and sort them separately and then combine them together
* Considerations
    * Time to completion: some searches take e(n) time , where n is the number of elements. this means that the more elements there are the search time would increase exponential. it should actually be more of a decay function, the max time a sort can take is that if it had to sequentially search through each element
    * [Big O Notation](https://en.wikipedia.org/wiki/Big_O_notation), this can thought of as the growth function O(n). How does the time grow with n? I think this we may not need to memorize and can do a quick look up.
    * Storage, can we sort it in place or we need to create multiple arrays ( i.e memory)
    * Search is done through an array which allows access to any index, whereas list have to index sequentially.
* Solutions or Algorithms
    * Merge sort. Concept:
      * Divide array into half
      * Sort each half
      * Merge and sort each half

* Implementation
  * A few things about writing in c++
       

       `// Program structure:
// in c++, main executable code is in .cpp files. I think we have .cpp and .hpp files for modularization. i.e .hpp files can be shared with our executable code. Also, there may be a possibly on how it compiles
        int arrA[8];`
       
`// in c++, you need to specify the value type of array. the size is optional.
        int arrA[8];`



