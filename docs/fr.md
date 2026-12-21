# Tester une carte de capture HDMI, un écran 3D ou un fichier d’impression

[English](../README.md) · [Español](../docs/es.md) · [Português (Brasil)](../docs/pt-BR.md) · [简体中文](../docs/zh-CN.md) · [العربية](../docs/ar.md)

Sous Windows, simulez une carte de capture ou vérifiez le G-code avant d’imprimer. Avec des lunettes 3D, sélectionnez le même format sur l’écran et dans le [test d’affichage](https://raydeoliveira.github.io/glassweave/?src=scoop#fr). Fermez un œil à la fois. Vous devez voir L de l’œil gauche et R de l’œil droit.

[Votre installation permet-elle d’envoyer la touche F2 ?](https://raydeoliveira.github.io/scoop-hardware/uvcpipe.html?src=scoop#fr/f2) · [Un câble de 5 A serait-il utile avec votre chargeur Xiaomi ou Samsung ?](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#fr)

## Essayer les outils avec Scoop sous Windows

Sur un PC Windows 64 bits équipé de [Scoop](https://scoop.sh/), ouvrez PowerShell. Vous pouvez omettre l’installation de l’outil dont vous n’avez pas besoin.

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

UVCpipe affiche une liste de périphériques simulés, dont une carte de capture HDMI sur USB. Ouvrez l’adresse locale indiquée par la visionneuse pour voir la mire de couleurs. Arrêtez-la avec Ctrl+C. La visualisation et la capture sont gratuites. Pour transmettre les frappes et les mouvements de la souris, il faut un câble CH9329 et [UVCpipe Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c?reference_id=v1.uvcpipe.scoop.listing.catalog.fr&utm_source=scoop&utm_medium=listing&utm_campaign=uvcpipe&utm_content=catalog&utm_term=fr), vendu 19 USD en un seul paiement.

### [GCodeGuard](https://github.com/raydeoliveira/gcodeguard)

```powershell
$sample = Join-Path (scoop prefix gcodeguard) 'examples\wrong-printer.gcode'
gcodeguard check $sample --machine ender3 --json
```

Le fichier d’exemple a été préparé pour une MK4S. La vérification avec le profil Ender-3 donne une erreur et deux avertissements. Le code de sortie 1 indique que GCodeGuard a détecté le problème. Le fichier reste sur le PC et le logiciel ne se connecte pas à l’imprimante.

## Relier un service à votre agent

Installez uniquement le module qui vous intéresse. L’exemple ajoute le calcul de débit vidéo à Claude Code ou Codex. Dans un autre client, copiez l’URL de la colonne HTTP et choisissez Streamable HTTP.

[Essayer les exemples gratuits dans le navigateur](https://raydeoliveira.github.io/scoop-hardware/try.html#fr) · [ZIP](https://github.com/raydeoliveira/scoop-hardware/releases/latest/download/scoop-hardware.zip)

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

| Essai gratuit | HTTP | Tarif par appel payant en USD | Licence |
|---|---|---|---|
| [Vérifier le débit HDMI ou USB-C](https://github.com/raydeoliveira/spatial-mcp-worker) · [`spatial-mcp-worker`](../plugins/spatial-mcp-worker/.mcp.json) | `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.01](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?reference_id=v1.spatial-bundle.scoop.listing.catalog.fr&utm_source=scoop&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=catalog&utm_term=fr) |
| [Calculer le ROS à partir de l’impédance](https://github.com/raydeoliveira/rfbench) · [`rfbench`](../plugins/rfbench/.mcp.json) | `https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.02](https://rfbench-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA?reference_id=v1.rfbench.scoop.listing.catalog.fr&utm_source=scoop&utm_medium=listing&utm_campaign=rfbench&utm_content=catalog&utm_term=fr) |
| [Estimer la résistance interne de la batterie du drone](https://github.com/raydeoliveira/flightmortem) · [`flightmortem`](../plugins/flightmortem/.mcp.json) | `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.015](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?reference_id=v1.flightmortem.scoop.listing.catalog.fr&utm_source=scoop&utm_medium=listing&utm_campaign=flightmortem&utm_content=catalog&utm_term=fr) |
| [Vérifier la syntaxe OpenQASM](https://github.com/raydeoliveira/qasmguard) · [`qasmguard`](../plugins/qasmguard/.mcp.json) | `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.02](https://qasmguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?reference_id=v1.qasmguard.scoop.listing.catalog.fr&utm_source=scoop&utm_medium=listing&utm_campaign=qasmguard&utm_content=catalog&utm_term=fr) |
| [Examiner un modèle d’erreurs de Stim](https://github.com/raydeoliveira/qecguard) · [`qecguard`](../plugins/qecguard/.mcp.json) | `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.015](https://qecguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?reference_id=v1.qecguard.scoop.listing.catalog.fr&utm_source=scoop&utm_medium=listing&utm_campaign=qecguard&utm_content=catalog&utm_term=fr) |

Demandez si une liaison USB-C HBR3 à quatre voies suffit pour une image de 3840 × 1080 à 60 Hz. Avec les paramètres ci-dessous, le calcul gratuit indique que le signal occupe 24,2 % de la capacité. L’écran doit aussi accepter ce mode.

`spatial_link_budget`

```json
{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}
```

Les services en ligne reçoivent les données envoyées. Commencez par les exemples. Aucune clé n’est nécessaire pour les calculs gratuits. Avant un appel payant, vérifiez le tarif. Utilisez une licence Polar qui couvre l’outil ou autorisez le montant dans un client x402. Conservez la clé dans un en-tête secret nommé `X-Polar-License-Key`. Les modules ne contiennent ni portefeuille ni identifiants.

## Désinstaller les outils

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

## Autres guides

[Vidéo 3D](https://github.com/raydeoliveira/stereoweave) · [Chargeurs USB-C](https://github.com/raydeoliveira/pdprobe) · [Lunettes 3D](https://github.com/raydeoliveira/xrctl)
