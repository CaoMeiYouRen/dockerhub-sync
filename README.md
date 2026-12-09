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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1.25.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1.25.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:krypton-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:slim-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-slim-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15.3-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-slim-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-slim-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.15-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8-jdk
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:27.0.1.1_4-jre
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:alpine3.22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/redis:8.8.6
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.4-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-bb49ef1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-b8c763f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-1e10d82
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-09
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-5f3e0c9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-e969894
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-67e2e22
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-2c8eb6d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-383e295
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-f80b734
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-ad4a791
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-9d40e35
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-96ed9e1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-b7ac5e3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-b7bd758
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-64422e4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-ef8bfc5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-e46d686
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-1d626e8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-09
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-5e33c97
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-1d626e8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-09
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-5e33c97
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-1d626e8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-09
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-5e33c97
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6339eb6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-09
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-768edc7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-86efb00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-08
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-27110cd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-98cd2ec
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6e47064
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-b9334e7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-8d7b6fd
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
