# GCP-Video Editor — Canal Oficial de Releases e Atualizações

Este repositório público distribui os instaladores oficiais e o canal de atualizações diretas dentro do aplicativo do **GCP-Video Editor**, desenvolvido por **Bruno Albertini | Gestão Cultural Pro** ([www.gestaoculturalpro.com.br](https://www.gestaoculturalpro.com.br)).

O código-fonte completo e o histórico de desenvolvimento estão disponíveis na [branch pública `codigo-fonte`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/tree/codigo-fonte).

## ⬇️ Baixar a última versão (`v1.13.0`)

O arquivo `SHA256SUMS.txt` contém os hashes para conferir a integridade de cada pacote.

| Sistema | Instalador | Como instalar |
|---|---|---|
| **BigLinux, Arch Linux, Manjaro, CachyOS** | [`gcp-video-editor-bin-1.13.0-1-x86_64.pkg.tar.zst`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-bin-1.13.0-1-x86_64.pkg.tar.zst) | 2 cliques no arquivo para instalar pelo gerenciador de pacotes. |
| **Debian, Ubuntu, Linux Mint, Pop!_OS** | [`gcp-video-editor_1.13.0_amd64.deb`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor_1.13.0_amd64.deb) | 2 cliques e escolha **Instalar**. |
| **Fedora, openSUSE, RHEL** | [`gcp-video-editor-1.13.0-1.x86_64.rpm`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-1.13.0-1.x86_64.rpm) | 2 cliques e escolha **Instalar**. |
| **Linux Universal (Portátil)** | [`gcp-video-editor-1.13.0-linux-x86_64.tar.gz`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-1.13.0-linux-x86_64.tar.gz) | Extraia e execute `./install-linux.sh`. |
| **Android (Celulares e Tablets)** | [`GCP-Video-Editor-1.13.0-Android.apk`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.0-Android.apk) | APK assinado com chave permanente (`arm64` + `armv7` + `x86_64`). |
| **Windows 10 / 11 (x64)** | [`GCP-Video-Editor-1.13.0-Windows-x64-Setup.exe`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.0-Windows-x64-Setup.exe) | 2 cliques para instalar. |
| **macOS Apple Silicon (M1–M4)** | [`GCP-Video-Editor-1.13.0-macOS-arm64.dmg`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.0-macOS-arm64.dmg) | Abra o `.dmg` e arraste para **Aplicativos**. |
| **macOS Intel (x86_64)** | [`GCP-Video-Editor-1.13.0-macOS-x86_64.dmg`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.0-macOS-x86_64.dmg) | Abra o `.dmg` e arraste para **Aplicativos**. |

A versão **1.13.0** traz **narração ao vivo vendo o vídeo na mesma janela** com barra destacada de **Pausar/Retomar e Parar**, novo motor de **filtros e efeitos (VFX) reais por pixel** em todos os sistemas, **texto escrito à mão** (**Giz na Lousa**, **Pincel Artístico**, **Caneta** e **Marca-Texto**) + **20 novos textos animados temáticos** (Jornalístico, Esportivo, Festas, Aberturas, Educativo e Redes Sociais), **18 Frames & Molduras de Vídeo** (Reels/TikTok/Shorts, Feed, YouTube, Live, Plantão, Placar, Festas, Quadro Negro/Branco, Cinema e Câmera), **12 botões animados com cores personalizáveis** (**Like 👍**, **Dislike 👎**, **Inscreva-se ▶**, **Sininho 🔔** e **Combo Creator**), **captura de atalhos direto pelo teclado**, **formas com desenho progressivo em tela**, **áudios contextuais automáticos**, **Sincronizar e Separar Áudio corrigidos**, **Auto-Ducking e Normalizar Volume (-14 LUFS)** reais no preview e exportação, **marcadores em faixa dedicada** e **Corte de Silêncio separado na trilha de áudio** no Estúdio de IA. [Notas da versão](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/tag/v1.13.0)

Página completa da última versão: [Releases (`latest`)](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest)

## 🔄 Atualizações diretas no aplicativo

- O **GCP-Video Editor** verifica automaticamente este canal público ao abrir (e a cada 30 minutos enquanto aberto), baixa o instalador exato do seu sistema operacional, confere o hash `SHA-256` e atualiza por cima sem perder projetos.
- **Linux portátil:** a partir da versão 1.9.0, o atualizador identifica a instalação portátil, aplica o pacote universal no mesmo local e reabre o aplicativo.
- **Android (`1.6.1+`):** o APK agora usa chave de assinatura permanente de produção. Quem estava na versão `1.5.1` ou anterior faz apenas uma migração única (exportar projetos → desinstalar a versão antiga → instalar a `1.6.1`). Da `1.6.1` em diante, todas as futuras atualizações são instaladas diretamente dentro do app.

---

**Autor:** Bruno Albertini | Gestão Cultural Pro — [www.gestaoculturalpro.com.br](https://www.gestaoculturalpro.com.br)
