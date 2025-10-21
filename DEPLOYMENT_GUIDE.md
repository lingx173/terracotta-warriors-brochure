# 🚀 部署指南 / Deployment Guide

## 快速开始 / Quick Start

### 方法一：部署到 Vercel（推荐）

#### 步骤：

1. **上传到 GitHub**
   ```bash
   # 在GitHub上创建新仓库（不要初始化README）
   # 然后在本地执行：
   
   cd terracotta_warriors_project
   git init
   git add .
   git commit -m "Initial commit: Terracotta Warriors brochure"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

2. **连接 Vercel**
   - 访问 [vercel.com](https://vercel.com)
   - 使用 GitHub 账号登录
   - 点击 "Add New Project"
   - 选择你刚创建的仓库
   - 点击 "Import"
   - 保持默认设置，点击 "Deploy"
   
3. **完成！**
   - Vercel 会自动构建并部署
   - 你会获得一个 `.vercel.app` 域名
   - 每次推送到 GitHub，Vercel 会自动重新部署

#### Vercel 配置说明：
- `vercel.json` 已配置好，会自动将根路径指向 `terracotta_warriors_brochure.html`
- 启用了缓存优化，提升加载速度

---

### 方法二：部署到 GitHub Pages

#### 步骤：

1. **准备文件**
   ```bash
   # 将主HTML文件重命名为 index.html
   mv terracotta_warriors_brochure.html index.html
   ```

2. **上传到 GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Terracotta Warriors brochure"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

3. **启用 GitHub Pages**
   - 进入仓库的 Settings > Pages
   - Source 选择 "main" 分支
   - 点击 Save
   - 等待几分钟

4. **访问网站**
   - 地址：`https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

---

### 方法三：部署到 Netlify

#### 步骤：

1. **上传到 GitHub**（同上）

2. **连接 Netlify**
   - 访问 [netlify.com](https://netlify.com)
   - 点击 "Add new site" > "Import an existing project"
   - 连接 GitHub 并选择仓库
   - Build settings 保持空白（静态站点）
   - 点击 "Deploy"

3. **完成！**
   - 获得 `.netlify.app` 域名
   - 支持自定义域名

---

## 文件结构说明

```
terracotta_warriors_project/
├── terracotta_warriors_brochure.html  # 主HTML文件（Vercel）
│   或 index.html                      # 主HTML文件（GitHub Pages）
├── imgs/                              # 图片资源文件夹
│   ├── terracotta-warriors-army-xian-china-pit.jpg
│   ├── terracotta_warriors_army_xian_china_excavation_hall.jpg
│   └── ... (其他图片)
├── README.md                          # 项目说明文档
├── DEPLOYMENT_GUIDE.md                # 本部署指南
├── .gitignore                        # Git忽略文件配置
└── vercel.json                       # Vercel配置文件
```

---

## 自定义域名

### Vercel 绑定域名：
1. 在项目 Settings > Domains
2. 添加你的域名
3. 按照提示配置 DNS 记录

### GitHub Pages 绑定域名：
1. 在仓库根目录创建 `CNAME` 文件
2. 文件内容为你的域名（如：`example.com`）
3. 在域名服务商处配置：
   - A记录指向 GitHub Pages IP
   - 或 CNAME 指向 `YOUR_USERNAME.github.io`

---

## 常见问题

### Q: 图片不显示？
**A:** 确保 `imgs/` 文件夹和所有图片都已上传到仓库。检查图片路径是否正确。

### Q: Vercel 部署后打开是404？
**A:** 确认 `vercel.json` 文件存在且配置正确。或者将HTML文件重命名为 `index.html`。

### Q: 如何更新网站内容？
**A:** 修改文件后，提交并推送到 GitHub：
```bash
git add .
git commit -m "Update content"
git push
```
Vercel/Netlify 会自动重新部署。GitHub Pages 可能需要几分钟。

### Q: 可以使用免费版吗？
**A:** 可以！GitHub Pages、Vercel 和 Netlify 都提供免费套餐，足够个人项目使用。

---

## 性能优化建议

1. **图片优化**：已使用 WebP 格式和适当压缩
2. **缓存策略**：Vercel.json 已配置缓存头
3. **CDN 加速**：Vercel/Netlify 自动提供全球 CDN
4. **字体加载**：使用 Google Fonts CDN，支持字体预加载

---

## 技术支持

如遇到问题，可以：
- 查看 [Vercel 文档](https://vercel.com/docs)
- 查看 [GitHub Pages 文档](https://docs.github.com/en/pages)
- 查看 [Netlify 文档](https://docs.netlify.com)

---

**祝部署顺利！🎉**
