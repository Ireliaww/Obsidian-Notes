# ArrayList源码解析

> 返回 [[Java ArrayList 知识体系]]

## 核心字段

```java
public class ArrayList<E> {
    // 默认初始容量
    private static final int DEFAULT_CAPACITY = 10;
    
    // 存储元素的数组
    transient Object[] elementData;
    
    // 实际元素个数
    private int size;
    
    // 修改次数（fail-fast）
    protected transient int modCount = 0;
}
```

---

## 关键方法源码

### add(E e)

```java
public boolean add(E e) {
    ensureCapacityInternal(size + 1);  // 确保容量
    elementData[size++] = e;            // 添加元素
    return true;
}
```

### get(int index)

```java
public E get(int index) {
    rangeCheck(index);              // 检查索引
    return elementData(index);      // 返回元素
}

private void rangeCheck(int index) {
    if (index >= size)
        throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
}

E elementData(int index) {
    return (E) elementData[index];
}
```

### remove(int index)

```java
public E remove(int index) {
    rangeCheck(index);
    
    modCount++;
    E oldValue = elementData(index);
    
    int numMoved = size - index - 1;
    if (numMoved > 0)
        // 移动后续元素
        System.arraycopy(elementData, index+1, elementData, index, numMoved);
    
    elementData[--size] = null;  // GC
    
    return oldValue;
}
```

---

## fail-fast 机制

```java
// 获取迭代器时记录 modCount
Iterator<String> it = list.iterator();
int expectedModCount = modCount;  // 记录当前修改次数

// 遍历时检查
while (it.hasNext()) {
    if (modCount != expectedModCount)
        throw new ConcurrentModificationException();
    // ...
}

// 如果在遍历中修改了列表
list.remove("item");  // modCount++
// 下次 it.next() 会抛异常
```

**正确做法**: 使用 Iterator.remove()

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("remove")) {
        it.remove();  // 安全删除
    }
}
```

---

## 序列化机制

```java
// elementData 不直接序列化
transient Object[] elementData;

// 自定义序列化
private void writeObject(ObjectOutputStream s) {
    s.defaultWriteObject();
    s.writeInt(size);  // 写入实际大小
    
    // 只序列化实际元素
    for (int i=0; i<size; i++) {
        s.writeObject(elementData[i]);
    }
}
```

**好处**: 不序列化 null 槽位，节省空间

---

**上一篇**: [[ArrayList与其他集合对比]]  
**下一篇**: [[ArrayList面试题精选]]

#Java #ArrayList #源码
