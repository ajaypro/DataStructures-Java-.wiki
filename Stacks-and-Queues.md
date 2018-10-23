# Stacks

* Build on top of arrays 
* Applications of stack are reverse a string, parsing, expression evaluation
* Analysis of Stack Operations

* Below mentioned are the time complexities for various operations that can be performed on the Stack data structure.

    Push Operation : O(1)
    Pop Operation : O(1)
    Top Operation : O(1)
    Search Operation : O(n)

* The time complexities for push() and pop() functions are O(1) because we always have to insert or remove the data 
 from the top of the stack, which is a one step process. 	 
* https://www.studytonight.com/data-structures/stack-data-structure

# Queues

Queue is used when things don’t have to be processed immediately, but have to be processed in First In First Out order like Breadth First Search. This property of Queue makes it also useful in following kind of scenarios.

1) When a resource is shared among multiple consumers. Examples include CPU scheduling, Disk Scheduling.
2) When data is transferred asynchronously (data not necessarily received at same rate as sent) between two processes. Examples include IO Buffers, pipes, file IO, etc.