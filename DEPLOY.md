# 🚀 GitHub Pages 部署指南

## 方法一：通过 GitHub 网页界面（最简单）

### 步骤 1：创建 GitHub 仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角的 `+` → `New repository`
3. 填写信息：
   - **Repository name**: `tetris-lava-escape`（或任何你喜欢的名字）
   - **Description**: 岩浆逃生俄罗斯方块游戏
   - **Public** 选项（必须是公开仓库才能使用免费的 GitHub Pages）
   - 勾选 `Add a README file`
4. 点击 `Create repository`

### 步骤 2：上传文件

1. 在仓库页面，点击 `Add file` → `Upload files`
2. 拖拽以下文件到页面：
   - `tetris.html`
   - `index.html`
   - `README.md`
3. 在底部填写提交信息（可选）
4. 点击 `Commit changes`

### 步骤 3：启用 GitHub Pages

1. 在仓库页面，点击 `Settings`（设置）
2. 在左侧菜单找到 `Pages`
3. 在 `Source` 下拉菜单中选择：
   - **Branch**: `main`（或 `master`）
   - **Folder**: `/ (root)`
4. 点击 `Save`
5. 等待几分钟，页面会显示你的网站地址：
   ```
   https://你的用户名.github.io/tetris-lava-escape/
   ```

### 步骤 4：访问游戏

打开浏览器，访问上面显示的地址，就可以玩游戏了！

---

## 方法二：使用 Git 命令行（适合熟悉 Git 的用户）

### 前提条件
- 安装 Git
- 配置 GitHub 账号

### 步骤

```bash
# 1. 初始化 Git 仓库
git init

# 2. 添加所有文件
git add tetris.html index.html README.md

# 3. 提交
git commit -m "Initial commit: Tetris Lava Escape Game"

# 4. 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/tetris-lava-escape.git

# 5. 推送到 GitHub
git branch -M main
git push -u origin main
```

然后按照方法一的步骤 3 启用 GitHub Pages。

---

## 🎯 分享给朋友

部署完成后，你可以：

1. **分享链接**：直接把 GitHub Pages 的链接发给朋友
   ```
   https://你的用户名.github.io/tetris-lava-escape/
   ```

2. **生成二维码**：使用在线工具生成二维码，方便手机扫描访问

3. **自定义域名**（可选）：
   - 如果你有自己的域名，可以在 GitHub Pages 设置中配置

---

## 📱 移动设备访问

游戏支持移动设备访问，但建议使用电脑键盘操作以获得最佳体验。

---

## 🔄 更新游戏

如果你修改了游戏代码，只需：

1. 在 GitHub 仓库页面点击文件名
2. 点击编辑按钮（铅笔图标）
3. 修改内容
4. 点击 `Commit changes`
5. 等待几分钟，更改会自动生效

---

## ⚠️ 注意事项

1. **数据存储**：游戏使用浏览器本地存储，每个玩家的数据独立保存
2. **排行榜**：由于是纯前端应用，排行榜数据保存在各自的浏览器中
3. **清除数据**：清除浏览器缓存会删除游戏数据

---

## 🆘 常见问题

**Q: 为什么访问链接显示 404？**
A: 等待 5-10 分钟，GitHub Pages 需要时间构建和部署。

**Q: 可以让朋友看到我的分数吗？**
A: 目前使用本地存储，每个人的数据独立。如果需要共享排行榜，需要添加后端服务。

**Q: 游戏在手机上能玩吗？**
A: 可以访问，但需要键盘操作，建议使用电脑。

**Q: 如何删除仓库？**
A: 进入仓库 Settings → 滚动到底部 → Danger Zone → Delete this repository

---

**部署成功后，记得在 README.md 中更新游戏链接！** 🎮
