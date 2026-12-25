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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.2-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:5.3.2_v2.1.3-ls496
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1-version-5.3.2_v1.2.20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1-5.3.2_v1.2.20-ls151
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.2-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-5.3.2-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-version-5.3.2_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-5.3.2_v2.1.3-ls496
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1-version-5.3.2_v1.2.20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:arm64v8-libtorrentv1-5.3.2_v1.2.20-ls151
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-version-5.3.2_v2.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/qbittorrent:amd64-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:1.31.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:1-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:1.31.1-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:stable
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.4-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.4-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.4-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-65faa82
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-a4c7110
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-6bc7aeb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-6bc7aeb-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-25-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-6bc7aeb-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-25-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-7c02296
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-8cc1a57
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-b75b8b3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-8be2924
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-d74c16d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-3131034
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-e7a5e0f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-764fb9e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-76e872c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-b24c767
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-924cd62
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-2099c45
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-52b8a26
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-b773a49
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-b4b74d9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:sha-965ab77
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:2026-12-25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:sha-fa1ac45
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:sha-d31e359
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:2026-12-24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:sha-f73b3ea
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-next:sha-4a8314d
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
