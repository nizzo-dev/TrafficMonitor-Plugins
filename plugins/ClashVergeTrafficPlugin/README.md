# ClashVergeTrafficPlugin

检测 Clash Verge 中当前订阅的流量使用情况，并显示仅经过代理节点的实时上传、下载速率。

## 使用前提

- Clash Verge 中存在可读取使用情况的当前订阅。
- TrafficMonitor 与 Clash Verge 均处于可正常运行状态。

无需开启 Clash Verge 的 TCP 外部控制器。插件优先读取配置中的命名管道；Clash Verge 2.5.4 服务模式的管道名会变成 `verge-mihomo-production-<hash>`，旧管道不存在时会发现当前生产管道，并仅在控制端口确实监听时回退到 TCP。

速率超过 512 KB/s 时数值显示黄色提示徽章，超过 1 MB/s 时显示红色提示徽章。

## 兼容性与修复（v1.4.6）

- 补齐 GDI `DrawItem()` 回退绘制，兼容插件 API < 8 的旧版 TrafficMonitor。
- 支持从 TrafficMonitor 的 `config.ini` 自动读取并热加载自定义显示文本（官方版无需 `EI_LABEL_TEXT` 也能在“显示文本设置”中修改）。
- 订阅用量百分比宽度改为按当前字体/DPI 实测预留，避免高 DPI 或大字体下被截断为 `68...`。
- 修复跨电脑读取 VPN 速率的兼容性问题（支持 `"connections":null`、顶层 YAML/JSON 严格解析、IPv6 `[::1]` 回环、便携版目录识别、`ERROR_PIPE_BUSY` 重试与备选/空密钥回退），并在鼠标悬停提示中显示具体失败原因。

## 安装

下载对应 ZIP 并解压到 TrafficMonitor 安装目录，确认以下文件位于 `plugins` 目录：

```text
plugins/ClashVergeTrafficPlugin.dll
```

重启 TrafficMonitor 后，在“选项 - 常规设置 - 插件管理”中启用插件。

插件提供三个显示项目：

- `Clash Verge用量`：当前订阅的已用流量百分比。
- `VPN上传速率`：排除 `DIRECT`、`REJECT` 后的代理上传速率。
- `VPN下载速率`：排除 `DIRECT`、`REJECT` 后的代理下载速率。
