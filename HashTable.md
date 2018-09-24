# Welcome to the DataStructures-Java- wiki!

## HashTable

* Most efficient DS, has time complexity for retrivel, insertion & deletion O(1), faster than binary search
* Since it uses arrays for all the above operations which inturn uses indexes so the performance is O(1)
* Uses Hashing function to find the index position in the array
* Uses modulo function along with hashing technique we generate index position of array
* Collisions are possible even in good hashing function 
* We use linear probing also known as open addressing method to find the empty slot(index position) in the array to insert the item, this avoids collision incase we end up 
  trying to insert into a index position which already has an item  
* But this linear probing is also not very efficient because the items are clustered and the item that we  trying to fetch will only get index position 
 from hashing function from which we have iterate to find the right index position which results in O(n)
* To solve this we can use quadratic probing which advances like x+1^2, x+2^2, x+3^2, x+4^2 jumping from 2 cells, 4 cells and 9 cells ....but still
 clusters exist 
* Double hashing is best apporach, which involves 2 functions, 
   func1 - takes item as argument & gives the index position of the item
   func2 - takes item as argument & gives step size of the item which gives the steps in cluster to find the index position
* For double hashing we need to have arraysize as a prime number
   step1 func1 takes item and gives index of array.
   step2 func2 takes item and gives steps required to find empty slot (index position)
           does a modulo with arraysize to give empty slot position, if its empty we fill in else we repeat the process
### Applications

* particularly for associative arrays, database indexing, caches, and sets.	

Image Explanation
[Hashtable working rough image 2](https://commons.wikimedia.org/wiki/File:Hashtable_DS1.png)
[Hashtable working rough image](https://commons.wikimedia.org/wiki/File:Hashtable_DS.png)



