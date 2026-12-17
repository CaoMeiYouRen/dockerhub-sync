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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:alpine-sts
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:lts
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:sts
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:2.45.6-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:2.45.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:2.45.6-linux-ppc64le-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/portainer-ce:2.45.6-linux-ppc64le
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/new-api:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/new-api:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/new-api:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1.25.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1.25.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:26.15.0-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:26.15-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:26.15-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:26-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:24.24.0-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:24.24.0-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:24.24-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:24.24-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:24-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:24-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:22.24.0-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:22.24.0-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:22.24-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jdk-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jre-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jdk-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17.0.21.1_2-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17.0.21.1_2-jre-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17.0.21.1_2-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17.0.21.1_2-jdk-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jre-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jre-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jdk-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk8-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk11-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk21-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk17-jammy
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:3.25.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3.18-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3.18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0.40-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0.40
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.2-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2-php8.2-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-php8.2-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-a9094ce
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-dd51c0e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-13cf59c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-a9094ce
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-dd51c0e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-13cf59c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-a9094ce
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-dd51c0e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-13cf59c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-0db9e06
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-a22109d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-fee2609
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-17
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-16d2a29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6df5d53
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-84a6065
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-ecadb71
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-17
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-330edf6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-17
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-c63c5d7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:1.35.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-e84e3e1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-6fa0a5a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-681b764
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-2329d67
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-51ba8d4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-ae42cbb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-16
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-88e4613
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-61c114f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-313a287
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-37c3901
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-000d62d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-ede9959
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-17
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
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
