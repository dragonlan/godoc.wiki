中文api：https://studygolang.com/pkgdoc

求模的公式： a%b = a - a/b * b

10%（-3） = 10 - 10 / （-3） * （-3） = 1

-10%（-3） = -10 - （-10）%（-3）*（-3） = -1

计算机中都是用补码运算的：正数的补码、反码、原码都是它本省，负数的反码是符号为不变，原码其他位取反码，补码是反码+1

所以 -2^3 = 1111 1110 ^ 0000 0010 = 1111 1100(补码)。实际是  - 000 0100 （- 4）  

 

配置go的goroot和gopath后，go run文件时，提示无法在goroot中找到包含的自定义包，但不再gopath中寻找，

解决办法是export GO111MODULE=off

设置该环境变量后，可能导致go mod不生效。

在源文件中，包的引入只需要写到文件的目录，不需要具体的包的文件名或者包名，go会自己寻找。

比如 main 中引入 myutils "practice1/utils"

那只要practice1/utils这个目录存在即可，即使utils下的文件 为debug.go 其包名为package abc，main中一样可以通过 myutils引用package abc中的变量

init执行顺序：

引用文件的全局变量赋值>按引用顺序调用各文件的init函数>main的全局变量>main的init函数>main函数
