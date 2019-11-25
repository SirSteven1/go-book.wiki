# beego添加自动生成API文档
---
### 本地swagger安装
```
   (1) go get -u github.com/swaggo/swag/cmd/swag
   (2) 验证 swag -v
   (3) swag version v1.6.2
```

到项目目录下执行命令：

```
  >$ bee run -gendoc=true -downdoc=true
```
会自动下载最新的 swagger 压缩文件

启动成功，直接访问http://localhost:8080/swagger/

会出来两个url，http://localhost:8080/swagger/swagger.json

http://localhost:8080/swagger/swagger.yml

> * 第一开启应用内文档开关，在配置文件中设置：EnableDocs = true,
> * 然后在你的 main.go 函数中引入 _ "beeapi/docs"（beego 1.7.0 之后版本不需要添加该引用）
> * 这样你就已经内置了 docs 在你的 API 应用中，然后你就使用 bee run -gendoc=true -downdoc=true,让我们的 API 应用跑起来，
> * -gendoc=true 表示每次自动化的 build 文档，-downdoc=true 就会自动的下载 swagger 文档查看器
 
### 设置本地工程

必须设置在 routers/router.go 中，文件的注释，最顶部：

```
    // @APIVersion 1.0.0
	// @Title mobile API
	// @Description mobile has every tool to get any job done, so codename for the new mobile APIs.
	// @Contact astaxie@gmail.com
	package routers
```

全局的注释如上所示，是显示给全局应用的设置信息，有如下这些设置

> * @APIVersion
> * @Title
> * @Description
> * @Contact
> * @TermsOfServiceUrl
> * @License
> * @LicenseUrl

### 路由解析须知
目前自动化文档只支持如下的写法的解析，其他写法函数不会自动解析，即 namespace+Include 的写法，而且只支持二级解析，一级版本号，二级分别表示应用模块

```python
  func init() {

	ns :=
		beego.NewNamespace("/v1",
			beego.NSNamespace("/demo",
				beego.NSInclude(
					&controllers.DemoController{},
				),
			),
		)
	beego.AddNamespace(ns)
	beego.SetStaticPath("/swagger", "swagger")
	// demo部分
	beego.Router("/v1/demo/price", &controllers.DemoController{}, "post:GetPrices")
}
```

### 应用注释
接下来就是我们最重要的注释了，就是我们定义的，我们先来看一个例子：

```
  package controllers

import (
	"gtc/common"
	"gtc/models"

	"github.com/astaxie/beego"
)

//DemoController ...
type DemoController struct {
	beego.Controller
}

// @Title GetPrice
// @Description 本文是测试练习怎么自动生成文档api，方便调用联合开发
// @Param   coinname   body  body  models.object   true        "币的名称"
// @Success 0000 {object} common.RespCode
// @Failure 9999 system is error
// @router /price/ [post]
func (otc *DemoController) GetPrices() {
	jsonData := &models.MOtc{
		Symbol:    "BGT",
		CoinPrice: "30.0",
		CoinHigh:  "200.0",
		CoinLow:   "50.0",
	}
	res := common.MakeResp2(common.ERROR_OK, jsonData)
	otc.Data["json"] = res
	otc.ServeJSON()
}
```

首先是 DemoController 定义上面的注释，这个是用来显示这个模块的作用。接下来就是每一个函数上面的注释，这里列出来支持的各种注释：

> * @Title

这个 API 所表达的含义，是一个文本，空格之后的内容全部解析为 title

> * @Description

这个 API 详细的描述，是一个文本，空格之后的内容全部解析为 Description

> * @Param

参数，表示需要传递到服务器端的参数，有五列参数，使用空格或者 tab 分割，五个分别表示的含义如下

1、参数名

2、参数类型，可以有的值是 formData、query、path、body、header，formData 表示是 post 请求的数据，query 表示带在 url 之后的参数，path 表示请求路径上得参数，例如上面例子里面的 key，body 表示是一个 raw 数据请求，header 表示带在 header 信息中得参数。

3、参数类型

4、是否必须

5、注释

> * @Success

成功返回给客户端的信息，三个参数，第一个是 status code。第二个参数是返回的类型，必须使用 {} 包含，第三个是返回的对象或者字符串信息，如果是 {object} 类型，那么 bee 工具在生成 docs 的时候会扫描对应的对象，这里填写的是想对你项目的目录名和对象，例如 models.ZDTProduct.ProductList 就表示 /models/ZDTProduct 目录下的 ProductList 对象。

> 注意： 三个参数必须通过空格分隔

> * @Failure

失败返回的信息，包含两个参数，使用空格分隔，第一个表示 status code，第二个表示错误信息

> * @router

路由信息，包含两个参数，使用空格分隔，第一个是请求的路由地址，支持正则和自定义路由，和之前的路由规则一样，第二个参数是支持的请求方法,放在 [] 之中，如果有多个方法，那么使用 , 分隔。

### 如何自动化生成文档
要使得文档工作，你需要做几个事情，

> * 第一开启应用内文档开关，在配置文件中设置：EnableDocs = true,
> * 然后在你的 main.go 函数中引入 _ "beeapi/docs"（beego 1.7.0 之后版本不需要添加该引用）
> * 这样你就已经内置了 docs 在你的 API 应用中，然后你就使用 bee run -gendoc=true -downdoc=true,让我们的 API 应用跑起来，-gendoc=true 表示每次自动化的 build 文档，-downdoc=true 就会自动的下载 swagger 文档查看器


```
   注意：
       （1）设置swagger的静态路径(在路由init下)
           beego.SetStaticPath("/swagger", "swagger")
        
       （2）启动工程需要入下命令
           bee run -gendoc=true -downdoc=true   
```

