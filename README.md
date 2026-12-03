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
1. Acesse a [última release](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest) e baixe **`AuroraWallpaper-Setup-3.3.3.exe`**.
2. Execute o instalador (abre direto no assistente moderno, sem pop-up prévio; instala em `%LOCALAPPDATA%\Programs\AuroraWallpaper` **sem exigir UAC**, ou para todos os usuários dentro do próprio assistente).
3. O instalador registra automaticamente o protocolo `aurora://` e opcionalmente a inicialização silenciosa na bandeja (`--tray`).

### Opção 2 — Pacote Portátil Self-Contained (`.zip`)
1. Baixe **`AuroraWallpaper-3.3.3-win-x64-self-contained.zip`**.
2. Extraia para qualquer pasta do seu usuário e execute `AuroraWallpaper.exe` (.NET 10 x64 já embutido).

---

## Verificação de Integridade (`SHA256SUMS.txt`)

```powershell
(Get-FileHash .\AuroraWallpaper-Setup-3.3.3.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt
```

---

## Destaques Recentes

- **`v3.3.3` (*Instalador Integrado + Toggle Padrão nos Perfis*):** Escolha de modo *Só para mim / Todos os usuários* integrada dentro do assistente do instalador (sem pop-up prévio) + clicar novamente no modo ativo (ou em **`Voltar ao Padrão`**) em *Configurações* restaura o perfil **Padrão (`Balanced`)**.
- **`v3.3.2` (*Barra Neon Áudio-Reativa WASAPI + Hot-Swap Automático*):** Reconexão automática ao trocar saída de áudio do Windows (caixa ↔ fone USB ↔ Voicemod), suporte 24-bit PCM, ganho perceptual com *noise gate* no FFT e espectro real de 32 bandas nos 4 efeitos de áudio da barra (`144` testes passando).
- **`v3.3.0` – `v3.3.1` (*Ultra-Light StudioUI `-98,9%` CPU*):** Queda de `5,70%` → `0,06%` CPU no WebView2 com a janela aberta (shaders *Hover-Only*, gradiente estático sem `blur-[140px]` animado, `ResizeObserver` nos canvases) + Cursor FX 100% click-through em 279 Hz nativo.
- **`v3.2.0` – `v3.2.1` (*Ultra-Performance, 100% PT/EN, Focus Mode, Per-App Rules & Saved Setups*):** Perfil lean + `MemoryUsageTargetLevel.Low` no WebView2, tradução 100% `PT-BR ↔ EN-US`, **Modo Reunião / Boss Key (`Ctrl+Alt+F`)**, **Regras por Aplicativo (`.exe`)** e **Presets de Setup Integrados**.
- **`v3.1.0` – `v3.1.1`:** Pop-up automático de atualização, Galeria Oficial (`gallery-v1` com SHA-256 + anti-ZipSlip), Export/Import `.aurora-profile.json`, Painel de Saúde e Central `/docs`.
- **`v3.0.0` – `v3.0.3` (*Centurion 400 + Win11 26H1*):** **400 efeitos únicos de Cursor FX** (`100×4` + `.ANI` 30 FPS + `21` sons) e Barra Transparente `ExplorerTAP` (`TranslucentTB 2026.4`).