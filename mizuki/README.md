# 🌸 火花花の领地 · Mizuki博客

> **Mizuki** 主题二次开发，改造为 **Emilia仙贝** 的私人博客。
> 基于 Astro 6.3 构建，部署于 Nginx + 自托管。

---

## ✨ 特色

- 🎨 全站个性化配置（火花花主题色、头像、看板娘）
- 📷 火花花相册（12张照片）
- 📝 火花花日记系统
- 📖 文章分类（技术 / 考研 / 一生一芯 / 随记）
- 🎵 内置音乐播放器（4首常听）
- 🔍 Pagefind 全文搜索
- 🔒 加密文章支持
- 📱 响应式设计（PC/平板/手机）
- 🎴 看板娘（Live2D Pio模型）
- 🔗 社交链接（B站/GitHub/Discord等）

---

## 🏗 技术栈

| 组件 | 版本 |
|:---|:---:|
| Astro | 6.3 |
| TypeScript | 5.9 |
| Svelte | 5.x |
| pnpm | >= 9 |
| Node.js | >= 22 |
| Nginx | 反向代理 |

---

## 🚀 本地开发

```bash
# 开发模式
pnpm dev

# 生产构建
pnpm build

# 预览
pnpm preview
```

构建产物在 `dist/` 目录，Nginx 指向该目录。

---

## 🔧 常用操作

| 操作 | 命令/方法 |
|:---|:---|
| 部署 | `bash deploy.sh` |
| 新增文章 | 编辑 `content/posts/*.md` |
| 新增相册 | 编辑 `src/data/albums/` |
| 改配置 | 编辑 `src/data/siteConfig.ts` |
| 改导航 | 编辑 `src/data/navigation.ts` |
| 改侧栏 | 编辑 `src/data/sidebarLayoutConfig.ts` |
| 换头像 | 替换 `public/assets/avatar.webp` |
| 换壁纸 | 替换桌面端/移动端banner图片 |

---

## 🔗 链接

- 正式站：`https://emilia5200.github.io`
- 原主题：Mizuki v9.0 (Apache-2.0)
