# OpenWrt 插件发布仓库

这里提供 LuCI 插件的 IPK 安装包、SHA-256 校验文件和版本说明。各插件独立发布，可在 [Releases](https://github.com/OLOrz996/openwrt-plugin-releases/releases) 查看历史版本。

## FGT IPsec Client

用于 OpenWrt 与 FortiGate 互联。默认的策略型按网段匹配流量。需要按设备分流时，可选路由型，通过 `vpn_fgt` 接口配合静态路由或 PBR。

| 正式版 | 安装包 | 校验文件 |
| --- | --- | --- |
| [2.5.0-3](https://github.com/OLOrz996/openwrt-plugin-releases/releases/tag/luci-app-fgt-ipsec-client-v2.5.0-3) | [下载 IPK](https://github.com/OLOrz996/openwrt-plugin-releases/releases/download/luci-app-fgt-ipsec-client-v2.5.0-3/luci-app-fgt-ipsec-client_2.5.0-3_all.ipk) | [下载 SHA-256](https://github.com/OLOrz996/openwrt-plugin-releases/releases/download/luci-app-fgt-ipsec-client-v2.5.0-3/luci-app-fgt-ipsec-client_2.5.0-3_all.ipk.sha256) |

### 安装与升级

适用于使用 opkg 和现代 JavaScript/ucode LuCI 的固件。安装包架构为 `all`，基础依赖为 `luci-base`、`jsonfilter`、`ip-full` 和 `ucode-mod-uci`。strongSwan 运行环境需另行检查。

1. 升级前备份现有配置、密钥和证书，确保有备用管理通道。
2. 下载上表中的两个文件，保留原文件名，上传至路由器的 `/tmp` 目录。
3. 登录路由器，执行以下命令。只有校验成功才会继续安装。

```sh
cd /tmp &&
sha256sum -c luci-app-fgt-ipsec-client_2.5.0-3_all.ipk.sha256 &&
opkg install ./luci-app-fgt-ipsec-client_2.5.0-3_all.ipk
```

4. 重新登录 LuCI，打开 **VPN → FGT IPsec Client → 系统设置** 检查运行环境，再配置隧道。模式和隧道共用草稿，保存后按状态页提示启用、重启或试切换。

### 使用提示

- 路由型需要 IPv4、IKEv2、预共享密钥和内核 XFRM。试切换就绪后，核对管理连接和业务可达性，在 120 秒内确认。超时后设备会尝试回退。
- 防火墙设置独立保存并应用。仅按需开放对端访问网关或 LAN 的权限。
- 请在 Release 的 Assets 中选择 `.ipk`。GitHub 自动生成的 Source code 压缩包只包含本发布仓库的文件。
