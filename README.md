# Nova · 个人作品集

纯静态网站（HTML + 图片），无需构建，可直接部署到 GitHub Pages。

## 目录结构

```
index.html        网站主页（所有样式与脚本已内联）
img/profile.jpg   职业形象照
img/ai-bot.png    AI 数字团队图标
img/hero-bg.jpg   首页背景图
.nojekyll         告诉 GitHub Pages 跳过 Jekyll 处理
README.md         本说明
```

## 首次部署

1. 登录 GitHub，新建仓库（New repository）。
   - 仓库需设为 **Public**（免费账号的 GitHub Pages 只支持公开仓库）。
   - 想用 `https://<用户名>.github.io/` 作为主网址：仓库名填 `<用户名>.github.io`。
   - 其他仓库名的网址为 `https://<用户名>.github.io/<仓库名>/`。
2. 进入仓库 → **Add file → Upload files**，把本文件夹内的**全部内容**（不是文件夹本身）拖进去，然后点 **Commit changes**。
   - 确认 `index.html` 位于仓库根目录。
   - 网页上传有时会忽略 `.nojekyll`，忽略了也不影响本站运行。
3. 进入 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，文件夹选 **/ (root)**，点 **Save**
4. 等待 1–3 分钟，页面顶部会显示网址。

## 更新网站

修改 `index.html` 或替换 `img/` 里的图片（文件名保持不变），然后用 **Upload files** 重新上传覆盖并提交。GitHub Pages 会自动重新部署，通常 1–3 分钟后生效（若看到旧内容，请强制刷新：Ctrl/Cmd + Shift + R）。

## 说明

- 隐私处理：邮箱、姓名、出生年月在源码中以编码形式存放，页面加载时才还原显示，可防止爬虫直接抓取；照片已清除拍摄信息（EXIF）并压缩为展示尺寸，禁用了右键保存和拖拽；页面设置了 `noindex`，搜索引擎不会收录。
- 注意：凡是显示在网页上的内容，访客都能看到并手动记录，以上措施只能降低被批量抓取的风险。
- 如需让搜索引擎收录，删除 `index.html` 顶部的 `<meta name="robots" ...>` 一行即可。
- 修改邮箱等隐私信息：在浏览器控制台运行 `btoa(String.fromCharCode(...new TextEncoder().encode([...'新内容'].reverse().join(''))))`，把结果替换到对应的 `data-pv` / `data-pv-copy` 属性里。
- 页面运行依赖以下 CDN：Tailwind、GSAP、Lucide 图标、Google Fonts。在中国大陆访问时，Google Fonts 可能加载缓慢，此时会自动改用系统字体，页面内容仍可正常显示。
