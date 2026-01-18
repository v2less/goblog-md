---
title: 欢迎使用 GoFrame + Vue 博客
slug: welcome
date: 2026-01-18T10:00:00Z
tags:
  - Go
  - Vue
  - 博客
summary: 这是一篇示例文章，展示博客的基本功能和 Markdown 渲染效果。
status: published
author: admin@example.com
---

# 欢迎使用 GoFrame + Vue 博客

这是一个基于 **GoFrame v2** 和 **Vue.js 3** 构建的现代博客系统。

## 主要特性

- 📝 **Markdown 写作** - 支持完整的 Markdown 语法
- 🔐 **OAuth2 登录** - GitHub / Google 第三方登录
- 🌓 **双主题模式** - 明亮/黑暗模式自由切换
- 📱 **响应式设计** - 完美适配各种设备

## 代码高亮示例

### Go

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello, World!")
    })
    http.ListenAndServe(":8080", nil)
}
```

### JavaScript

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello, World!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

### Python

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(debug=True)
```

## 表格示例

| 技术 | 版本 | 说明 |
|------|------|------|
| GoFrame | v2.8+ | 后端框架 |
| Vue.js | v3.4+ | 前端框架 |
| SQLite | - | 数据库 |
| Vite | v5.0+ | 构建工具 |

## 引用示例

> 简洁是智慧的灵魂。
> 
> — 威廉·莎士比亚

## 列表示例

### 有序列表

1. 第一步：安装依赖
2. 第二步：配置环境
3. 第三步：运行项目

### 无序列表

- 支持 Markdown 语法
- 支持代码高亮
- 支持表格和图片
- 支持明暗主题

## 图片示例

当您上传图片后，可以这样引用：

```markdown
![图片描述](/uploads/images/example.jpg)
```

---

感谢使用本博客系统！如有问题，欢迎反馈。
