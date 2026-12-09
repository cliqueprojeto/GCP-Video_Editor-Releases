# GCP-Video Editor — Canal Oficial de Releases e Atualizações

Este repositório público distribui os instaladores oficiais e o canal de atualizações diretas dentro do aplicativo do **GCP-Video Editor**, desenvolvido por **Bruno Albertini | Gestão Cultural Pro** ([www.gestaoculturalpro.com.br](https://www.gestaoculturalpro.com.br)).

O código-fonte completo e o histórico de desenvolvimento estão disponíveis na [branch pública `codigo-fonte`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/tree/codigo-fonte).

## ⬇️ Baixar a última versão (`v1.13.3`)

O arquivo `SHA256SUMS.txt` contém os hashes para conferir a integridade de cada pacote.

| Sistema | Instalador | Como instalar |
|---|---|---|
| **BigLinux, Arch Linux, Manjaro, CachyOS** | [`gcp-video-editor-bin-1.13.3-1-x86_64.pkg.tar.zst`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-bin-1.13.3-1-x86_64.pkg.tar.zst) | 2 cliques no arquivo para instalar pelo gerenciador de pacotes. |
| **Debian, Ubuntu, Linux Mint, Pop!_OS** | [`gcp-video-editor_1.13.3_amd64.deb`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor_1.13.3_amd64.deb) | 2 cliques e escolha **Instalar**. |
| **Fedora, openSUSE, RHEL** | [`gcp-video-editor-1.13.3-1.x86_64.rpm`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-1.13.3-1.x86_64.rpm) | 2 cliques e escolha **Instalar**. |
| **Linux Universal (Portátil)** | [`gcp-video-editor-1.13.3-linux-x86_64.tar.gz`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-1.13.3-linux-x86_64.tar.gz) | Extraia e execute `./install-linux.sh`. |
| **Android (Celulares e Tablets)** | [`GCP-Video-Editor-1.13.3-Android.apk`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.3-Android.apk) | APK assinado com chave permanente (`arm64` + `armv7` + `x86_64`). |
| **Windows 10 / 11 (x64)** | [`GCP-Video-Editor-1.13.3-Windows-x64-Setup.exe`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.3-Windows-x64-Setup.exe) | 2 cliques para instalar. |
| **macOS Apple Silicon (M1–M4)** | [`GCP-Video-Editor-1.13.3-macOS-arm64.dmg`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.3-macOS-arm64.dmg) | Abra o `.dmg` e arraste para **Aplicativos**. |
| **macOS Intel (x86_64)** | [`GCP-Video-Editor-1.13.3-macOS-x86_64.dmg`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.13.3-macOS-x86_64.dmg) | Abra o `.dmg` e arraste para **Aplicativos**. |

A versão **1.13.3** deixa a **prévia WebView como padrão**, com reprodução fluida, cortes sem tela preta e **som sincronizado com a imagem**. Também traz a **timeline acompanhando a agulha** durante a reprodução, **latência de áudio ajustável**, **áudio alinhado desde o primeiro quadro** em gravações de OBS, telas e celulares, **exportação de áudio mais precisa** e **clipes com FPS diferentes ajustados ao projeto**. O motor nativo FFmpeg segue disponível como opção experimental, agora com mixer de som próprio. Quem já tem o app instalado recebe o aviso e atualiza direto pelo aplicativo. [Notas da versão](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/tag/v1.13.3)

Página completa da última versão: [Releases (`latest`)](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest)

## 🔄 Atualizações diretas no aplicativo

- O **GCP-Video Editor** verifica automaticamente este canal público ao abrir (e a cada 30 minutos enquanto aberto), baixa o instalador exato do seu sistema operacional, confere o hash `SHA-256` e atualiza por cima sem perder projetos.
- **Linux portátil:** a partir da versão 1.9.0, o atualizador identifica a instalação portátil, aplica o pacote universal no mesmo local e reabre o aplicativo.
- **Android (`1.6.1+`):** o APK agora usa chave de assinatura permanente de produção. Quem estava na versão `1.5.1` ou anterior faz apenas uma migração única (exportar projetos → desinstalar a versão antiga → instalar a `1.6.1`). Da `1.6.1` em diante, todas as futuras atualizações são instaladas diretamente dentro do app.

---

**Autor:** Bruno Albertini | Gestão Cultural Pro — [www.gestaoculturalpro.com.br](https://www.gestaoculturalpro.com.br)
