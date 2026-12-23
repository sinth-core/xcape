# Sinth WebOS — histórico de versões

## Sinth OS 1.0 — terminal com kernel Linux real (23/12/2026)

- Terminal de verdade no Sinth WebOS: kernel Linux 7.3.10-0-virt bootando
  em PC x86 emulado (v86/WebAssembly), distro Sinth OS leve estilo Termux
  sobre base Alpine, bash, sudo, `pkg` e `sudo apt update` instalando
  pacotes reais do repositório Sinth curado.
- Atalho Terminal na área de trabalho e no dock; janela com comportamento
  Linux (Ctrl+Alt+T, Alt+Tab, Super, Ctrl+C, Ctrl+Shift+C/V).
- Publicado no site Sinth e copiado para este repositório em
  `sinth-webos/sinth-os/`, preservando o desktop original. Notas completas
  e limites honestos em [README.md](README.md).

## 1.0.0-beta.1 — desktop ampliado

### Aplicativos adicionados
- **Terminal Sinth:** shell virtual local com comandos `help`, `ls`, `pwd`, `date`, `whoami`, `sysinfo`, `echo`, `mkdir`, `touch`, `cat`, `write`, `rm` e `clear`. Os comandos operam exclusivamente no workspace virtual Sinth; não executam comandos do sistema hospedeiro.
- **Gerenciador de Tarefas:** lista janelas/aplicativos, indica estado visível/minimizado e permite finalizar processos do próprio desktop.
- **Calendário e Agenda:** navegação mensal, seleção de datas, criação e exclusão de compromissos com persistência local.
- **Informações do Sistema:** versão, conectividade, janelas, estimativa de armazenamento e capacidades disponíveis no navegador.

### Integração
- Aplicativos registrados no menu Iniciar e no catálogo Programas.
- Continuidade das versões XP Luna, Windows 7 Aero e Windows 10 Tiles; interface responsiva e PWA preservadas.
- Versão de produto registrada como `1.0.0-beta.1`.

### Limites
- Terminal é um shell virtual restrito ao workspace, não um terminal Linux e não executa processos do dispositivo.
- Gerenciador não recebe métricas privilegiadas de CPU/RAM por processo; o navegador não as expõe.
- Calendário e arquivos permanecem locais ao navegador; não há sincronização multiusuário.
- Informações do sistema mostram somente métricas disponibilizadas pela Web Platform.

### Homologação em duas etapas
1. Testes estáticos: parsing do JavaScript, manifesto PWA, cache offline e registro dos aplicativos.
2. Testes E2E Chromium: comandos do terminal e CRUD virtual, calendário, gerenciador de tarefas, informações do sistema, persistência, aplicativos anteriores e erros de runtime.


## 0.10.0 — Workspace persistente e extensível

### Implementado nesta versão
- Ponte IndexedDB com migração inicial das chaves sinth-* do localStorage e espelhamento compatível; fallback automático quando IndexedDB não estiver disponível.
- Backup JSON local com exportação e restauração validada, limite de arquivo, confirmação e escopo restrito às chaves Sinth.
- Sinth Studio: editor local de HTML, CSS e JavaScript, persistência por linguagem, download do código e prévia em iframe sandbox sem acesso à origem do sistema.
- Explorador: criação de documentos e pastas, edição simples, exclusão para Lixeira, restauração e esvaziamento confirmado.
- Service Worker inclui o módulo de persistência no cache do shell.

### Limites deliberados
- IndexedDB recebe um espelho; localStorage permanece como camada síncrona de compatibilidade nesta etapa. A migração integral será gradual.
- Perfis autenticados, marketplace remoto, FTP, sincronização multiusuário e permissões corporativas exigem backend e não são simulados no GitHub Pages.
- IDE não equivale a ambiente profissional completo; execução ocorre em iframe sandbox com origem opaca.
- Arquivos e pastas são virtuais, sem acesso ao disco do aparelho.

### Validação
- CI amplia os testes estáticos e E2E em Chromium para IDE, backup, IndexedDB e persistência após recarga.
- Firefox, WebKit e dispositivos móveis permanecem fora da matriz automatizada atual.

## 0.9.1 — segurança e estabilidade

### Alterações implementadas nesta branch
- Writer: conteúdo HTML persistido é sanitizado antes de ser restaurado; a lista permitida mantém formatação textual básica e remove scripts, elementos ativos, atributos de evento e marcação não autorizada.
- Writer: links aceitam somente protocolos HTTP, HTTPS, mailto e tel; links restaurados passam pela mesma validação.
- Writer: exportação HTML usa conteúdo sanitizado; o estado de gravação informa sucesso ou falha de armazenamento, sem esconder erro de quota.
- Interface: nomes próprios Sinth Writer, Sinth Calc e Sinth Sheets evitam sugerir que pacotes oficiais de terceiros estejam incorporados.
- Landing page: link de código atualizado para a pasta mantida na branch main.
- E2E: adicionado cenário Chromium para carga maliciosa no Writer, preservação de formatação, persistência, reabertura e exportação HTML.

### Limites e validação
- Versão 0.9.1 incorporada à main; conferir o deploy antes de anunciar uma atualização pública.
- CSP estrita não foi ativada: o desktop ainda contém CSS e JavaScript inline, e uma política restritiva aplicada agora bloquearia o aplicativo. A migração para arquivos externos/hashes e a política de cabeçalhos devem ser tratadas como etapa própria.
- A sanitização reduz o risco de XSS no conteúdo do Writer, mas não substitui uma auditoria de segurança de todos os aplicativos e caminhos de importação/exportação.
- Testes E2E em Chromium não equivalem a homologação em Firefox, Safari/WebKit ou dispositivos móveis.

## 0.5.0 — Sinth Dark e ferramentas ampliadas

- Nova identidade Sinth Dark: preto/grafite, azul-claro para seleção e destaque, linhas retas e contraste reforçado.
- Wallpaper cósmico gerado para o Sinth, com wafer de silício e núcleo luminoso; abertura de apresentação com duração total de 3 segundos.
- Ícones de desktop reservados em coluna própria; janelas não se sobrepõem à área de ícones. Em telas pequenas, janelas começam abaixo dos atalhos.
- Menu Iniciar animado e botão circular com árvore; Painel de Controle acessível por ícone no desktop.
- Painel com aparência, volume de mídia do próprio ambiente, teste de som, gravação de tela via permissões do navegador, relógio/fuso horário e idioma.
- Idiomas Português (Brasil) e English (United States), com indicador PT/US na bandeja.
- Writer com edição rica básica, salvamento local e exportação TXT, HTML, RTF, DOCX e ODT.
- Calc/Excel com grade editável, fórmulas aritméticas e funções SUM, AVERAGE, MIN, MAX e COUNT, importação CSV e exportação CSV, TSV e XLSX.
- Paint com lápis, borracha, linha, retângulo, elipse, texto, importação de imagem, desfazer e exportação PNG.
- Navegador com campo de endereço/pesquisa e abertura em nova aba pelo navegador padrão do dispositivo.
- Transições de abertura, minimização, maximização e fechamento de janelas.

### Limites técnicos da versão 0.5.0
- O Sinth WebOS é um desktop web, não um sistema operacional instalado. Não controla o volume global do aparelho nem acessa livremente o sistema de arquivos.
- O controle de volume se aplica a elementos de áudio/vídeo da própria página; o teste de som é local. A gravação depende de HTTPS, suporte a MediaRecorder e permissão explícita do navegador.
- O módulo Navegador não é o Firefox nem inclui seu motor; encaminha URLs para o navegador do dispositivo.
- Writer e planilhas são editores próprios simplificados; DOCX/ODT e XLSX são formatos de intercâmbio básicos, não equivalem a toda a compatibilidade dos aplicativos oficiais. Fórmulas suportadas estão documentadas na interface.
- Arquivos e preferências permanecem no armazenamento local do navegador.

# Sinth WebOS — histórico de versões

## 0.1.0 — primeira versão pública

- Direção visual revisada: referências estéticas a Windows XP, Windows 7 e Windows 10 — paleta azul/verde viva, brilho Aero, janelas claras, botão Iniciar verde, barra azul translúcida e menu de aplicativos em blocos.
- Wallpaper e ícones estilizados construídos no próprio projeto com CSS e caracteres; sem uso de ativos oficiais ou logotipos.
- Desktop web inicial com área de trabalho e identidade visual própria Sinth.
- Janelas com foco, movimentação, minimização, maximização e fechamento.
- Barra de tarefas e menu de aplicativos.
- Aplicativos iniciais: Arquivos (demonstração), Notas com persistência local, Terminal demonstrativo, Calculadora, Configurações e Sobre.
- Interface visual original inspirada em convenções de desktops clássicos; sem ativos oficiais de terceiros.

### Limitações conhecidas

- Esta versão é um shell de desktop executado no navegador, não uma distribuição Linux nem um kernel Linux em execução.
- O Terminal é demonstrativo e não executa comandos do sistema hospedeiro.
- O Explorador de Arquivos ainda usa conteúdo de demonstração; operações reais de arquivos e armazenamento virtual persistente estão no roadmap.

 
## 0.2.0 — identidade visual clássica e landing page renovada

- Reformulada a página pública com linguagem visual azul/céu/verde, tipografia Segoe UI, cartões claros e preview alinhado ao desktop.
- Atualizada a identidade do desktop: wallpaper original com céu azul e colinas verdes, janelas claras, molduras azuladas, controles com volume, barra Aero azul e botão Iniciar verde.
- Atualizados título, metadados, textos de versão e apresentação para 0.2.0.
- Preservados os aplicativos existentes e suas limitações documentadas.
- Não foram copiados logotipos, wallpapers ou ícones oficiais de terceiros.

### Limitações mantidas
- Shell executado no navegador; não é um sistema operacional instalado.
- Terminal permanece demonstrativo, sem kernel Linux conectado.
- Explorador ainda não implementa um sistema de arquivos virtual completo.


## 0.2.1 — correção de identidade visual e sessões independentes

- Debug da cascata CSS: removidas as revisões conflitantes acumuladas no desktop; uma folha de estilos única passa a controlar a interface.
- Sessão XP Luna: janelas azuis, barra azul, botão Iniciar verde e menu clássico.
- Sessão Windows 7 Aero: janelas e barra translúcidas, desfoque, reflexos e botão Iniciar circular.
- Sessão Windows 10 Tiles: barra escura, menu Iniciar escuro e grade de blocos coloridos.
- Seletor XP / 7 Aero / 10 Tiles no desktop e nas Configurações; preferência salva localmente no navegador.
- Mantidas as limitações funcionais já documentadas: terminal demonstrativo e explorador de arquivos de exemplo.


## 0.3.0 — experiência adaptável por dispositivo

- Layout específico para telefone: aplicativos ocupam a área útil como telas de trabalho, com barra inferior compacta, menu adaptado e controles maiores para toque.
- Layout para tablets: janelas com dimensões intermediárias, controles ampliados, ícones reorganizados e menu dimensionado para uso tátil.
- Layout desktop preservado: janelas livres, arraste com mouse, barra de tarefas e menu completo.
- Ajuste ao redimensionamento e à rotação da tela; janelas são reposicionadas para permanecer na área visível.
- Suporte a áreas seguras (notch e indicadores de gesto), altura dinâmica de viewport e preferência por movimento reduzido.
- As três sessões visuais (XP Luna, Windows 7 Aero e Windows 10 Tiles) permanecem disponíveis nos três formatos.


## 0.4.0 — menu compacto, bandeja do sistema e aplicativos

- Menu Iniciar compacto, com acesso aos programas instalados, Documentos, Configurações e Finalizar sessão.
- Área de trabalho simplificada: apenas Documentos, Lixeira e Programa.
- Bandeja à direita da barra de tarefas com indicador de conexão à Internet e atalhos para aplicativos em segundo plano.
- LibreOffice Writer adaptado: edição de texto e salvamento local.
- LibreOffice Calc e Excel adaptados: planilhas editáveis e armazenamento local no navegador.
- Firefox integrado como navegador web experimental, com opção de abrir páginas em nova aba quando o site bloquear incorporação.
- Paint adaptado: desenho por toque ou mouse, escolha de cor e espessura e exportação PNG.
- Explorador com Documentos e Lixeira virtuais, com criação de pastas/itens, exclusão e restauração.
- Finalização de sessão com tela de encerramento e opção de iniciar novamente.
- Mantidas as três sessões visuais e os layouts responsivos.

### Limitações da versão 0.4.0
- Os aplicativos de produtividade são implementações simplificadas no navegador, não pacotes oficiais LibreOffice, Microsoft Excel ou Mozilla Firefox.
- Writer salva conteúdo no armazenamento local; exportação ODT/DOCX ainda não integrada.
- Calc/Excel salvam a grade localmente; importação/exportação XLSX/ODS e cálculo de fórmulas ainda não integrados.
- O navegador depende do suporte de cada site a iframes; abrir em nova aba é a alternativa.
- Documentos e Lixeira são um workspace virtual no navegador, não acesso irrestrito ao armazenamento do dispositivo.
- O indicador de Internet reflete o estado de rede reportado pelo navegador, não uma medição de velocidade.


## 0.4.1 — correções de funcionamento

- Firefox: removida a dependência de iframe externo. A janela agora oferece pesquisa, atalhos e abertura em nova aba pelo navegador do dispositivo; informa quando o bloqueio de pop-ups impede a navegação.
- Corrigido o retorno da abertura de abas, evitando falso aviso de bloqueio.
- Área de trabalho: aplicativos abrem com um clique, inclusive em dispositivos de toque.
- Configurações: seletor de sessão também funciona dentro da janela dinâmica.
- Writer: conteúdo tratado como texto simples no armazenamento local, com opção de baixar TXT.
- Paint: preservação do desenho no armazenamento local, além da exportação PNG.
- Calculadora: substituída a avaliação dinâmica de código por um parser aritmético com precedência e parênteses.
- Explorador: controles de criação aparecem apenas em Documentos; Lixeira oferece esvaziamento e restauração.
- Verificação estática da sintaxe JavaScript após as correções.

### Limitações mantidas
- Firefox é um lançador web que utiliza o navegador do dispositivo; não incorpora o motor Firefox.
- Calc/Excel continuam como grades editáveis com salvamento local, sem motor de fórmulas nem importação/exportação XLSX/ODS.
- Writer ainda não exporta ODT/DOCX; oferece TXT.
- Documentos e Lixeira são virtuais e locais ao navegador.


## 0.9.0 — Enterprise Web Workspace

### Entregue nesta etapa
- Landing page redesenhada com identidade escura Sinth, contraste, tipografia responsiva e descrição técnica sem promessas indevidas.
- Aplicação PWA com manifesto, ícone original e Service Worker.
- Cache offline restrito ao shell e aos ativos explicitamente listados; navegação usa rede primeiro e fallback local para a página inicial.
- Botão de instalação exibido apenas quando o navegador oferece o evento de instalação.
- Aplicativo Integridade do Sistema com verificações reais de armazenamento local, Blob/URL, Canvas 2D, conectividade, contexto seguro, gravação de tela, clipboard, Service Worker e métricas de memória quando expostas.
- Diagnóstico local não transmite documentos nem resultados a servidores; último relatório é guardado no armazenamento local.
- Foco de teclado visível, respeito a preferência por movimento reduzido e layout adaptável do diagnóstico.
- Testes automatizados Node.js para sintaxe dos scripts, manifesto, ativos offline, presença do diagnóstico e controles de janela.
- Workflow GitHub Actions independente para validar o Sinth WebOS em pushes e pull requests.
- Interface chama o módulo de navegação de Navegador; não afirma incorporar o motor Firefox.

### Limites conhecidos e próximos marcos
- PWA/offline depende de HTTPS e de uma primeira visita online bem-sucedida. O cache não inclui conteúdo de sites externos, documentos remotos nem APIs.
- Persistência segue isolada por navegador/dispositivo; não existe sincronização multiusuário, SSO, RBAC ou administração central nesta versão.
- Diagnóstico mede capacidades expostas pelo navegador; não é auditoria de segurança do endpoint nem certificação enterprise.
- Writer/Calc/Excel/Paint continuam ferramentas web próprias. Exportações devem ser validadas em LibreOffice e Microsoft Office antes de declarar compatibilidade integral.
- Sem kernel Linux, execução de processos do host ou controle do sistema operacional nativo.
- Próxima fase: testes E2E em Chromium/Firefox/WebKit, armazenamento IndexedDB com migração e backup, política de segurança CSP, identidade/SSO e backend auditável.

### Validação
- Workflow automatizado da versão 0.9.0 executado com testes estáticos e E2E em Chromium (execução de referência: https://github.com/linkialex-star/xcape/actions/runs/50216734186).
- Cobertura limitada aos fluxos explicitamente listados no teste; homologação em Firefox, Safari/WebKit e dispositivos móveis permanece pendente.
