The _ArrayList_ size increases dynamically because whenever the _ArrayList_ class requires to re size then it is creating a new array of bigger size and copies all the elements from the old array to the new array. And now it is using the new array’s reference for its internal usage. As the old array is no longer in use, it will be garbage collected in the next garbage collection.

Let's see how _ArrayList_ size increases dynamically in detail.
## How ArrayList Grows Dynamically?
As we know that _Array_ is fixed length data structure and once it is created , we can't change it's size but in case  ArrayList re-size itself when gets full depending upon capacity and load factor.

Basically the ArrayList is resizable-array implementation of the _List_ interface. Implements all optional list operations, and permits all elements, including null.

Let's create an example of ArrayList with default Constructor to know the default size of 10.

## Create ArrayList Example
```java
public class CreateArrayListExample {

    public static void main(String[] args) {
        // Creating an ArrayList of String using
    	List<String> animals = new ArrayList<>();
        // Adding new elements to the ArrayList
        animals.add("Lion");
        animals.add("Tiger");
        animals.add("Cat");
        animals.add("Dog");

        System.out.println(animals);

        // Adding an element at a particular index in an ArrayList
        animals.add(2, "Elephant");

        System.out.println(animals);
    }
}
```
Output:
```
[Lion, Tiger, Cat, Dog]
[Lion, Tiger, Elephant, Cat, Dog]
```
From above example, the default constuctor is used to create a ArrayList instance.
_new ArrayList<>();_ - Constructs an empty list with an initial capacity of ten.

## ArrayList internal Implementation

Let’s take a look at, what is present inside the _ArrayList_ class. We will be looking at implementations according to Java 8.
Steps to see in the internal implementation of _ArrayList_ class
1. Find the DEFAULT_CAPACITY of the ArrayList
2. ArrayList increase the size dynamically while adding the elements to it so look at internal working add() method of ArrayList.
3. Look at how the size of the ArrayList grows?

### Find the DEFAULT_CAPACITY of the ArrayList

Observe the DEFAULT_CAPACITY instance variable in assigned with value 10.
```java
 /**
     * Default initial capacity.
     */
    private static final int DEFAULT_CAPACITY = 10;
```
## Internal working add() method 
ArrayList increase the size dynamically while adding the elements to it so look at internal working add() method of ArrayList.

As more and more elements are added to the ArrayList, the size of the array keeps on increasing. How does that happen ?

Lets take a look at the add method :
```java
public boolean add(E e) {

  ensureCapacityInternal(size + 1);  // Increments modCount!!

  elementData[size++] = e;

  return true;

}
```
Whenever the add method is called, it calls the ensureCapacityInternal method and passes existing size+1 as method argument.
```java
private void ensureCapacityInternal(int minCapacity) {

  modCount++;

  // overflow-conscious code

  if (minCapacity - elementData.length > 0)

    grow(minCapacity);

}
```
It checks, if the _(current size + 1)_ is greater than the current length of the array. If it is, then it calls the grow method.

The grow method creates a new Array of size int _newCapacity = oldCapacity + (oldCapacity >> 1)_ And then copy all the elements in the new array from the older one.
```java
private void grow(int minCapacity) {

        // overflow-conscious code

        int oldCapacity = elementData.length;

        int newCapacity = oldCapacity + (oldCapacity >> 1);

        if (newCapacity - minCapacity < 0)

            newCapacity = minCapacity;

        if (newCapacity - MAX_ARRAY_SIZE > 0)

            newCapacity = hugeCapacity(minCapacity);

        // minCapacity is usually close to size, so this is a win:

        elementData = Arrays.copyOf(elementData, newCapacity);

}
```
So the backing array is not growing, every time when it is full, The _ArrayList_ class is creating a new array of bigger size and copies all the elements from the old array to the new array. And now it is using the new array’s reference for its internal usage. As the old array is no longer in use, it will be garbage collected in the next garbage collection.