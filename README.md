# POS-WebPage

POS-WebPage 是用于开发 POS 机单页网站的总仓库。

## 分支约定

- `main` 分支仅用于保留仓库说明、基础约定和公共信息。
- `main` 分支不存放实际开发的单页网站代码。
- 不同单页网站应在不同的子分支中开发。

## 新建单页分支

从 `main` 创建新的开发分支：

```powershell
git switch -c page/example-name
```

分支命名建议：

```text
page/<page-name>
```

示例：

```text
page/product-a
page/product-b
page/campaign-2026
```

## 开发说明

每个单页分支可以根据实际页面需求独立维护项目结构、依赖、构建脚本和静态资源。

