# 觅影 2.0 · Docker 容器版

私有影音媒体库（Docker 部署）。本仓库是**用户交付包下载源**，只放客户部署需要的文件。

## 最新版本

- 主程序空包：`2.1.45`

到 [Releases](../../releases/latest) 下载：

| 文件 | 用途 |
| --- | --- |
| `miying2-empty-2.1.45.zip` | 空包主程序（必装，解压后 `docker compose up -d --build`） |

> 短剧核心组件（短剧库）暂不在此提供，按需另行获取。

## 一键部署

在 NAS / Linux / macOS 的 SSH 终端里，整段复制执行（需已装 Docker、`docker compose` 插件、`curl`、`unzip`）：

```bash
mkdir -p ~/miying2 && cd ~/miying2 \
  && curl -fL -o miying2-empty.zip https://github.com/supertrueli6-svg/miying2-release/releases/download/v2.1.45/miying2-empty-2.1.45.zip \
  && unzip -oq miying2-empty.zip \
  && cd miying2-empty \
  && sudo docker compose up -d --build
```

执行完检查：

```bash
docker compose ps        # 看到 miying2 状态 Up / running 即成功
docker compose logs --tail=50
```

- 第一次要构建镜像，刷屏 3~10 分钟属正常，别中途 Ctrl+C。
- 系统没有 `unzip`：把上面 `unzip -oq miying2-empty.zip` 换成 `python3 -m zipfile -e miying2-empty.zip .`。
- 电影默认放 `~/miying2/miying2-empty/media`（没有会自动创建）；想指向别的目录，在同目录新建 `.env` 写 `MEDIA_HOST_DIR=/你的/电影路径`。
- 启动后浏览器打开 `http://<NAS或服务器IP>:8788`，用 `admin / admin123` 登录，首次会弹出配置向导。

## 部署步骤（手动）

1. 下载并解压 `miying2-empty-2.1.45.zip`。
2. 按包内 `README.md` / `部署容器-超简版.md` 执行 `docker compose up -d --build`。
3. 浏览器打开 `http://<服务器或 NAS 的 IP>:8788`，用管理员账号登录。
4. 在「设置 → 授权与更新」查看本机部署码，把部署码发给作者获取 `license.lic`，上传激活。
5. 如需短剧库：向作者获取短剧核心组件 zip，在「设置 → 参数配置 → 短剧库」上传组件（无需重启），再用支持 Emby 的播放器连接 `8790` 端口。

## 说明

- 升级只要保留 `config/` 目录，授权、配置与媒体数据自动延续。
- 空包与短剧核心组件版本相互独立；只有组件更新时才需要重新上传组件 zip。
- 本软件需要有效授权后使用。
