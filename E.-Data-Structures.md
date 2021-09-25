E. Data Structures

The data structures used are the follwing:

Doubly Linked List: A DLL (doubly linked list) is a linked data structure that consists of a set of sequentially linked records called nodes. Each node contains three fields: two link fields and one data field. We are using the Java.util implementation of LinkedList which is also a DoublyLinked list so we can meet the requirements of the project. The DLL is used for traversing the tiles on the game board, because the players move forward or backwards depending on the tiles they endup on.

Hash Map: It’s a data structure that implements an associative array abstract data type, a structure that can map keys to values. A hash map uses a hash function to compute an index, also called a hash code, into an array of buckets or slots, from which the desired value can be found. During lookup, the key is hashed and the resulting hash indicates where the corresponding value is stored. The EventManager class stores the listeners in an hash map. Whenever it’s required, the corresponding clients are sent a request with the new information they have to update.