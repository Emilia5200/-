# 📚 火花花 · 考研/技术笔记站

> 基于 **VitePress** 构建的个人知识库，作为 Mizuki 博客的子站点运行。
> 集成在 `https://emilia5200.github.io/notes/` 路径下，共享域名和 Nginx。

---

## 📖 内容结构

```
docs/
├── 考研/
│   ├── 概览.md        ← 考研总体规划
│   ├── 数学.md        ← 高数/线代/概率
│   ├── 英语.md        ← 考研英语备考
│   └── 408.md         ← 计算机统考408
├── 专业课/
│   ├── 半导体物理.md
│   ├── 数字IC设计.md
│   └── 计算机组成.md
├── 一生一芯/
│   ├── 项目概览.md
│   ├── 学习笔记.md
│   └── 踩坑记录.md
├── 杂项/
│   └── 杂七杂八.md
└── index.md           ← 首页
```

**总计：13页内容，涵盖考研四门+专业课+一生一芯**

---

## 🛠 技术栈

| 组件 | 版本 |
|:---|:---:|
| VitePress | latest |
| Node.js | >= 20 |
| pnpm | >= 8 |

---

## 🚀 开发命令

```bash
# 开发
pnpm docs:dev

# 构建
pnpm docs:build

# 预览
pnpm docs:preview
```

构建产物输出到 Mizuki 的 `dist/notes/` 目录，随博客一起部署。

---

## 🔗 链接

- 线上：`https://emilia5200.github.io/notes/`
- 构建方式：与 Mizuki 博客一起 `pnpm build` 集成
