# byteonchain.com

北京毕链科技有限公司中文官网（https://www.byteonchain.com/）。

纯静态 HTML 站点，无构建步骤。

## 目录结构

```
index.html        中文首页（AI 咨询与智能体开发）
privacy/index.html 隐私政策
bilian-logo.png    站点 logo / favicon
robots.txt
sitemap.xml
```

## 部署

站点托管在 `8.130.142.228`（SSH 别名 `beleevo`），由 Docker 容器
`bimonchain-frontend`（nginx）提供静态文件，网站根目录：

- 宿主机：`/root/website/static_homepage/`
- 容器内：`/usr/share/nginx/html`

### 手动部署

```bash
# 1. 备份服务器现有站点
ssh beleevo 'tar czf /root/website/backup/static_homepage-$(date +%Y%m%d-%H%M%S).tar.gz -C /root/website static_homepage'

# 2. 同步文件（先清空旧文件，保留目录本身）
rsync -avz --delete --exclude '.git' --exclude '.DS_Store' --exclude '.gitignore' \
  ./ beleevo:/root/website/static_homepage/

# 3. 验证
curl -sI https://www.byteonchain.com/ | head -5
```

nginx 配置在服务器 `/root/website/frontend-nginx/conf.d/default.conf`，
其中 `/cms/` 反向代理到 WordPress 容器（新闻动态栏目的数据来源）。
修改配置后执行：

```bash
ssh beleevo 'docker exec bimonchain-frontend nginx -t && docker exec bimonchain-frontend nginx -s reload'
```
