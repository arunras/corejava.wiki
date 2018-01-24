# Collection
![Collection Diagram](https://www.programcreek.com/wp-content/uploads/2009/02/java-collection-hierarchy.jpeg)
> ## Sorting Data
Question - When compare 2 objects, which one should come first?

| Book1                            | Book2                    |
|----------------------------------|--------------------------|
| **id**: 1                        | **id**: 2                    |
| **title**: The Lord of the Rings | **title**: Le Petit Prince   |
| **author**: J. R. R. Tolkien     | **author**: Antoine De Saint |

**Option 1**: implement Comparable

**Option 2**: define a Comparator

> ## Comparable Interface
```java
@Override
public int compareTo(Object arg0) {
  // code goes here
  // return 0 - the same value
  // return <0 - current object comes first
  // return >0 - arg0 comes first
}
```

> ## Comparator Interface
```java
public class MyComparator implements Comparator<Book> {
  @Override
  public int compare(Book arg0, Book arg1) {
    //return 0, +1, -1
  }
}
```
**To use Collections.sort()**
```java
Collections.sort(myList, new MyComparator());
```
> ## List: ArrayList & LinkedList
|          | ArrayList | LinkedList     |
|----------|-----------|----------------|
| get()    | O(1)      | O(n)           |
| add()    | O(1)      | O(1) amortized |
| remove() | O(n)      | O(n)           |
| sort()   | O(n)      | O(n)           |

> ## Nested Static Class
```java
public class Book implements Comparable<Book>{
  public static class ReverseTitleComparator implements Comparator<Book> {
    @Override
      public int compare(Book arg0, Book arg1) {
	return -(arg0.getTitle().compareTo(arg1.getTitle()));
      }
  }
  ...
  ...
}
```
Instantiate NestedStaticClass
```java
Collections.sort(books, new Book.ReverseTitleComparator());
```
> ## Anonymous Class
**Anonymous** is a class which doesn't have **Name**
```java
Collections.sort(books, new Comparator<Book>() {
  @Override
  public int compare(Book o1, Book o2) {
    return -(o1.getId() - o2.getId());
  }
});
``` 
> ## Map: HashMap & LinkedHasMap
**Map**: is a **key** and **value**. Each key of **Map** points to value

**1. HashMap:** items iterate in a "random" order. When we instantiate a new HashMap, it's created as an array with an initial capacity of 16 elements. Each bucket(element) of the array could contain many objects which is a LinkedList. It has a factor which has value of 0.75 (3 quarters). When 3 quarters of the buckets have one or more elements in them, then the HashMap is considered to be getting full, so it's resized. And in fact, it will double in size at this point. 

**2. LinkedHashMap:** items iterate in a defined order.

**HashCode:** each Object in Java has a HashCode. 
* If two objects are decided to be equal to each other,  they must have the same hashCode. 
* If two objects have the same hashCodes, it doesn't necessary mean that they're equal.
* If two objects have different hashCodes, they must definitely be different objects. 

# Generics
**A Generic Class**:
* Can either manipulate or contains other classes
* We don't know at design time which classes will be used
* Example: ArrayList<String>
> ## Generic Class Definition
```java
public class MyClass<A,B,C,...>  
```
> ## Generic Method Definition
```java
public <E> void myMethod<E myValue>  
public <E> E myMethod<E myValue> 
public <A> A myMethod<A myValue1, A myValue2> 
```
> ## Raw and Parameterized Types
**Paramenterized Type**
```java
List<String> list1 = new ArrayList<String>();
List<Double> list2 = new ArrayList<Double>();
```
**Raw Type**
```java
List list3 = new ArrayList();
```
> ## Dealing with Warnings:
1. Understand the warning
2. Use a type-safe alternative
3. Accept the warning message (use `@SuppressWarnings`)
4. Test thoroughly!

> ## Type Erasure
**Type Erasure** is a compile-time process of replacing all parameterized types with casts.

**Parameterized type**
```java
List<Integer> myList = new ArrayList<Integer>();
myList.add(123);
myList.add(456);

Integer item1 = myList.get(0);
Integer item2 = myList.get(1);
```
**Converted to Raw type and casts are inserted to convert the types**
```java
List myList = new ArrayList();
myList.add(123);
myList.add(456);

Integer item1 = (Integer) myList.get(0);
Integer item2 = (Integer) myList.get(1);
```

> ## For Each Syntax
```java
for (Book book: bookList) {
  System.out.println(book.getTitle);
}
```
```java
Iterator iterator = new bookList.iterator();
while (iterator.hasNext() {
  System.out.println(iterator.next().getTitle);
}
```
```java
for (int i = 0; i < bookList.size(); i++) {
  System.out.println(bookList.get[i].getTittle());
}
```
> ## More Flexible Collection 
1. Provide an Interface as a parameterized type
2. Use sub classes
3. Use Whildcards

**Unbounded Wildcard** - works with any type of object
```java
List<?>
```
**Bounded Wildcard** - works with a defined set of objects
```java
List<? extends CustomerInterface>
List<? extends Number>
```

**Bounded Wildcard - Alternative**
```java
List<? super Person>
```
> ## Method Signature
```java
public static <T> void sort(List<T> list, Comparator<? super T> c)
``` 
**Interpretation:** It's a public static method. a <T> in ankle brackets which is a generic method with identifier of **T**. The **void** keyword indicates the method doesn't return any value and it's call **sort**. The method takes 2 parameters. The first is called **list**, and it's a List of parameterized T, and the T matches the identifier started of the line so if we passed in a List of a strings then T will represent a string. If it's a list of customer, T will represent a customer. And the second parameter which is called **c** is a comparator object. The comparator is also a generic type which will work with either the type itself or any super type.