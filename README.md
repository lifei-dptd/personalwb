# 个人网站项目

## 项目简介

这是一个简洁现代的个人展示网站，适合大学生、实习生或个人介绍使用。网站采用纯 HTML + CSS + JavaScript 开发，无需任何框架，可直接在浏览器中打开运行。

## 项目结构

```
个人网站/
├── index.html      # 主页面文件（包含所有5个部分）
├── style.css       # 样式文件
├── script.js       # 交互脚本文件
└── README.md       # 项目说明文件（本文件）
```

## 页面结构

网站采用单页应用（SPA）设计，包含以下主要部分：

1. **首页（Home）** - 个人介绍和欢迎信息
2. **关于我（About Me）** - 基本信息和专业背景
3. **技能分析（Skills）** - 专业技能展示
4. **求学经历（Timeline）** - 个人求学时间轴
5. **兴趣爱好（Hobbies）** - 个人爱好介绍
6. **照片墙（Gallery）** - 照片展示和管理
7. **联系方式（Contact）** - 联系信息

## 使用方法

### 方法一：直接打开
1. 双击 `index.html` 文件
2. 网站将在默认浏览器中打开

### 方法二：使用本地服务器（推荐）
1. 如果使用 VS Code，可以安装 "Live Server" 扩展
2. 右键点击 `index.html`，选择 "Open with Live Server"
3. 或者使用 Python 简单服务器：
   ```bash
   # Python 3
   python -m http.server 8000
   
   # 然后在浏览器访问 http://localhost:8000
   ```

### 方法三：部署到 GitHub Pages（在线访问）

GitHub Pages 是 GitHub 提供的免费静态网站托管服务，可以将你的网站直接发布到互联网上。

#### 部署步骤：

1. **创建 GitHub 仓库**
   - 登录 GitHub 账号
   - 点击右上角 "+" 号，选择 "New repository"
   - 仓库名建议：`your-username.github.io`（这样可以直接用 `https://your-username.github.io` 访问）
   - 或者使用其他名称（访问地址会是 `https://your-username.github.io/仓库名`）
   - 选择 Public（公开），点击 "Create repository"

2. **上传文件到 GitHub**
   
   **方法A：使用 GitHub 网页上传**
   - 在仓库页面，点击 "uploading an existing file"
   - 将项目文件夹中的所有文件（index.html, style.css, script.js, README.md）拖拽上传
   - 点击 "Commit changes" 提交

   **方法B：使用 Git 命令行**
   ```bash
   # 在项目文件夹中打开终端/命令行
   git init
   git add .
   git commit -m "Initial commit: Personal website"
   git branch -M main
   git remote add origin https://github.com/your-username/your-repo-name.git
   git push -u origin main
   ```

3. **启用 GitHub Pages**
   - 进入仓库页面，点击 "Settings"（设置）
   - 在左侧菜单找到 "Pages"
   - 在 "Source" 部分，选择 "Deploy from a branch"
   - Branch 选择 "main"（或 "master"），文件夹选择 "/ (root)"
   - 点击 "Save" 保存

4. **访问网站**
   - 等待几分钟后（通常 1-2 分钟），GitHub 会生成网站地址
   - 地址格式：`https://your-username.github.io` 或 `https://your-username.github.io/仓库名`
   - 在浏览器中访问该地址即可查看网站

#### GitHub Pages 的优势：
- ✅ 完全免费
- ✅ 自动 HTTPS 加密
- ✅ 全球 CDN 加速
- ✅ 支持自定义域名
- ✅ 每次推送代码自动更新网站

#### 注意事项：
- ⚠️ 照片墙功能使用 localStorage，数据只保存在本地浏览器，不会同步到 GitHub
- ⚠️ 如果修改了代码，需要重新推送到 GitHub，网站会自动更新（可能需要几分钟）
- ⚠️ 确保仓库是 Public（公开），否则 GitHub Pages 可能无法访问

## 技术特点

- ✅ 纯 HTML/CSS/JavaScript，无框架依赖
- ✅ 响应式设计，支持手机和电脑访问
- ✅ 现代简洁的UI设计，学术科技风格
- ✅ 柔和配色方案（浅蓝/白/灰）
- ✅ 平滑的页面切换动画
- ✅ 代码结构清晰，包含中文注释

## 个人信息

- **姓名**：刘力菲
- **年龄**：19岁
- **学校**：武汉理工大学
- **专业**：智能经济
- **邮箱**：lifeiliu68@gmail.com

## 自定义修改

### 修改个人信息
在 `index.html` 文件中搜索对应的文本内容进行修改。

### 修改颜色主题
在 `style.css` 文件的 `:root` 选择器中修改 CSS 变量：
```css
:root {
    --primary-color: #4A90E2;      /* 主色调 */
    --secondary-color: #7BB3F0;    /* 次要色 */
    --background-color: #F5F7FA;   /* 背景色 */
    /* ... 其他颜色变量 */
}
```

### 添加新内容
1. 在 `index.html` 中添加新的 `<section>` 区域
2. 在导航栏中添加对应的链接
3. 在 `style.css` 中添加相应的样式
4. 在 `script.js` 中无需额外修改（会自动处理）

## 浏览器兼容性

- Chrome（推荐）
- Firefox
- Edge
- Safari
- 移动端浏览器

## 注意事项

- 确保所有文件在同一目录下
- 如果修改文件路径，请相应更新 HTML 中的引用路径
- 建议使用现代浏览器以获得最佳体验

## 许可证

本项目仅供个人使用。


