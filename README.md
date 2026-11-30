# Aurora Wallpaper — Canal Oficial de Releases & Downloads (Windows x64)

[![Última Release](https://img.shields.io/github/v/release/NiccolasMS/aurora-wallpaper-releases?style=flat-square&label=Vers%C3%A3o&color=38BDF8)](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011%20(24H2%20%7C%2026H1)-0078D4?style=flat-square&logo=windows)](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest)
[![Site Oficial](https://img.shields.io/badge/Site%20Oficial-aurora--wallpaper--site.vercel.app-6366F1?style=flat-square)](https://aurora-wallpaper-site.vercel.app)

Este repositório distribui exclusivamente os **instaladores oficiais, pacotes portáteis e checksums SHA-256** do **Aurora Wallpaper** para Windows 10 e Windows 11 (x64), além de servir como canal oficial de **Auto-Update** do aplicativo.

- **Download Direto (Última Versão):** [Releases — Latest](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest)
- **Site Oficial & Aurora Pro:** https://aurora-wallpaper-site.vercel.app

---

## Como Instalar

### Opção 1 — Instalador Oficial Windows (Recomendado)
1. Acesse a [última release](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest) e baixe **`AuroraWallpaper-Setup-<versão>.exe`**.
2. Execute o instalador (instala em `%LOCALAPPDATA%\Programs\AuroraWallpaper` **sem exigir permissão de Administrador / UAC**).
3. O instalador registra automaticamente o protocolo `aurora://` (ativação Pro em 1 clique) e opcionalmente a inicialização silenciosa na bandeja (`--tray`).

### Opção 2 — Pacote Portátil Self-Contained (`.zip`)
1. Baixe **`AuroraWallpaper-<versão>-win-x64-self-contained.zip`**.
2. Extraia para qualquer pasta do seu usuário e execute `AuroraWallpaper.exe`.
3. Não é necessário instalar o .NET Runtime manualmente (pacote 100% self-contained).

---

## Verificação de Integridade (`SHA256SUMS.txt`)

Todas as releases incluem o arquivo `SHA256SUMS.txt`. Para validar o arquivo baixado no PowerShell:

```powershell
# Calcula o hash SHA-256 do instalador baixado
(Get-FileHash .\AuroraWallpaper-Setup-3.0.3.exe -Algorithm SHA256).Hash.ToLowerInvariant()

# Compare com o conteúdo de SHA256SUMS.txt da mesma release
Get-Content .\SHA256SUMS.txt
```

---

## Requisitos do Sistema

| Requisito | Especificação |
| :--- | :--- |
| **Sistema Operacional** | Windows 10 (1903+) ou Windows 11 (`22H2`, `24H2`, `25H2`, `26H1 Build 28000+`) — x64 |
| **WebView2** | Microsoft Edge WebView2 Runtime (pré-instalado no Windows 11) |
| **GPU** | Compatível com DirectX 11/12 / WebGL2 (aceleração por hardware) |
| **Permissões** | Usuário padrão (sem UAC) |

---

## Destaques Recentes

- **`v3.0.3`:** Compatibilidade completa de transparência da Barra de Tarefas no **Windows 11 26H1 (`Build 28000+`)** com `ExplorerTAP` base **TranslucentTB `2026.4`**, checagem de `HRESULT` e auto-recuperação após reinício do Explorer.
- **`v3.0.2`:** Auditoria completa das **100 Auras** com integração de fase monotônica (`dt`), suavidade até **279 Hz** e animação contínua mesmo com o mouse parado.
- **`v3.0.1`:** Correção de cursores animados **`.ANI` a 30 FPS (18 frames)** aplicados diretamente via Win32 sem achatar frames.
- **`v3.0.0` (*Centurion 400 Edition*):** **400 efeitos únicos de Cursor FX** (`100` Ponteiros 4x SSAA + `100` Auras com física + `100` Cliques + `100` Rastros + `21` Sons), 8 cenas WebGL2 embutidas, Desktop HUD, Shader Studio, Áudio Reativo WASAPI e Performance Governor.

---

## Diagnóstico Rápido

- **Logs do app:** `%LOCALAPPDATA%\AuroraWallpaper\logs\aurora.log`
- **Diagnóstico de desktop/monitores:** execute `AuroraWallpaper.exe --probe-desktop`
- **Barra de tarefas após atualização do Windows 11:** certifique-se de estar na `v3.0.3+`, feche utilitários concorrentes de taskbar (TranslucentTB standalone, Windhawk taskbar mods, StartAllBack) e, se necessário, reinicie o *Windows Explorer* no Gerenciador de Tarefas.