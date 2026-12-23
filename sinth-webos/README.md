# Sinth WebOS

Desktop web da Sinth — interface em janelas, barra de tarefas, menu e
aplicativos, direto no navegador, sem instalar nada.

- **Desktop:** [desktop.html](desktop.html) (original, Beta 1.0)
- **Preview:** [index.html](index.html)
- **Terminal · Sinth OS:** [sinth-os/index.html](sinth-os/index.html)
- **Histórico de versões:** [CHANGELOG.md](CHANGELOG.md)
- **Arquitetura e roadmap:** [../docs/SINTH-WEBOS.md](../docs/SINTH-WEBOS.md)
- **No site Sinth:** https://linkialex-star.github.io/SINTH-S/webos/

## Sinth OS — terminal com kernel Linux real (atualização de 23/12/2026)

O Sinth WebOS ganhou um **terminal de verdade**: o **Sinth OS 1.0 (WebOS
Edition)**, distro própria e leve, estilo Termux, rodando sobre um **kernel
Linux real (7.3.10-0-virt)** num PC x86 emulado em WebAssembly (v86) dentro
do navegador. Não é shell simulado: o que se digita vai para a serial do
kernel.

- **Onde abrir:** ícone **Terminal** na área de trabalho ou no dock da página
  do Sinth WebOS — no site Sinth
  (https://linkialex-star.github.io/SINTH-S/webos/) e na cópia deste
  repositório em [`sinth-os/`](sinth-os/index.html). O
  [desktop original](desktop.html) segue intacto ao lado.
- **Sistema:** base Alpine, usuário `xcape@sinth`, bash, sudo sem senha,
  MOTD em português, `neofetch`/`sinthfetch`, `help`. Ferramentas Linux
  esperadas pré-instaladas (89 pacotes): coreutils/busybox, nano, curl,
  iproute2, procps, htop, jq, less, tar/xz/zip/unzip, make, util-linux.
- **Pacotes:** `pkg` estilo Termux e `sudo apt update` / `apt install` de
  verdade, instalando pacotes reais (.apk assinados) do repositório Sinth
  curado (34 pacotes: git, openssh, tmux, tree, strace, rsync, wget,
  sqlite, lua, socat…), servido pela própria página via service worker. A
  camada `apt` traduz a sintaxe para o gerenciador real (apk) — declarado
  no `apt --help`, não disfarçado.
- **Desktop com comportamento Linux:** janela arrastável,
  minimizar/maximizar/fechar, foco captura o teclado, **Ctrl+Alt+T** abre o
  terminal, **Alt+Tab** alterna, **Super** abre, Alt+F4/F10, Ctrl+C
  interrompe (SIGINT), **Ctrl+Shift+C/V** copia/cola, seleção com mouse.
- **Evidência de teste** (mesma imagem publicada, emulador em Node):
  `uname` → `Linux sinth 7.3.10-0-virt … i686`;
  `sudo apt update` → `OK: 123 distinct packages available`;
  `pkg install tree` instalou e rodou.

### Limites honestos

- Primeiro boot baixa ~22 MB (kernel + initramfs em chunks) e guarda em
  cache via service worker; o boot leva alguns segundos.
- A sessão vive na memória: recarregar a página reinicia o sistema, sem
  persistência ainda. Emulador x86 32-bit, 512 MB de RAM.
- A rede online do guest passa pelo navegador (CORS): o repositório Sinth
  sempre funciona; sites externos podem falhar conforme o destino.
- Nada é instalado no aparelho do visitante. Nenhuma senha ou chave
  privada faz parte desta publicação — a chave de assinatura do
  repositório de pacotes nunca é publicada.

### Histórico

- **23/12/2026** — Sinth OS 1.0: terminal com kernel Linux real publicado
  no site Sinth e copiado para este repositório (`sinth-webos/sinth-os/`),
  com estas notas nos dois lugares.
- Antes, o terminal do desktop era um shell virtual demonstrativo,
  restrito ao workspace — substituído em função pelo Sinth OS, sem apagar
  o desktop original.
