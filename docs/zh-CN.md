# 测试 HDMI 采集卡、3D 显示器和打印文件

[English](../README.md) · [Español](../docs/es.md) · [Português (Brasil)](../docs/pt-BR.md) · [Français](../docs/fr.md) · [العربية](../docs/ar.md)

在 Windows 上可以模拟采集卡，也可以在打印前检查 G 代码。测试 3D 眼镜时，请在显示器和[立体测试页](https://raydeoliveira.github.io/glassweave/?src=scoop#zh-CN)上选择相同的格式。轮流遮住一只眼，左眼应看到 L，右眼应看到 R。

[用现有的采集设备能给另一台电脑发送 F2 键吗？](https://raydeoliveira.github.io/scoop-hardware/uvcpipe.html?src=scoop#zh-CN/f2) · [小米或三星充电器换用 5 A 线能提高充电功率吗？](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#zh-CN)

## 在 Windows 上用 Scoop 试用

在已安装 [Scoop](https://scoop.sh/) 的 64 位 Windows 电脑上打开 PowerShell。只需运行所需工具的安装命令。

```powershell
scoop bucket add ray https://github.com/raydeoliveira/scoop-hardware
scoop install ray/uvcpipe
scoop install ray/gcodeguard
```

### [UVCpipe](https://github.com/raydeoliveira/uvcpipe)

```powershell
uvcpipe probe --sim --json
uvcpipe view --sim --port 0
```

UVCpipe 会列出模拟设备，包括 USB 接口的 HDMI 采集卡。在浏览器中打开终端显示的本机地址即可看到彩条。按 Ctrl+C 停止。预览和抓图免费。发送键盘和鼠标操作需要 CH9329 线缆和 [UVCpipe Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c?reference_id=v1.uvcpipe.scoop.listing.catalog.zh-CN&utm_source=scoop&utm_medium=listing&utm_campaign=uvcpipe&utm_content=catalog&utm_term=zh-CN) 许可证，买断价为 19 美元。

### [GCodeGuard](https://github.com/raydeoliveira/gcodeguard)

```powershell
$sample = Join-Path (scoop prefix gcodeguard) 'examples\wrong-printer.gcode'
gcodeguard check $sample --machine ender3 --json
```

示例文件是为 MK4S 切片的。用 Ender-3 的行程范围检查时，GCodeGuard 会报告一个错误和两条警告。退出码 1 表示发现了不匹配。文件保留在本机，程序不会连接打印机。

## 为智能体接入一项服务

按需安装插件。下面以在 Claude Code 或 Codex 中添加显示带宽计算器为例。使用其他客户端时，请复制 HTTP 栏中的地址，选择 Streamable HTTP。

[在浏览器中免费试用示例](https://raydeoliveira.github.io/scoop-hardware/try.html#zh-CN) · [ZIP](https://github.com/raydeoliveira/scoop-hardware/releases/latest/download/scoop-hardware.zip)

**Codex**

```sh
codex plugin marketplace add raydeoliveira/scoop-hardware
codex plugin add spatial-mcp-worker@ray-hardware
```

**Claude Code**

```sh
claude plugin marketplace add raydeoliveira/scoop-hardware
claude plugin install spatial-mcp-worker@ray-hardware
```

| 免费功能 | HTTP | 每次付费调用的美元价格 | 许可证 |
|---|---|---|---|
| [计算 HDMI 或 USB-C 带宽](https://github.com/raydeoliveira/spatial-mcp-worker) · [`spatial-mcp-worker`](../plugins/spatial-mcp-worker/.mcp.json) | `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.01](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?reference_id=v1.spatial-bundle.scoop.listing.catalog.zh-CN&utm_source=scoop&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=catalog&utm_term=zh-CN) |
| [根据阻抗计算电压驻波比](https://github.com/raydeoliveira/rfbench) · [`rfbench`](../plugins/rfbench/.mcp.json) | `https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.02](https://rfbench-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA?reference_id=v1.rfbench.scoop.listing.catalog.zh-CN&utm_source=scoop&utm_medium=listing&utm_campaign=rfbench&utm_content=catalog&utm_term=zh-CN) |
| [估算无人机电池内阻](https://github.com/raydeoliveira/flightmortem) · [`flightmortem`](../plugins/flightmortem/.mcp.json) | `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.015](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?reference_id=v1.flightmortem.scoop.listing.catalog.zh-CN&utm_source=scoop&utm_medium=listing&utm_campaign=flightmortem&utm_content=catalog&utm_term=zh-CN) |
| [检查 OpenQASM 语法](https://github.com/raydeoliveira/qasmguard) · [`qasmguard`](../plugins/qasmguard/.mcp.json) | `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.02](https://qasmguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?reference_id=v1.qasmguard.scoop.listing.catalog.zh-CN&utm_source=scoop&utm_medium=listing&utm_campaign=qasmguard&utm_content=catalog&utm_term=zh-CN) |
| [检查 Stim 探测器错误模型](https://github.com/raydeoliveira/qecguard) · [`qecguard`](../plugins/qecguard/.mcp.json) | `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.015](https://qecguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?reference_id=v1.qecguard.scoop.listing.catalog.zh-CN&utm_source=scoop&utm_medium=listing&utm_campaign=qecguard&utm_content=catalog&utm_term=zh-CN) |

可以问智能体，四通道 HBR3 USB-C 连接能否传输 3840 × 1080、60 Hz 的画面。用下列参数免费计算，结果显示带宽足够，占用率为 24.2%。显示器本身也必须支持该模式。

`spatial_link_budget`

```json
{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}
```

在线服务会收到你提交的数据。建议先用示例测试。免费功能无需密钥。付费调用前请核对当前价格，使用适用的 Polar 许可证，或在支持 x402 的客户端中确认金额。请将许可证密钥保存在客户端的机密请求头 `X-Polar-License-Key` 中。插件不含钱包或凭据。

## 卸载已安装的工具

```powershell
scoop uninstall uvcpipe
scoop uninstall gcodeguard
scoop bucket rm ray
```

**Codex**

```sh
codex plugin remove spatial-mcp-worker@ray-hardware
codex plugin marketplace remove ray-hardware
```

**Claude Code**

```sh
claude plugin uninstall spatial-mcp-worker@ray-hardware
claude plugin marketplace remove ray-hardware
```

## 相关指南

[3D 视频](https://github.com/raydeoliveira/stereoweave) · [USB-C 充电器](https://github.com/raydeoliveira/pdprobe) · [3D 眼镜](https://github.com/raydeoliveira/xrctl)
