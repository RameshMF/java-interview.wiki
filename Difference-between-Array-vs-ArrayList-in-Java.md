| Array  | ArrayList |
| ------------- | ------------- |
| Array is a fixed length data structure that is you can not change length of Array once created in Java | ArrayList is a variable length Collection class that is ArrayList re-size itself when gets full depending upon capacity and load factor  | ------------- | -------------| 
We can not use Generics along with Array, as Array instance knows about what kind of type it can hold and throws ArrayStoreException, if you try to store type which is not convertible into type of Array  |  ArrayList allows you to use Generics to ensure type-safety  |
| Array can contain both primitive data types as well as objects of a class depending on the definition of the array  | ArrayList only supports object entries, not the primitive data types  |
| Java provides add() method to insert element into ArrayList  | We use assignment operator to store element into Array
| Its mandatory to provide size of Array  | We can create ArrayList with default size of 10 |
| Each array object has the length variable which returns the length of the array|Length of the ArrayList is provided by the size() method|
| Array can be multi dimensional|ArrayList is always single dimensional|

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
 
        // ArrayList Example   
  
        ArrayList<String> arrlistobj = new ArrayList<String>();
        arrlistobj.add("Alive is awesome");
        arrlistobj.add("Love yourself");
        Iterator it = arrlistobj.iterator();
        System.out.print("ArrayList object output :");  
        while(it.hasNext())         
        System.out.print(it.next() + " ");            
          
         
        // Array Example
 
        String[] arrayobj = new String[3];
        arrayobj[0]= "Love yourself";  
        arrayobj[1]= "Alive is awesome";
        arrayobj[2]= "Be in Present"; 
        System.out.print("Array object output :");
        for(int i=0; i < arrayobj.length ;i++)
        System.out.print(arrayobj[i] + " ");   
 
 }
}
```

## Similarities Between Array and ArrayList

1. add and get method : Performance of Array and ArrayList are similar for the add and get operations .Both operations runs in constant time.

2. Duplicate elements : Both array and arraylist can contain duplicate elements.

3. Null Values : Both can store null values and uses index to refer to their elements.

4. Unordered :  Both does not guarantee ordered  elements.