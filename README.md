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
1. Acesse a [última release](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest) e baixe **`AuroraWallpaper-Setup-3.3.1.exe`**.
2. Execute o instalador (instala em `%LOCALAPPDATA%\Programs\AuroraWallpaper` **sem exigir permissão de Administrador / UAC**).
3. O instalador registra automaticamente o protocolo `aurora://` e opcionalmente a inicialização silenciosa na bandeja (`--tray`).

### Opção 2 — Pacote Portátil Self-Contained (`.zip`)
1. Baixe **`AuroraWallpaper-3.3.1-win-x64-self-contained.zip`**.
2. Extraia para qualquer pasta do seu usuário e execute `AuroraWallpaper.exe` (.NET 10 x64 já embutido).

---

## Verificação de Integridade (`SHA256SUMS.txt`)

```powershell
(Get-FileHash .\AuroraWallpaper-Setup-3.3.1.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt
```

---

## Destaques Recentes

- **`v3.3.1` (*Hotfix Click-Through + Ultra-Light StudioUI `-98,9%` CPU*):** Click-through 100% restaurado no `CursorFxOverlayWindow` no Windows 11 26H1 (`AllowsTransparency="True"` + 279 Hz nativo), mantendo intacta a redução de **`-98,9%` CPU** na janela do Studio (`5,70%` → `0,06%` no WebView2 via shaders *Hover-Only*, gradiente estático sem `blur-[140px]` animado e `ResizeObserver` nos canvases).
- **`v3.2.0` – `v3.2.1` (*Ultra-Performance, 100% PT/EN, Focus Mode, Per-App Rules & Saved Setups*):** Perfil lean + `MemoryUsageTargetLevel.Low` no WebView2, tradução 100% `PT-BR ↔ EN-US`, **Modo Reunião / Boss Key (`Ctrl+Alt+F`)**, **Regras por Aplicativo (`.exe`)**, **Presets de Setup Integrados** (1 clique / `Ctrl+K`) e **143 testes passando**.
- **`v3.1.0` – `v3.1.1`:** Pop-up automático de atualização, Galeria Oficial (`gallery-v1` com SHA-256 + anti-ZipSlip), Export/Import `.aurora-profile.json`, Painel de Saúde e Central `/docs`.
- **`v3.0.0` – `v3.0.3` (*Centurion 400 + Win11 26H1*):** **400 efeitos únicos de Cursor FX** (`100×4` + `.ANI` 30 FPS + `21` sons) e Barra Transparente `ExplorerTAP` (`TranslucentTB 2026.4`).