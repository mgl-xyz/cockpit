# MGL Packages 自建 APT 软件源

MGL 自行构建和维护的开源软件包仓库。

**APT 地址：** https://mirrors.mgl.xyz/

本仓库不是 Ubuntu 或 Debian 的镜像站。这里只发布从上游正式源码独立构建、测试并签名的 .deb 软件包。

## 支持平台

- Ubuntu 24.04 LTS（Noble），amd64
- Ubuntu 26.04 LTS（Resolute），amd64

每个 Ubuntu 版本使用独立 Suite。客户端只配置与自身系统版本对应的 Suite。

## 软件项目

| 项目 | 上游源码 | 构建策略 |
|---|---|---|
| Cockpit | https://github.com/cockpit-project/cockpit | 独立检查、构建、安装/升级测试和版本历史 |

后续可以增加 NUT 等自行打包的软件。每个项目有独立的构建 Workflow 和 GitHub Release 命名空间；统一发布器负责汇总所有项目的 .deb，生成 APT 索引。

## 配置软件源

### 1. 安装仓库公钥

~~~bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSLo /etc/apt/keyrings/mgl-archive-keyring.asc \\
  https://mirrors.mgl.xyz/mgl-archive-keyring.asc
sudo chmod 0644 /etc/apt/keyrings/mgl-archive-keyring.asc
~~~

### 2. 添加 APT 源

Ubuntu 24.04 使用 noble：

~~~bash
sudo tee /etc/apt/sources.list.d/mgl-packages.sources >/dev/null <<'EOF'
Types: deb
URIs: https://mirrors.mgl.xyz/
Suites: noble
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/mgl-archive-keyring.asc
EOF
~~~

Ubuntu 26.04 将 Suite 改为 resolute。

### 3. 更新索引并安装软件

~~~bash
sudo apt update
sudo apt install cockpit
~~~

后续正常升级：

~~~bash
sudo apt update
sudo apt upgrade
~~~

## 仓库设计

- 每个软件项目独立构建，不共享构建状态。
- 每个 Ubuntu Suite 独立构建和测试。
- 每天检查上游版本；没有新版本就跳过编译和发布。
- 新版本必须通过构建、软件包校验、安装和升级测试才会发布。
- 每个项目、每个 Suite 保留最近两个成功版本。
- 统一发布器汇总所有软件包，生成 noble 和 resolute 独立索引，签名后一次性原子部署。
- GPG 私钥和密码只保存在 GitHub Actions Secrets 中。

本仓库不替代 Ubuntu 系统依赖源，也不需要使用 trusted=yes 或关闭 APT 签名校验。

## 增加新项目

项目清单位于 packages.json。增加项目时：

1. 在 packages.json 中增加项目元数据。
2. 为该项目增加独立的 Ubuntu 构建 Workflow。
3. 发布 .deb 文件到 GitHub Release，Tag 使用 project-version-suite 格式，例如 nut-2.8.3-noble。
4. Release 发布后触发 Publish signed MGL APT repository。

统一发布器根据项目清单自动发现 Release，不需要为每个项目重复编写 APT 索引发布逻辑。
