# 🚀 GitHub Pages 部署指南

## 目标
将 TRAETI 人格测试项目部署到 GitHub Pages，通过 `https://你的用户名.github.io/traeti/` 访问

---

## 📋 前置条件

1. 一个 GitHub 账号
2. 项目代码已准备好（index.html + image 文件夹）

---

## 🛠️ 部署步骤

### 第一步：初始化 Git 仓库

```bash
# 进入项目目录
cd /Users/roylee/Desktop/TRAETI

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交代码
git commit -m "Initial commit: TRAETI 人格测试"
```

### 第二步：创建 GitHub 仓库

1. 打开 https://github.com/new
2. 仓库名称填写：`traeti`（或者你喜欢的名字）
3. 选择 **Public**（公开仓库才能免费使用 GitHub Pages）
4. 不要勾选 "Add a README file"
5. 点击 **Create repository**

### 第三步：推送代码到 GitHub

```bash
# 添加远程仓库（将 YOUR_USERNAME 替换为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/traeti.git

# 推送到 main 分支
git branch -M main
git push -u origin main
```

### 第四步：启用 GitHub Pages

1. 打开你的 GitHub 仓库页面
2. 点击 **Settings**（设置）
3. 左侧菜单点击 **Pages**
4. **Source** 部分选择 **Deploy from a branch**
5. **Branch** 选择 **main**，文件夹选择 **/(root)**
6. 点击 **Save**

### 第五步：等待部署完成

- 等待 1-5 分钟
- 刷新页面，你会看到一个绿色的提示框，显示访问链接
- 链接格式：`https://YOUR_USERNAME.github.io/traeti/`

---

## 🔗 图片路径说明

你的项目中的图片路径已经是相对路径，GitHub Pages 可以正确识别：

```javascript
// index.html 中的图片路径（已经是正确的相对路径）
const TYPE_IMAGES = {
  "SHEP-D": "./image/SHEP-D.png",
  "SHOP-R": "./image/SHOP-R.png",
  // ... 其他图片
};
```

**注意**：确保 `image` 文件夹和 `index.html` 在同一目录下

---

## 📝 自定义域名（可选）

如果你想使用自定义域名（如 `https://traeti.example.com`）：

1. 在仓库根目录创建 `CNAME` 文件
2. 文件内容填写你的域名，如：`traeti.example.com`
3. 提交并推送
4. 在你的域名服务商处添加 CNAME 记录，指向 `YOUR_USERNAME.github.io`

---

## 🔄 更新网站

当你修改代码后，重新部署：

```bash
# 添加修改的文件
git add .

# 提交修改
git commit -m "更新内容描述"

# 推送到 GitHub
git push origin main
```

GitHub Pages 会自动重新部署（约 1-5 分钟后生效）

---

## ❓ 常见问题

### Q: 页面显示 404 错误？
- 检查仓库是否为 Public
- 检查 GitHub Pages 设置是否正确
- 等待 5 分钟后刷新

### Q: 图片加载不出来？
- 检查 `image` 文件夹是否已上传到 GitHub
- 检查图片路径是否正确（区分大小写）
- 在浏览器开发者工具中查看网络请求

### Q: 如何修改访问路径？
- 如果仓库名是 `traeti`，访问路径是 `https://用户名.github.io/traeti/`
- 如果仓库名是 `用户名.github.io`，访问路径是 `https://用户名.github.io/`

---

## ✅ 部署检查清单

- [ ] Git 仓库已初始化
- [ ] 代码已提交
- [ ] GitHub 仓库已创建
- [ ] 代码已推送到 GitHub
- [ ] GitHub Pages 已启用
- [ ] 网站可以正常访问
- [ ] 图片可以正常显示
- [ ] 测试功能正常工作

---

## 📚 参考链接

- GitHub Pages 官方文档：https://docs.github.com/zh/pages
- Git 基础教程：https://www.liaoxuefeng.com/wiki/896043488029600
