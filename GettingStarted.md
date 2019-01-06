本文说明如何使用该组件

### 开如使用

定义 使用 bean 和调用方法
目录路径: src/test/mockobject/case1.go 
```go
package mockobject

import "fmt"

type Case1MockObj1 struct {
}

func (this *Case1MockObj1) SayHello() {
	fmt.Println("case 1 mock object 1 ")
}

type Case1MockObj2 struct {
}

func (this *Case1MockObj2) SayHello() {
	fmt.Println("case 1 mock object 2 ")
}
```
