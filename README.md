# JDC BE6500 纯净版 ImmortalWrt 云编译

基于 [VIKINGYFY/immortalwrt](https://github.com/VIKINGYFY/immortalwrt)（`owrt` 分支，Linux 6.18 + 满血高通 PPE 加速）构建的京东云 **BE6500（`jdcloud_re-cs-06`）** 纯净版固件。

## 特性说明
- **默认管理地址**：`192.168.2.1`
- **内置 4 款 LuCI 主题**（默认 Argon，后台可自由切换）：
  - `luci-theme-argon` + `luci-app-argon-config`
  - `luci-theme-aurora` + `luci-app-aurora-config`
  - `luci-theme-kucat` + `luci-app-kucat-config`
  - `luci-theme-vantage` + `luci-app-vantage`
- **纯净系统**：已将 `VIKINGYFY/packages` 加入 `feeds.conf.default`，但不勾选任何杂项第三方插件，仅保留官方基础管理与高通 PPE 加速组件。

## 触发重新编译
进入仓库 **Actions → Build JDC BE6500 Clean ImmortalWrt → Run workflow** 即可一键触发，编译完成后固件会自动发布到 **Releases** 页面。
