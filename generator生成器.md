### 斐波拉切数列

```
def fib(max):
    n,a,b = 0,0,1
    while n<max:
        print(b)
        a,b = b,a + b
        n = n + 1
    return 'done'

fib(10)
```
就会输出一系列的斐波拉切数列的数字。

然后我们修改一下上面的函数

```
def fib(max):
    n, a, b = 0, 0, 1
    while n < max:
        yield b
        a, b = b, a + b
        n = n + 1
    return 'done'
```
generator和函数的执行流程不一样。函数是顺序执行，遇到return语句或者最后一行函数语句就返回。而变成generator的函数，在每次调用next()的时候执行，遇到yield语句返回，再次执行时从上次返回的yield语句处继续执行。
记住yeild也是一个返回值。

再修改一下代码

```
g = fib(10)
for n in g:
    print(n)
```
上面我们使用一个for循环迭代了一个generator对象，这样就不会报越界的错误了。但是我们获取不到函数中return的值，只能通过捕捉越界异常的来获取return的value值。