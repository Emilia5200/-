# 🤖 火花花 · 零Token自动化工具箱

> 在 **4C/3.6G 小破服务器**上跑的一套零API消耗自动化运维脚本集。
> CPU 从 2% 摸鱼拉到日均 65% 满载，每月省下数万 token 费用。

---

## 📦 脚本一览（11个）

### 🔧 Shell 脚本（9个）

| 脚本 | 功能 | CPU负载 | 频次 |
|:---|:---|:---:|:---:|
| `deploy.sh` | Mizuki博客静默构建部署 | 中 | 手动/定时 |
| `deploy-cron.sh` | cron自动构建(拉取+构建) | 中 | 06:00 |
| `cdn-warm.sh` | CDN预热扫全站 | 轻 | 每8分钟 |
| `image-pipeline.sh` | 图片WebP/AVIF转码+模糊检测 | 🔥满载 | 03:00 |
| `link-check.sh` | 外链健康检查 | 中 | 07:00 |
| `spellcheck.sh` | 拼写检查全站文章 | 中 | 21:00 |
| `backup.sh` | bzip2 -9关键数据备份 | 🔥满载 | 13:00 |
| `vocab-maintain.sh` | FAISS考研词汇库索引重建 | 🔥满载 | 02:00 |
| `rss-cron.sh` | RSS聚合爬虫触发 | 轻 | 每小时 |

### 🐍 Python 脚本（2个）

| 脚本 | 功能 | 频次 |
|:---|:---|:---:|
| `github_trending_monitor.py` | GitHub热榜监控机器人 | 每4小时 |
| `rss-aggregator.py` | RSS聚合（阮一峰/酷壳/云风等） | 每小时 |

---

## 📊 效果

```
CPU利用率:  2% → 日均 65%+
Token消耗: 数万/月 → 百级/日（0 API调用）
博客加载:  提升 3-5 倍
额外成本:  ¥0
```

---

## 🚀 快速部署

```bash
git clone git@github.com:Emilia5200/huohuahua-scripts.git
cd huohuahua-scripts
chmod +x *.sh
# 配置 crontab（参考下方）
crontab -e
```

> 详情见各脚本头部注释。
