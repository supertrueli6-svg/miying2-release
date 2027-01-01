# 觅影 2.0 · Docker 容器版

私有影音媒体库（Docker 部署）。本仓库是**用户部署源**：提供现成镜像（GitHub 容器镜像库 GHCR，直接拉取即可运行）与离线空包 zip 下载。

## 最新版本

- 主程序镜像（推荐）：`ghcr.io/supertrueli6-svg/miying2:latest`（当前 `2.1.46`；固定版本用 `ghcr.io/supertrueli6-svg/miying2:2.1.46`）
- 离线空包（备用）：[`miying2-empty-2.1.46.zip`](../../releases/latest)

> 短剧核心组件（短剧库）暂不在此提供，按需另行获取。

## 一键部署（直接拉镜像，无需构建）

在 NAS / Linux / macOS 的 SSH 终端里整段复制执行（需已装 Docker 与 `docker compose` 插件、`curl`）：

```bash
mkdir -p ~/miying2 && cd ~/miying2 \
  && curl -fL -o docker-compose.yml https://github.com/supertrueli6-svg/miying2-release/releases/latest/download/docker-compose.yml \
  && docker compose up -d
```

或者在 NAS 的 Compose 界面新建项目，直接粘贴：

```yaml
services:
  miying2:
    image: ghcr.io/supertrueli6-svg/miying2:latest
    container_name: miying2
    restart: unless-stopped
    environment:
      TZ: Asia/Shanghai
      MEDIA_DIRS: /media/library
      PUID: 1000
      PGID: 1000
      WEB_PUBLIC_PORT: "8788"
      LEGACY_EMBY_PUBLIC_PORT: "8789"
      DRAMA_EMBY_PUBLIC_PORT: "8790"
      SCRAPER_MODE: watch
      SCRAPER_AUTOSTART: "true"
      SCRAPER_AUTORESTART: "true"
    ports:
      - "8788:8787"   # 2.0 Web 界面 + 虚拟库
      - "8789:8788"   # 1.0 本地媒体库（Emby 协议）
      - "8790:8790"   # 短剧库（上传短剧核心组件后生效）
    volumes:
      - ./media:/media/library
      - ./config:/config
```

执行完检查：

```bash
docker compose ps        # 看到 miying2 状态 Up / running 即成功
docker compose logs --tail=50
```

- 启动后浏览器打开 `http://<NAS或服务器IP>:8788`，用 `admin / admin123` 登录，首次会弹出配置向导。
- 电影默认放 `~/miying2/media`（没有会自动创建）；想指向别的目录，在同目录新建 `.env` 写 `MEDIA_HOST_DIR=/你的/电影路径`。
- 8788 / 8789 / 8790 被占用时：在 `.env` 里改 `WEB_PUBLIC_PORT` / `LEGACY_EMBY_PUBLIC_PORT` / `DRAMA_EMBY_PUBLIC_PORT`（或直接改 compose 的 `ports` 左边）。

## 升级到最新镜像

```bash
cd ~/miying2
docker compose pull && docker compose up -d
```

`config/` 目录保留，授权、配置与媒体数据自动延续。想固定版本就把 `image:` 改成 `ghcr.io/supertrueli6-svg/miying2:2.1.46`。

## 拉不动镜像？用离线空包自行构建（备用）

如当前网络无法访问 `ghcr.io`：到 [Releases](../../releases/latest) 下载 `miying2-empty-2.1.46.zip`，解压后 `docker compose up -d --build`（首次构建 3~10 分钟）。

```bash
mkdir -p ~/miying2 && cd ~/miying2 \
  && curl -fL -o miying2-empty.zip https://github.com/supertrueli6-svg/miying2-release/releases/download/v2.1.46/miying2-empty-2.1.46.zip \
  && unzip -oq miying2-empty.zip \
  && cd miying2-empty \
  && docker compose up -d --build
```

- 系统没有 `unzip`：把上面 `unzip -oq miying2-empty.zip` 换成 `python3 -m zipfile -e miying2-empty.zip .`。

## 激活与短剧组件

1. 在「设置 → 授权与更新」查看本机部署码，把部署码发给作者获取 `license.lic`，上传激活。
2. 如需短剧库：向作者获取短剧核心组件 zip，在「设置 → 核心服务」上传组件（无需重启），再用支持 Emby 的播放器连接 `8790` 端口。

## 最近更新（2.1.46）

- 配置向导新增「网络代理」步骤：TMDB 访问代理 / Telegram 抓取代理 / 115 访问代理，均可选、留空直连；提示容器内不要写 127.0.0.1，代理装在 NAS 上要填宿主机/局域网 IP
- 配置向导新增「找片源」步骤：TG 频道源、聚影个人 API Key、GYING 站点账号密码、癫影登录邮箱密码，并写明获取入口
- 完成页检查清单增加「网络代理」「找片源」汇总；场景选「只用 1.0 本地库」时自动跳过 115 与找片源步骤

## 说明

- 本仓库镜像由 GitHub Actions 在发布 Release 时自动构建并推送：`ghcr.io/supertrueli6-svg/miying2:<版本>` 与 `:latest`。
- 空包与短剧核心组件版本相互独立；只有组件更新时才需要重新上传组件 zip。
- 本软件需要有效授权后使用。
