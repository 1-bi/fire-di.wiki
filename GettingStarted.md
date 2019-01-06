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

定义 使用模块

目录路径: src/test/modules/case1_module.go 
```go
package modules

import (
	di "github.com/1-bi/fire-di"
	"github.com/1-bi/fire-di/test/mockobject"
	"log"
)

type Case1Module struct {
}

func (this *Case1Module) Bind(ctx di.ModuleContext) {

	/**
	 * 注册提供使用的 struct bean
	 */
	ctx.GetRegister().RegBean(this.provideCase1Obj1())

	/**
	 * 定义提供使用的 struct bean
	 */
	ctx.GetRegister().Invoke( this.injectCase1 )

}

/**
 * 定义注册的bean
 */
func (this *Case1Module) provideCase1Obj1() *di.RegisterBean {

	var pro func() *mockobject.Case1MockObj1
	rb := new(di.RegisterBean)
	rb.Bean = &mockobject.Case1MockObj1{}
	rb.ProvideFun = &pro

	return rb
}

/**
 * 调用函数
 */
func (this *Case1Module) injectCase1(obj1 *mockobject.Case1MockObj1) {
	log.SetPrefix("Case1Module.injectCase1: ")

	log.Print(" Start to invoke function  -> ")
	obj1.SayHello()
	log.Print(" End to invoke function  <- ")

}
```


在主入口 case1.test.go 定义代码
```go
package test

import (
	di "github.com/1-bi/fire-di"
	"github.com/1-bi/fire-di/test/mockobject"
	"github.com/1-bi/fire-di/test/modules"
	"log"
	"testing"
)

/**
 * sample case 01 for generate id
 */
func TestDI_module_case01(t *testing.T) {

	// ----- register module pre defined ----
	bs := di.RegisterModules(&modules.Case1Module{})

	// ----- create injector for modules
	injector, err := di.CreateInjector(bs)

	// ----- create injector ----
	if err != nil {
		log.Fatal(err)
	} else {
		injector.Execute(bootstrapCase1)
	}

}

func bootstrapCase1(helper *mockobject.Case1MockObj1) {

	log.SetPrefix("bootstrapCase1: ")

	log.Print(" Start to invoke function  -> ")
	helper.SayHello()
	log.Print(" End to invoke function  <- ")

}
```
