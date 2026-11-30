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
1. Acesse a [última release](https://github.com/NiccolasMS/aurora-wallpaper-releases/releases/latest) e baixe **`AuroraWallpaper-Setup-3.1.0.exe`**.
2. Execute o instalador (instala em `%LOCALAPPDATA%\Programs\AuroraWallpaper` **sem exigir permissão de Administrador / UAC**).
3. O instalador registra automaticamente o protocolo `aurora://` e opcionalmente a inicialização silenciosa na bandeja (`--tray`).

### Opção 2 — Pacote Portátil Self-Contained (`.zip`)
1. Baixe **`AuroraWallpaper-3.1.0-win-x64-self-contained.zip`**.
2. Extraia para qualquer pasta do seu usuário e execute `AuroraWallpaper.exe` (.NET 10 x64 já embutido).

---

## Verificação de Integridade (`SHA256SUMS.txt`)

```powershell
# Calcula o hash SHA-256 do instalador baixado
(Get-FileHash .\AuroraWallpaper-Setup-3.1.0.exe -Algorithm SHA256).Hash.ToLowerInvariant()

# Compare com o conteúdo de SHA256SUMS.txt da mesma release
Get-Content .\SHA256SUMS.txt
```

---

## Requisitos do Sistema

| Requisito | Especificação |
| :--- | :--- |
| **Sistema Operacional** | Windows 10 (1903+) ou Windows 11 (`22H2`, `24H2`, `25H2`, `26H1 Build 28000+`) — x64 |
| **WebView2** | Microsoft Edge WebView2 Runtime (pré-instalado no Windows 11) |
| **GPU** | Compatível com DirectX 11/12 / WebGL2 |
| **Permissões** | Usuário padrão (sem UAC) |

---

## Destaques Recentes

- **`v3.1.0` (*Gallery, Profiles, Diagnostics & Global Docs*):** Galeria Oficial real (`gallery-v1`, 8 shaders WebGL2 verificados por SHA-256 + proteção anti-ZipSlip), Exportar/Importar Setups completos (`.aurora-profile.json`), Painel de Saúde & Diagnóstico Visual em tempo real (`WorkerW`, `ExplorerTAP`, detector de conflitos de shell, processos e botão Reinjetar TAP), suporte bilíngue `PT-BR` / `EN-US` no Studio e no site + Central pública `/docs` e **141 testes passando**.
- **`v3.0.3`:** Compatibilidade completa de transparência da Barra de Tarefas no **Windows 11 26H1 (`Build 28000+`)** com `ExplorerTAP` base **TranslucentTB `2026.4`**, checagem de `HRESULT` e auto-recuperação.
- **`v3.0.2`:** Auditoria completa das **100 Auras** com fase monotônica (`dt`), suavidade até **279 Hz** e animação contínua em repouso.
- **`v3.0.1`:** Cursores animados **`.ANI` a 30 FPS (18 frames)** aplicados diretamente via Win32 sem achatar frames.
- **`v3.0.0` (*Centurion 400 Edition*):** **400 efeitos únicos de Cursor FX** (`100` Ponteiros 4x SSAA + `100` Auras + `100` Cliques + `100` Rastros + `21` Sons).