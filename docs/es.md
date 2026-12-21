# Cómo probar una capturadora HDMI, una pantalla 3D o un archivo de impresión

[English](../README.md) · [Português (Brasil)](../docs/pt-BR.md) · [Français](../docs/fr.md) · [简体中文](../docs/zh-CN.md) · [العربية](../docs/ar.md)

En Windows puedes simular una capturadora o revisar el código G antes de imprimir. Si usas gafas 3D, elige el mismo formato en la pantalla y en la [prueba de imagen](https://raydeoliveira.github.io/glassweave/?src=scoop#es). Tápate un ojo y luego el otro. Debes ver la L con el izquierdo y la R con el derecho.

[¿Puedes pulsar F2 con tu equipo de captura?](https://raydeoliveira.github.io/scoop-hardware/uvcpipe.html?src=scoop#es/f2) · [¿Te conviene un cable de 5 A para tu cargador Xiaomi o Samsung?](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#es)

## Prueba las herramientas con Scoop en Windows

En un equipo Windows de 64 bits con [Scoop](https://scoop.sh/), abre PowerShell. Puedes omitir la instalación que no necesites.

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

UVCpipe muestra dispositivos simulados, entre ellos una capturadora HDMI por USB. Abre la dirección local que indica el visor para ver las barras de color. Pulsa Ctrl+C para salir. Ver y capturar imágenes es gratis. Para enviar pulsaciones o movimientos del ratón necesitas un cable CH9329 y [UVCpipe Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c?reference_id=v1.uvcpipe.scoop.listing.catalog.es&utm_source=scoop&utm_medium=listing&utm_campaign=uvcpipe&utm_content=catalog&utm_term=es), con un pago único de 19 USD.

### [GCodeGuard](https://github.com/raydeoliveira/gcodeguard)

```powershell
$sample = Join-Path (scoop prefix gcodeguard) 'examples\wrong-printer.gcode'
gcodeguard check $sample --machine ender3 --json
```

Prueba en una Ender-3 simulada un archivo preparado para una MK4S. Verás un error y dos avisos. El código de salida 1 indica que GCodeGuard detectó el problema. El archivo se queda en el equipo y el programa no se conecta a la impresora.

## Conecta un servicio a tu agente

Instala solo el complemento que necesites. El ejemplo añade la calculadora de pantalla a Claude Code o Codex. En otros clientes, copia la URL de la columna HTTP y selecciona Streamable HTTP.

[Prueba los ejemplos gratis en el navegador](https://raydeoliveira.github.io/scoop-hardware/try.html#es) · [ZIP](https://github.com/raydeoliveira/scoop-hardware/releases/latest/download/scoop-hardware.zip)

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

| Prueba gratuita | HTTP | Precio por consulta de pago en USD | Licencia |
|---|---|---|---|
| [Calcular el ancho de banda HDMI o USB-C](https://github.com/raydeoliveira/spatial-mcp-worker) · [`spatial-mcp-worker`](../plugins/spatial-mcp-worker/.mcp.json) | `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.01](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?reference_id=v1.spatial-bundle.scoop.listing.catalog.es&utm_source=scoop&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=catalog&utm_term=es) |
| [Calcular la ROE a partir de la impedancia](https://github.com/raydeoliveira/rfbench) · [`rfbench`](../plugins/rfbench/.mcp.json) | `https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.02](https://rfbench-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA?reference_id=v1.rfbench.scoop.listing.catalog.es&utm_source=scoop&utm_medium=listing&utm_campaign=rfbench&utm_content=catalog&utm_term=es) |
| [Estimar la resistencia interna de la batería del dron](https://github.com/raydeoliveira/flightmortem) · [`flightmortem`](../plugins/flightmortem/.mcp.json) | `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.015](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?reference_id=v1.flightmortem.scoop.listing.catalog.es&utm_source=scoop&utm_medium=listing&utm_campaign=flightmortem&utm_content=catalog&utm_term=es) |
| [Revisar la sintaxis de OpenQASM](https://github.com/raydeoliveira/qasmguard) · [`qasmguard`](../plugins/qasmguard/.mcp.json) | `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.02](https://qasmguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?reference_id=v1.qasmguard.scoop.listing.catalog.es&utm_source=scoop&utm_medium=listing&utm_campaign=qasmguard&utm_content=catalog&utm_term=es) |
| [Inspeccionar un modelo de errores de Stim](https://github.com/raydeoliveira/qecguard) · [`qecguard`](../plugins/qecguard/.mcp.json) | `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.015](https://qecguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?reference_id=v1.qecguard.scoop.listing.catalog.es&utm_source=scoop&utm_medium=listing&utm_campaign=qecguard&utm_content=catalog&utm_term=es) |

Pregunta si una señal de 3840 × 1080 a 60 Hz cabe en un enlace USB-C HBR3 de cuatro carriles. Con los argumentos de abajo, la herramienta gratuita indica que sí y que se usa el 24,2 % de la capacidad. La pantalla también debe admitir el modo.

`spatial_link_budget`

```json
{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}
```

Los servicios en línea reciben los datos que envías. Empieza con los ejemplos. Las consultas gratuitas no requieren clave. Antes de una consulta de pago, revisa el precio. Usa una licencia Polar válida para la herramienta o aprueba el importe en un cliente x402. Guarda la clave como secreto en la cabecera `X-Polar-License-Key`. Los complementos no incluyen credenciales ni monedero.

## Desinstalar las herramientas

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

## Más guías

[Vídeo 3D](https://github.com/raydeoliveira/stereoweave) · [Cargadores USB-C](https://github.com/raydeoliveira/pdprobe) · [Gafas 3D](https://github.com/raydeoliveira/xrctl)
