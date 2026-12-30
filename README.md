<div align="center">
  <img alt="Earthworm" width="120" height="120" src="./assets/logo/logo-1000.png">
  <h1>Earthworm</h1>
  <p>Open-source English whole-sentence typing prototype (<code>AGPL-3.0</code>)</p>
  <p>
    Looking for a hosted product by the same team? Visit Julebu (Chinese UI · for Chinese-speaking learners):
    <a href="https://julebu.co/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=hero">julebu.co</a> (China) ·
    <a href="https://julebu.ai/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=hero">julebu.ai</a> (Global)
  </p>
  <span>English | <a href="./README.zh-CN.md">中文</a></span>
</div>

<div align="center">
  <br/>
  <a href="https://hellogithub.com/repository/9433615761f548cf9648434c670cd85b" target="_blank"><img src="https://abroad.hellogithub.com/v1/widgets/recommend.svg?rid=9433615761f548cf9648434c670cd85b&claim_uid=249cPWvjfNmU7dp" alt="Featured｜HelloGitHub" style="width: 250px; height: 54px;" width="250" height="54" /></a>
</div>

## ⚡ Introduction

**Earthworm** is an open-source (`AGPL-3.0`) English-learning web app built around **active whole-sentence typing and dictation**—helping learners who recognize isolated words finally build and output complete English sentences like playing a game.

### 🌱 Looking for a hosted platform without self-hosting? Meet **Julebu (句乐部)**

Earthworm is the open-source (`AGPL-3.0`, 11k+ Stars) typing prototype I started on a Bilibili livestream in 2023. Over the past two years, our team independently rewrote **Julebu (句乐部)** from scratch as a full-featured commercial platform (**800,000+ registered learners, 45M+ completed sentence drills**, proprietary software copyright)—turning basic desktop sentence typing into an addictive **listening, speaking, reading & writing loop with AI coaching** (both sites currently provide a Chinese UI for Chinese-speaking learners):

| Evolution Dimension | Earthworm (This Repo · 2023 Open-Source Prototype) | Julebu (`julebu.co` / `julebu.ai` · Full Commercial Platform) |
| --- | --- | --- |
| **1. 5 Course Modalities & Listening/Writing Loop** | Desktop plain-text translation typing | **Text, Audio/Podcasts, Music, Video & Visual Vocab** across **6 modes**: word → chunk → full-sentence scaffolding, **15 syntactic highlights + dependency trees**, dictation, hands-free **blind → 0.7x slow → subtitle** connected-speech listening, and **100LS video mode** (single-sentence loop & hard-subtitle masking) |
| **2. Phoneme-Level Speaking Mode & AI Coach** | Text answer check only | **Dedicated Speaking Mode with word & phoneme-level AI pronunciation scoring** (supports Chinese-prompt speaking, blind recall & scenario dialogue drills; free daily quota: Free 5 / Pro 100 / Trial 200 / Pro+ & Lifetime 1,000 evals/day, zero diamonds consumed) + in-context **AI tutor** (**Pro+**, diamond-billed) + desktop **AI Agent personal coach** integration |
| **3. Ready-Made Catalog + Custom Course Editor** | Basic sample packs, manual DB setup | **3-min free vocabulary & tense diagnostics** + **1,000+ course packs** on CN (`julebu.co`) / **260+ live packs** on Global (`julebu.ai`); **Pro+ Editor** turns textbook photos (OCR), articles, local MP3/MP4 (waveform slicing), **Bilibili/Douyin** (CN) or **YouTube** (Global extension) into gamified drills (**your custom courses remain playable even if subscription expires**) |
| **4. Rhythm-Game Flow, Multiplayer PK & FSRS Memory** | Basic single-player repetition | Mechanical rhythm audio, combo streaks, **C–SSS clear ranks**, study groups & **real-time multiplayer PK**; built-in **FSRS spaced repetition**, mistake book & **unlimited free vocabulary book** (9 export formats incl. Anki on Pro+) |
| **5. Zero-Deploy Desktop / Mobile / Tablet Sync** | Self-hosted Docker + Postgres + Redis + Logto | Instant browser / PWA access; physical keyboard on desktop + built-in **dedicated English soft keyboard** on mobile/tablet (up to **4 concurrent devices** synced) |
| **6. Free Tier & Transparent Standard Pricing** | Free self-hosted (`AGPL-3.0`) | **No-login web trial** + **100% free full access to free course packs** + first 2 lessons free on member packs + **no-card 3-day Pro+ trial**; **CN (`julebu.co`)**: Pro ¥25/mo · ¥228/yr, Pro+ ¥45/mo · ¥399/yr (Lifetime ¥1,999); **Global (`julebu.ai`, USD via Stripe)**: Pro $7.99/mo · $59.99/yr, Pro+ $14.99/mo · $109.99/yr — see [CN Plans](https://julebu.co/docs/plans/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=plans) · [Global Plans](https://julebu.ai/docs/plans/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=plans) |

> **Clarification:** Earthworm (`cuixueshe/earthworm`) remains open-source under `AGPL-3.0` for self-hosting and code study. **Julebu** (China: [julebu.co](https://julebu.co/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=intro), operated by 北京句乐部科技有限公司 · Global: [julebu.ai](https://julebu.ai/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=intro), operated by Julebu Labs, LLC) is an independently rewritten proprietary commercial platform built by the original creator and team—not a free open-source mirror. Accounts and subscriptions on `julebu.co` and `julebu.ai` are separate.

## 🚀 How To Start?

> [!TIP]
> **Just want to practice English without setting up Docker, Postgres, Redis, and Logto?**
> Try **Julebu** (a separate commercial platform built by our team; Chinese interface, free courses + no-card 3-day trial):
> [julebu.co](https://julebu.co/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=deploy_tip) (China) · [julebu.ai](https://julebu.ai/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=deploy_tip) (Global)

**The mentioned operations below are based on the root directory of the current project, please be attentive to ensure there are no errors!**

### Requirements

- **pnpm version >= 8**

  ```bash
  corepack enable
  ```

- **Node.js version >= v20**
  > Use the version from .node-version. [Supported tools](https://github.com/shadowspawn/node-version-usage#compatibility-testing)
- **Postgres version >= 14.0.0**
- **Redis version >= 5.0.0**
- **Docker**. please make sure it is installed and running successfully on your local machine.

```bash
docker --version # Docker version 24.0.7, build afdd53b

node --version # v20+

pnpm -v # 8+
```

### Editor

#### VSCode

- Install the recommended extensions [extensions.json](./.vscode/extensions.json)

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Configure the `.env` File

You can choose to copy the contents of `./apps/api/.env.example` to`./apps/api/.env`. note that the' example' file contains sample configuration. the main storage system's environment variable information, such as database connection address, user name, password, port, key, etc. the back-end service will read the configuration from this file, **of course you can also change it to your own configuration information**.

Windows users recommend shortcut keys to copy and paste, Linux users can operate through the following command.

#### Server

```bash
cp ./apps/api/.env.example ./apps/api/.env
```

#### Client

```bash
cp ./apps/client/.env.example ./apps/client/.env
```

### 3. Restore Data Of Logto

Uncompress `logto_db_init_data.zip` to `.volumes/`

```bash
unzip logto_db_init_data.zip -d .volumes/
```

- Admin URL: http://localhost:3011
- Username: admin
- Password: WkN7g5-i8ZrJckX

> if you want to [Manual Configuration Logto](https://github.com/cuixueshe/earthworm/wiki/%E8%BF%81%E7%A7%BB-Logto-%E7%94%A8%E6%88%B7%E7%B3%BB%E7%BB%9F%E5%90%8E%E6%9C%AC%E5%9C%B0%E5%90%AF%E5%8A%A8%E9%85%8D%E7%BD%AE%E6%96%B9%E6%A1%88%EF%BC%88%E8%B4%A1%E7%8C%AE%E8%80%85%EF%BC%89)

### 4. Start Docker Compose Service

The backend relies on Postgres and Redis services. Start and stop these services using the commands configured in `package.json` below.

```bash
# start
pnpm docker:start

# When needed, execute the following command
# stop
pnpm docker:stop
# delete
pnpm docker:delete
# Complete deletion (including Volume data)
pnpm docker:down
```

If you prefer manual, you can use the commands below.

```bash
docker compose up -d
docker compose stop
docker compose down

# commands compatible with older versions of Docker
docker-compose up -d
```

### 5. Initialize Database Schema

When executing this command, try to keep a little time from the previous command, because the `-d` parameter just used will suspend its service execution in the background. At this time, the docker service may still be running. If an error is found, execute it again.

```bash
pnpm db:init
```

### 6. Create and Upload Course Data

**Only Execute This During the Initial Database Initialization**.

```bash
pnpm db:upload
```

### 7. Start the Backend Service

```bash
pnpm dev:serve
```

### 8. Start the Frontend Service

```bash
pnpm dev:client
```

## 🛠️ About testing

**Run the test before submitting the commit, and submit the code after the test passes, so as to avoid multiple commits to solve the test problem**.

### Front-end Testing

The main is the single test of Vitest and the automated test of cypress, execute the following command:

```bash
# Enter the front-end project directory
cd apps/client

# vitest
pnpm test:unit:run
# cypress
pnpm test:e2e:run

# monitor vitest, convenient hot update to see test results
pnpm test:unit:watch
```

### Backend Testing

Mainly Jest single test and end-to-end test, but need to access the test database, so you need to ensure that:

1. testdb and testRedis services in Docker Compose started normally.
2. The configuration information in the `.env.test` file is correct. If there is no such file, you can copy the contents of the `apps/api/.env.test.example` file to the `apps/api/.env.test` file. The following command is provided to directly use.

Execute the following command:

```bash
# Enter Backend Project Directory
cd apps/api

# If you have an.env.test file, you don't need to run this step
cp .env.test.example .env.test

# Single test
pnpm test:unit
# End-to-end testing
pnpm test:e2e
# Single test and end-to-end test run together
pnpm test
```

## Docs Project

Project based on Vitepress documentation，execute the following command:

```bash
# Local Development
pnpm docs:dev
```

## ❓ FAQ

### Where did the old online demo site (`earthworm.cuixueshe.com`) go?

The old Earthworm demo site has been retired. If you prefer an online browser-based platform without self-hosting, visit **Julebu** (Chinese UI · for Chinese-speaking learners): [julebu.co](https://julebu.co/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=faq) (China) or [julebu.ai](https://julebu.ai/?utm_source=github&utm_medium=readme_en&utm_campaign=earthworm&utm_content=faq) (Global).

### What is the licensing boundary between Earthworm and Julebu?

This repository (`cuixueshe/earthworm`) is licensed under `AGPL-3.0` for self-hosting and open-source use. **Julebu** (`julebu.co` / `julebu.ai`) is an independently rewritten proprietary commercial platform operated by the original team, and is not covered by Earthworm's `AGPL-3.0` license.

### Database connection failed

My Docker and the database inside are running normally, but when I run the `db:init` command, I still report an error, indicating that the database connection failed.

You can check whether the database configuration in the `.env` file is correct, or even whether this file has it! 😠

### How To Correctly Update Course Data?

when you identify incorrect course data and make modifications, you should use the following command to update the course data in the database.

```bash
pnpm db:update
```

### pnpm Install Error?

Some dependencies require compilation during installation, necessitating the presence of relevant build environments.
If these environments are not available, the compilation process may fail. Additionally, different modules may require different build environments, so specific issues need to be analyzed individually.
Below are specific problems encountered along with their solutions.

First try the following command to update `pnpm`.

```shell
pnpm i -g
# or
pnpm i -g pnpm
# or
npx pnpm i -g pnpm@latest
```

**Error Installing the argon2 Module On Windows**

- Install Visual Studio 2015 or later, specifically the "Desktop development with C++" component. (In practice, any component containing C++ development tools and libraries will suffice.)
- If you encounter Chinese characters display issues during compilation, execute `chcp 437` in the command prompt, then rerun the install command.

### Docker Permission Denied in Docker?

When using WSL2 as a development environment in Windows, the following error occurs when starting Docker with `docker compose up -d` :

```bash
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.24/containers/json": dial unix /var/run/docker.sock: connect: permission denied
```

> Solution

Add the current user to the docker group

```bash
# Add docker user group
sudo groupadd docker
# Add the logged-in user to the docker user group
sudo gpasswd -a $USER docker
# Update user group
newgrp docker
# Test if docker command is working properly
docker images
```

## 🤝 Frontend Development Guideline

1. Do not Destructure Pinia store.

   - The readability will be better when using `store`
   - Destructuring can lead to reactivity loss and using `storeToRefs` is also quite cumbersome

2. Avoid including UI logic in composables.

   - Such as `toast.info()`
   - We categorize the router as UI logic, and for ease of testing, avoid including routerrelated logic in there

## 🚀 Star History

[![Stargazers over time](https://starchart.cc/cuixueshe/earthworm.svg?variant=adaptive)](https://starchart.cc/cuixueshe/earthworm)

## 🌟 Contributing

Thanks to everyone who has already contributed to Earthworm! 🎉

<a href="https://github.com//cuixueshe/earthworm/graphs/contributors"><img src="https://contributors.nn.ci/api?repo=cuixueshe/earthworm" /></a>
