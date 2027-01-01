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
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/uptime-kuma:push
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.71.0-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.71.0-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.71.0-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:v3.71.0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aio
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-ffmpeg
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/alist:main-aria2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/freshrss:edge-alpine
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/nginx-proxy-manager:2-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/nginx-proxy-manager:3-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:next
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-b91d27f-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-b91d27f-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-b91d27f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-b91d27f-debian-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-debian-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-b91d27f-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-b91d27f-pc-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:2.50.24-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.8.6-46e21c7-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.8.6-46e21c7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.8.6-46e21c7-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.8.6-debian
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.8.6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/n8n:3.8.6-pc
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:arm64v8-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:amd64-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/watchtower:i386-nightly
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-c9c1021
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2027-01-02
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-a4c9c40
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-42f9760
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-5489fa2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-b1fb7a7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-d4f9575
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-3fdc59b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/momei:sha-99396a3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-5daad86
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-2b26ea6
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-c9b3049
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-509b3ee
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:sha-6cc5852
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-auth:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-87699e1
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-cf60488
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-8e1c24b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:sha-26e1a76
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/afdian-linker:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-e2011e4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-77c4e67
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-46142fe
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/onebot-status-helper:sha-06aa3ab
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-3015f41
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-dee9440
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/sharp-cloud-uploader:sha-d4a1bef
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-287e03a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-791fc00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-0dd33be
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-b42a601
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-d90ef43
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-34c292f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-6ac1020
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox-full:sha-8e45a9f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-287e03a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-791fc00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-0dd33be
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-b42a601
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-d90ef43
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-34c292f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-6ac1020
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix-sandbox:sha-8e45a9f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-287e03a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-791fc00
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-0dd33be
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-b42a601
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-d90ef43
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-34c292f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-6ac1020
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/dependfix:sha-8e45a9f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-7bf1f06
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:1.19.13
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-5803921
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-9305f5a
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-fbb7607
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-impact-server:sha-daad15d
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:sha-545b6d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-sha-545b6d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:sha-b7fc486
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-sha-b7fc486
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/hono-template:bun-2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-d00f59f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:sha-6c1b9d2
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/caomei-todo:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-e796651
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-a39f6a0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-a39f6a0
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-22d98d9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:sha-05a9fb3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-05a9fb3
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/cookie-cloudflare:bun-sha-275cc1b
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-573b451
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-5b83f96
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:sha-4bba894
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/tinyfish-mcp:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-8deda3f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-8deda3f-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2027-01-01-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-8deda3f-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2027-01-01-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:latest-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-1f083d4
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-1f083d4-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-1f083d4-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-bafaa14
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-bafaa14-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-31-amd64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:sha-bafaa14-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/push-all-in-cloud:2026-12-31-arm64
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-da047e9
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:sha-3400aea
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/auto-backup-database:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:sha-731ca4c
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-image-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-012bb2f
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2027-01-01
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:latest
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-41008ec
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:2026-12-31
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/rss-resources-download:sha-878bfed
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:sha-2b54ae7
registry.cn-hangzhou.aliyuncs.com/caomeiyouren/vision-augment:2027-01-01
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
