# alpine-apk

构建**版本固定 + 安全补丁**的 Alpine APK，供任意以 Alpine 为基础的项目（镜像构建、CI、
嵌入式 rootfs 等）直接引用。

上游 Alpine 仓库里的包不保证满足需求（版本漂移、CVE 未 backport、ABI/so 版本变化），
这个仓库把这些包固定下来，以 `pkgrel=100` 重新打包，使用方可以用 `pkg=ver-r100` 精确安装。

## 包含的包

| 目录 | 版本 | 说明 |
| --- | --- | --- |
| `wolfssl/` | 5.9.4 | curl 的 TLS 后端，构建顺序上必须先于 curl |
| `curl/` | 8.23.0 | 依赖 wolfssl，`update-curl-ssl.sh` 会自动把 wolfssl 的版本拼成 `wolfssl-dev=<ver>-r100` |

> libxml2 不再由本仓库打包：Alpine 3.24-stable 的 2.13.9-r5 已包含所需的 2026 系列 CVE 修复
> （CVE-2026-0989/0990/0992/11979/1757 及 86137～86144），Dockerfile 直接固定官方版本。
> 注意：Alpine r5 未修复 CVE-2025-8732（`xmlcatalog` SGML 递归，CVSS 4.0 1.9 LOW），
> 镜像未安装 `xmlcatalog`/`xmllint`，暂接受；详见主仓库 Readme。

所有包 `pkgrel` 统一为 `100`，既能与官方仓库区分，也便于在 Dockerfile 中锁定版本。

## 快速开始

依赖：docker。编译全部在 `alpine` 容器内完成（自动 `apk add alpine-sdk`）。

```bash
./build-apk.sh              # 默认构建 wolfssl curl
./build-apk.sh curl         # 只构建指定包
./build-apk.sh 2>&1 | tee build.log

./check-apk.sh curl wolfssl  # 对照 stable / edge / 本地仓库 / 基础镜像已装版本
```

产物：

- `x86_64/*.apk` —— 构建结果（不入库，见 `.gitignore`）
- `x86_64/APKINDEX.tar.gz` —— 每次构建后用当前密钥重签
- `.abuild/` —— 首次运行自动生成的签名密钥与 `abuild.conf`（不入库）

构建脚本 `bin/build.sh` 在容器内执行，宿主机只负责挂载：
`docker run -it --rm -v ./:/root alpine /root/bin/build.sh <pkg...>`。

## 目录结构

```
.
├── bin/build.sh          # 容器内构建脚本：装 alpine-sdk、管理密钥、逐包 abuild、重签索引
├── build-apk.sh          # 宿主机入口
├── check-apk.sh          # 对照 stable / edge / 本地仓库 / 基础镜像的包版本
├── wolfssl/APKBUILD
├── curl/APKBUILD
├── update-curl-ssl.sh    # 从上游 aports 刷新 wolfssl + curl
└── .abuild/  x86_64/     # 本地生成物，均被忽略
```

## 更新上游

```bash
./update-curl-ssl.sh     # wolfssl → curl，按依赖顺序
```

脚本流程：

1. 通过 GitLab API 列出 `main/<pkg>` 下的文件并逐个下载到 `<pkg>.tmp/`
   （`ALPINE_GITLAB_API` / `ALPINE_GITLAB_RAW`）；
2. 修改 APKBUILD：`pkgrel=100`、固定依赖版本、调整 configure 开关；
3. 自检（APKBUILD 非空、`pkgrel=100`）；
4. 原子替换：原目录改名为 `<pkg>.bak`，`.tmp` 转正。

任一步失败都会清理 `.tmp` 并保留原目录，脚本可重复执行（幂等），重跑结果一致。

> 注意：`set -e` 在 `func || { ... }` 上下文中会失效，脚本内所有关键调用都显式写了
> `if ! func; then return 1; fi`，新增逻辑请保持同样风格。

## 签名

- 首次构建自动执行 `abuild-keygen -an` 生成 `.abuild/abuild.key{,.pub}`，并把公钥复制进构建容器的
  `/etc/apk/keys/`；
- 每次构建完成后用同一密钥重签 `x86_64/APKINDEX.tar.gz`；
- 密钥不入库。使用方需要 `.abuild/*.pub` 才能信任这些包，见下一节。

## 在其它项目中引用

产物就是一个普通的 Alpine 本地仓库（`x86_64/*.apk` + 重签过的 `APKINDEX.tar.gz`），
任何 Alpine 项目都能用，引入方式不限：

**1. 打包进镜像 / rootfs（离线）**

```dockerfile
FROM alpine:3.24

COPY x86_64 /usr/src/repo/x86_64
COPY .abuild/*.pub /etc/apk/keys/

RUN echo '/usr/src/repo/' >> /etc/apk/repositories && \
    apk add --no-cache wolfssl=5.9.4-r100 curl=8.23.0-r100
```

**2. 通过 HTTP 提供仓库**

```bash
python3 -m http.server -d . 8000        # 或任何静态文件服务
```

```dockerfile
RUN wget -qO /etc/apk/keys/abuild.key.pub http://host:8000/.abuild/abuild.key.pub && \
    echo 'http://host:8000/' >> /etc/apk/repositories && \
    apk add --no-cache curl=8.23.0-r100
```

**3. 作为源码仓库挂在项目里**（submodule / 子目录 / 构建前 `git clone` 均可），
构建时再把 `x86_64/` 与 `.abuild/*.pub` 拷入构建上下文。

注意：

- 版本号带 `-r100`，与官方仓库同版本号（如 `curl 8.23.0-r0`）共存时不会互相覆盖；
  建议始终写完整版本（`pkg=ver-r100`），避免 `apk upgrade` 漂移到上游包。
- `x86_64/`、`.abuild/` 不入库，**先在本仓库执行 `./build-apk.sh`** 才有可用的产物和公钥。
- 需要其它架构时，需同时调整 `bin/build.sh` 里写死的 `~/x86_64` 与 `abuild -a`/构建容器平台。

## 版本对照：判断上游是否已修 CVE

`check-apk.sh` 把同一个包在 **stable（Alpine 3.x）**、**edge**、**本地仓库**里的版本并排列出，
用来决定「固定到哪个版本的包」。每个通道只显示一行（main/community 取较高者），
版本仅来自 community 时标注 `(community)`。

还会列出**基础镜像**（默认取 `../Dockerfile.template` 里 builder 阶段的镜像，如 `alpine:3.24`，
可用 `BASE_IMAGE=<镜像:tag>` 覆盖）中该包**已安装**的版本——因为 `apk add <pkg>` 不会自动升级
已安装的包：仓库里已是新版、镜像自带旧版时，仍必须显式 pin 才会升级。

```bash
./check-apk.sh curl wolfssl zlib
```

国内网络下 `dl-cdn.alpinelinux.org` 常因 DNS 解析失败而 `apk update` 报错（脚本此时会明确报错
并提示镜像源，不再静默退出）。加 `-m` 改用 `mirrors.nju.edu.cn`，或用 `MIRRORS=<镜像站>` 指定：

```bash
./check-apk.sh -m curl wolfssl
MIRRORS=mirrors.aliyun.com ./check-apk.sh curl
```

```
Alpine 3.24.4（stable: v3.24 + edge）
基础镜像 = alpine:3.24（apk add 就执行在这个镜像上）
本地仓库 = /usr/src/repo（本仓库 ./build-apk.sh 产物）
==========================
curl
  8.23.0-r0                stable (v3.24)
  8.23.0-r0                edge
  8.23.0-r100              本地仓库
  -                        基础镜像 (alpine:3.24)
  => pinning local curl=8.23.0-r100
==========================
wolfssl
  5.9.4-r0 (community)     stable (v3.24)
  5.9.4-r0 (community)     edge
  5.9.4-r100               本地仓库
  -                        基础镜像 (alpine:3.24)
  => pinning local wolfssl=5.9.4-r100
==========================
zlib
  1.4-r0                   stable (v3.24)
  1.4-r0                   edge
  -                        本地仓库
  1.3.2-r1                 基础镜像 (alpine:3.24)
  => pinning stable zlib=1.4-r0（基础镜像只有 1.3.2-r1，不 pin 不会升级）
==========================
```

结论行先取「三个仓库通道的最高版本」，再与基础镜像已装版本比较，直接对应 Dockerfile 里要不要 pin：

| 结论 | 含义 |
| --- | --- |
| `=> 无需pinning` | 镜像里没装该包（`apk add` 会直接装 stable 最新版），或镜像自带的版本已不低于最高版 |
| `=> pinning stable <pkg>=<ver>` | 最高版在 stable，但镜像里是更旧的版本，不显式 pin 就不会升级（如 `zlib`） |
| `=> pinning edge <pkg>=<ver>` | 需固定到 edge 的版本（新版可能连带其它改动） |
| `=> pinning local <pkg>=<ver>` | 需固定到本地仓库的包（`pkgrel=100`，含 backport） |
| `=> 三处均未找到该包` | 包不在 stable/edge/本地仓库中，检查包名 |

比较的是**完整版本号（含 `-rN`）**，`pkgrel` 不忽略：`8.23.0-r100`（本地）> `8.23.0-r0`（stable/edge）。仅当版本号完全相同时才按 `stable > edge > local` 取。

`libxml2` 现在直接使用 stable 的 `2.13.9-r5`，不再有本地 `-r100` 包；
`pinning local` 仅用于 wolfssl/curl 这类本仓库重新打包的包。

`zlib` 则是 `pinning stable` 的情况：stable/edge 已经是 `1.4-r0`，但 `alpine:3.24` 基础镜像自带
`1.3.2-r1`，只写 `apk add zlib` 会保持旧版不升级，所以 Dockerfile 里保留 `zlib=~1.4-r0`
（同理 `musl-utils` / `libcrypto3` / `libssl3` 固定到 edge 版本才会真正升级）。

## 验证产物

```bash
# 直接检查产物元信息
for f in x86_64/*.apk; do tar -xzOf "$f" .PKGINFO | head -5; done
```

## 已知限制

- 只构建 `x86_64`（产物目录写死 `x86_64/`）。
- 构建容器固定用 `alpine`（latest）的默认仓库，与使用方的基础镜像版本解耦；
  上游 APKBUILD 结构或 configure 开关变化时需要人工跟进。
- 仓库不含 CI 工作流，构建需本地执行或自建流水线。

## License

[MIT](./LICENSE)
