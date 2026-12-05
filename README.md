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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-lithium
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25.0.5.1_2-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25.0.5.1_2-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21.0.13.1_2-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21.0.13.1_2-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17.0.21.1_2-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17.0.21.1_2-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9-jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9-jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9-jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:3.25.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.5-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.5-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.9-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.9-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.9-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.9-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.9-alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.9-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4.9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.4-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-06d5623
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-06
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-76615cd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-bf235a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:1.20.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-bf554af
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-e4a067e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-68929c1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-b55801e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-df57de9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-9f22872
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6668232
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-cbbad80
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-61540d0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-4101491
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-e0bbf23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-acdd122
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-a9cf5bf
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-aa44cad
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:1.33.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-da82f18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-d808034
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-4fe506c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-9b9eeaa
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-788f192
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-fd834a3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-f94aa3e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-07eabd4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-3ed142c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-d8148e0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-f94aa3e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-07eabd4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-3ed142c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-d8148e0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-83f986c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:1.19.11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:sha-6fb39be
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-53e16eb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:2026-12-05
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:sha-06da410
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-6357a11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:latest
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
