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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:version-5.3.2_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.2_v2.1.3-ls497
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.2-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1-version-5.3.2_v1.2.20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1-5.3.2_v1.2.20-ls152
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-version-5.3.2_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.2_v2.1.3-ls497
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-version-5.3.2_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.2_v2.1.3-ls497
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.2-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.2-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1-version-5.3.2_v1.2.20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.10.5-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.10.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-989ca5e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2.1.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:platform-2.1.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-4240955
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-dce8e21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-989ca5e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2.1.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:platform-2.1.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-4240955
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-dce8e21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-989ca5e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:platform-2.1.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-4240955
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-dce8e21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-2b27126
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-506d6f4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-4e1cb00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-fffcc45
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-25311d7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-949891d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-ca36f2d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:1.23.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-cd4a2d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-508f36e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-900dd33
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-7c02296
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:1.6.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-65faa82
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:1.19.12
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
