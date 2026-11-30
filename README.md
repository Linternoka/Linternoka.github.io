# liNterNoka_11

个人归档站。一条记录一件事，收的多半是改过的条目、写过的说明、做过的项目。

线上 <https://linternoka.github.io/>，另外绑了 <https://www.whitealice.cn/>。

页面用 Hugo 和 PaperMod 生成，推到 `main` 后由 GitHub Actions 构建，发到 GitHub Pages。站点没有后端和数据库，加一条记录就是往 `content/archive/` 放一个 md 文件。

## 站里有什么

| 位置 | 内容 |
| --- | --- |
| `/archive/` | 归档条目，一条一个 md。`platform` 和 `kind` 自动生成分面页，如 `/platforms/moegirl/`、`/kinds/edit/` |
| `/works/` | 推荐作品，按 Galgame / 音乐 / 轻小说 / 其他分类 |
| 首页 | 头像、昵称、导言、分科目录；目录条目在 `data/subjects.yaml` |

## 加一条归档

在 `content/archive/` 放一个 md：

```yaml
---
title: "萌百：条目「XXX」整段重写"
date: 2026-05-12
platform: ["moegirl"]      # 决定 /platforms/moegirl/
kind: ["edit"]             # 决定 /kinds/edit/
summary: "一句话说清改了什么。"
---
```

正文写一句说明，外链放 `source`。`url` 改的是页面地址，不要拿它存外链。

## 结构

```text
hugo.toml                    站点配置（导航、taxonomy、首页头像与副标题）
content/
  _index.md                  首页正文
  archive/                   归档条目
  works/                     推荐作品
  archives.md                归档页（layout: archives）
  search.md                  搜索页
data/subjects.yaml           首页分科目录的标题、分类与链接
layouts/home.html            首页：置顶头像昵称 + 导言 + 分科目录
layouts/_shortcodes/subject-cards.html  首页分科目录
assets/css/extended/kam.css  唯一的样式覆盖，只改排版与配色
themes/PaperMod              submodule，锁在 1181196
.github/workflows/hugo.yml   构建与部署
```

## 本地预览

```powershell
hugo server -D
```

打开 <http://127.0.0.1:1313/>。Hugo 0.170，用 winget 装的。

## 主题版本

PaperMod v8.0 在 Hugo 0.170 下会报 `site.Social` 不存在（Hugo 删了这个字段），master 已迁到 `layouts/_partials/` 结构，所以锁在 `1181196`。升级前先在本机跑一次 `hugo --minify`，过了再动 submodule。

## 部署

推 `main` → Actions 跑 `hugo --minify --gc` → 发布 Pages。Pages 的 Source 必须是「GitHub Actions」，不能选分支。产物约 0.8 MB。

本机 git 全局代理指向没启动的 7897，推送时绕开：

```powershell
git -c http.proxy= -c https.proxy= push
```