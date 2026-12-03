# Cockpit for Ubuntu 中文使用说明

本文介绍如何在 Ubuntu 24.04 LTS（Noble）和 Ubuntu 26.04 LTS（Resolute）上使用本项目提供的 Cockpit 软件包。

> 本项目是社区构建的 Ubuntu 软件包仓库，并非 Cockpit 上游或 Ubuntu 官方仓库。软件包由 GitHub Actions 从 Cockpit 上游正式源码构建。

## 适用范围

- 操作系统：Ubuntu 24.04 LTS（Noble）或 Ubuntu 26.04 LTS（Resolute）
- 架构：amd64
- 软件来源：本项目 GitHub Releases 发布的 Cockpit 软件包
- APT 仓库：https://cockpit.mgl.xyz/

目前仅支持 amd64；不支持 ARM64 或其他发行版。

## 添加 APT 软件源

### 1. 安装仓库公钥

```bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSLo /tmp/cockpit-archive-keyring.asc \
  https://cockpit.mgl.xyz/cockpit-archive-keyring.asc

sudo install -m 0644 /tmp/cockpit-archive-keyring.asc \
  /etc/apt/keyrings/cockpit-archive-keyring.asc

rm -f /tmp/cockpit-archive-keyring.asc
```

### 2. 添加 deb822 软件源配置\n\nUbuntu 24.04 使用 `noble`；Ubuntu 26.04 请将下面的 `Suites: noble` 改为 `Suites: resolute`。一台机器不要同时配置两个 Suite。

```bash
sudo tee /etc/apt/sources.list.d/cockpit.sources >/dev/null <<'EOF'
Types: deb
URIs: https://cockpit.mgl.xyz/
Suites: noble
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/cockpit-archive-keyring.asc
EOF
```

### 3. 更新软件包索引

```bash
sudo apt update
```

更新输出中应出现类似下面的仓库条目：

```text
Get: https://cockpit.mgl.xyz noble InRelease
```

如果输出中完全没有 `cockpit.mgl.xyz`，说明 APT 没有读取到本项目的软件源配置。检查配置文件是否存在、内容是否正确：

```bash
cat /etc/apt/sources.list.d/cockpit.sources
```

确认公钥和仓库元数据可以访问：

```bash
curl -fI https://cockpit.mgl.xyz/cockpit-archive-keyring.asc
curl -fI https://cockpit.mgl.xyz/dists/noble/InRelease\n# Ubuntu 26.04 则检查：\n# curl -fI https://cockpit.mgl.xyz/dists/resolute/InRelease
```

如果出现签名错误，请勿使用 `trusted=yes` 或关闭 APT 的签名验证；应检查仓库公钥和发布工作流。

## Ubuntu 版本选择\n\n同一个仓库域名提供两个相互独立的发行版套件：\n\n| Ubuntu 版本 | APT Suite |\n|---|---|\n| Ubuntu 24.04 LTS | `noble` |\n| Ubuntu 26.04 LTS | `resolute` |\n\n**一台机器只能配置与自身 Ubuntu 版本对应的 Suite。** 24.04 使用 `noble`，26.04 使用 `resolute`。不要同时配置两个 Suite。\n\n两个版本分别构建、测试和发布，各自保留最近两个成功版本。上游 Cockpit 发布新稳定版本时，两个构建流程独立检测并构建；一个版本构建失败不会取消另一个版本的构建。APT 网站由一个原子部署流程同时发布两个已签名的 Suite。\n\n## Ubuntu 版本选择\n\n同一个仓库域名提供两个相互独立的发行版套件：\n\n| Ubuntu 版本 | APT Suite |\n|---|---|\n| Ubuntu 24.04 LTS | `noble` |\n| Ubuntu 26.04 LTS | `resolute` |\n\n**一台机器只能配置与自身 Ubuntu 版本对应的 Suite。** 24.04 使用 `noble`，26.04 使用 `resolute`。不要同时配置两个 Suite。\n\n两个版本分别构建、测试和发布，各自保留最近两个成功版本。上游 Cockpit 发布新稳定版本时，两个构建流程独立检测并构建；一个版本构建失败不会取消另一个版本的构建。APT 网站由一个原子部署流程同时发布两个已签名的 Suite。\n\n## 查看版本并安装

查看 APT 识别到的软件版本和来源：

```bash
apt-cache policy cockpit
```

确认版本表中包含 `https://cockpit.mgl.xyz`，再安装：

```bash
sudo apt install cockpit
```

以后通过系统常规更新流程升级：

```bash
sudo apt update
sudo apt upgrade
```

## 访问 Cockpit

安装完成后，Cockpit Web 服务通常监听 TCP 9090 端口。浏览器访问：

```text
https://服务器IP地址:9090/
```

首次访问可能会提示证书不受信任，这是因为 Cockpit 默认使用本机生成的证书。请根据实际部署情况配置可信 TLS 证书，并确保防火墙只允许可信管理网络访问 9090 端口。

## 仓库与密钥说明

- APT 仓库元数据由项目专用 GPG 私钥签名。
- 客户端只需要公开的 `cockpit-archive-keyring.asc` 公钥来验证签名。
- 私钥和私钥密码只用于 GitHub Actions 发布流程，不会分发给安装用户。
- 每个 Ubuntu Suite 独立保留最近两个稳定版本的发布包。
- 本仓库仅提供 Cockpit 软件包；系统依赖由 Ubuntu 官方 APT 源提供。

## 项目链接

- GitHub 仓库：https://github.com/mgl-xyz/cockpit
- GitHub Releases：https://github.com/mgl-xyz/cockpit/releases
- APT 仓库：https://cockpit.mgl.xyz/
