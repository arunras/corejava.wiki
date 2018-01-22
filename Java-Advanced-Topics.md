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
> ## Types of List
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