> ## Thread
**A Thread:** is a single flow of code within an application.

**Multi-Threading:** is a many different flows through the code running at the same time.

**Process:** is a running application. Each process could have many threads.

![Thread](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/images/Chapter4/4_01_ThreadDiagram.jpg)

Each **process** has it's own memory. **Threads** within the process share that memory.

> ## Collections
* Modern collections are NOT thread-safe
* Create a Thread-Safe version with:

```
CopyOnWriteArrayList
```
```
Collections.synchronizedList
```
```
Collections.synchronizedMap
```