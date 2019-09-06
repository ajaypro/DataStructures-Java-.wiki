# Welcome to the DataStructures-Java- wiki!

## HashTable

* Most efficient DS, has time complexity for retrivel, insertion & deletion O(1), faster than binary search
* Since it uses arrays for all the above operations which inturn uses indexes so the performance is O(1)
* Uses Hashing function to find the index position in the array
* Uses modulo function along with hashing technique we generate index position of array
* Collisions are possible even in good hashing function 
Hashtable 

use hashing function that gives the index position of the array which it uses to store 

### Resolving collisions

* We use linear probing to find empty slots such as moving one slot to another to find empty slot 
* However linear probing is not efficient as this gives o(n) where n no. of hops to find empty slot
* We use quadratic probing such as that the if index position is `x`, if its full then we jump to `x+1^2`, `x+2^2`, `x+3^2`
* But still this approach has more clustering such as for the above equation if `x=1` then it would be 1, 4, 9 ,16. 
* Better approach is double hashing which has two hashing functions 
where `func1` will return index position and if it
has occupied it will go to `func2` which gives the step size to find the array index open position.

* We do modulus of index which we got from `func2` with arraysize because sometimes the `index` that we have got might go beyond arraysize which would be `arrayOutOfBoundException`. 

* Important is arraysize should be prime number which does not go into endless infinite loop of modulo.

### Applications

* particularly for associative arrays, database indexing, caches, and sets.	
* [Consistent Hashing](https://www.youtube.com/watch?v=zaRkONvyGr8)
* [Load balancing - why consistent hashing required](https://www.youtube.com/watch?v=K0Ta65OqQkY)




