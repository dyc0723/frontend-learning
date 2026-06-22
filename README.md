# 🚀 前端零基础 → 做出能找实习的项目

> 这套项目是专门为你写的。每个项目都带**超详细中文注释**，你照着读、改、部署就好。

## 学习路线

| 项目 | 难度 | 核心知识点 | 预计时间 |
|------|------|-----------|---------|
| **项目1：个人名片页** | ⭐ | HTML结构 / CSS布局 / Flexbox | 2天 |
| **项目2：Todo List** | ⭐⭐ | DOM操作 / 事件 / LocalStorage | 3天 |
| **项目3：天气预报App** | ⭐⭐⭐ | Fetch API / async-await / 错误处理 | 4天 |
| 之后进入Vue3阶段 → | | | |

## 怎么学这套项目？

### 第一步：建立学习环境

1. **装 VS Code**（代码编辑器）
   - 官网下载：https://code.visualstudio.com/
   - 装两个插件：`Live Server`（右键HTML可以预览）、`Chinese Language Pack`

2. **学用 GitHub**（代码托管平台，面试必看）
   - 注册 GitHub 账号：https://github.com
   - 下载 Git：https://git-scm.com/
   - 配置 Git（打开终端/命令行，一行一行执行）：
     ```
     git config --global user.name "你的GitHub用户名"
     git config --global user.email "你注册用的邮箱"
     ```

### 第二步：拿到代码

**方式一：下载压缩包（最简单）**
1. 打开我给你创建的每个项目文件夹
2. 把里面的文件复制到你本地的一个文件夹里（比如桌面建一个 `前端学习` 文件夹）
3. 用 VS Code 打开这个文件夹

**方式二：用 GitHub（推荐，面试加分）**
```
# 在你电脑上创建一个新仓库并上传
echo "# frontend-learning" >> README.md
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/你的用户名/frontend-learning.git
git push -u origin main
```

### 第三步：运行项目

每个项目文件夹里都有一个 `index.html`。在 VS Code 里打开它，右键 → "Open with Live Server"，浏览器就会自动打开看到效果。

### 第四步：修改项目（这才是最重要的）

每个项目的 README 最后都有 **"你自己动手改"** 环节，你要做的是：
1. 改颜色、改文字、改布局
2. 加新功能
3. 搞坏了？没关系，重新复制一份我的代码再改

---

## 给我反馈的方式

每做完一个项目，回到这里来告诉我：
- 哪里看不懂？
- 哪里报错了？
- 你想加什么功能不会写？

我会给你解释，或者直接更新代码。
