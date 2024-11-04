委托相当于是一个函数的类型的声明，可以用声明的类型去声明指向一类函数的变量，lambda表达式是用于创建简单的匿名函数。
``` cs
delegate bool Comparison(C, C)

class C
    public integer i
    public integer value
    public C(integer i, integer value)
        this.i = i
        this.value = value

BubbleSort(C[] cs, Comparison c)
    var length = cs.Getlength()
    for var x = 0; x < length - 1; x++
        for var y = x + 1; y < length; y++
            if c(cs[y], cs[y -1])
                var tmp = cs[y]
                cs[y] = cs[y - 1]
                cs[y - 1] = tmp

bool CompC(C c1, C c2)
    return c1.value > c2.value
Main()
    var prime = 79
    var cs = C[64]
    for var i, var len = cs.GetLength(); i < len; i++
        cs[i] =  C(i, i * prime % len)
    BubbleSort(cs, CompC)               //将cs以i升序排列
    //cs后面跟的是分号，会优先于lambda表达式分割出来，
    //所以不影响后面lambda表达式的解析
    BubbleSort(cs; a, b => a.i < b.i)   //将cs以i降序排列
```