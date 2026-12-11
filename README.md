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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/nginx-proxy-manager:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/nginx-proxy-manager:2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:jod-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:22.24.0-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:22.24-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:22-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-slim-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.11-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-slim-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-slim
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.26.12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:8u514-b01-jre
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk8-ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk8-ubi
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk11-ubi9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk11-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.4-jdk25-ubi10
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0.1-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-fpm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6-apache
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:php8.5-fpm-alpine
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-a1299a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-dd02919
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-a1299a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-dd02919
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-a1299a6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-dd02919
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-10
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-fedf06e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-2faa05f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-d90bb37
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-1fe46ae
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-189744e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-6b02857
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-92dbb62
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-07db500
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-8ec0c19
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-ce75fc6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-bc4c6e2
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
