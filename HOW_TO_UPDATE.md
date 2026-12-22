# 更新指南

用 VS Code 打开这个文件夹就能更新网站。内容和版式是分开的，平时只需要动下面这些地方。

## 每次更新都是这四步

1. 先点 **Pull**（VS Code 左下角的同步图标，或 GitHub Desktop 的 Pull origin），拿到最新版本。
2. 从 `_templates` 里复制一个模板，放到对应的文件夹，改名，填内容，按 Ctrl+S 保存。
3. 在 VS Code 左侧的 Source Control 里写一句说明，点 **Commit**，再点 **Sync Changes**。
4. 等一两分钟，刷新 https://mengchen-li.github.io 就能看到。没变化就按 Ctrl+F5。

## 想更新什么，放到哪里

| 想做的事 | 用哪个模板 | 放到哪里 |
|---|---|---|
| 写博客 | `_templates/blog.md` | `_blog/`，文件名如 `2027-01-31-my-title.md` |
| 加论文 | `_templates/publication.md` | `_publications/年份/` |
| 加作品 | `_templates/portfolio.md` | `_portfolio/`，PDF 放 `assets/files/portfolio/` |
| 加作品并放上首页 | `_templates/portfolio-homepage.md` | `_portfolio/`，截图放 `assets/images/portfolio/` |
| 加相册 | `_templates/gallery.md` | `_gallery/` 里的 `travel`、`life` 或 `pet`，照片放 `assets/images/gallery/` |
| 加新闻 | `_templates/news.md` | `_news/`，首页只显示最新 4 条，更早的自动进 News 页面 |
| 改首页文字 | 不用模板 | `_data/home.yml` |
| 改经历、奖项、换简历 | 不用模板 | `_data/profile.yml` |
| 给首页相机加照片 | 不用模板 | 风景放 `assets/images/home/camera-scenery/`，人物放 `assets/images/home/camera-people/`，放进去就会自动出现 |

排序和分年份、分学期都是按 `date` 自动算的。

## 写的时候注意

- 开头和结尾的两行 `---` 要保留。
- 冒号后面要有一个空格，冒号用英文的。
- 标题里有冒号或引号时，整个标题用英文双引号包起来。
- `>-` 下面的文字要缩进两个空格。
- 作者名字后面加 `*` 表示共同一作，页面会自动写上 equal contribution。
- `group` 只能写 `Travel`、`Life` 或 `My Pets`。
- 相册不想显示日期，加一行 `date_text: ""`；想写别的，就写 `date_text: "Summer 2027"`。
- 暂时不想公开的相册，加一行 `show: false`。

## 照片

- 横的竖的都可以，页面会自动排整齐，不会裁掉。相机里的照片会裁成正方形。
- 上传前最好先压缩到 2000 像素以内。
- 手机原图里可能带着拍摄地点。在 Windows 里右键照片，选「属性」，再选「详细信息」，点「删除属性和个人信息」就能清掉。用微信发过的照片一般已经没有了。

## 不要放进来的东西

这个仓库是公开的，任何人都能看到里面的每个文件。密码、证件号、成绩单和申请材料都不要放。

## 版式

样式在 `assets/css/site.css`，动画和相机在 `assets/js/site.js`，页面结构在 `_layouts` 和 `_includes`。平时不用动。

旧版网站完整保留在 GitHub 的 `old-design` 分支里。
