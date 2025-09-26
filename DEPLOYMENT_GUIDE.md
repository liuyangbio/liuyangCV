# 网站部署指南

本指南将详细介绍如何将个人学术展示网站部署到GitHub和Vercel平台。

## 目录结构

确保您的项目具有以下文件结构：

```
├── index.html      # 主页面文件
├── vercel.json     # Vercel配置文件
├── README.md       # 项目说明文件
└── DEPLOYMENT_GUIDE.md  # 部署指南文件
```

## GitHub部署步骤

### 1. 创建GitHub仓库

1. 访问 [GitHub](https://github.com/) 并登录您的账户
2. 点击右上角的 "+" 号，选择 "New repository"
3. 输入仓库名称（例如：liuyang-academic-website）
4. 选择设为公开（Public）或私有（Private）
5. 不要初始化README、.gitignore或license
6. 点击 "Create repository"

### 2. 上传代码到GitHub

在本地项目目录中打开Git Bash或终端，执行以下命令：

```bash
# 初始化git仓库
git init

# 添加所有文件
git add .

# 提交更改
git commit -m "Initial commit: Academic website"

# 添加远程仓库地址（将your-username替换为您的GitHub用户名）
git remote add origin https://github.com/your-username/your-repo-name.git

# 推送到GitHub
git branch -M main
git push -u origin main
```

### 3. 配置GitHub Pages（可选）

1. 在GitHub仓库页面，点击 "Settings" 选项卡
2. 向下滚动到 "Pages" 部分
3. 在 "Source" 下拉菜单中选择 "GitHub Actions"
4. 点击 "Choose a workflow" 并选择 "Static HTML"
5. 点击 "Configure"，然后点击 "Start commit"
6. 提交更改并等待工作流运行完成

## Vercel部署步骤（推荐）

### 1. 注册/登录Vercel

1. 访问 [Vercel官网](https://vercel.com/)
2. 点击 "Sign Up" 或 "Log In"
3. 使用GitHub、GitLab或Bitbucket账户登录

### 2. 导入项目

1. 点击右上角的 "Add New..." 按钮，选择 "Project"
2. 点击 "Import Git Repository"
3. 选择您刚刚创建的GitHub仓库
4. 点击 "Import"

### 3. 配置项目

1. 在 "Configure Project" 页面中：
   - Project Name: 可以保持默认或自定义
   - Framework Preset: 选择 "Other"（因为这是一个静态网站）
   - Root Directory: 保持空白（如果所有文件都在根目录）
2. 点击 "Deploy"

### 4. 完成部署

1. Vercel将自动构建和部署您的网站
2. 部署完成后，您将获得一个Vercel提供的URL
3. 您可以自定义域名或继续使用Vercel提供的子域名

## 自定义域名（可选）

如果您想使用自己的域名：

1. 在Vercel项目设置中，点击 "Domains"
2. 输入您的自定义域名
3. 按照指示配置DNS记录
4. 等待DNS传播完成

## 更新网站内容

要更新网站内容：

1. 在本地编辑 `index.html` 文件
2. 提交更改到GitHub：
   ```bash
   git add .
   git commit -m "Update website content"
   git push origin main
   ```
3. 如果使用Vercel，推送后会自动重新部署
4. 如果使用GitHub Pages，需要等待工作流完成

## 故障排除

### 常见问题

1. **网站无法访问**
   - 检查所有文件是否已正确推送到GitHub
   - 确认部署是否成功完成
   - 检查网络连接

2. **样式显示不正确**
   - 检查网络连接，确保CDN资源可以正常加载
   - 确认浏览器控制台是否有错误信息

3. **功能不工作**
   - 检查JavaScript控制台是否有错误
   - 确认所有外部依赖库是否正确加载

### 联系支持

- GitHub支持：https://support.github.com/
- Vercel支持：https://vercel.com/support

## 技术支持

如果您在部署过程中遇到任何问题，请检查：
1. 所有文件是否完整上传
2. `vercel.json` 配置文件是否存在
3. 网络连接是否正常
4. 浏览器控制台是否有错误信息