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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:base3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:base3-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a3-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16-rc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261212-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261212-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261212
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28-rc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jdk-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jdk-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:27.0.1.1_4-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:27.0.1.1_4-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:27-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:27-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:27-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25.0.5.1_2-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25.0.5.1_2-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:25-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk25-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk25-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk21-ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk21-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk21-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.3-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.3-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7.2.0-php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-ed786ac
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:2026-12-20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:1.9.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-c696aa1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-a6906b7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-168084d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-889973d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-2e86b89
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:1.22.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-d9d2b4e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-1838626
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2.0.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:platform-2.0.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-e5409d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-e7b296d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-f773b1f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-d9d2b4e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2.0.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:platform-2.0.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-e5409d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-e7b296d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-f773b1f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-d9d2b4e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-20
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-1838626
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:platform-2.0.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-e5409d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-e7b296d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-f773b1f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-2ccc11c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-8b42a2c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-1e57e2d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-ab6696c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-0a6ef3e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-2a47fe7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-bdef33a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-bdef33a-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-19-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-bdef33a-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-19-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-b0455ae
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-b0455ae-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-b0455ae-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-b62164c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-b62164c-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-b62164c-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-18-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-18-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-dc146b4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-ed5601b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-bb37003
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:2026-12-19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-fcbe12a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:2026-12-18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-afc94fa
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-c2e173d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-18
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
