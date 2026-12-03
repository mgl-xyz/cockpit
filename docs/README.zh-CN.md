# Cockpit for Ubuntu 中文使用说明

本文介绍如何在 Ubuntu 24.04 LTS（Noble）和 Ubuntu 26.04 LTS（Resolute）上安装、更新本项目构建的 Cockpit。

> 本项目是社区构建的 Ubuntu 软件包仓库，并非 Cockpit 上游或 Ubuntu 官方仓库。软件包直接从 Cockpit 上游正式源码构建。

## 支持范围

- Ubuntu 24.04 LTS（Noble），amd64
- Ubuntu 26.04 LTS（Resolute），amd64
- APT 仓库：https://cockpit.mgl.xyz/

目前不支持 ARM64 或其他发行版。

## 重要：选择正确的 Ubuntu Suite

同一个仓库域名提供两个独立的软件源套件：

| Ubuntu 版本 | APT Suite |
|---|---|
| Ubuntu 24.04 LTS | noble |
| Ubuntu 26.04 LTS | resolute |

**一台机器只能配置与自身 Ubuntu 版本对应的 Suite。不要同时配置 noble 和 resolute。**

两个版本分别构建、测试和发布，各自维护独立的 GitHub Release 历史，并分别保留最近两个成功版本。一个版本构建失败不会取消或覆盖另一个版本的构建和发布。APT 网站使用一次原子部署同时更新两个已签名的 Suite，避免站点出现半更新状态。

## 添加 APT 软件源

### 1. 安装仓库公钥

~~~bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSLo /tmp/cockpit-archive-keyring.asc \
  https://cockpit.mgl.xyz/cockpit-archive-keyring.asc

sudo install -m 0644 /tmp/cockpit-archive-keyring.asc \
  /etc/apt/keyrings/cockpit-archive-keyring.asc

rm -f /tmp/cockpit-archive-keyring.asc
~~~

### 2. 添加 deb822 软件源配置

Ubuntu 24.04 使用 noble；Ubuntu 26.04 使用 resolute。下面以 Ubuntu 24.04 为例：

~~~bash
sudo tee /etc/apt/sources.list.d/cockpit.sources >/dev/null <<'EOF'
Types: deb
URIs: https://cockpit.mgl.xyz/
Suites: noble
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/cockpit-archive-keyring.asc
EOF
~~~

如果是 Ubuntu 26.04，只需将配置中的：

~~~text
Suites: noble
~~~

改为：

~~~text
Suites: resolute
~~~

### 3. 更新软件包索引

~~~bash
sudo apt update
~~~

Ubuntu 24.04 应看到类似：

~~~text
Get: https://cockpit.mgl.xyz noble InRelease
~~~

Ubuntu 26.04 应看到：

~~~text
Get: https://cockpit.mgl.xyz resolute InRelease
~~~

检查软件源配置：

~~~bash
cat /etc/apt/sources.list.d/cockpit.sources
~~~

检查公钥和仓库元数据：

~~~bash
curl -fI https://cockpit.mgl.xyz/cockpit-archive-keyring.asc
# Ubuntu 24.04
curl -fI https://cockpit.mgl.xyz/dists/noble/InRelease
# Ubuntu 26.04
curl -fI https://cockpit.mgl.xyz/dists/resolute/InRelease
~~~

如果出现签名错误，请勿使用 trusted=yes 或关闭 APT 签名验证；应检查仓库公钥和发布工作流。

## 查看版本并安装

查看 APT 识别到的软件版本和来源：

~~~bash
apt-cache policy cockpit
~~~

确认候选版本来自 https://cockpit.mgl.xyz 后安装：

~~~bash
sudo apt install cockpit
~~~

后续通过常规 APT 更新流程升级：

~~~bash
sudo apt update
sudo apt upgrade
~~~

## 访问 Cockpit

安装完成后，Cockpit Web 服务通常监听 TCP 9090 端口：

~~~text
https://服务器IP地址:9090/
~~~

首次访问可能提示证书不受信任，这是因为 Cockpit 默认使用本机生成的证书。建议根据实际部署情况配置可信 TLS 证书，并确保防火墙只允许可信管理网络访问 9090 端口。

## 仓库与密钥说明

- APT 仓库元数据由项目专用 GPG 私钥签名。
- 客户端只需要公开的 cockpit-archive-keyring.asc 公钥来验证签名。
- 私钥和私钥密码只用于 GitHub Actions 发布流程，不会分发给安装用户。
- Noble 和 Resolute 分别保留最近两个成功发布版本。
- 本仓库仅提供 Cockpit 软件包；系统依赖由对应 Ubuntu 官方 APT 源提供。
- 每个发行版独立构建上游最新稳定版；构建失败不会覆盖已发布的可用版本。

## 项目链接

- GitHub 仓库：https://github.com/mgl-xyz/cockpit
- GitHub Releases：https://github.com/mgl-xyz/cockpit/releases
- APT 仓库：https://cockpit.mgl.xyz/
