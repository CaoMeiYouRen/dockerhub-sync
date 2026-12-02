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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:2.5.13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:next
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:2.5.13-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:2-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:next-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:2.5.13-rootless
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:2-rootless
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:rhel-ubi9-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-rhel-ubi9-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:rhel-ubi9-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-rhel-ubi9-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:slim-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-slim-jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:latest-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:slim-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:2.593-slim-jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/jenkins:alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/memos:canary
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-trixie-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-lithium
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-bookworm-slim
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/node:lts-alpine3.24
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-bookworm
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-alpine3.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-alpine3.23
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261127
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261122-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:tip-20261122
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.4-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27-trixie
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/golang:1.27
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21.0.13.1_2-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21.0.13.1_2-jre-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21.0.13.1_2-jdk-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21.0.13.1_2-jdk-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21-ubi10-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/eclipse-temurin:21-jre-ubi9-minimal
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk25
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk21
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk17
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-noble
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-lts-and-current-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-lts-and-current
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-25-and-27-resolute
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/gradle:jdk-25-and-27
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alpine:20261128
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0-php8.2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.5
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/wordpress:cli-3-php8.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-e2a6983
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-2e2258d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-4d0207f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-66e451b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-c45e291
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-9bd0262
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-954d023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-4ae18d3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-e2a6983
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-2e2258d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-4d0207f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-66e451b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-c45e291
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-9bd0262
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-954d023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-4ae18d3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-e2a6983
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-2e2258d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-4d0207f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-66e451b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-c45e291
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-9bd0262
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-954d023
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-4ae18d3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-8dedb74
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-03
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-e81d2e1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6d72cee
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-79878fe
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-87bc35b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-3cd30c9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-578cd28
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-c55c0b8
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-af5226b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-b32cdd4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-534988a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-14affb2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-5086bc1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-a1cc6f7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-3256636
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:1.1.4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-1da36b4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:2026-12-01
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-383edb9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-383edb9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-623d1be
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-2114774
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-8505a8e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-4aae041
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-2ee338c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-360d908
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-930efd4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-c6a5176
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-358021f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:1.32.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-5a94b6f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-8a5ee89
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-f83c59f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-6fa558a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-652d2e7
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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-8c238ef
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rsshub-never-die:sha-120220a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-03a7c33
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-d209aef
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-83f986c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-f44589e
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-cc4260f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-ec8babd
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:sha-10fbb48
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:2026-12-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:sha-81847a4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:2026-12-01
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
