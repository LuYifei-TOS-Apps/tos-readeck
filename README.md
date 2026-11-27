# Readeck for TOS 7

Readeck 把网页收藏、文章副本和阅读进度存到 NAS。此安装包使用上游容器镜像，提供 x86_64 和 aarch64 安装包。

## 开始收藏

1. 安装 Docker Engine 并启动 Readeck。从 TOS 桌面打开应用，或在可信网络访问 `http://<NAS-IP>:18795/`。
2. 首次访问时创建管理员账号。登录后粘贴文章链接，即可将其加入收藏。也可以安装上游提供的浏览器扩展。
3. 加载完成后打开文章阅读，使用标签整理收藏。请先完成初始账号设置，再允许其他用户访问。

## 数据与备份

TOS 应用数据目录挂载到容器内的 `/readeck`，用来保存配置、账号和已收藏内容。停止应用后备份整个数据目录。重建容器时继续使用同一数据目录。

[隐私政策](PRIVACY.md) · [上游项目](https://codeberg.org/readeck/readeck) · [项目网站](https://readeck.org/) · [TOS 安装包](https://github.com/LuYifei-TOS-Apps/tos-readeck/releases)
