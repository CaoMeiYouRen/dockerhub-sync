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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:latest-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11.18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12.16
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.12
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.10-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14.10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.14
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.13.18-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/python:3.16.0a2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-jdk-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:11-jdk-ubi10-minimal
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk27-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk27-ubi
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:9.9.3-jdk25-ubi10
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9.0.8-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9.0.8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9.0-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3.17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3.17
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0.38-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0.38
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/mongo:8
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-38a59c6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-1de3ce1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-9d1fe77
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-73a48d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-a6deb00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-962dd00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-92d094a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-72245fd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-9aa24bf
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-c568f88
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-8955427
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-8dedb74
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-e81d2e1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6d72cee
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-79878fe
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-87bc35b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-eeecff6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-04
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-27553a0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-592fd8d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-c68b0f8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-3b4ce3b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-cad6c03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-a50e910
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-37c408b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-f007de8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-e2a6983
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-2e2258d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-4d0207f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-66e451b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-c45e291
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-37c408b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-f007de8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-e2a6983
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-2e2258d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-4d0207f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-66e451b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-c45e291
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-37c408b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-f007de8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-e2a6983
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-2e2258d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-4d0207f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-66e451b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-c45e291
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-c435638
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-e3f1252
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-a1cc6f7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-3256636
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:1.1.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-b247c78
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-1.5.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-b247c78
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:1.5.1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-b6813db
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-b6813db
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-0a89de3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-d1738bd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-d1738bd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-623d1be
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-2114774
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-2ee338c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-360d908
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-bbc8cae
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-74ff51d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:sha-904f1ea
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hexo-cloudflare-counter:sha-bce8e11
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2.6.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-18d53e0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-18d53e0-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-02-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-18d53e0-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2.6.4-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-02-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2.6.4-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-2fd2d76
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-2fd2d76-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-2fd2d76-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2.6.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-4b88c24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-4b88c24-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-4b88c24-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2.6.3-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-d6e41c4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:1.5.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-03a7c33
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-d209aef
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-83f986c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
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
