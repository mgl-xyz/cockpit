# mGL Packages 自建 APT 软件源

mGL 自行构建和维护的开源软件包仓库。

**APT 地址：** https://mirrors.mgl.xyz/

本仓库不是 Ubuntu 或 Debian 的镜像站。这里只发布从上游正式源码独立构建、测试并签名的 .deb 软件包。

## 支持平台

- Ubuntu 24.04 LTS（Noble），amd64、arm64
- Ubuntu 26.04 LTS（Resolute），amd64、arm64

安装命令会自动识别 Ubuntu 发行版代号和系统架构，只接受当前仓库实际支持的版本及架构。

## 软件项目

| 项目 | 上游源码 | 构建策略 |
|---|---|---|
| Cockpit | https://github.com/cockpit-project/cockpit | 独立检查、构建、安装/升级测试和版本历史 |

后续可以增加 NUT 等自行打包的软件。每个项目有独立的构建 Workflow 和 GitHub Release 命名空间；统一发布器负责汇总所有项目的 .deb，生成 APT 索引。

## 配置软件源

下面是一套完整命令，自动识别系统版本，不需要手动选择 Noble 或 Resolute：

~~~bash
set -e

. /etc/os-release
CODENAME="${UBUNTU_CODENAME:-${VERSION_CODENAME:-}}"
ARCH="$(dpkg --print-architecture)"

case "$CODENAME" in
  noble|resolute) ;;
  *)
    echo "不支持的 Ubuntu 版本：${CODENAME:-unknown}" >&2
    exit 1
    ;;
esac

case "$ARCH" in
  amd64|arm64) ;;
  *)
    echo "不支持的系统架构：$ARCH" >&2
    exit 1
    ;;
esac

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://mirrors.mgl.xyz/mgl-archive-keyring.asc \
  -o /etc/apt/keyrings/mgl-archive-keyring.asc
sudo chmod 0644 /etc/apt/keyrings/mgl-archive-keyring.asc

sudo tee /etc/apt/sources.list.d/mgl-packages.sources >/dev/null <<EOF
Types: deb
URIs: https://mirrors.mgl.xyz/
Suites: $CODENAME
Components: main
Architectures: $ARCH
Signed-By: /etc/apt/keyrings/mgl-archive-keyring.asc
EOF

sudo apt update
~~~

自动识别结果：

- Ubuntu 24.04：使用 `noble`。
- Ubuntu 26.04：使用 `resolute`。

## 安装 Cockpit 与后续更新

首次安装：

~~~bash
sudo apt update
sudo apt install cockpit
~~~

**后续升级必须保留 mGL 软件源配置。** `/etc/apt/sources.list.d/mgl-packages.sources` 不要删除或禁用，否则 APT 将无法从 mGL 软件源获取后续 Cockpit 版本。日常更新执行：

~~~bash
sudo apt update
sudo apt upgrade
~~~

Ubuntu 官方软件源也应保持启用，它们继续提供系统依赖；mGL 软件源提供本仓库维护的 Cockpit 软件包。

### 从已有 Cockpit 版本迁移

通常不需要先卸载原有 Cockpit。先配置 mGL 软件源，再更新索引并检查候选版本：

~~~bash
sudo apt update
apt policy cockpit cockpit-ws cockpit-bridge cockpit-system
sudo apt install cockpit
~~~

确认候选版本来自 `https://mirrors.mgl.xyz/` 后，APT 会原位升级已安装的软件包。如果某个组件没有 mGL 源候选版本，不要先强制卸载；应先检查对应 Ubuntu 版本和架构是否已经发布该组件。

## 仓库设计

- 每个软件项目独立构建，不共享构建状态。
- 每个 Ubuntu Suite 独立构建和测试。
- 每天检查上游版本；没有新版本就跳过编译和发布。
- 新版本必须通过构建、软件包校验、安装和升级测试才会发布。
- 每个项目、每个 Suite 保留最近两个成功版本。
- 统一发布器汇总所有软件包，生成 noble/amd64、noble/arm64、resolute/amd64、resolute/arm64 独立索引，验证 Cockpit 核心组件存在后签名并部署。
- GPG 私钥和密码只保存在 GitHub Actions Secrets 中。

本仓库不替代 Ubuntu 系统依赖源，也不需要使用 trusted=yes 或关闭 APT 签名校验。

## 增加新项目

项目清单位于 packages.json。增加项目时：

1. 在 packages.json 中增加项目元数据。
2. 为该项目增加独立的 Ubuntu 构建 Workflow。
3. 发布 .deb 文件到 GitHub Release，Tag 使用 project-version-suite 格式，例如 nut-2.8.3-noble。
4. Release 发布后触发 Publish signed MGL APT repository。

统一发布器根据项目清单自动发现 Release，不需要为每个项目重复编写 APT 索引发布逻辑。
