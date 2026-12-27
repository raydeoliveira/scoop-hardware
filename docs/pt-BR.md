# Como testar uma placa de captura HDMI, uma tela 3D ou um arquivo de impressão

[English](../README.md) · [Español](../docs/es.md) · [Français](../docs/fr.md) · [简体中文](../docs/zh-CN.md) · [العربية](../docs/ar.md)

No Windows, simule uma placa de captura ou confira o código G antes de imprimir. Se usar óculos 3D, escolha o mesmo formato na tela e no [teste de imagem](https://raydeoliveira.github.io/glassweave/?src=scoop#pt-BR). Cubra um olho de cada vez. Você deve ver L com o esquerdo e R com o direito.

[Dá para apertar F2 com o seu equipamento de captura?](https://raydeoliveira.github.io/scoop-hardware/uvcpipe.html?src=scoop#pt-BR/f2) · [Vale a pena usar um cabo de 5 A com seu carregador Xiaomi ou Samsung?](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#pt-BR)

## Teste as ferramentas com o Scoop no Windows

Abra o PowerShell em um PC com Windows de 64 bits e [Scoop](https://scoop.sh/). Você pode pular a instalação da ferramenta que não vai usar.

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

O UVCpipe lista dispositivos simulados, entre eles uma placa de captura HDMI via USB. Abra o endereço local que aparece no terminal para ver as barras coloridas. Pressione Ctrl+C para sair. A visualização e a captura são gratuitas. Para enviar comandos de teclado ou mouse, você precisa de um cabo CH9329 e do [UVCpipe Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c?reference_id=v1.uvcpipe.scoop.listing.catalog.pt-BR&utm_source=scoop&utm_medium=listing&utm_campaign=uvcpipe&utm_content=catalog&utm_term=pt-BR), com pagamento único de US$ 19.

### [GCodeGuard](https://github.com/raydeoliveira/gcodeguard)

```powershell
$sample = Join-Path (scoop prefix gcodeguard) 'examples\wrong-printer.gcode'
gcodeguard check $sample --machine ender3 --json
```

O arquivo de exemplo foi fatiado para uma MK4S. Ao conferir os limites de uma Ender-3, o GCodeGuard encontra um erro e dois avisos. O código de saída 1 indica que ele detectou a incompatibilidade. O arquivo fica no computador e o programa não se conecta à impressora.

## Um cabo de 5 A faz diferença no carregador Samsung de 25 W?

Com a saída fixa de 9 V, o [Samsung EP-T2510NBPGBR](https://www.samsung.com/br/mobile-accessories/25w-power-adapter-black-ep-t2510nbpgbr/) fornece até 2,77 A. O limite é de 24,93 W tanto com o cabo de 3 A quanto com o de 5 A. A potência real depende do celular. [Comparar os dois cabos a 9 V](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#pt-BR/EP-T2510NBPGBR/9000)

## Conecte um serviço ao seu agente

Instale apenas o plug-in que você vai usar. O exemplo adiciona a calculadora de vídeo ao Claude Code ou Codex. Em outros clientes, copie o endereço da coluna HTTP e escolha Streamable HTTP.

[Teste os exemplos grátis no navegador](https://raydeoliveira.github.io/scoop-hardware/try.html#pt-BR) · [ZIP](https://github.com/raydeoliveira/scoop-hardware/releases/latest/download/scoop-hardware.zip)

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

| Teste gratuito | HTTP | Preço por chamada paga em USD | Licença |
|---|---|---|---|
| [Calcular a largura de banda HDMI ou USB-C](https://github.com/raydeoliveira/spatial-mcp-worker) · [`spatial-mcp-worker`](../plugins/spatial-mcp-worker/.mcp.json) | `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.01](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?reference_id=v1.spatial-bundle.scoop.listing.catalog.pt-BR&utm_source=scoop&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=catalog&utm_term=pt-BR) |
| [Calcular a ROE a partir da impedância](https://github.com/raydeoliveira/rfbench) · [`rfbench`](../plugins/rfbench/.mcp.json) | `https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.02](https://rfbench-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA?reference_id=v1.rfbench.scoop.listing.catalog.pt-BR&utm_source=scoop&utm_medium=listing&utm_campaign=rfbench&utm_content=catalog&utm_term=pt-BR) |
| [Estimar a resistência interna da bateria do drone](https://github.com/raydeoliveira/flightmortem) · [`flightmortem`](../plugins/flightmortem/.mcp.json) | `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.015](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?reference_id=v1.flightmortem.scoop.listing.catalog.pt-BR&utm_source=scoop&utm_medium=listing&utm_campaign=flightmortem&utm_content=catalog&utm_term=pt-BR) |
| [Conferir a sintaxe de OpenQASM](https://github.com/raydeoliveira/qasmguard) · [`qasmguard`](../plugins/qasmguard/.mcp.json) | `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.02](https://qasmguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?reference_id=v1.qasmguard.scoop.listing.catalog.pt-BR&utm_source=scoop&utm_medium=listing&utm_campaign=qasmguard&utm_content=catalog&utm_term=pt-BR) |
| [Inspecionar um modelo de erros do Stim](https://github.com/raydeoliveira/qecguard) · [`qecguard`](../plugins/qecguard/.mcp.json) | `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.015](https://qecguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?reference_id=v1.qecguard.scoop.listing.catalog.pt-BR&utm_source=scoop&utm_medium=listing&utm_campaign=qecguard&utm_content=catalog&utm_term=pt-BR) |

Pergunte se um sinal de 3840 × 1080 a 60 Hz cabe em um enlace USB-C HBR3 de quatro pistas. Com os parâmetros abaixo, o cálculo gratuito indica que sim e que o sinal ocupa 24,2% da capacidade. A tela também precisa aceitar esse modo.

`spatial_link_budget`

```json
{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}
```

Os serviços on-line recebem os dados que você envia. Comece com os exemplos. Testes gratuitos dispensam chave. Confira o preço antes de uma chamada paga. Use uma licença Polar que cubra a ferramenta ou aprove o valor em um cliente x402. Guarde a chave como segredo no cabeçalho `X-Polar-License-Key`. Os plug-ins não incluem carteira nem credenciais.

## Desinstalar as ferramentas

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

## Outros guias

[Vídeo 3D](https://github.com/raydeoliveira/stereoweave) · [Carregadores USB-C](https://github.com/raydeoliveira/pdprobe) · [Óculos 3D](https://github.com/raydeoliveira/xrctl)
