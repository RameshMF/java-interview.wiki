| Array  | ArrayList |
| ------------- | ------------- |
| Array is a fixed length data structure that is you can not change length of Array once created in Java | ArrayList is a variable length Collection class that is ArrayList re-size itself when gets full depending upon capacity and load factor  | ------------- | -------------| 
We can not use Generics along with Array, as Array instance knows about what kind of type it can hold and throws ArrayStoreException, if you try to store type which is not convertible into type of Array  |  ArrayList allows you to use Generics to ensure type-safety  |
| Array can contain both primitive data types as well as objects of a class depending on the definition of the array  | ArrayList only supports object entries, not the primitive data types  |
| Java provides add() method to insert element into ArrayList  | We use assignment operator to store element into Array
| Its mandatory to provide size of Array  | We can create ArrayList with default size of 10 |
| Each array object has the length variable which returns the length of the array|Length of the ArrayList is provided by the size() method|
| Array can be multi dimensional|ArrayList is always single dimensional|
| Use Array, when you know that the size is fixed|Use ArrayList, when you don't know about the size of elements|

1.  _Array_ is a fixed length data structure that is you can not change length of Array once created in Java where as ArrayList is a variable length Collection class that is _ArrayList_ re-size itself when gets full depending upon capacity and load factor.

2. We can not use _Generics_ along with Array, as Array instance knows about what kind of type it can hold and throws ArrayStoreException, if you try to store type which is not convertible into type of _Array_. _ArrayList_ allows you to use Generics to ensure type-safety.

3. _Array_ can contain both primitive data types as well as objects of a class depending on the definition of the array where as _ArrayList_ only supports object entries, not the primitive data types.

4.  Java provides _add()_ method to insert element into _ArrayList_ and we can use assignment operator to store element into _Array_.

5. When creating Array object, its mandatory to provide size of Array but when creating _ArrayList_ object, no need to pass the size, if size is not passed then _ArrayList_ internally initialized with default size of 10.

6. Array can be multi dimensional but _ArrayList_ is always single dimensional.

7. Use Array, when you know that the size is fixe and use _ArrayList_, when you don't know about the size of elements.


Let's understand more about  Array and ArrayList with examples.

## Performance of Array and ArrayList 

Performance of Array and ArrayList depends on the operation you are performing :

### resize() opertation : 

Automatic resize of ArrayList will slow down the performance as it will use temporary array to copy elements from the old array to new array.
ArrayList is internally backed by Array during resizing  as it calls the native implemented method System.arrayCopy(src,srcPos,dest,destPos,length) .

### add() or get() operation : 

adding an element or retrieving an element from the array or arraylist object has almost same  performance , as for ArrayList object these operations  run in constant time.

## Array and ArrayList Example

```java
public class ArrayArrayListExample {
    
    public static void main(String[] args) {
        // Creating an ArrayList of String using
    	List<String> animals = new ArrayList<>();
        // Adding new elements to the ArrayList
        animals.add("Lion");
        animals.add("Tiger");
        animals.add("Cat");
        animals.add("Dog");
        System.out.println(animals);
        
        String[] arrayOfAnimals = new String[4];
        System.out.println(arrayOfAnimals.length);
        arrayOfAnimals[0] = "Lion";
        arrayOfAnimals[1] = "Tiger";
        arrayOfAnimals[2] = "Cat";
        arrayOfAnimals[3] = "Dog";
        for (String string : arrayOfAnimals) {
        	System.out.println(string);
        }
        
    }
}
```
Output:
```java
[Lion, Tiger, Cat, Dog]
4
Lion
Tiger
Cat
Dog
```
## When can I use Arrays and ArrayList?
Arrays can be used when you have a fixed number of elements to work on and you’re sure this number is never going to change. Arrays also offer a neat way of storing data in multiple rows and columns (multi-dimensional arrays).

But even with that, you can still simultaneously enjoy the strength of an Array and the strength of an _ArrayList_ because Java allows you to convert from an Array to an _ArrayList_ and vice-versa.To convert from an ArrayList to an Array, use the _toArray()_ method. To convert from an Array to an _ArrayList_, use the _Array.asList()_ method.

## Similarities Between Array and ArrayList

1. _add and get method :_ Performance of Array and ArrayList are similar for the add and get operations .Both operations runs in constant time.

2. _Duplicate elements :_ Both array and arraylist can contain duplicate elements.

3. _Null Values :_ Both can store null values and uses index to refer to their elements.

4. _Unordered :_  Both does not guarantee ordered  elements.