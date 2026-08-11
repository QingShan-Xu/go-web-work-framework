# web

基于 chi + gorm + viper 的 Go Web 框架。

## 环境

- Go 1.22+
- MySQL

## 安装

```bash
go get github.com/QingShan-Xu/web
```

## 配置

创建 `app.ini`：

```ini
[DB]
Type = mysql
User = root
Password = your_password
Address = 127.0.0.1
Port = 3306
DBName = your_db

[App]
Dev = true
Port = 8600
```

## 快速开始

```go
package main

import (
	"net/http"

	"github.com/QingShan-Xu/web/bm"
	"github.com/QingShan-Xu/web/gm"
	"github.com/QingShan-Xu/web/rt"
)

type Pet struct {
	bm.Model
	Name string
	Type string
}

var router = rt.Router{
	Path: "/",
	Children: []rt.Router{
		{
			Path: "/pet",
			Children: []rt.Router{
				{
					Name:   "新建",
					Path:   "/",
					Method: http.MethodPost,
					Model:  Pet{},
					Bind: struct {
						Name string `bind:"name" validate:"required"`
					}{},
					CreateOne: map[string]string{
						"Name": "Name",
					},
				},
				{
					Name:   "详情",
					Path:   "/{id}",
					Method: http.MethodGet,
					Model:  Pet{},
					Bind: struct {
						ID string `bind:"id" validate:"required"`
					}{},
					GetOne: true,
					Where: [][]string{
						{"id", "ID"},
					},
				},
				{
					Name:   "列表",
					Path:   "/",
					Method: http.MethodGet,
					Model:  Pet{},
					Bind: struct {
						bm.Pagination
					}{},
					GetList: true,
				},
			},
		},
	},
}

func main() {
	gm.Start(
		gm.Cfg{
			FileName: "app",
			FileType: "ini",
			FilePath: []string{"."},
		},
		&router,
		func() {},
	)
}
```

## 启动

```bash
go run .
```

服务默认监听配置中的端口（示例为 `8600`）。
