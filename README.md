# Aurora Wallpaper — Canal Oficial de Releases & Downloads (Windows x64)

[![Última Release](https://img.shields.io/github/v/release/NiccolasMS/aurora-wallpaper-releases?style=flat-square&label=Vers%C3%A3o&color=38BDF8)](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011%20(24H2%20%7C%2026H1)-0078D4?style=flat-square&logo=windows)](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest)
[![Site & Docs](https://img.shields.io/badge/Docs%20Oficiais-aurora--wallpaper--site.vercel.app%2Fdocs-6366F1?style=flat-square)](https://aurora-wallpaper-site.vercel.app/docs)

Este repositório distribui os **instaladores oficiais, pacotes portáteis, checksums SHA-256** e o **catálogo oficial da Galeria (`gallery-v1`)** do **Aurora Wallpaper** para Windows 10 e Windows 11 (x64), além de servir como canal oficial de **Auto-Update** do aplicativo.

- **Download Direto (Última Versão):** [Releases — Latest](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest)
- **Central de Documentação (`/docs`):** https://aurora-wallpaper-site.vercel.app/docs
- **Site Oficial:** https://aurora-wallpaper-site.vercel.app

---

## Como Instalar

### Opção 1 — Instalador Oficial Windows (Recomendado)
1. Acesse a [última release](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest) e baixe **`AuroraWallpaper-Setup-3.7.0.exe`**.
2. Execute o instalador (abre direto no assistente moderno, sem pop-up prévio; instala em `%LOCALAPPDATA%\Programs\AuroraWallpaper` **sem exigir UAC**, ou para todos os usuários dentro do próprio assistente).
3. O instalador registra automaticamente o protocolo `aurora://` e opcionalmente a inicialização silenciosa na bandeja (`--tray`).

### Opção 2 — Pacote Portátil Self-Contained (`.zip`)
1. Baixe **`AuroraWallpaper-3.7.0-win-x64-self-contained.zip`**.
2. Extraia para qualquer pasta do seu usuário e execute `AuroraWallpaper.exe` (.NET 10 x64 já embutido).

---

## Verificação de Integridade (`SHA256SUMS.txt`)

```powershell
(Get-FileHash .\AuroraWallpaper-Setup-3.7.0.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt
```

---

## Destaques Recentes

- **`v3.7.0` (*Full-Stack QA Hardening — Zero Falhas*):** Correção completa de todos os 9 pontos da auditoria QA: paridade 1:1 dos 8 estilos de relógio do HUD (`NordicClean`, `MinimalDigital`, `RetroArcade`), `taskbar.restoreDefault` persistente, sincronização de áudio WASAPI e rotação de playlists ao importar/aplicar presets e editar playlists, diferenciação real entre `Modo Gamer` e `Modo Trabalho`, sub-abas do Cursor FX sem clipping, `100%` das strings `EN-US` + data dinâmica no HUD, `aurora-cli list` + `show_studio` no Screensaver e **147/147** testes passando.
- **`v3.3.2` – `v3.3.3` (*Audio WASAPI Hot-Swap + Instalador Integrado + Toggle Padrão*):** Troca automática de saída de áudio + espectro real de 32 bandas, instalador integrado sem pop-up prévio e toggle-off nos perfis rápidos.
- **`v3.3.0` – `v3.3.1` (*Ultra-Light StudioUI `-98,9%` CPU*):** WebView2 aberto reduzido de `5,70%` → `0,06%` CPU (shaders *Hover-Only*, gradiente estático, `ResizeObserver`) + Cursor FX 100% click-through em 279 Hz nativo.
- **`v3.2.0` – `v3.2.1`:** Modo Reunião (`Ctrl+Alt+F`), Regras por Aplicativo (`.exe`), Presets de Setup Integrados e WebView2 `MemoryUsageTargetLevel.Low`.
- **`v3.0.0` – `v3.1.1` (*Centurion 400 + Win11 26H1 + Galeria SHA-256*):** **400 efeitos únicos de Cursor FX**, Barra Transparente `ExplorerTAP` (`TranslucentTB 2026.4`), Galeria Oficial (`gallery-v1`), Painel de Saúde e Pop-up de Auto-Update.