# XCAPE Radio

**Direção do produto:** uma rádio online. O site público é deliberadamente enxuto: identidade XCAPE, player da programação e acesso à transmissão. Não incluir portal de notícias, curiosidades, artigos ou seções editoriais.

**Diretriz atual:** o site público usa o player nativo XCAPE conectado ao stream HTTPS do AzuraCast/Azure. Spotify não fornece o áudio da rádio e não aparece como player principal; fica restrito a referências externas de rankings Top 10.

Plataforma web profissional para rádio online 24/7. O site público e o painel administrativo são construídos em React/TypeScript; a transmissão contínua é executada fora do navegador por AzuraCast, Liquidsoap e Icecast.

## Aplicação

- **Site do ouvinte:** player de rádio, controle de volume/mute, status, música atual, histórico de eventos e programação semanal.
- **Painel administrativo:** acesso por Supabase Auth em `/#admin`, com navegação para dashboard, biblioteca, playlists, AutoDJ, programação, transmissão, webcam, conexões, estatísticas, usuários e configurações. Dashboard, biblioteca, playlists, AutoDJ e configurações têm implementação funcional inicial; os demais módulos estão estruturados para a próxima etapa.
- **Biblioteca:** upload múltiplo para Supabase Storage privado, metadados no Postgres e sincronização de arquivos para a estação AzuraCast pela Edge Function.
- **AutoDJ:** execução 24 horas no AzuraCast/Liquidsoap. Fechar o painel ou desligar o computador do operador não interrompe a automação no servidor.
- **Segurança:** API key do AzuraCast e Supabase service role ficam nos secrets da Edge Function, nunca no frontend.

## Stack

- React 18 + TypeScript + Vite
- Tailwind CSS + lucide-react
- Supabase Auth, Postgres, Storage e Edge Functions
- AzuraCast + Liquidsoap + Icecast
- LiveKit/WebRTC previsto para a camada de vídeo ao vivo

## Desenvolvimento

1. Node.js 20+
2. `cp .env.example .env.local`
3. Preencha as variáveis públicas do Supabase e do stream.
4. `npm ci`
5. `npm run dev`

Sem credenciais, a interface abre, mas não há transmissão real nem dados persistidos.

## Publicação pelo próprio GitHub

O workflow `.github/workflows/pages.yml` compila o React e publica o site no GitHub Pages a cada push em `main`. O painel administrativo é acessível pelo botão **Área administrativa** e pela rota `/#admin`, compatível com hospedagem estática.

Para ativar a publicação, em **Settings → Pages**, selecione **GitHub Actions** como fonte. Em **Settings → Secrets and variables → Actions → Variables**, configure os valores públicos necessários para o build:

- `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` para autenticação e dados do painel.
- `VITE_RADIO_STREAM_URL` com a URL HTTPS pública do mount point Icecast/AzuraCast.
- `VITE_AZURACAST_NOWPLAYING_URL` com o endpoint público Now Playing da estação.
- `VITE_RADIO_STATION_NAME` (opcional; padrão `XCAPE`).

Esses valores `VITE_*` são incluídos no JavaScript público. Use somente URLs e chaves públicas; nunca coloque chaves AzuraCast, `service_role`, senhas ou tokens administrativos nessas variáveis. Configure credenciais privadas como secrets no backend/Edge Function.

O workflow de Pages executa `npm ci` e `npm run build` a cada push em `main`, envia `dist/` como artefato e publica via GitHub Actions. Para receber deploy, **Settings → Pages → Build and deployment → Source** deve estar definido como **GitHub Actions**; o `GITHUB_TOKEN` do workflow não tem permissão administrativa para criar essa configuração. O workflow de validação roda em pull requests. A URL esperada é `https://linkialex-star.github.io/xcape/`.

Se uma execução aparecer como `action_required` sem jobs, revise a política de Actions e as regras do repositório; esse bloqueio ocorre antes do YAML e não pode ser contornado pelo workflow. Se `Configure Pages` responder `404`, habilite Pages com **GitHub Actions** em **Settings → Pages**. Essas configurações são controladas pelo repositório, não pelo YAML.

Para transmissão real, provisionar uma estação AzuraCast, configurar AutoDJ/Liquidsoap, enviar faixas e criar playlists, habilitar um mount point público HTTPS e usar suas URLs nos valores acima. GitHub Pages só hospeda arquivos estáticos e GitHub Actions executa tarefas temporárias; nenhum deles mantém um AutoDJ ou stream 24/7. Sem um host de rádio persistente e endpoint acessível, o player e os dados de transmissão permanecem indisponíveis. Sob a restrição de não usar VPS, máquina própria ou outro serviço de hospedagem, o AutoDJ contínuo não é tecnicamente realizável.

Leia [docs/DEPLOY-XCAPE.md](docs/DEPLOY-XCAPE.md) para a integração posterior com Supabase e AzuraCast.

Arquitetura: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).


## Integração alternativa — Listen2MyRadio / Shoutcast

Em 15/12/2026 foi disponibilizado um servidor Shoutcast do Listen2MyRadio para a XCAPE. Esta é uma alternativa de transmissão externa à estação AzuraCast prevista originalmente no projeto.

### Dados não secretos do servidor

- **Protocolo:** Shoutcast
- **Hostname:** `uk15freenew.listen2myradio.com`
- **IP:** `37.157.242.101`
- **Porta:** `8131`
- **Página de administração Shoutcast:** [abrir painel do servidor](http://uk15freenew.listen2myradio.com:8131/index.html)
- **Páginas oficiais de audição:**
  - [xcape.radio12345.com](http://xcape.radio12345.com)
  - [xcape.radiostream321.com](http://xcape.radiostream321.com)
  - [xcape.radiostream123.com](http://xcape.radiostream123.com)

**Não versionar senhas:** a senha de transmissão e a senha administrativa não fazem parte deste README, do código-fonte, de variáveis `VITE_*), de commits ou de logs. Como essas credenciais foram compartilhadas em uma conversa, recomenda-se alterá-las no painel do provedor antes de colocar a estação em produção.

### Compatibilidade com o player XCAPE

O frontend já possui um player HTML5 baseado em `Audio()`. Ele aceita uma URL pública de áudio em `VITE_RADIO_STREAM_URL` ou no campo **URL pública do stream** das configurações da estação. Isso, por si só, não garante compatibilidade com qualquer hospedagem.

O material oficial do Listen2MyRadio informa que, no serviço gratuito, a escuta deve ocorrer nas páginas fornecidas pelo provedor; conexões externas por players próprios podem ser bloqueadas e o uso do stream fora da plataforma é restringido pelos termos do serviço. Consulte:
- [Tutorial oficial de transmissão e audição no serviço gratuito](https://mobile.listen2myradio.com/tutorials/Free%20Service%20-%20Broadcasting%20with%20Shoutcast%20DSP%20plugin.pdf)
- [Suporte oficial — problemas de escuta e conexões externas](https://www.listen2myradio.com/support.php)
- [Termos oficiais de uso](https://www.listen2myradio.com/company-terms-of-use.php)

**Decisão técnica para a conta atual:** não configurar o endereço IP/porta como fonte direta do player XCAPE, nem implementar proxy, iframe ou outro mecanismo para contornar a restrição do plano. A integração segura nesta etapa é oferecer, no site XCAPE, um link/botão que abra uma das páginas oficiais de audição do provedor. A reprodução continuará hospedada na página do Listen2MyRadio, não dentro do player nativo XCAPE.

Para habilitar reprodução nativa dentro do WebApp, será necessário confirmar com o provedor um plano/permissão que autorize explicitamente embedding e acesso direto ao stream, ou migrar para um servidor que forneça uma URL pública de áudio compatível com players HTML5. Após essa confirmação, testar a URL real em navegador, HTTPS/mixed content, tipo MIME, redirecionamentos e disponibilidade externa antes de ativar a configuração.

### AutoDJ e biblioteca musical: limites da integração

Os dados de hostname, IP, porta e painel Shoutcast não comprovam que a conta disponibilize AutoDJ, FTP de mídia, API de gerenciamento ou sincronização de playlists. Portanto:

- O servidor Listen2MyRadio pode ser tratado como destino de uma transmissão Shoutcast externa, por exemplo, de um software de transmissão ao vivo compatível.
- A biblioteca XCAPE no Supabase e as playlists do painel não passam a alimentar automaticamente o Listen2MyRadio.
- A sincronização de mídia, playlists e AutoDJ implementada atualmente no projeto continua específica para a integração AzuraCast.
- Não exibir **AutoDJ ativo** apenas porque o servidor Shoutcast está acessível. O estado do motor deve ser confirmado separadamente no provedor.
- Antes de prometer operação 24/7, confirmar se o plano oferece AutoDJ no servidor ou manter um encoder/automação compatível conectado continuamente.

### Próximas etapas

1. Alterar as duas credenciais expostas e guardá-las apenas no gerenciador seguro do operador.
2. Confirmar no painel do Listen2MyRadio se há AutoDJ e quais recursos estão incluídos na conta.
3. Manter os links oficiais de audição disponíveis na experiência pública XCAPE enquanto o plano não autorizar embedding.
4. Solicitar ao provedor confirmação expressa sobre reprodução em player HTML5 próprio e uso em domínio externo.
5. Se houver autorização, obter a URL direta oficial do stream e executar teste de reprodução antes de preencher `VITE_RADIO_STREAM_URL` ou `station_settings.stream_url`.
6. Manter AzuraCast como opção de evolução caso a XCAPE precise controlar biblioteca, playlists, rotação, crossfade e AutoDJ por integração de API.

**Status desta integração:** servidor Shoutcast identificado; páginas oficiais de audição identificadas; player nativo ainda não homologado; AutoDJ e sincronização XCAPE–Listen2MyRadio não comprovados. Não declarar a rádio integrada ou operacional dentro do WebApp até concluir os testes e confirmar as permissões do provedor.


## Limite operacional transparente

O código do site e a integração estão versionados neste repositório. A rádio só entra efetivamente no ar após conectar um projeto Supabase e uma estação AzuraCast hospedada. A interface não inventa status online quando o motor não está conectado.


## Diretriz visual e funcional

- O site público deve permanecer uma página de rádio online, com player em destaque e navegação mínima.
- Spotify não participa da reprodução da rádio; ver a seção atualizada de rankings Top 10.
- A transmissão Listen2MyRadio deve ser acessada pelos links oficiais listados neste documento, respeitando as limitações do plano gratuito.
- Painel administrativo: área protegida em `/#admin`, com monitor da saída AutoDJ; a integração real depende da conexão Supabase/AzuraCast.
- Não adicionar notícias, curiosidades musicais, portal de entretenimento, blog ou seções editoriais.


## Decisão de arquitetura — GitHub como centro do projeto e Azure para AutoDJ

**Registro: 16/12/2026**

A aplicação XCAPE volta a ser desenvolvida, versionada, validada e publicada a partir deste repositório. Lovable não faz parte do fluxo. O GitHub é a fonte oficial do código, documentação, CI/CD e publicação do site. A conta Azure com créditos será usada como infraestrutura do motor de rádio persistente, após a conexão segura por GitHub Actions.

### Arquitetura-alvo

- **GitHub:** código-fonte, issues, histórico, GitHub Actions e GitHub Pages.
- **GitHub Pages:** hospedagem do site público estático.
- **Azure Virtual Machine (Linux):** execução persistente do AzuraCast, Docker, Liquidsoap e Icecast para AutoDJ e streaming 24/7.
- **AzuraCast:** gerenciamento de estação, biblioteca, playlists, AutoDJ, metadados e stream.
- **GitHub Actions + OpenID Connect (OIDC):** autenticação federada no Azure para provisionar/atualizar recursos sem armazenar senha ou client secret no repositório.
- **GitHub Secrets/Variables:** somente identificadores e parâmetros de deploy; credenciais administrativas e segredos da estação permanecem no servidor/cofre apropriado.

### Regra de operação

GitHub Pages não executa processos de áudio persistentes. GitHub Actions executa tarefas temporárias e não deve ser usado como transmissor contínuo. O AutoDJ ficará no servidor Linux Azure, que permanece ligado e envia áudio pelo Icecast. O site no GitHub Pages consome somente a URL pública HTTPS do stream e o endpoint público de Now Playing.

### Provisionamento Azure — pendente de conexão

O repositório deve conter IaC (Bicep) e workflow manual para provisionar uma VM Linux e instalar AzuraCast. O provisionamento só deve ocorrer depois de confirmar assinatura, região, tamanho de VM, orçamento/créditos e identidade OIDC. Não criar recursos pagos sem a confirmação desses parâmetros.

Identificadores esperados para a conexão federada, configurados como GitHub Actions Variables:
- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_SUBSCRIPTION_ID`

O workflow usará `azure/login` com OIDC e permissões mínimas. Não criar nem solicitar senha da conta Azure, client secret ou credencial pessoal. Nunca inserir segredos em arquivos versionados, variáveis `VITE_*`, HTML ou JavaScript público.

### Etapas de execução

1. Corrigir e validar o build do site no GitHub Actions.
2. Confirmar assinatura Azure ativa, saldo/créditos, região e orçamento mensal aceitável.
3. Criar identidade de automação Azure com federação OIDC para este repositório e branch `main`.
4. Configurar os três identificadores Azure nas GitHub Actions Variables.
5. Provisionar VM Linux e disco persistente por IaC, com portas mínimas necessárias e SSH restrito.
6. Instalar e configurar AzuraCast; criar estação XCAPE, biblioteca, playlist pop e AutoDJ.
7. Configurar Icecast/mount HTTPS e endpoint Now Playing.
8. Integrar as URLs públicas ao site; testar em celular e desktop, com painel fechado.
9. Testar troca automática de faixas, reinício do serviço e recuperação após falha.
10. Atualizar este README com evidências, custos estimados e estado real da transmissão.

### Critérios de aceite do AutoDJ

- O mesmo stream é ouvido em dois dispositivos independentes.
- A música continua quando o navegador e o painel administrativo são fechados.
- Liquidsoap avança as faixas automaticamente sem intervenção.
- Playlists e biblioteca persistem após reinicialização.
- O status exibido corresponde ao servidor real.
- O stream é acessível por HTTPS e testado fora da rede Azure.
- Nenhuma senha, token ou chave privada é publicada.

### Estado em 16/12/2026

- Código e documentação no GitHub: **ativo**.
- GitHub Pages/Actions: workflow existente, mas última execução verificada falhou na etapa de validação do README; correção em andamento.
- Conta Azure com créditos: **informada pelo operador, ainda não conectada**.
- Identidade OIDC, assinatura, VM, AzuraCast e AutoDJ: **pendentes**.
- Stream XCAPE 24/7: **não confirmado ativo**.

## Atualização Azure — 16/12/2026

O operador iniciou no portal Azure a implantação da VM para o AutoDJ. A tela de implantação informou:
- Assinatura: `Azure subscription 1`
- Grupo de recursos: `Xperia`
- VM: `xcape`
- Imagem selecionada anteriormente: Ubuntu Server 24.04 LTS
- Região selecionada: Brazil South
- Recursos de rede exibidos como criados: rede virtual, interface de rede, IP público e grupo de segurança de rede.

**Atenção:** a tela recebida indicava implantação em andamento. Portanto, ainda não há confirmação de que a VM esteja em execução, de qual tamanho foi efetivamente provisionado, qual IP público foi atribuído ou de que o AzuraCast esteja instalado. O AutoDJ ainda não está ativo.

Foi adicionado o instalador idempotente `scripts/install-azuracast.sh` e o procedimento passo a passo em [docs/GUIA-AZURE-AZURACAST.md](docs/GUIA-AZURE-AZURACAST.md). A primeira instalação pode ser executada pelo portal Azure em **VM → Operações → Executar comando → RunShellScript**, sem SSH e sem compartilhar credenciais. A abertura das portas web e de streaming deve ser feita somente após a confirmação do estado da VM e seguindo o guia.

**Próxima validação necessária:** confirmar VM em execução, tamanho, IPv4 público e resultado do Run Command. Não registrar senhas, chaves SSH privadas ou tokens no repositório.
## Atualização de produto, branding e operação — 16/12/2026

### Identidade XCAPE

- Marca: **XCAPE RADIO**.
- Assinatura: **POP / URBAN · 24H**.
- Posicionamento: rádio digital independente, com curadoria Pop e Urban, linguagem visual premium e foco na experiência musical.
- Sistema visual: base grafite/preto, acentos violeta e azul elétrico, tipografia Space Grotesk, monograma X e assinatura compacta RADIO / MUSIC CULTURE.
- Favicon atualizado para o monograma X. Evitar portal de notícias, curiosidades, blog e excesso de seções editoriais.

### Player público e Studio

- A raiz index.html agora monta a aplicação React/Vite (src/main.tsx); a versão estática antiga com iframe Spotify foi substituída.
- O player público consome VITE_RADIO_STREAM_URL ou station_settings.stream_url e consulta VITE_AZURACAST_NOWPLAYING_URL / station_settings.nowplaying_url para música atual, estado e ouvintes.
- A entrada public/adm.html redireciona para o painel protegido /#admin.
- Na seção AutoDJ, o Studio apresenta um deck de monitoramento da saída pública do AzuraCast, com Play/Pause, Stop e volume, em linguagem visual inspirada no SAM Broadcaster. Esse deck apenas monitora o stream para o operador; não interrompe nem altera o motor AutoDJ no servidor.
- A biblioteca e as playlists usam Supabase e a Edge Function xcape-radio para sincronizar faixas e playlists com AzuraCast. A integração depende das credenciais privadas configuradas no backend.

### Spotify e rankings

- Não usar Spotify como fonte de áudio da rádio, fallback do AutoDJ ou player de transmissão.
- Spotify permanece somente em dois atalhos de consulta editorial: Top 10 Pop / Rock / Eletrônica Brasil e Top 10 Mais Tocadas no Brasil.
- Os atalhos apontam para consultas do Spotify; não são uma API de chart nem uma lista de posições sincronizada. Não publicar posições, reproduções ou nomes de faixas como ranking verificado sem fonte atual e data de referência.
- A programação musical contínua da XCAPE deve vir das playlists próprias carregadas no AzuraCast e executadas pelo AutoDJ.

### Azure — estado real e próximo vínculo

- Arquitetura confirmada: GitHub Pages entrega o site; VM Linux Azure executa Docker/AzuraCast, Liquidsoap e Icecast 24/7.
- O player do site e o monitor do Studio só funcionarão quando stream_url apontar para uma URL pública HTTPS real e nowplaying_url para o endpoint Now Playing da estação.
- A documentação anterior registra a VM xcape, Ubuntu 24.04 LTS, Brazil South e grupo de recursos Xperia, mas a implantação estava em andamento no último estado informado. Não declarar VM, AzuraCast, AutoDJ ou stream como ativos até confirmar execução e realizar teste externo.
- Não inserir IP, senha, token, chave SSH ou chave API privada no código público ou neste README. Segredos AzuraCast permanecem no Supabase Edge Function Secrets.
- O monitor administrativo é um ouvinte técnico da saída Icecast; controles reais de playlist, biblioteca e AutoDJ são enviados à integração backend/AzuraCast, não ao elemento de áudio do navegador.

### Validação de publicação

- O workflow GitHub Pages executa npm ci, npm run build e valida os assets de rádio existentes antes do deploy.
- Após cada alteração, conferir o resultado em Actions. A conclusão do commit não significa que o site já foi publicado.
- Critérios de aceite: player público toca o stream Azure em rede externa; música atual e status refletem Now Playing; AutoDJ continua com navegador/painel fechados; Studio monitora o mesmo stream; credenciais não aparecem no bundle.

## Acesso administrativo — Google OAuth

- Conta proprietária autorizada: `linkialex@gmail.com`.
- O login do Studio usa o botão **Continuar com Google**; autenticação por e-mail/senha foi retirada da interface.
- O frontend rejeita sessões de qualquer outro endereço. A Edge Function valida novamente o e-mail autorizado e exige perfil de equipe.
- A migration `supabase/migrations/202612160002_google_owner_auth.sql` promove a conta proprietária para `owner`.
- Para ativar OAuth, habilitar o provedor Google no Supabase Auth, cadastrar o callback no Google Cloud Console, adicionar a URL do GitHub Pages à allowlist e configurar `VITE_SUPABASE_URL` + `VITE_SUPABASE_ANON_KEY` nas Actions Variables. Instruções detalhadas em [docs/DEPLOY-XCAPE.md](docs/DEPLOY-XCAPE.md).
- Client Secret Google, Supabase service role e API key AzuraCast nunca devem ser commitados.

**Estado da ativação:** o fluxo de login Google e a restrição por e-mail estão implementados no código. O login real depende de habilitar o provedor no painel Supabase e inserir as credenciais OAuth/variáveis públicas, que não estão disponíveis no repositório.

## Registro de continuidade — acesso Google e próxima fase Azure — 16/12/2026

### Fase concluída no código: identidade e acesso administrativo

- A conta proprietária autorizada do XCAPE Studio é **linkialex@gmail.com**.
- O formulário de acesso por senha foi substituído pelo fluxo **Continuar com Google** (Supabase Auth OAuth).
- O frontend verifica o e-mail da sessão e encerra sessões de outras contas.
- A Edge Function `supabase/functions/xcape-radio` também verifica o e-mail autorizado antes de executar operações administrativas.
- Foi criada a migration `supabase/migrations/202612160002_google_owner_auth.sql` para promover o perfil da conta autorizada a `owner`.
- O endereço autorizado é uma regra de autorização, não uma credencial. Não registrar senha Google, Client Secret OAuth, chave service-role ou token no GitHub.

### Ativação externa ainda necessária

A implementação no repositório não configura automaticamente os serviços externos. Para o login Google funcionar em produção:
1. Aplicar a migration `202612160002_google_owner_auth.sql` no projeto Supabase.
2. Habilitar Google em Supabase Authentication → Providers.
3. Configurar Client ID e Client Secret no painel Supabase e o callback Supabase no Google Cloud Console.
4. Configurar a URL do GitHub Pages na allowlist de redirecionamentos do Supabase.
5. Definir `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` nas variáveis de build do GitHub Actions e publicar novamente.
6. Testar a conta proprietária e confirmar que uma conta Google diferente é recusada.

### Próxima fase: provisionar e validar o servidor de rádio Azure

Objetivo: deixar o AutoDJ XCAPE executando 24 horas no servidor, independente do navegador, painel administrativo ou computador do operador.

Ordem de execução:
1. No portal Azure, verificar o estado real da VM `xcape` no grupo de recursos `Xperia`, região Brazil South.
2. Confirmar tamanho da VM, estado de energia e IPv4 público atribuído.
3. Se estiver parada ou a implantação tiver falhado, corrigir o provisionamento antes de instalar serviços.
4. Executar o instalador versionado `scripts/install-azuracast.sh` pelo Run Command, conforme `docs/GUIA-AZURE-AZURACAST.md`.
5. Confirmar Docker e AzuraCast operacionais; abrir somente as portas necessárias, com regras de rede restritas e documentadas.
6. Criar a estação XCAPE e configurar biblioteca, playlists Pop/Urban e AutoDJ.
7. Obter a URL pública HTTPS do stream e o endpoint Now Playing.
8. Configurar as URLs no Supabase e no build do site; não publicar chaves privadas.
9. Testar o stream externamente, em dois dispositivos, e confirmar continuidade do AutoDJ após fechar o Studio e reiniciar os serviços.

### Estado honesto no fechamento deste registro

- Login Google restrito a `linkialex@gmail.com`: **implementado no código; ativação Supabase/OAuth pendente**.
- Migration de proprietário: **criada no repositório; aplicação no Supabase pendente**.
- VM Azure: **criada/iniciada conforme registro anterior; estado atual e IP público ainda precisam ser verificados no portal**.
- AzuraCast, estação XCAPE, AutoDJ 24/7 e stream HTTPS: **não confirmados operacionais**.
- Player público e monitor administrativo: **interface implementada; dependem das URLs reais e do servidor de áudio ativo**.

**Próxima ação do operador:** abrir Azure → Virtual Machines → `xcape` → Overview e compartilhar uma captura mostrando apenas o estado (Running/Stopped) e o IPv4 público. Ocultar IDs de assinatura, credenciais e outros dados sensíveis. A partir dessa evidência, seguir com a instalação e validação do AzuraCast.


## Continuidade da instalação Azure — regras de rede e Run Command — 16/12/2026

### Regras de entrada informadas pelo operador

O operador informou que adicionou ao Grupo de Segurança de Rede as seguintes regras de entrada:

- TCP 80 — HTTP — prioridade 300 — nome esperado: `Allow-AzuraCast-HTTP`.
- TCP 443 — HTTPS — prioridade 310 — nome esperado: `Allow-AzuraCast-HTTPS`.
- TCP 8000 — streaming — prioridade 320 — nome esperado: `Allow-XCAPE-Streaming`.

**Estado:** regras adicionadas segundo relato do operador; ainda não foi recebida captura para confirmar o NSG associado à NIC da VM, os valores finais, a origem configurada ou se as regras estão habilitadas. A porta 8000 é apenas uma porta inicialmente liberada; a porta efetiva de saída da estação deverá ser confirmada no AzuraCast. O guia de instalação menciona que o AzuraCast pode atribuir portas dentro da faixa 8000–8500. Não abrir a faixa inteira sem verificar a configuração da estação e a necessidade real.

### Instalação pelo portal Azure

O operador chegou à tela **VM xcape → Operações → Executar comando → RunShellScript**. Foi orientado a copiar o conteúdo completo de `scripts/install-azuracast.sh` do repositório e executá-lo pelo portal.

**Importante: o script ainda não foi confirmado como executado.** A próxima evidência necessária é a saída do Run Command após a execução, incluindo mensagens de sucesso ou erro. Não repetir a instalação antes de analisar essa saída.

### Estado honesto desta etapa

- Regras TCP 80, 443 e 8000: **adicionadas conforme relato; configuração ainda não verificada por captura**.
- Tela RunShellScript: **aberta/preparada conforme relato**.
- Instalador AzuraCast: **execução e resultado ainda não confirmados**.
- Painel AzuraCast, estação XCAPE, AutoDJ e stream: **não declarar ativos até validação**.

Próximo passo: executar uma vez o script versionado pelo Run Command e registrar a saída para diagnóstico. Não incluir no README IP público, senhas, tokens, chaves privadas ou segredos do servidor.


## Retorno do Azure Run Command — 16/12/2026

O operador executou a ação pelo portal Azure em **VM xcape → Operações → Executar comando → RunShellScript** e recebeu exatamente:

```text
Enable succeeded:
[stdout]

[stderr]
```

### Interpretação e estado

- A mensagem **Enable succeeded** confirma que a operação/extensão de execução foi habilitada pelo Azure.
- As seções `stdout` e `stderr` vieram vazias. Portanto, não há saída que comprove que o conteúdo de `scripts/install-azuracast.sh` foi executado até o fim, nem que Docker ou AzuraCast foram instalados.
- Não declarar a instalação concluída, painel disponível, estação XCAPE criada ou AutoDJ ativo com base somente nesse retorno.

### Próxima verificação

1. Na página da VM, abrir **Executar comando → RunShellScript** e conferir o histórico/resultado da execução, se disponível.
2. Confirmar que o conteúdo completo do arquivo `scripts/install-azuracast.sh` foi efetivamente colado no campo de script antes de executar.
3. Se o comando foi enviado sem o conteúdo do instalador, executar o script correto uma única vez.
4. Se o conteúdo foi enviado, mas a saída permaneceu vazia, verificar o log de instalação em `/var/log/xcape-azuracast-install.log` por meio do Run Command antes de repetir qualquer instalação.

**Status registrado:** Run Command habilitado pelo Azure; execução bem-sucedida do instalador e instalação do AzuraCast **não confirmadas**. Não registrar IP público, senhas, tokens ou chaves privadas no repositório.


## Auditoria técnica e evolução — 16/12/2026

Foi criado o relatório detalhado [docs/DIAGNOSTICO-TECNICO-2026-12-16.md](docs/DIAGNOSTICO-TECNICO-2026-12-16.md), com inventário do código, diagnóstico por camada, riscos, plano de testes e critérios de aceite.

### Atualização operacional recebida do operador

- O painel AzuraCast foi acessado por HTTPS no IP público da VM e a conta inicial foi criada.
- A estação **XCAPE** foi criada no painel AzuraCast.
- A saída do Azure Run Command mostrou listeners `docker-proxy` nas portas TCP 80, 443, 8000 e em várias portas adicionais entre 8005 e 8096.
- A partição raiz mostrou 29 GB totais, 5,8 GB usados e 23 GB livres (aprox. 21% de ocupação).

### Diagnóstico e ressalvas

- Painel acessível e estação criada: **confirmados pelo relato do operador**.
- Docker com encaminhamento de portas publicado: **observado na saída de `ss`**.
- Saúde individual dos containers: **não confirmada**, pois a saída compartilhada não incluiu os resultados completos de `docker ps -a` e `docker compose ps`.
- AutoDJ/Liquidsoap em execução, faixa tocando, stream público e Now Playing: **ainda não confirmados**.
- Integração do site React com o stream: **pendente das URLs reais e do deploy de produção**.
- Integração administrativa Supabase–AzuraCast: código da Edge Function presente; migrations, deploy e secrets ainda precisam de validação externa.

### Comentário sobre portas

A listagem de listeners não é uma lista de portas que devem ser abertas individualmente na Azure. A documentação AzuraCast descreve HTTP/HTTPS em 80/443 e faixa de portas de estação normalmente entre 8000 e 8499, além de proxy de rádio por HTTP/HTTPS. Confirmar o mount point e a URL de reprodução da estação antes de alterar o NSG. Não abrir toda a faixa 8000–8096 por tentativa.

### Próxima evolução

1. Validar AutoDJ e status da estação XCAPE no painel.
2. Enviar músicas autorizadas e criar/ativar uma playlist POP.
3. Testar o stream em dispositivo externo e obter o endpoint Now Playing.
4. Configurar as URLs públicas no GitHub Actions e os secrets privados no Supabase Edge Function.
5. Validar upload/sincronização de mídia e playlists.
6. Confirmar publicação Pages e os critérios de operação 24/7.

**Regra de status:** não marcar a XCAPE como “no ar 24/7” até o AutoDJ avançar faixas, o áudio tocar externamente e o stream continuar com o painel fechado. O IP público, senhas, tokens e chaves privadas não foram incluídos neste registro.


## Correção do player e endpoints padrão — 16/12/2026

O frontend agora inicializa o player público e o monitor do Studio com os endpoints padrão da estação AzuraCast informada pelo operador:

- Stream: `https://191.233.0.170/listen/xcape/radio.mp3`
- Now Playing: `https://191.233.0.170/api/nowplaying/1`

As variáveis `VITE_RADIO_STREAM_URL` e `VITE_AZURACAST_NOWPLAYING_URL` continuam podendo substituir esses padrões no build. As configurações persistidas em `station_settings` também podem sobrescrevê-los.

**Importante — validação pendente:** o ambiente de execução desta sessão não conseguiu alcançar o IP da VM; portanto, não foi possível confirmar o shortcode `xcape`, o ID `1`, o certificado HTTPS, a existência de áudio na playlist ou o estado do AutoDJ. Os endpoints seguem o padrão público do AzuraCast e precisam ser testados no navegador/rede do operador.

O painel XCAPE continua dependendo de Supabase Auth, tabelas, Storage e da Edge Function `xcape-radio`. Sem `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, migrations aplicadas, OAuth habilitado e secrets privados da função, as áreas de biblioteca, playlists e controle não executam operações reais. O frontend não deve simular sucesso quando esses serviços estiverem ausentes.

**Critério para declarar a correção concluída:** abrir o site por HTTPS, iniciar o player, confirmar áudio contínuo, verificar Now Playing e validar que a faixa muda com o painel administrativo fechado.


## Atualização — correção do login Google e publicação — 16/12/2026

### Alterações implementadas no código

- Corrigido o cálculo da URL de retorno OAuth para usar a URL base real do site publicado no GitHub Pages, mantendo o caminho `/xcape/` e o retorno à rota `#admin`.
- Melhorado o tratamento de erros devolvidos pelo Google/Supabase: a mensagem de falha é exibida na tela de acesso.
- Tratamento de falha ao recuperar sessão Supabase, evitando que o login fique indefinidamente em carregamento.
- O estado de autenticação é atualizado ao receber eventos do Supabase; sessões de contas diferentes de `linkialex@gmail.com` continuam sendo encerradas.
- O workflow GitHub Pages agora injeta no build as variáveis públicas `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`, além das URLs públicas opcionais do stream e Now Playing.
- Nenhuma credencial privada foi incluída no repositório.

### Commits desta atualização

- `163ff831` — correção do redirecionamento OAuth e gerenciamento de sessão.
- `9cb9dcee` — injeção das variáveis públicas do Supabase no build do Pages.
- `13cfdf02` — documentação de configuração OAuth em `docs/DEPLOY-XCAPE.md`.

### Configuração externa ainda obrigatória

A alteração do código não habilita por si só o provedor Google nem cria credenciais externas. Para o login funcionar na produção, o proprietário precisa confirmar:

1. GitHub → Settings → Secrets and variables → Actions → Variables: definir `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` do projeto correto.
2. Supabase → Authentication → Providers → Google: habilitar o provedor e cadastrar o OAuth Client ID e Client Secret.
3. Google Cloud Console → OAuth Client Web: adicionar como URI de redirecionamento autorizada `https://<PROJECT_REF>.supabase.co/auth/v1/callback`.
4. Supabase → Authentication → URL Configuration: Site URL `https://linkialex-star.github.io/xcape/` e Redirect URLs incluindo `https://linkialex-star.github.io/xcape/**`.
5. Aplicar as migrations do projeto, incluindo `202612160002_google_owner_auth.sql`.

O Client Secret Google, Supabase service role/secret key e API key AzuraCast nunca devem ser enviados ao GitHub, ao chat ou ao bundle do frontend.

### Estado de validação

- Código do OAuth e tratamento de sessão: **alterados no repositório**.
- Workflow: **atualizado para ler as variáveis Actions**.
- Configuração das variáveis no GitHub: **não verificável por este conector**.
- Provedor Google e callback Supabase/Google Cloud: **dependem de configuração nos painéis externos**.
- Login de ponta a ponta: **pendente de teste com a conta proprietária após configuração externa e deploy bem-sucedido**.

Guia operacional: [docs/DEPLOY-XCAPE.md](docs/DEPLOY-XCAPE.md).


## Verificação de publicação e continuidade — 16/12/2026

### GitHub Pages — validação objetiva

Após a correção do tratamento de erros OAuth, a execução **191** do workflow `XCAPE — build and deploy GitHub Pages` foi concluída com sucesso no commit `32602682e3d4b5b33b64ae38ab940868bc83306e`.

Etapas confirmadas como concluídas:
- instalação das dependências com `npm ci`;
- compilação TypeScript/Vite com `npm run build`;
- validação de `public/radio.js`, `radio.js`, `dist/index.html`, `dist/adm.html`, `dist/radio.js` e `dist/radio.css`;
- configuração do GitHub Pages;
- upload do artefato;
- deploy do site.

**Resultado:** pipeline de build e deploy do GitHub Pages aprovado. Isso comprova a publicação do artefato, mas não comprova autenticação Google de ponta a ponta, conexão Supabase, áudio do stream ou AutoDJ.

### Teste de conectividade do stream nesta sessão

Foi feita tentativa de conexão aos endpoints atualmente registrados:
- `https://191.233.0.170/api/nowplaying/1`
- `https://191.233.0.170/listen/xcape/radio.mp3`

O ambiente de verificação não conseguiu estabelecer conexão HTTPS com o IP (conexão recusada). Esse resultado não permite concluir sozinho se a VM está parada, se o serviço está escutando em outra porta, se o NSG está bloqueando o acesso ou se o endpoint mudou. Não alterar portas nem reinstalar AzuraCast com base somente nesse teste.

### Próxima ação técnica — diagnóstico não destrutivo na VM

No Azure Portal, abrir **VM xcape → Operações → Executar comando → RunShellScript** e executar:

```bash
echo "=== VM ==="
hostname
uptime
echo "=== DOCKER ==="
sudo systemctl is-active docker || true
sudo docker ps -a --format 'table {{.Names}} | {{.Status}} | {{.Ports}}'
echo "=== AZURACAST COMPOSE ==="
if [ -d /var/azuracast ]; then
  cd /var/azuracast && sudo docker compose ps
else
  echo "Diretório /var/azuracast não encontrado"
fi
echo "=== PORTAS WEB E STREAM ==="
sudo ss -lntp | grep -E ':(80|443|8000|8001|8002|8080) ' || true
echo "=== LOG DO INSTALADOR ==="
if [ -f /var/log/xcape-azuracast-install.log ]; then
  sudo tail -n 60 /var/log/xcape-azuracast-install.log
else
  echo "Log do instalador não encontrado"
fi
```

O comando apenas consulta estado, containers, portas e log; não reinicia nem modifica serviços. Compartilhar a saída para identificar a causa antes de qualquer correção.

### Estado atualizado

- GitHub Pages: **build e deploy aprovados na execução 191**.
- Código de login Google: **correção publicada; OAuth real ainda depende da configuração externa Supabase/Google**.
- Player React: **implementado; reprodução real não homologada**.
- Conectividade HTTPS do stream: **não estabelecida no teste desta sessão**.
- Docker/AzuraCast/Liquidsoap/AutoDJ: **aguardam diagnóstico objetivo da VM**.
- Operação 24/7: **não confirmada**.

**Regra de continuidade:** não reinstalar, reiniciar ou abrir novas portas antes de analisar a saída de diagnóstico acima.


## Teste de autenticação Google — 16/12/2026

### Verificações realizadas nesta sessão

- Revisado o fluxo de autenticação em `src/App.tsx`: o botão chama `supabase.auth.signInWithOAuth({ provider: 'google' })`, solicita seleção de conta e define o retorno para a URL base publicada com a rota `#admin`.
- Confirmado que o painel só aceita a conta proprietária `linkialex@gmail.com`; outras contas são encerradas pelo frontend.
- Confirmado que o workflow de Pages injeta `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` no build a partir das GitHub Actions Variables.
- Tentada a abertura do site publicado pelo ambiente de verificação desta sessão; a ferramenta não conseguiu acessar a página. Isso não comprova falha do site, mas impediu executar o fluxo interativo no navegador.

### Resultado e limites

**Resultado: teste ponta a ponta não concluído.** A revisão do código confirma a implementação do início do OAuth, mas não comprova que as variáveis públicas estejam preenchidas, que o provedor Google esteja efetivamente habilitado no projeto Supabase correto, que o Client ID/Secret e callback estejam válidos, nem que o usuário retorne autenticado.

Não foi possível clicar no botão, selecionar a conta Google e observar a sessão real nesta sessão. Também não é possível ler valores de GitHub Actions Variables ou credenciais privadas por meio desta verificação. Nenhuma credencial foi solicitada, exposta ou alterada.

### Teste manual de aceite necessário

1. Abrir `https://linkialex-star.github.io/xcape/#admin` em uma janela normal do navegador.
2. Clicar em **Continuar com Google** e selecionar `linkialex@gmail.com`.
3. Confirmar retorno para `https://linkialex-star.github.io/xcape/#admin` com o painel administrativo aberto.
4. Confirmar que a sessão persiste após atualizar a página.
5. Fazer logout e repetir com outra conta Google; o acesso deve ser recusado.

Se falhar, registrar a mensagem exata exibida pelo Google ou pelo painel. Não compartilhar Client Secret, tokens, cookies ou chaves privadas.

**Status:** código revisado; autenticação Google real ainda **não homologada** até concluir os passos manuais acima.


## Registro de continuidade — Docker no WSL e preparação do servidor — 16/12/2026

### Resultado confirmado no ambiente local

O operador instalou Docker Engine no Ubuntu/WSL do Windows e executou com sucesso:

- `docker version`: cliente e componentes do Engine disponíveis.
- `docker run hello-world`: imagem baixada do Docker Hub, container executado e mensagem **Hello from Docker!** recebida.
- O acesso ao daemon funciona sem `sudo` após reabrir a sessão Ubuntu; a associação do usuário `xcape` ao grupo `docker` foi aplicada.

**Interpretação:** Docker local está instalado e funcional. Isso valida o ambiente de preparação, mas não instala nem mantém o servidor público do XCAPE. Fechar o Windows/WSL interrompe containers executados apenas nessa máquina.

### Arquitetura que permanece válida

1. GitHub é a fonte do código, documentação e automação.
2. GitHub Actions compila e publica o frontend estático no GitHub Pages.
3. A VM Linux persistente é o host do motor de rádio (AzuraCast, Liquidsoap e Icecast/stream).
4. O site público consome a URL HTTPS do stream e o endpoint Now Playing.

GitHub Pages não executa containers nem processos persistentes de servidor; é hospedagem estática. Não tentar instalar Docker dentro do GitHub Actions como servidor 24/7. Referências: [o que é GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) e [limites do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits).

### Próxima fase — validar o servidor já existente antes de instalar novamente

O histórico do projeto registra que a VM Azure `xcape` foi criada, o painel AzuraCast foi acessado e a estação XCAPE foi criada, conforme relato do operador. Portanto, **não executar novamente o instalador AzuraCast e não criar outra VM** até verificar o estado atual.

A próxima ação é consultar a VM existente e validar Docker/containers, sem modificar serviços. No Azure Portal: **Máquinas virtuais → xcape → Executar comando → RunShellScript**, executar:

```bash
set +e
echo '=== HOST ==='
hostname; uptime
echo '=== DOCKER ==='
sudo systemctl is-active docker
sudo docker version --format 'client={{.Client.Version}} server={{.Server.Version}}'
echo '=== CONTAINERS ==='
sudo docker ps -a --format 'table {{.Names}}\\t{{.Status}}\\t{{.Ports}}'
echo '=== AZURACAST ==='
if [ -d /var/azuracast ]; then
  cd /var/azuracast && sudo docker compose ps
else
  echo 'Diretório /var/azuracast não encontrado; não reinstalar automaticamente.'
fi
echo '=== PORTAS ==='
sudo ss -lntp | grep -E ':(80|443|8000|8001|8080) ' || true
```

Esse diagnóstico é somente leitura. Compartilhar a saída para decidir a próxima intervenção. Não publicar IPs, senhas, tokens, chaves SSH ou API keys no README.

### Critérios para concluir a instalação do servidor XCAPE

- Docker ativo na VM persistente (não apenas no WSL local).
- Containers AzuraCast saudáveis e estação XCAPE online.
- AutoDJ habilitado, playlist POP com faixas autorizadas e avanço automático.
- Stream HTTPS e Now Playing acessíveis externamente.
- Site GitHub Pages apontando para os endpoints reais.
- Reprodução mantida após fechar o navegador e o painel administrativo.

**Status atualizado:** Docker local/WSL — validado; VM Azure — existente segundo histórico, estado atual a verificar; AzuraCast e estação — criação relatada, saúde atual não verificada; AutoDJ e player público — ainda não homologados. Não declarar transmissão 24/7 antes dos critérios acima.


---

## Decisão vigente de infraestrutura — GitHub + Ubuntu local — 16/12/2026

### Mudança de arquitetura

A partir desta atualização, o XCAPE deixa de utilizar Azure/VM em nuvem. O ambiente escolhido é:

- **GitHub:** repositório, versionamento, documentação e automação.
- **GitHub Pages:** publicação do site público estático.
- **Ubuntu local (WSL):** servidor de execução do rádio, com Docker Engine.
- **AzuraCast:** estação, biblioteca, playlists e AutoDJ; Liquidsoap/Icecast entregam o stream.

As instruções antigas de Azure foram substituídas. O arquivo `docs/GUIA-AZURE-AZURACAST.md` permanece apenas como registro histórico e não deve ser executado.

### Docker local — resultado confirmado

O operador confirmou que `docker version` funciona e que `docker run hello-world` concluiu com sucesso no Ubuntu/WSL. Isso valida o Docker local, mas ainda não comprova AzuraCast instalado, estação XCAPE ativa, AutoDJ ou transmissão externa.

### Alterações publicadas nesta atualização

- `scripts/install-azuracast.sh` foi adaptado para Ubuntu local; valida distribuição, Docker e Docker Compose.
- O instalador verifica se já existe instalação em `/var/azuracast` e não sobrescreve configuração encontrada.
- `docs/ARCHITECTURE.md` agora define GitHub + Ubuntu local como arquitetura vigente.
- `docs/ATIVACAO-RADIO.md` descreve preparação, instalação, configuração da estação e testes.
- `docs/DEPLOY-XCAPE.md` separa publicação do site e execução do servidor local.

### Comando de continuidade no Ubuntu

Depois que esta atualização estiver publicada, no terminal Ubuntu:

```bash
cd ~/xcape
git pull origin main
sudo bash scripts/install-azuracast.sh
```

Se o repositório estiver em outro diretório, entrar nele antes de executar o comando. O instalador oficial pode solicitar respostas no terminal. Se encontrar AzuraCast em `/var/azuracast`, não reinstala: apenas consulta os containers.

### Limites de disponibilidade pública

- GitHub Pages não executa AutoDJ nem processos persistentes de áudio.
- O computador precisa permanecer ligado, sem suspensão, com Ubuntu/Docker e internet ativos.
- WSL2 exige configuração de encaminhamento de portas no Windows/roteador para acesso externo.
- IP sob CGNAT pode impedir conexões externas de entrada.
- O site HTTPS precisa consumir stream HTTPS válido; não usar URL HTTP no player publicado.
- Não publicar senhas, tokens, API keys ou chaves privadas no repositório.

### Estado operacional após esta atualização

| Componente | Estado |
|---|---|
| GitHub repository | Publicado |
| GitHub Pages workflow | Configurado; execução desta atualização pendente de resultado |
| Docker Engine no Ubuntu/WSL | Validado com hello-world |
| Instalador AzuraCast local | Publicado; ainda não executado nesta etapa |
| Estação XCAPE | Pendente de verificação/criação |
| Playlist POP / AutoDJ | Pendente |
| Stream HTTPS público | Pendente |
| Player integrado ao stream real | Pendente |
| Transmissão contínua | Não homologada |

**Próximo marco técnico:** executar o instalador no Ubuntu, verificar os containers sem reinstalação destrutiva, configurar a estação XCAPE/playlist POP e então integrar as URLs reais do stream e Now Playing no GitHub Actions.


### Registro de execução — primeira chamada do instalador Ubuntu — 16/12/2026

**Resultado observado pelo operador:**
- Ubuntu 26.04 (codinome resolute), arquitetura x86_64.
- Docker já instalado e reconhecido pelo instalador oficial.
- Docker Compose v2 já instalado.
- Verificações preliminares do AzuraCast aprovadas.
- Operador confirmou mudança do canal Rolling Release para Stable.
- O script utilitário Docker do AzuraCast foi atualizado automaticamente.
- A saída terminou com a mensagem para repetir o comando anterior após atualizar o utilitário.

**Interpretação:** esta execução atualizou o utilitário e encerrou o processo; não há evidência nesta saída de que os containers AzuraCast foram criados ou iniciados. Portanto, não marcar AzuraCast, estação XCAPE, AutoDJ ou stream como instalados/ativos.

**Próxima ação segura:** repetir no Ubuntu:
```bash
cd ~/xcape
sudo bash scripts/install-azuracast.sh
```

Após a execução, verificar:
```bash
cd /var/azuracast
sudo docker compose ps
```

Se o instalador apresentar novas perguntas, registrar a saída antes de responder a opções que possam substituir dados. Não executar `docker compose down -v`, não remover volumes e não apagar `/var/azuracast`.

**Estado atualizado:** pré-requisitos Docker/Compose confirmados no Ubuntu; atualização do utilitário oficial confirmada; instalação efetiva do stack AzuraCast ainda não comprovada.


### Registro de execução — instalação efetiva do AzuraCast — 16/12/2026

**Resultado confirmado pelo terminal Ubuntu/WSL:**
- O instalador oficial concluiu com `[OK] AzuraCast installation complete!`.
- O endereço informado pelo instalador para concluir a configuração inicial é `http://177.54.161.134`.
- Os containers `azuracast` e `azuracast_updater` foram criados e iniciados.
- Portas padrão mantidas; atualização de imagens Docker pela interface web habilitada; bloqueio automático de bots/crawlers não habilitado.
- O script XCAPE encerrou com sucesso e indicou a verificação `cd /var/azuracast && sudo docker compose ps`.

**Interpretação:** a instalação do stack AzuraCast está concluída e os containers iniciaram. Isso ainda não comprova que estejam saudáveis, nem que a estação, playlist POP, AutoDJ ou stream estejam configurados e acessíveis.

**Próxima ação — verificar estado dos containers:**
```bash
cd /var/azuracast
sudo docker compose ps
```

Em seguida, abrir o endereço indicado pelo instalador no navegador e concluir o assistente inicial. Não compartilhar credenciais no chat nem no repositório. Depois, configurar a estação XCAPE, habilitar AutoDJ e criar/importar a playlist POP.

**Estado operacional mais recente:** Docker/Compose — confirmado; AzuraCast instalado e containers iniciados — confirmado; saúde dos containers — pendente de `docker compose ps`; estação/playlist/AutoDJ — pendentes; stream público e player XCAPE — pendentes; transmissão contínua — não homologada.

Este registro supersede a nota anterior que descrevia a instalação efetiva do AzuraCast como pendente.


### Verificação dos containers após instalação — 16/12/2026

Comando executado em `/var/azuracast`:
```bash
sudo docker compose ps --format "table {{.Name}}\t{{.Status}}"
```

Saída confirmada:
- `azuracast` — `Up 2 minutes`.
- `azuracast_updater` — `Up 2 minutes (healthy)`.

**Diagnóstico:** ambos os containers estão em execução. O updater reporta healthcheck saudável; o container principal aparece como `Up`, sem indicação `(healthy)` nesta saída, portanto não declarar ainda o healthcheck do serviço principal como aprovado.

**Próximo passo operacional:** acessar o painel no endereço informado pelo instalador e concluir a configuração inicial. Criar a estação XCAPE, configurar AutoDJ e playlist POP. Depois testar o stream e sua acessibilidade externa. Não inserir credenciais no README.

**Estado:** AzuraCast instalado; containers em execução; updater saudável; painel/estação/AutoDJ/stream ainda aguardam configuração e testes.

## Rankings Spotify e compartilhamento — 16/12/2026

### Experiência pública

A seção Top 10 em destaque foi substituída por duas vitrines de rankings Spotify incorporados ao site:

- Top 50 Brasil — playlist oficial 37i9dQZEVXbMMy2roB9myp.
- Top 50 Global — playlist oficial 37i9dQZEVXbMDoHDwVN2tF.
- Players oficiais incorporados, com faixas, artistas e capas/arte dos lançamentos conforme disponibilização do Spotify.
- Ações para abrir cada ranking no Spotify e compartilhar o link pela função nativa do dispositivo; quando indisponível, o site tenta copiar o link.
- Estética pop/urban com tratamento visual próprio, responsivo e separado do player principal XCAPE.

### Limites da integração

O player oficial do Spotify controla a disponibilidade das prévias e das imagens de capa. Esta versão apresenta a arte dos lançamentos dentro do player; não consulta a API autenticada do Spotify nem garante retratos individuais de perfil de cada artista. Não há scraping ou credenciais Spotify no frontend.

### Arquivos alterados

- src/App.tsx — embeds dos rankings e ações de compartilhamento.
- src/styles.css — identidade visual da área de charts.

### Publicação e validação

As alterações foram enviadas para a branch principal. O deploy público depende da conclusão bem-sucedida do workflow GitHub Pages; verificar o resultado da execução antes de considerar a publicação homologada. O funcionamento do stream local em http://localhost/listen/xcape/radio.mp3 não significa que o áudio já esteja acessível publicamente.


## Diagnóstico de página em branco — 16/12/2026

- O workflow mais recente de GitHub Pages executou instalação, compilação TypeScript/Vite, validação dos assets e deploy com resultado **success**. Isso confirma a publicação do artefato, mas não substitui um teste real de navegador.
- A inspeção do código não encontrou erro de compilação no módulo público; a aplicação dependia de uma renderização React sem uma fronteira de erro, então uma exceção durante a montagem poderia deixar a área raiz vazia.
- `src/main.tsx` recebeu uma `AppErrorBoundary` para capturar falhas de renderização e mostrar diagnóstico técnico em uma tela XCAPE escura, com opção de recarregar. Também há uma mensagem explícita se o elemento `#root` não existir.
- Os rankings Spotify permanecem incorporados em iframes oficiais. Falhas de carregamento desses embeds não devem derrubar a aplicação React.
- Próxima validação obrigatória: abrir `https://linkialex-star.github.io/xcape/` em navegador desktop e celular, verificar console e confirmar que os embeds Spotify carregam. O build/deploy verde, isoladamente, não comprova que o navegador do visitante esteja sem erros.


## Correção adicional — tela branca / GitHub Pages

- Diagnóstico confirmado por execução: em cada push estavam sendo disparados tanto o workflow do projeto `XCAPE — build and deploy GitHub Pages` (Vite) quanto o workflow dinâmico `pages build and deployment` (Jekyll / publicação pela origem em branch). São dois mecanismos diferentes tentando publicar o mesmo site. O workflow dinâmico publica os arquivos-fonte da raiz; nesse cenário, o `index.html` aponta para `/src/main.tsx`, que é TypeScript/JSX e não é executável diretamente pelo navegador. Isso explica a página vazia quando a publicação Jekyll vence a disputa.
- `index.html` agora contém uma tela inicial HTML/CSS independente do React. Se a publicação de branch servir o código-fonte e o módulo TSX não carregar, o visitante ainda verá a página de contingência XCAPE, com links dos rankings e compartilhamento; no deploy correto do Vite, o React substitui essa contingência pela aplicação completa.
- **Ação necessária nas configurações do repositório:** Settings → Pages → Build and deployment → Source → selecionar **GitHub Actions** (em vez de Deploy from a branch). Isso desativa o deploy Jekyll concorrente e deixa somente `.github/workflows/pages.yml` responsável pela publicação compilada.
- A compilação e o deploy Vite do commit anterior foram concluídos com sucesso; o acesso HTTP externo não pôde ser validado deste ambiente. Após alterar a fonte do Pages, aguardar o workflow `XCAPE — build and deploy GitHub Pages` e validar no navegador.

## Correção do player em ambiente local — 17/12/2026

O frontend agora seleciona automaticamente os endpoints locais do AzuraCast quando o próprio site é aberto em `localhost` ou `127.0.0.1`, ou quando o operador ativa o modo de teste local com `?localRadio=1` na URL:

- Stream: `http://localhost/listen/xcape/radio.mp3`
- Now Playing: `http://localhost/api/nowplaying/1`

Quando o site é aberto em um domínio publicado, mantém os endpoints públicos configurados como padrão. Isso evita apontar o player de desenvolvimento local para o IP remoto e, ao mesmo tempo, evita publicar `localhost` como endereço de rádio para visitantes externos. Variáveis `VITE_RADIO_STREAM_URL` e `VITE_AZURACAST_NOWPLAYING_URL`, ou valores salvos em `station_settings`, continuam podendo substituir os padrões.

**Validação disponível:** o operador confirmou resposta HTTP 200, MIME `audio/mpeg`, identificação `XCAPE` e fluxo contínuo de dados no endpoint local via `curl`. A reprodução no navegador ainda precisa ser confirmada após atualizar/reiniciar o frontend; o teste por `curl` não comprova sozinho a reprodução HTML5. O player também exibe uma mensagem de diagnóstico quando o navegador não consegue iniciar o áudio.


---

## Projeto AppWeb — acesso remoto Desktop no Windows

O repositório também registra o projeto **AppWeb**, um portal web para autenticação e acesso remoto autorizado à área de trabalho de um PC Windows.

- **Portal:** GitHub Pages (interface estática).
- **Motor remoto inicial:** MeshCentral (servidor persistente, autenticação, agente Windows e Desktop remoto no navegador).
- **Piloto recomendado:** acesso privado com dispositivos autorizados.
- **Segurança:** não expor RDP/3389; não publicar senhas ou tokens; HTTPS e MFA obrigatórios.
- **Limite técnico:** GitHub Pages não executa MeshCentral nem mantém sessões remotas. Integração unificada com iframe/login token exige backend seguro.

Escopo, arquitetura, etapas, critérios de aceite, segurança, backup e histórico estão em **[docs/APPWEB.md](docs/APPWEB.md)**.

**Estado em 17/12/2026:** planejamento inicial registrado; interface, servidor MeshCentral, agente Windows e integração ainda não implantados. Próxima etapa: confirmar se o PC Windows também será o host do servidor e se o acesso será privado ou pela internet pública.


---

## Sinth WebOS — Desktop Web

Projeto experimental: **Sinth WebOS**, desktop web com interface em janelas, barra de tarefas, menu e aplicativos.

- Preview: [sinth-webos/index.html](sinth-webos/index.html)
- Desktop: [sinth-webos/desktop.html](sinth-webos/desktop.html)
- Terminal · Sinth OS: [sinth-webos/sinth-os/index.html](sinth-webos/sinth-os/index.html)
- Notas do projeto: [sinth-webos/README.md](sinth-webos/README.md)
- Arquitetura e roadmap: [docs/SINTH-WEBOS.md](docs/SINTH-WEBOS.md)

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
