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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-debian-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-debian-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-pc-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-pc-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-pc-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-ca72e16-debian-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-pc-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.21-debian-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1.27.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1.27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1.27.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1.27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-1.27.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-1.27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-1.27.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261225-alpine3.25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261225-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261225-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261225-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261225-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261225
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-310f35e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-30
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-5ae19e4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-190b29d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-00a2748
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-0c65b24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-6239fe6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-d56004a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-34fba47
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-310f35e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-30
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-5ae19e4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-190b29d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-00a2748
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-0c65b24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-6239fe6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-d56004a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-34fba47
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-310f35e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-30
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-5ae19e4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-190b29d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-00a2748
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-0c65b24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-6239fe6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-d56004a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-34fba47
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-9cbec01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-30
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-961eff1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-b997572
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-6d8641a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-01d6826
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-2007ffe
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-200c598
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-61433e2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-c5601f6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-921e994
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-5932ace
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-b0b2612
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-29
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-11848a1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-6bc7aeb
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-6bc7aeb-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-6bc7aeb-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-28-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-28-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-8f86615
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-8f86615
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-2026-12-28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-latest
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
