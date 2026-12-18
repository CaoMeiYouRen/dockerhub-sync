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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.70.0-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.70.0-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.70.0-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.70.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:next
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:stable
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.7.4-f7b5fc4-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.7.4-f7b5fc4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.7.4-f7b5fc4-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.7.4-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.7.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.7.4-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-97fb172
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-97fb172-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-97fb172-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-97fb172-debian-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-debian-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-97fb172-pc-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.6.8-97fb172-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-lithium
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-bookworm-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-bookworm-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lithium
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:current-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28rc1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.28-rc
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/registry:3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.2-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.2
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5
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
