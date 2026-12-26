# GCP-Video Editor — Canal Oficial de Releases e Atualizações

Este repositório público distribui os instaladores oficiais e o canal de atualizações diretas dentro do aplicativo do **GCP-Video Editor**, desenvolvido por **Bruno Albertini | Gestão Cultural Pro** ([www.gestaoculturalpro.com.br](https://www.gestaoculturalpro.com.br)).

O código-fonte completo e o histórico de desenvolvimento estão disponíveis na [branch pública `codigo-fonte`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/tree/codigo-fonte).

## ⬇️ Baixar a última versão (`v1.15.0`)

O arquivo `SHA256SUMS.txt` contém os hashes para conferir a integridade de cada pacote.

| Sistema | Instalador | Como instalar |
|---|---|---|
| **BigLinux, Arch Linux, Manjaro, CachyOS** | [`gcp-video-editor-bin-1.15.0-1-x86_64.pkg.tar.zst`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-bin-1.15.0-1-x86_64.pkg.tar.zst) | 2 cliques no arquivo para instalar pelo gerenciador de pacotes. |
| **Debian, Ubuntu, Linux Mint, Pop!_OS** | [`gcp-video-editor_1.15.0_amd64.deb`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor_1.15.0_amd64.deb) | 2 cliques e escolha **Instalar**. |
| **Fedora, openSUSE, RHEL** | [`gcp-video-editor-1.15.0-1.x86_64.rpm`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-1.15.0-1.x86_64.rpm) | 2 cliques e escolha **Instalar**. |
| **Linux Universal (Portátil)** | [`gcp-video-editor-1.15.0-linux-x86_64.tar.gz`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/gcp-video-editor-1.15.0-linux-x86_64.tar.gz) | Extraia e execute `./install-linux.sh`. |
| **Android (Celulares e Tablets)** | [`GCP-Video-Editor-1.15.0-Android.apk`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.15.0-Android.apk) | APK assinado com chave permanente (`arm64` + `armv7` + `x86_64`). |
| **Windows 10 / 11 (x64)** | [`GCP-Video-Editor-1.15.0-Windows-x64-Setup.exe`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.15.0-Windows-x64-Setup.exe) | 2 cliques para instalar. |
| **macOS Apple Silicon (M1–M4)** | [`GCP-Video-Editor-1.15.0-macOS-arm64.dmg`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.15.0-macOS-arm64.dmg) | Abra o `.dmg` e arraste para **Aplicativos**. |
| **macOS Intel (x86_64)** | [`GCP-Video-Editor-1.15.0-macOS-x86_64.dmg`](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest/download/GCP-Video-Editor-1.15.0-macOS-x86_64.dmg) | Abra o `.dmg` e arraste para **Aplicativos**. |

A versão **1.15.0** torna as **permissões do macOS diretas**, em Macs Intel e Apple Silicon: um botão **Permitir** para microfone, câmera e notificações, com a pergunta do próprio sistema na hora do clique, e permissões que continuam valendo nas próximas atualizações. O app também passa a **avisar pelo sistema** quando sai uma versão nova e quando a exportação termina. Quem já tem o app instalado recebe o aviso e atualiza direto pelo aplicativo. [Notas da versão](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/tag/v1.15.0)

A versão **1.14.0** deixou a **exportação até 4× mais rápida**: os trechos sem efeitos vão do decodificador direto ao codificador, e um **cronômetro regressivo ou progressivo** mostra quanto falta e a hora de término. O **FFmpeg agora vem embutido nos instaladores de Windows e macOS** (nativo para Apple Silicon e Intel), as **transições podem ir para qualquer lado do clipe ou para os dois**, a nova aba **Camadas** permite **editar, ocultar e remover efeitos, máscaras e transições** (também pelo botão direito ou toque longo) e o **áudio separado fica sincronizado** na prévia. Quem já tem o app instalado recebe o aviso e atualiza direto pelo aplicativo. [Notas da versão](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/tag/v1.14.0)

Página completa da última versão: [Releases (`latest`)](https://github.com/cliqueprojeto/GCP-Video_Editor-Releases/releases/latest)

## 🔄 Atualizações diretas no aplicativo

- O **GCP-Video Editor** verifica automaticamente este canal público ao abrir (e a cada 30 minutos enquanto aberto), baixa o instalador exato do seu sistema operacional, confere o hash `SHA-256` e atualiza por cima sem perder projetos.
- **Linux portátil:** a partir da versão 1.9.0, o atualizador identifica a instalação portátil, aplica o pacote universal no mesmo local e reabre o aplicativo.
- **Android (`1.6.1+`):** o APK agora usa chave de assinatura permanente de produção. Quem estava na versão `1.5.1` ou anterior faz apenas uma migração única (exportar projetos → desinstalar a versão antiga → instalar a `1.6.1`). Da `1.6.1` em diante, todas as futuras atualizações são instaladas diretamente dentro do app.

---

**Autor:** Bruno Albertini | Gestão Cultural Pro — [www.gestaoculturalpro.com.br](https://www.gestaoculturalpro.com.br)
