# GitHub Pages 快速部署指南

## 🚀 5分钟快速部署

### 第一步：创建 GitHub 仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角 **"+"** → **"New repository"**
3. 填写仓库信息：
   - **Repository name**: `your-username.github.io`（推荐，可直接访问）
   - 或使用其他名称（如：`personal-website`）
   - 选择 **Public**（公开）
   - 点击 **"Create repository"**

### 第二步：上传文件

#### 方式一：网页上传（最简单）

1. 在新建的仓库页面，点击 **"uploading an existing file"**
2. 将以下文件拖拽到上传区域：
   - `index.html`
   - `style.css`
   - `script.js`
   - `README.md`
3. 点击页面底部的 **"Commit changes"**

#### 方式二：使用 Git（推荐，适合后续更新）

```bash
# 1. 在项目文件夹中打开终端/命令行
cd "C:\Users\11987\Desktop\个人网站"

# 2. 初始化 Git 仓库
git init

# 3. 添加所有文件
git add .

# 4. 提交文件
git commit -m "Initial commit: Personal website"

# 5. 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/your-username/your-repo-name.git

# 6. 推送到 GitHub
git branch -M main
git push -u origin main
```

### 第三步：启用 GitHub Pages

1. 在仓库页面，点击 **"Settings"**（设置）
2. 在左侧菜单找到 **"Pages"**
3. 在 **"Source"** 部分：
   - 选择 **"Deploy from a branch"**
   - Branch 选择 **"main"**（或 "master"）
   - Folder 选择 **"/ (root)"**
4. 点击 **"Save"** 保存

### 第四步：访问网站

- 等待 1-2 分钟后，GitHub 会生成网站地址
- 地址格式：
  - 如果仓库名是 `your-username.github.io`：`https://your-username.github.io`
  - 其他名称：`https://your-username.github.io/仓库名`
- 在浏览器中访问该地址即可！

## 📝 后续更新网站

如果修改了代码，需要重新推送：

```bash
git add .
git commit -m "Update website"
git push
```

推送后，GitHub Pages 会自动更新（通常需要 1-2 分钟）。

## ⚠️ 重要提示

1. **照片墙数据**：照片保存在浏览器本地（localStorage），不会上传到 GitHub
2. **仓库必须公开**：Private 仓库无法使用免费的 GitHub Pages
3. **文件路径**：确保所有文件在同一目录下，路径引用正确

## 🎉 完成！

现在你的个人网站已经可以在互联网上访问了！

---

**需要帮助？** 查看 [GitHub Pages 官方文档](https://docs.github.com/en/pages)

