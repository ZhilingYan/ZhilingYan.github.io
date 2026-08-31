# 个人学术主页

格式照搬 https://dlyuangod.github.io/zhengqingyuan/ ，内容为 Zhiling Yan 的 CV。
结构：左栏（头像 / 姓名 / 一句话 / 地点 / 联系方式）+ 右栏（Bio → 🔥 News → 📝 Selected Publications → 📰 Peer Review → 🎖 Honors and Awards）。

单页静态，不需要 Ruby / Jekyll / npm。

## 目录

```
index.html
images/avatar.jpg     ← 已放好（你给的证件照，裁成正方形 600×600）
files/cv.pdf          ← 需要你自己放
```

## 上线

```bash
# 新建 Public 仓库 ZhilingYan.github.io，然后在本目录：
git init && git add . && git commit -m "init"
git branch -M main
git remote add origin git@github.com:ZhilingYan/ZhilingYan.github.io.git
git push -u origin main
```

Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`。
两分钟后访问 https://zhilingyan.github.io/

## 维护

**加 News**：在 `<section id="news">` 的 `<ul>` 最上面插一行

```html
<li><span class="date">2026.09</span>: 🎉 内容</li>
```

**加论文**：复制一个 `<li>`，格式是「标题(链接) + 作者(自己用 `<strong>`，共一加 ❁) + (Venue 年份) + [Code] + star 徽章」。star 徽章改 `img.shields.io/github/stars/<owner>/<repo>` 里的仓库名即可。

**改主色**：CSS 顶部 `--link:#2a7ae2`。
