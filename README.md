# 同事版 Mark 小工具

这是给同事单独使用的 GitHub Pages 静态版。

## 上传到 GitHub 的文件

新建一个独立 GitHub 仓库，例如：

```text
coworker-mark-tools
```

把本目录里的 3 个文件上传到仓库根目录：

```text
index.html
README.md
.nojekyll
```

## Google 表格链接

当前 `index.html` 已经接入同事独立 Google 表格：

```js
const DAILY_CSV_URL = "...gid=2005332137...";
const CART_CSV_URL = "...gid=512170271...";
const LINK_CSV_URL = "...gid=1889161542...";
```

以后如果换成另一份同事表，只需要替换这 3 行 CSV 链接。

## Google 表格字段

### 日常发布

```text
排序编号, 可复制文案, 中文注释, 语言, 使用时间
```

### 挂车发布

```text
排序编号, 商品名称, 可复制文案, 中文注释, 语言, 使用时间
```

### 挂车链接

```text
编号, 商品名, PID
```

PID 只填商品链接最后的数字，网页会自动拼成 TikTok 商品链接。

## GitHub Pages 设置

1. 打开新仓库 Settings。
2. 进入 Pages。
3. Source 选择 `Deploy from a branch`。
4. Branch 选择 `main`。
5. Folder 选择 `/root`。
6. 保存后等待 GitHub Pages 生成独立链接。

## 隔离说明

同事版使用独立的 localStorage 前缀：

```js
coworker_tools_google_sheet_v1_
```

所以它和你的原版网页不会互相串进度。
