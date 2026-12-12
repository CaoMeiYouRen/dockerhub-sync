<h1 align="center">dockerhub-sync </h1>
<p>
  <img alt="Version" src="https://img.shields.io/badge/version-0.1.0-blue.svg?cacheSeconds=2592000" />
  <img src="https://img.shields.io/badge/node-%3E%3D16-blue.svg" />
  <a href="https://github.com/CaoMeiYouRen/dockerhub-sync#readme" target="_blank">
    <img alt="Documentation" src="https://img.shields.io/badge/documentation-yes-brightgreen.svg" />
  </a>
  <a href="https://github.com/CaoMeiYouRen/dockerhub-sync/graphs/commit-activity" target="_blank">
    <img alt="Maintenance" src="https://img.shields.io/badge/Maintained%3F-yes-green.svg" />
  </a>
  <a href="https://github.com/CaoMeiYouRen/dockerhub-sync/blob/master/LICENSE" target="_blank">
    <img alt="License: MIT" src="https://img.shields.io/github/license/CaoMeiYouRen/dockerhub-sync?color=yellow" />
  </a>
</p>


> 同步 dockerhub 的镜像到其他镜像源

## 当前同步版本

<!-- DOCKER_START -->
```
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:version-5.3.1_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.1_v2.1.3-ls493
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.1-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1-version-5.3.1_v1.2.20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1-5.3.1_v1.2.20-ls148
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-version-5.3.1_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.1_v2.1.3-ls493
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-version-5.3.1_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.1_v2.1.3-ls493
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.1-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.1-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1-version-5.3.1_v1.2.20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.67.0-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.67.0-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.67.0-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.67.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk8-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk8-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk11-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk11-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-lts-and-current-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-lts-and-current-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-25-and-27-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-25-and-27-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk27-corretto-al2023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk27-corretto
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.10-alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.10-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.2.13-alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.2.13-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.2-alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9.0.9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.3-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.4-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.3-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-2ea151e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-5462651
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-3a344e7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-d18aa2d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-34bd9fc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-87c57d4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-f99dc30
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-f9b6bee
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-be680e4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-3468081
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:1.21.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-fd14723
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-21ab05f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-c6e4e38
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-afb12b3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:1.34.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-b6ffdf9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-88ff52a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-5345c91
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-4986807
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-8850ee1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-989a9de
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-838a23c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-4976fd2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-1fd57d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:1.4.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:platform-1.4.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-4f75899
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-a1299a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-1fd57d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:1.4.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:platform-1.4.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-4f75899
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-a1299a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-1fd57d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:platform-1.4.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-4f75899
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-a1299a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-0ad59e8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:1.19.11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-4875fde
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-56d64c6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:2026-12-12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-1248d30
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:1.5.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-10f5116
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-8a011f9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-d7941cf
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:sha-bab6dd5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-sha-bab6dd5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-latest
```
<!-- DOCKER_END -->

## 🏠 主页

[https://github.com/CaoMeiYouRen/dockerhub-sync#readme](https://github.com/CaoMeiYouRen/dockerhub-sync#readme)


## 📦 依赖要求


- node >=16

## 🚀 安装

```sh
npm install
```

## 👨‍💻 使用

```sh
npm run start
```

## 🛠️ 开发

```sh
npm run dev
```

## 🔧 编译

```sh
npm run build
```

## 🔍 Lint

```sh
npm run lint
```

## 💾 Commit

```sh
npm run commit
```


## 👤 作者


**CaoMeiYouRen**

* Website: [https://blog.cmyr.ltd/](https://blog.cmyr.ltd/)

* GitHub: [@CaoMeiYouRen](https://github.com/CaoMeiYouRen)


## 🤝 贡献

欢迎 贡献、提问或提出新功能！<br />如有问题请查看 [issues page](https://github.com/CaoMeiYouRen/dockerhub-sync/issues). <br/>贡献或提出新功能可以查看[contributing guide](https://github.com/CaoMeiYouRen/dockerhub-sync/blob/master/CONTRIBUTING.md).

## 💰 支持

如果觉得这个项目有用的话请给一颗⭐️，非常感谢

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=CaoMeiYouRen/dockerhub-sync&type=Date)](https://star-history.com/#CaoMeiYouRen/dockerhub-sync&Date)

## 📝 License

Copyright © 2024 [CaoMeiYouRen](https://github.com/CaoMeiYouRen).<br />
This project is [MIT](https://github.com/CaoMeiYouRen/dockerhub-sync/blob/master/LICENSE) licensed.

***
_This README was generated with ❤️ by [cmyr-template-cli](https://github.com/CaoMeiYouRen/cmyr-template-cli)_
