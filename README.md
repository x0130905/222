# 超级无敌学习资料平台

这是一个可以直接部署到 Netlify 的邀请制 PDF 学习资料平台。网站使用 Netlify Identity 做邮箱邀请登录，拥有 `learner` 或 `admin` 角色后才能进入资料库。

页面只提供 PDF 在线查看，不提供下载按钮。PDF 使用 PDF.js 在平台内 Canvas 渲染，尽量避免手机浏览器直接打开原生 PDF 下载界面。

## 当前版本的更新方式

这一版不需要 Git，不需要 Git Gateway，也没有在线资料后台。

更新资料时使用最原始、最稳定的方式：

1. 在本地把 PDF 放进 `public/pdfs/`。
2. 在本地修改 `data/pdfs.json`。
3. 重新打包整个项目。
4. 把新的文件夹或 zip 再次拖拽部署到 Netlify。

Netlify 部署完成后，前台就会读取新版本的 `data/pdfs.json` 和 PDF 文件。

## 项目结构

```text
.
├── index.html
├── src/
│   ├── app.js
│   └── styles.css
├── data/
│   └── pdfs.json
├── public/
│   └── pdfs/
├── netlify/
│   └── functions/
│       ├── admin-users.js
│       ├── pdf-data.js
│       └── pdf-file.js
├── README.md
└── netlify.toml
```

## 如何添加新的 PDF

1. 把 PDF 文件放到 `public/pdfs/`，例如：

```text
public/pdfs/chapter-01.pdf
```

2. 打开 `data/pdfs.json`，在 `pdfs` 数组里新增一条：

```json
{
  "id": "chapter-01",
  "title": "第一章学习资料",
  "category": "理论力学",
  "description": "这份资料的简短说明。",
  "fileUrl": "public/pdfs/chapter-01.pdf",
  "uploadDate": "2026-06-06",
  "size": "2.4 MB",
  "tags": ["理论力学", "第一章"]
}
```

3. 重新部署整个项目到 Netlify。

注意：

- `id` 必须唯一，不能和已有资料重复。
- `fileUrl` 必须指向 `public/pdfs/` 里的真实 PDF 文件。
- JSON 最后一条后面不要加多余逗号。
- 文件名建议使用英文、数字和短横线，中文文件名也支持，但英文更稳。

## 如何修改分类

打开 `data/pdfs.json`，修改对应资料的 `category` 字段。

例如把：

```json
"category": "大学物理"
```

改成：

```json
"category": "理论力学"
```

保存后重新部署。页面左侧分类会自动根据 `data/pdfs.json` 生成。

## 如何删除 PDF

1. 从 `data/pdfs.json` 的 `pdfs` 数组里删除对应条目。
2. 如果不再需要这个 PDF 文件，也可以从 `public/pdfs/` 删除。
3. 重新部署到 Netlify。

## Netlify 邀请制设置

部署后需要在 Netlify 后台完成这些设置：

1. 开启 Identity。
2. Registration preference 选择 `Invite only`。
3. 先邀请管理员邮箱。
4. 在 Identity 用户详情里给管理员添加 `admin` 角色。
5. 管理员登录网站后，可以在“用户管理”里邀请学生邮箱，并设置 `learner` 或 `admin` 角色。

不需要开启 Git Gateway。

## 接受邀请 / 设置密码

登录页有独立的“接受邀请 / 设置密码”窗口：

- `邀请邮件链接`：粘贴邮件里按钮对应的完整链接。
- `邀请码`：如果链接里包含 `invite_token`，页面会自动识别；也可以手动粘贴。
- `设置密码` / `再次输入密码`：两次输入一致后提交，完成后使用新密码登录。

从邮箱链接直接打开网站时，页面会自动识别链接中的 `invite_token` 并打开设置密码窗口。

## 用户角色

- `learner`：可以登录并在线查看 PDF。
- `admin`：可以在线查看 PDF，也可以邀请用户、调整角色和移除用户。

用户管理依赖 `netlify/functions/admin-users.js`。资料读取依赖 `netlify/functions/pdf-data.js` 和 `netlify/functions/pdf-file.js`。

## 本地运行

本地可以用静态服务器预览界面：

```bash
python -m http.server 8080
```

然后访问：

```text
http://localhost:8080
```

注意：Netlify Identity、用户管理函数和受保护 PDF 读取需要部署到 Netlify 后才能完整工作。

## 部署到 Netlify

最简单方式：

1. 把整个项目文件夹压缩成 zip。
2. 打开 Netlify 的 Deploy 页面。
3. 拖拽 zip 或整个项目文件夹上传。
4. 每次新增或修改 PDF 后，都重新拖拽部署一次。

Build command 留空，Publish directory 使用 `.`，Functions directory 使用 `netlify/functions`。

## 重要说明

这是 Netlify 静态站点 + Netlify Functions + Netlify Identity 的方案，不需要传统后端服务器、数据库或 Git 仓库。

浏览器不能直接修改已经部署到 Netlify 的文件。所以资料更新靠“本地改文件 + 重新部署”完成，这是最朴素但稳定的方案。
