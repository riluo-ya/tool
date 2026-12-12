# tool

> 个人小工具导航站 · 实用的在线工具集合

**在线体验：** [riluo-ya.github.io/tool](https://riluo-ya.github.io/tool/)

---

## 📂 工具列表

| 工具 | 说明 |
|------|------|
| [QRepository](./QRepository/) | 📦 二维码压缩包 — 生成可解压二维码，方便分享文件 |
| [UkuleleProTuner](./UkuleleProTuner/) | 🎸 专业尤克里里调音器 |
| [mindscale](./mindscale/) | 🧠 MindScale — 专业心理健康评估工具 |
| [zipmask](./zipmask/) | 🖼️ ZIP 图片伪装工具 — 将压缩包伪装成图片 |

---

## 🛠️ 技术栈

- **纯前端** — HTML + CSS + JavaScript，无后端依赖
- **数据驱动** — 所有站点内容存于 `data.json`，页面访问时自动加载并渲染
- **静态部署** — GitHub Pages 直接托管，开箱即用
- **响应式设计** — 适配桌面端与移动端

---

## ✏️ 编辑站点内容

站点首页的所有内容（站点、分类、标题、头像、链接等）都集中在根目录的 [`data.json`](./data.json) 中，页面打开时会自动读取该文件并渲染。编辑方式二选一：

- **可视化后台**：访问 [`/admin/`](./admin/)，输入管理密码后即可增删改站点、分类与站点设置。注意：编辑操作只作用于页面内的临时数据，**不会自动写回项目**；完成后必须点击下方「导出 data.json」下载文件，或点「一键复制 JSON」复制内容，再用它替换仓库中的 `data.json` 并提交，改动才会真正上线。
- **直接改 JSON**：手动编辑 `data.json` 并提交，效果即时生效。

> 提示：由于是纯静态站点，后台无法直接写文件。所有增删改都需要最后一步「导出 / 复制 JSON」并替换仓库中的 `data.json`，才会同步到线上。

搜索框会直接按站点**显示名称**实时匹配，无需维护额外的搜索关键词。

### data.json 结构

```json
{
  "meta": {
    "title": "小工具·导航",
    "subtitle": "RiLuo-ya",
    "avatar": "./jpg/tx.jpg",
    "searchPlaceholder": "搜索网站...",
    "themeColor": "#f0f0f0",
    "github": { "url": "...", "name": "@riluo-ya", "desc": "..." }
  },
  "categories": [
    { "id": "tools", "label": "实用工具" }
  ],
  "sites": [
    {
      "title": "站点名称（同时用于搜索匹配）",
      "icon": "📄",
      "category": "tools",
      "desc": "简介描述",
      "linkLayout": "stack",
      "links": [
        { "text": "按钮文字", "url": "https://...", "icon": "external", "blank": true }
      ]
    }
  ]
}
```

字段说明：`linkLayout` 取 `stack`（纵向）或 `grid`（双列居中）；链接 `icon` 取 `external`（外链箭头）、`bolt`（闪电）或 `none`；`blank` 表示是否新窗口打开。

---

## 🚀 快速开始

```bash
git clone https://github.com/riluo-ya/tool.git
cd tool
npx serve .
```

> 请通过本地 HTTP 服务器或 GitHub Pages 访问，直接双击打开 HTML 文件时浏览器会阻止读取 `data.json`。

---

## 👤 作者

- **GitHub：** [@riluo-ya](https://github.com/riluo-ya)
- **主页：** [riluo-ya.github.io/tool](https://riluo-ya.github.io/tool/)

---

## 📄 许可证

MIT License © riluo-ya
