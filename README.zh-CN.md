# MTProxy / SOCKS5 自动安装器中文说明

## 项目定位
面向 Linux 的 MTProxy 和 SOCKS5 安装脚本，默认端口分别为 1443 和 1080，实际值以脚本为准。

## 使用
`git clone -b stable https://github.com/shiyi-log/mtproxy_autoinstaller.git && cd mtproxy_autoinstaller && chmod ugo+x install.sh socks_install.sh set_AD_TAG.sh && ./install.sh`。可传入 secret 或 SOCKS5 账号密码。执行前审阅脚本和防火墙规则，安装后检查服务、端口和重启持久化。
