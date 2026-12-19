# 犹格索托斯的庭院 · 存档守护同步（AstroBox V4 插件）

《犹格索托斯的庭院》小米穿戴端（小米手环 9/10 Pro、REDMI Watch 5/6、小米 Watch S3/S4/S5）配套存档守护同步插件。

## 核心功能

- **连接自动拉起小程序**：检测到穿戴设备连接后自动打开手环/手表上的游戏「存档同步」页面并自动握手读取存档（支持在插件内一键开关或手动拉起）。
- **防崩坏停等分片同步**：支持与穿戴端快应用 `io.github.luckywszl.ysyyard` 通过 `interconnect` 通信拉取/回写存档，内置 `YSY1` 停等分片协议、宿主定时器自动重传看门狗、落盘确认主动复核（尾片重发 + `SLOTS_META` 元数据核验）与 `CRC32` 完整性校验。
- **10 版本时光机回滚**：每次同步自动留存历史快照，支持随时查看并一键回滚任意历史版本。
- **PC 存档互转**：支持导入导出标准 `YSY_VAULT_BUNDLE_V1` 存档包，与 PC 云玩同步中心无缝衔接。

## 插件规格

- **API Level**: `4`
- **WASI Version**: `3`
- **入口文件**: `dist/ysy_astrobox_savesync.wasm`
- **权限清单**: `device`、`interconnect`、`register_interconnect_recv`、`thirdpartyapp`、`ui`

## 目录结构

```text
.
├── index.txt                      # 指向 dist
├── README.md
└── dist/
    ├── manifest.json              # 插件清单
    ├── ysy_astrobox_savesync.wasm # wasm32-wasip2 Release 构建产物
    ├── icon.png                   # 插件图标
    └── ysy_astrobox_savesync.abp  # 可直接本地导入的 .abp 包
```

## 免责声明

本插件为非官方同人配套工具，原 IP 及素材版权归 Bone Nail（骨钉工作室）所有，与 AstroBox、小米及其他设备厂商无关，严禁商用，权利人如有异议即刻配合下架。
