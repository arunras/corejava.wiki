> ### Sorting Data
Question - When compare 2 objects, which one should come first?

| Book1                            | Book2                    |
|----------------------------------|--------------------------|
| **id**: 1                        | **id**: 2                    |
| **title**: The Lord of the Rings | **title**: Le Petit Prince   |
| **author**: J. R. R. Tolkien     | **author**: Antoine De Saint |

> ### Comparable Interface
```java
@Override
public int compareTo(Object arg0) {
  // code goes here
}
```