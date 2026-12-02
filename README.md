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
1. Acesse a [última release](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest) e baixe **`AuroraWallpaper-Setup-3.2.1.exe`**.
2. Execute o instalador (instala em `%LOCALAPPDATA%\Programs\AuroraWallpaper` **sem exigir permissão de Administrador / UAC**).
3. O instalador registra automaticamente o protocolo `aurora://` e opcionalmente a inicialização silenciosa na bandeja (`--tray`).

### Opção 2 — Pacote Portátil Self-Contained (`.zip`)
1. Baixe **`AuroraWallpaper-3.2.1-win-x64-self-contained.zip`**.
2. Extraia para qualquer pasta do seu usuário e execute `AuroraWallpaper.exe` (.NET 10 x64 já embutido).

---

## Verificação de Integridade (`SHA256SUMS.txt`)

```powershell
(Get-FileHash .\AuroraWallpaper-Setup-3.2.1.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt
```

---

## Destaques Recentes

- **`v3.2.1` (*Hotfix: VSync 100% Nativo 60–360 Hz no Cursor FX*):** Removido throttle artificial no `CursorFxOverlayWindow`, restaurando fluidez 100% nativa (até 279–360 Hz sem pulo de quadro) enquanto preserva todas as economias reais de RAM da `v3.2.0` (`-35%` Host, `-31%` Player, `-71%` Watchdog).
- **`v3.2.0` (*Ultra-Performance, 100% PT/EN, Focus Mode, Per-App Rules & Saved Setups*):** Perfil lean + `MemoryUsageTargetLevel.Low` no WebView2, tradução 100% `PT-BR ↔ EN-US`, **Modo Reunião / Boss Key (`Ctrl+Alt+F`)**, **Regras por Aplicativo (`.exe`)**, **Presets de Setup Integrados** (1 clique / `Ctrl+K`) e **143 testes passando**.
- **`v3.1.1` (*Full-App i18n, Startup Update Pop-up & Site Parity*):** Pop-up automático de nova atualização ao abrir o Studio (com changelog e 1-clique), tradução `PT-BR` ↔ `EN-US` nas **9 abas completas** do app e paridade 100% do site oficial.
- **`v3.1.0` (*Gallery, Profiles, Diagnostics & Global Docs*):** Galeria Oficial real (`gallery-v1`, 8 shaders WebGL2 verificados por SHA-256 + anti-ZipSlip), Export/Import `.aurora-profile.json`, Painel de Saúde em tempo real, Central `/docs`, GitHub Actions CI e **141 testes passando**.
- **`v3.0.3`:** Transparência da Barra de Tarefas no **Windows 11 26H1 (`Build 28000+`)** com `ExplorerTAP` base **TranslucentTB `2026.4`** e auto-recuperação.
- **`v3.0.0` – `v3.0.2` (*Centurion 400*):** **400 efeitos únicos de Cursor FX** (`100` Ponteiros 4x SSAA + `12` animados `.ANI` 30 FPS + `100` Auras física 279 Hz + `100` Cliques + `100` Rastros + `21` Sons).