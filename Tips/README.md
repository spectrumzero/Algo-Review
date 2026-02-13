# Tips

## 集合知识JCF

1. Collection层级：`boolean add(E e)`，`int size()`，`boolean isEmpty()`，`boolean contains(Object o)`，`boolean remove(Object o)`，`Object[] toArray()`（将集合转换为一个对象数组）。
2. List层级：`void add(int index, E element)`；`E remove(int index)`；`int indexOf(Object o)`；`int lastIndexOf(Object o)`；`E get(int index)`；`E set(int index, E element)`。
3. Queue层级：`add(e)`/`offer(e)`，将元素添加到队尾（可以理解为Collection层级），offer 在队列满时返回 false 而不是抛出异常；`remove()`/`poll()`，移除并返回队头元素，poll 在队列空时返回 null 而不会抛出异常；`element()`/`peek()`，查看但不移除队头元素，在队列空时返回 null。
4. Deque继承了Queue，在Java中，一般使用Deque来模拟栈和队列的行为。队列FIFO直接用offer+poll来模拟，栈LIFO用push+pop来模拟。`E peek()`，查看栈顶元素但不移除（等价于 `peekFirst()`），如果栈为空则返回 null。一般使用ArrayDeque作为Deque的实现类，而不使用LinkedList。
5. Map属于另一个体系：`V put(K key, V value)`，将指定的键值对存入 Map。如果键已存在，则覆盖旧值，并返回旧值，如果键是新的，则返回 null；`V get(Object key)`，根据键获取其对应的值，如果键不存在，则返回 null；`boolean containsKey(Object key)`，检查 Map 中是否包含指定的键；`boolean containsValue(Object value)`，检查 Map 中是否包含指定的值（此操作效率可能较低）；`V remove(Object key)`，根据键删除对应的键值对，并返回被删除的值；`int size()`，返回 Map 中键值对的数量；`boolean isEmpty()`，判断 Map 是否为空。
6. 补充：== 用于比较基本数据类型（如 int, char）时，它比较的是变量储存的**数值**是否相等，用于比较对象引用（如 String, ArrayList）时，它比较的是两个引用是否指向堆内存中的**同一个对象**，即它们的内存地址是否相同。为了在两个对象的内容之间进行比较，.equals() 诞生了，但在未经重写（Override）的情况下，一个类的 .equals() 方法默认行为与 == 完全相同，依旧是比较内存地址，所以像 String、Integer、ArrayList 等 Java 核心类都重写了 .equals() 方法，使其不再比较内存地址，而是比较对象的实际内容（例如，字符串的字符序列、列表的元素），判断"Do they look the same?"

## 字符串与字符数组之间的相互转化

有时候我们会遇到需要对字符串进行处理的情况，比如排序。这个时候我们可以将它转变为字符数组后，利用数组的排序方法对它进行处理：

- 字符串转字符数组的方法：`s.toCharArray()`。这里的s就是任意一个字符串对象。
- 数组的排序：`Arrays.sort(chars)`
- 将字符数组变为字符串：一是可以使用字符串的构造函数，直接传入字符数组；二是可以使用静态方法 `String.valueOf(chars)`