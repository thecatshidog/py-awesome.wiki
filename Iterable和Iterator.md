####  Iterable
凡是能够用for循环的都是Iterable类型，即可迭代对象。

可以使用Iterable的collection的isinstance()函数来确认。

```
from collections import Iterator
isintance([],Iterable)
```

#### Iterator

不但可以使用for循环，也可以使用next函数不断调用并返回下一个值，直到抛出StopIteration错误。这种叫做迭代器。

可以使用Iterable的collection的isinstance()函数来确认。

```
isintance([],Iterator)
```

Iterator意义在哪里，之前在生成器中说过，无限数据的问题，Iterator可以循环无限的数据，但是像dict，list，str，tuple这样的，数据是有限的。所以无限数据，代表它可以存储一个自然数，或者某个无限集合。

其实for循环的本质也是调用next函数。这里需要注意，内部实现不代表这个是Iterator和Iterable的差别。

```
for x in [1,2,3,4,5]:
    pass
```

等价于

```
it = iter([1,2,3,4,5])
while True:
    try:
        x = next(i)
    except StopIteration:
        break
```