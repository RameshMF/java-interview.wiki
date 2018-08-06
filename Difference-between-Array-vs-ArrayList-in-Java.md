| Array  | ArrayList |
| ------------- | ------------- |
| Array is a fixed length data structure that is you can not change length of Array once created in Java | ArrayList is a variable length Collection class that is ArrayList re-size itself when gets full depending upon capacity and load factor  | ------------- | -------------| 
We can not use Generics along with Array, as Array instance knows about what kind of type it can hold and throws ArrayStoreException, if you try to store type which is not convertible into type of Array  |  ArrayList allows you to use Generics to ensure type-safety  |
| Array can contain both primitive data types as well as objects of a class depending on the definition of the array  | ArrayList only supports object entries, not the primitive data types  |
| Java provides add() method to insert element into ArrayList  | We use assignment operator to store element into Array
| Its mandatory to provide size of Array  | We can create ArrayList with default size of 10 |
