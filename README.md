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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:rhel-ubi9-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.594-rhel-ubi9-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:rhel-ubi9-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.594-rhel-ubi9-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:slim-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.594-slim-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.2-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.2-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.10-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.10-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261206
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:17-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11.0.33.1_1-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11.0.33.1_1-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk25-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk25-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk21-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk21-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk17-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk17-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9-jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:lts-oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:lts-oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:lts
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:innovation-oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:innovation-oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:innovation
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7.4.1-oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7.4.1-oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7.4.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7.4-oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7.4-oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7-oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7-oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9.7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9-oraclelinux9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mysql:9-oracle
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:7-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.3-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-99ca43a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-09
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-55e7bd6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-a0c887f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-e0abbf7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-7c73a9b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-8b246e9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-6ff901e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-f15a084
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-97b605c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-e896102
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-4e3919a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-86efb00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-27110cd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-98cd2ec
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6e47064
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-b9334e7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-8d7b6fd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-059f9a8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-0c3db01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-5e33c97
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-2b08fc9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-6941acb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-5e33c97
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-2b08fc9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-6941acb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-5e33c97
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-2b08fc9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-6941acb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-3f28504
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-066adbe
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-fbfd7dc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-fbfd7dc-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-07-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-fbfd7dc-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-07-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:sha-5b739fb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:2026-12-07
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:latest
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
