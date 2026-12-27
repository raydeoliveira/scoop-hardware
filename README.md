# Check an HDMI capture card, a 3D display or a print file

[Español](docs/es.md) · [Português (Brasil)](docs/pt-BR.md) · [Français](docs/fr.md) · [简体中文](docs/zh-CN.md) · [العربية](docs/ar.md)

On Windows, try a simulated capture card or check a G-code file before it reaches your printer. For 3D glasses, match the format on the display and the [stereo test](https://raydeoliveira.github.io/glassweave/?src=scoop#en). Cover one eye at a time. Look for L on the left and R on the right.

[Can you press F2 with your capture setup?](https://raydeoliveira.github.io/scoop-hardware/uvcpipe.html?src=scoop#en/f2) · [Would a 5 A cable help your Xiaomi or Samsung charger?](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#en)

[Try a live wallpaper and compare a 2D movie with its 3D conversion](https://raydeoliveira.github.io/scoop-hardware/apps/). The guide also covers the Android HDMI viewer and the offline flight comparison.

## Try the Windows tools with Scoop

On a 64-bit Windows PC with [Scoop](https://scoop.sh/), run these commands in PowerShell. You can skip either install command.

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

UVCpipe lists simulated devices, including a USB HDMI capture card. Open the local address printed by the viewer to see color bars. Press Ctrl+C to stop. Viewing and capture are free. Sending keystrokes or mouse input requires a CH9329 cable and [UVCpipe Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c?reference_id=v1.uvcpipe.scoop.listing.catalog.en&utm_source=scoop&utm_medium=listing&utm_campaign=uvcpipe&utm_content=catalog&utm_term=en), USD 19 once.

### [GCodeGuard](https://github.com/raydeoliveira/gcodeguard)

```powershell
$sample = Join-Path (scoop prefix gcodeguard) 'examples\wrong-printer.gcode'
gcodeguard check $sample --machine ender3 --json
```

Check a file sliced for an MK4S against an Ender-3. Expect one error and two warnings. Exit code 1 means GCodeGuard caught the mismatch. The file stays on your PC. The program never connects to the printer.

## Does a 5 A cable help with Samsung’s 45 W charger?

At 11 V over PPS, a 3 A cable limits the [Samsung EP-T4510XBEGWW](https://www.samsung.com/africa_en/business/mobile-accessories/45w-power-adapter-ep-t4510xbegww/) to 33 W. A 5 A cable raises that ceiling to 44.55 W. Your phone decides how much power to draw. [Compare both cables at 11 V](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#en/EP-T4510XBEGWW/11000)

## Connect one service to an agent

Install just the plugin you need. The example adds the display calculator to Claude Code or Codex. In other clients, copy the URL from the HTTP column and choose Streamable HTTP.

[Try the free examples in your browser](https://raydeoliveira.github.io/scoop-hardware/try.html#en) · [ZIP](https://github.com/raydeoliveira/scoop-hardware/releases/latest/download/scoop-hardware.zip)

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

| Run a free check | HTTP | Price per paid call in USD | License |
|---|---|---|---|
| [Check HDMI or USB-C bandwidth](https://github.com/raydeoliveira/spatial-mcp-worker) · [`spatial-mcp-worker`](plugins/spatial-mcp-worker/.mcp.json) | `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.01](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?reference_id=v1.spatial-bundle.scoop.listing.catalog.en&utm_source=scoop&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=catalog&utm_term=en) |
| [Calculate VSWR from impedance](https://github.com/raydeoliveira/rfbench) · [`rfbench`](plugins/rfbench/.mcp.json) | `https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.02](https://rfbench-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA?reference_id=v1.rfbench.scoop.listing.catalog.en&utm_source=scoop&utm_medium=listing&utm_campaign=rfbench&utm_content=catalog&utm_term=en) |
| [Estimate drone battery resistance](https://github.com/raydeoliveira/flightmortem) · [`flightmortem`](plugins/flightmortem/.mcp.json) | `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.015](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?reference_id=v1.flightmortem.scoop.listing.catalog.en&utm_source=scoop&utm_medium=listing&utm_campaign=flightmortem&utm_content=catalog&utm_term=en) |
| [Check OpenQASM syntax](https://github.com/raydeoliveira/qasmguard) · [`qasmguard`](plugins/qasmguard/.mcp.json) | `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.02](https://qasmguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?reference_id=v1.qasmguard.scoop.listing.catalog.en&utm_source=scoop&utm_medium=listing&utm_campaign=qasmguard&utm_content=catalog&utm_term=en) |
| [Inspect a Stim detector error model](https://github.com/raydeoliveira/qecguard) · [`qecguard`](plugins/qecguard/.mcp.json) | `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.015](https://qecguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?reference_id=v1.qecguard.scoop.listing.catalog.en&utm_source=scoop&utm_medium=listing&utm_campaign=qecguard&utm_content=catalog&utm_term=en) |

Ask whether a 3840 × 1080 signal at 60 Hz fits a four-lane HBR3 USB-C link. Use the free tool with the arguments below. The result reports a fit at 24.2% utilization. The display must also accept the mode.

`spatial_link_budget`

```json
{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}
```

The online services receive the data you send. Use sample data first. Free checks need no key. Review the current price before a paid call. Use an eligible Polar license or approve the amount in an x402 client. Store the key in a secret header named `X-Polar-License-Key`. These plugins include no wallet or credentials.

## Remove the tools you installed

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

## See also

[3D video](https://github.com/raydeoliveira/stereoweave) · [USB-C chargers](https://github.com/raydeoliveira/pdprobe) · [3D glasses](https://github.com/raydeoliveira/xrctl)
