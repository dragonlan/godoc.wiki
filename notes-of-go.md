 1. 匿名函数
    `res := func （n1，n2 int) int{
        return n1 + n2
    }(10, 20)`
 2. 闭包
    函数及其引用的变量的集合,相当于一个类
    闭包及其引用的参数的值会一直保存
    `f := func AddUpper()func(int)int {
        var n  = 10
        return func(x int)int{
            return x + n
        }
    }
    fmt.Println(f(1)) //11
    fmt.Println(f(2)) //13
`

    代码2
    ` func makeSuffix(suffix string) func(string) string{
        return func(filename string)string{
            suffix += "suf"
            return filename + suffix
        }
    }
    f2 := makeSuffix("jpg")
    f2("winter") // winterjpgsuf
    f2("summer") //summerjpgsufsuf
    `

 3. defer的作用
    延时执行，遇到语句则压入到栈中不执行，直到函数执行结束，再从栈中按照先入后出的方式执行。
    一般用在文件描述符，数据库链接等创建后延时关闭。
    `file = openfile(go.txt)
    defer close(file)
    content = read(file)...`

 4. 数组的注意事项
    在函数参数传递时，数组是值传递
    数组的赋值方法有4中：
    `var arrDays [3]int = [3]int{1,1,1}
     var arrDays = [3]int{1,1,1}
     var arrDays = [...]int{1,1,1}
     var names = [3]string{1:"tom", 0:"jerry", 2:"cat"}`

    遍历方法
    for-range方法
    var arrDays = [...]int{0:100, 2:1, 1:2}
    for index, value := range arrDays{
       fmt.Println(index, value)
    }

 5. 切片
    动态数组: 切片 slice[m:n] 包含m，不包含n的下标[m,n),内存布局实际上是元素起始地址，长度，容量
    ·var arr [10]int = {1,2,3,4,5,6,7,8,9,10}
     var sli []int = arr[2:4]·
 6. 其他