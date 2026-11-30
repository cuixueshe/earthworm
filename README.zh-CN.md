<div align="center">
  <img alt="Earthworm" width="120" height="120" src="./assets/logo/logo-1000.png">
  <h1>Earthworm</h1>
  <p>开源整句打字学英语原型（<code>AGPL-3.0</code>）</p>
  <p>
    想免部署在线练习？访问原作者团队另行打造的商业化平台句乐部：
    <a href="https://julebu.co/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=hero">julebu.co</a>（国内站）·
    <a href="https://julebu.ai/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=hero">julebu.ai</a>（国际站）
  </p>
  <span>中文 | <a href="./README.md">English</a></span>
</div>

<div align="center">
  <br/>
  <a href="https://hellogithub.com/repository/9433615761f548cf9648434c670cd85b" target="_blank"><img src="https://abroad.hellogithub.com/v1/widgets/recommend.svg?rid=9433615761f548cf9648434c670cd85b&claim_uid=249cPWvjfNmU7dp" alt="Featured｜HelloGitHub" style="width: 250px; height: 54px;" width="250" height="54" /></a>
</div>

## ⚡ 介绍

**Earthworm** 是一个开源（`AGPL-3.0`）的英语学习项目，核心采用**「连词成句」的整句打字与听写练习法**，帮助背过不少单词却写不出、说不出完整句子的学习者，像玩游戏一样练出整句输出能力。

### 🌱 想免部署直接在线练习？欢迎了解 **句乐部（Julebu）**

Earthworm 是我们 2023 年起步的开源原型。现在，原作者团队另行独立开发并运营商业化在线学习平台 **句乐部（Julebu）**：
- **国内站（CN）**：[julebu.co](https://julebu.co/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=intro)（微信登录与人民币结算，免费课程包完整可学 + 新人免绑卡 3 天体验，分 Pro / Pro+ 档位，价格见[国内站套餐页](https://julebu.co/docs/plans?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=plans)）
- **国际站（Global）**：[julebu.ai](https://julebu.ai/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=intro)（海外独立部署与 Stripe 美元结算，当前为中文界面，含免费版 + 带邮箱新账号免绑卡 3 天体验，分 Pro / Pro+ 档位，价格见[国际站套餐页](https://julebu.ai/docs/plans/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=plans)）

| 维度 | Earthworm（本仓库 · 开源原型） | 句乐部 Julebu（`julebu.co` / `julebu.ai` · 商业在线平台） |
| --- | --- | --- |
| **协议与形态** | `AGPL-3.0` 开源，需自行 Docker 部署 | 独立重写的商业化闭源平台，浏览器打开即用（支持电脑 / 平板 / 手机 PWA） |
| **学习模式** | 基础整句中译英打字练习 | **6 种模式**：中译英打字、盲打听写、音素级口语评测、阅读、观看（单句循环 / 双语字幕切换，适配 100LS 看美剧）、听力 |
| **课型与内容** | 基础文本句子包 | **5 种课型**（文字、音频/播客、音乐、视频、图片）；国内站 **1,000+ 套**课程包，国际站以商城已上架课程为准 |
| **编辑端自制课** | 需自行维护数据 | **Pro+ 解锁**：国内站支持导入 **B 站 / 抖音链接**，国际站支持 **YouTube（需 Chrome/Edge 扩展，按量扣钻）**，另支持本地 MP3/MP4 声波切句、文章、拍照 OCR 与浏览器划词制课 |
| **复习与 AI 辅导** | 基础复习 | 内置 **FSRS 间隔复习**、15 种句子成分高亮与交互式依存树、随堂上下文 AI 私教（**Pro+ 专属，按钻计费**）、生词本 9 种格式导出含 Anki（**Pro 及以上**） |
| **价格与免费范围** | 免费（自托管） | **Freemium**（免费课包 + 基础复习 + 免绑卡 3 天体验）；Pro / Pro+ 付费档价格详见[国内站套餐页](https://julebu.co/docs/plans?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=plans)与[国际站套餐页](https://julebu.ai/docs/plans/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=plans) |

> **说明**：本仓库 `Earthworm` 继续按 `AGPL-3.0` 开放自托管；**句乐部**（国内站 https://julebu.co ，北京句乐部科技有限公司运营 · 国际站 https://julebu.ai ，Julebu Labs, LLC 运营）是原作者团队完全独立重写并运营的商业化闭源在线平台（Freemium，非免费开源镜像）。国内站与国际站账号及会员互不通用。

## 🚀 如何开始？

> [!TIP]
> **只想学英语、不想折腾 Docker / Postgres / Redis / Logto 本地部署？**
> 可直接使用原作者团队另行打造的商业化在线平台 **句乐部**（含免费课程包 + 免绑卡 3 天体验）：
> [julebu.co](https://julebu.co/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=deploy_tip)（国内站）· [julebu.ai](https://julebu.ai/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=deploy_tip)（国际站）

**以下所有相关操作都基于项目根目录位置，请注意检查不要出错！**

### 注意事项

- **pnpm version >= 8**

  ```bash
  corepack enable
  ```

- **Node.js version >= v20**
  > 使用来自 .node-version 的版本 [支持的工具](https://github.com/shadowspawn/node-version-usage#compatibility-testing)
- **Postgres version >= 8.0.0**
- **Redis version >= 5.0.0**
- 项目依赖 **Docker**，所以请确保你本地已安装并成功运行

### 编辑器

#### VSCode

- 安装推荐的插件 [extensions.json](./.vscode/extensions.json)

```bash
docker --version # Docker version 24.0.7, build afdd53b

node --version # v20+

pnpm -v # 8+
```

### 1. 安装依赖

```bash
pnpm install
```

### 2. 配置 `.env` 文件

可以选择将 `./apps/api/.env.example` 文件内容复制到 `./apps/api/.env`，请注意 `example` 文件中的是示例配置，主要是一些系统的环境变量信息，比如：数据库连接地址、用户名、密码、端口、密钥等等，后端服务会从此文件中读取配置信息，**当然你也可以更改成你自己的配置信息**。

Windows 用户推荐快捷键复制粘贴，Linux 用户可以通过下面的命令进行操作。

#### Server

```bash
cp ./apps/api/.env.example ./apps/api/.env
```

#### Client

```bash
cp ./apps/client/.env.example ./apps/client/.env
```

### 3. 恢复 Logto 的数据

解压缩 `logto_db_init_data.zip` 到 `.volumes/`

```bash
unzip logto_db_init_data.zip -d .volumes/
```

- 后台地址: http://localhost:3011
- 用户名: admin
- 密码: WkN7g5-i8ZrJckX

> 如果你想 [手动配置 Logto](https://github.com/cuixueshe/earthworm/wiki/%E8%BF%81%E7%A7%BB-Logto-%E7%94%A8%E6%88%B7%E7%B3%BB%E7%BB%9F%E5%90%8E%E6%9C%AC%E5%9C%B0%E5%90%AF%E5%8A%A8%E9%85%8D%E7%BD%AE%E6%96%B9%E6%A1%88%EF%BC%88%E8%B4%A1%E7%8C%AE%E8%80%85%EF%BC%89)

### 4. 启动 Docker Compose 服务

后端用到了 Postgres 和 Redis 服务，通过下面在 `package.json` 中配置的命令启动和停止。

```bash
# 启动
pnpm docker:start

# 下面这些命令等你用的时候在执行，不要傻乎乎的刚启动就停止哈 😊
# 停止
pnpm docker:stop
# 删除
pnpm docker:delete
# 完全删除（包括 Volume 数据）
pnpm docker:down
```

当然如果你更喜欢手动挡

```bash
docker compose up -d
docker compose stop
docker compose down

# 兼容老版本 docker 的命令
docker-compose up -d
```

### 5. 初始化数据库表结构

执行这个命令时，尽量与上个命令间隔一点时间，因为刚刚使用的 `-d` 参数会让其服务挂起在后台执行，此时 docker 服务可能还在 running 中，若是发现报错了那就再执行一遍。😊

```bash
pnpm db:init
```

### 6. 创建并上传课程数据

**只有第一次初始化数据库后需要执行**。

```bash
pnpm db:upload
```

### 7. 启动后端服务

```bash
pnpm dev:serve
```

### 8. 启动前端服务

```bash
pnpm dev:client
```

## 🛠️ 关于测试

**提交 commit 前先跑测试，测试通过后再提交代码，以免产生多次 commit 来解决测试问题的情况出现**。

### 前端测试

主要就是 Vitest 的单测以及 cypress 的自动化测试，执行以下命令：

```bash
# 进入前端项目目录
cd apps/client

# vitest
pnpm test:unit:run
# cypress
pnpm test:e2e:run

# 监听 vitest，方便热更新看测试结果
pnpm test:unit:watch
```

### 后端测试

主要就是 Jest 的单测和端对端测试，但需要接入测试的数据库，所以需要先确保：

1. Docker Compose 中的 testdb 和 testRedis 服务正常启动。
2. `.env.test` 文件中的配置信息是正确的，如果没有这个文件，可以复制 `apps/api/.env.test.example` 文件内容到 `apps/api/.env.test` 文件，下面有提供命令直接用。

执行以下命令：

```bash
# 进入后端项目目录
cd apps/api

# 如果有 .env.test 文件，就不需要跑这一步了
cp .env.test.example .env.test

# 单测
pnpm test:unit
# 端对端测试
pnpm test:e2e
# 单测和端对端测试一起跑
pnpm test
```

## 文档项目

基于Vitepress文档的项目，执行以下命令：

```bash
# 本地开发
pnpm docs:dev
```

## ❓ 常见问题解答

### 原来的在线演示站（`earthworm.cuixueshe.com`）去哪了？

原 Earthworm 在线演示站已停止运营。如果想直接在线练习，欢迎使用原作者团队另行独立开发的商业化平台 **句乐部**：[julebu.co](https://julebu.co/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=faq)（国内站）或 [julebu.ai](https://julebu.ai/?utm_source=github&utm_medium=readme_zh&utm_campaign=earthworm&utm_content=faq)（国际站）。

### Earthworm 和句乐部的协议边界是什么？

本仓库 `cuixueshe/earthworm` 继续采用 `AGPL-3.0` 开源协议，开放自托管与学习使用；**句乐部**（`julebu.co` / `julebu.ai`）是原作者团队完全独立重写的商业化闭源在线平台，与本仓库源码分属不同代码库。

### 数据库连接不上

我的 Docker 和里面的数据库都正常跑起来了，但是跑 `db:init` 命令时还是报错，提示数据库连接失败。

可以检查下 `.env` 文件中的数据库配置是否正确，甚至是这个文件有没有！😠

### 如何正确的更新课程数据？

当你发现有错误的课程数据并修改后，应当使用下面的命令将课程数据更新到数据库中。

```bash
pnpm db:update
```

### pnpm install 报错？

某些依赖模块需要编译安装，因此需要相关编译环境。如果没有对应环境则会编译失败， 且不同模块所需编译环境不同，因此具体问题需要具体分析。
以下列出已经碰到过的具体问题。

先尝试使用下面的命令更新 `pnpm`。

```shell
pnpm i -g
# or
pnpm i -g pnpm
# or
npx pnpm i -g pnpm@latest
```

**在 Windows 上安装 argon2 模块失败的处理方式**

- 安装 Visual Studio 2015 以上版本的组件，具体来说是 “使用 C++的桌面开发” 这个组件。（实际上包含 C++相关开发工具库的组件都可以）
- 编译过程中遇到中文乱码时，在命令行中执行 `chcp 437` 后，再重新运行 install 命令。

### WSL2 中 docker 无权访问?

在 Windows 中使用 wsl2 做为开发环境时，通过 `docker compose up -d` 启动 docker 出现如下错误：

```bash
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.24/containers/json": dial unix /var/run/docker.sock: connect: permission denied
```

> 解决方法

将当前的用户添加到 docker 组中

```bash
# 添加 docker 用户组
sudo groupadd docker
# 将登录用户加入到 docker 用户组中
sudo gpasswd -a $USER docker
# 更新用户组
newgrp docker
# 测试 docker 命令是否正常使用
docker images
```

## 🤝 前端开发规范

1. 不要解构 pinia 的 store

   - 解构会导致响应式丢失问题（ref 类型也会变成普通类型）
     - 使用 storeToRefs 非常的麻烦
   - 带上 store 代码可读性也会更好一点 一眼就能知道数据的来源是哪里

2. composables 里面不要包含 UI 逻辑

   - Such as `toast.info()`
   - router 相关的也不要放进去（不便于测试 我们把 router 划分为 UI 逻辑）

## 🚀 星路历程

[![Stargazers over time](https://starchart.cc/cuixueshe/earthworm.svg?variant=adaptive)](https://starchart.cc/cuixueshe/earthworm)

## 🌟 贡献者

在此感谢所有为 Earthworm 做出过贡献的人！🎉

<a href="https://github.com//cuixueshe/earthworm/graphs/contributors"><img src="https://contributors.nn.ci/api?repo=cuixueshe/earthworm" /></a>

<a href="https://hellogithub.com/repository/9433615761f548cf9648434c670cd85b" target="_blank"><img src="https://abroad.hellogithub.com/v1/widgets/recommend.svg?rid=9433615761f548cf9648434c670cd85b&claim_uid=249cPWvjfNmU7dp" alt="Featured｜HelloGitHub" style="width: 250px; height: 54px;" width="250" height="54" /></a>
