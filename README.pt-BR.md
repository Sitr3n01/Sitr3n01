<div align="center">

<img src="assets/banner.pt-BR.svg" width="100%" alt="José Gilberto, desenvolvedor full-stack. Construo sistemas completos e cuido deles em produção.">

[English](https://github.com/Sitr3n01) · **Português**

Brasília, DF · [Portfólio](https://sitr3n01.github.io/) · [zegilfarias@outlook.com](mailto:zegilfarias@outlook.com) · Discord `sakikmr`

</div>

Desenvolvo e mantenho software de ponta a ponta, da modelagem de dados e interface aos testes, deploy e operação. Para um cliente real, cuido de uma plataforma Django + Wagtail que atende dois sites em produção e o painel editorial da equipe. Separadamente, construí o Local AI, uma pilha pessoal para modelos locais: um servidor de inferência em Go para agentes de código e um app desktop em Rust na frente dele. O servidor funciona para o uso a que se destina e segue identificado como canary, sem qualificação formal de produção. No Windows, construí o XGB_P, uma barra de jogo pensada para o controle no modo Xbox de tela cheia. Também desenvolvo sistemas de multiplayer e gameplay em projetos de equipe Unity no programa de incubação Brasília Game Hub.

## Projetos em destaque

<p align="center">
  <a href="https://github.com/Sitr3n01/news_portal/blob/master/README.pt-BR.md"><img src="https://raw.githubusercontent.com/Sitr3n01/news_portal/master/docs/images/social-preview.jpg" width="32%" alt="news_portal: um único código Django + Wagtail por trás de dois sites em produção e da redação deles"></a>
  <a href="https://github.com/Sitr3n01/Local_AI/blob/main/README.pt-BR.md"><img src="https://raw.githubusercontent.com/Sitr3n01/Local_AI/main/docs/images/social-preview.png" width="32%" alt="Local AI: um servidor de inferência restrito a loopback e um app desktop para modelos locais e agentes de código, ao lado do app pedindo permissão para rodar um comando e do cartão de RAM do monitor"></a>
  <a href="https://github.com/Sitr3n01/XGB_P/blob/main/README.pt-BR.md"><img src="https://raw.githubusercontent.com/Sitr3n01/XGB_P/main/docs/images/social-preview.png" width="32%" alt="XGB_P: barra de jogo pensada para o controle no modo Xbox de tela cheia do Windows 11, ao lado do painel Início com dois jogos abertos e o acesso rápido"></a>
</p>

### [news_portal](https://github.com/Sitr3n01/news_portal/blob/master/README.pt-BR.md) &nbsp; ![status: em produção](https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-2ea44f)

Um único código Django 5.2 + Wagtail 7.4 por trás de dois sites em produção para um cliente real e do painel editorial que a equipe usa todo dia. A [Komuniki](https://komuniki.com.br) é o site de uma escola de comunicação e artes, e o [Blog da Kelly](https://kellyfarias.com.br/news/) é um portal de notícias. Construí e opero tudo de ponta a ponta; está no ar desde junho de 2026.

**Em números:** 823 testes, cobertura de branches exigida a partir de 82%, 7 problemas de uma revisão interna de segurança (3 altos) corrigidos com teste de regressão, cache de build do Docker de 23,95 GB para 442 MB.

<details>
<summary>O que tem dentro</summary>
<br>

- **Movimento que respeita quem lê.** Hero em WebGL com three.js e shaders próprios, e reveal de texto com GSAP. Tudo isso recua com `prefers-reduced-motion`.
- **Um painel que a equipe da cliente usa de verdade.** O Django admin (Unfold) e o admin do Wagtail viraram um painel só, com fluxo editorial: o repórter escreve, o editor aprova, e o agendamento só publica revisão aprovada.
- **Revisão interna de segurança.** Uma revisão interna em cinco categorias de segurança achou 7 problemas (3 altos), todos corrigidos com teste de regressão. CSP com nonce, checagem de extensão e MIME nos uploads, login com Google, django-axes e Cloudflare Turnstile.
- **Operação numa VPS pequena.** Docker Compose atrás do Cloudflare numa VPS de 1 vCPU e 4 GB. O deploy é puxado pela VPS a partir de uma tag aprovada, então o CI não guarda credencial do servidor. Achei e corrigi um deploy que ficou dois meses repetindo em loop e imagens Docker que cresciam de forma quadrática com os dumps do banco, o que levou o cache de build de 23,95 GB para 442 MB.
- **Travas de qualidade.** 823 testes, cobertura de branches exigida a partir de 82% (hoje, 83,5%), CodeQL, pip-audit, varredura de segredos e `master` protegido.

**Tecnologias:** Python · Django · Wagtail · PostgreSQL · HTMX · Alpine.js · Tailwind CSS · three.js · GSAP · Docker · Nginx · GitHub Actions

</details>

### [Local AI](https://github.com/Sitr3n01/Local_AI/blob/main/README.pt-BR.md) &nbsp; ![status: servidor canary, app 1.2.0](https://img.shields.io/badge/status-servidor%20canary%20%C2%B7%20app%201.2.0-orange)

Uma pilha de IA local para Windows, num repositório só: um servidor de inferência em Go, restrito a loopback, que permite rodar agentes de código como Codex, Claude Code e OpenCode contra um modelo local, sem que código-fonte, prompts ou credenciais saiam da máquina, e um app desktop em Rust que reúne o chat, esses agentes e uma memória pessoal com consentimento numa janela só.

**Em números:** overhead p95 de 18,2 ms no edge contra um gate de 50 ms, retenção de 12/12 até 1M tokens numa placa de 16 GB, uma rodada ao vivo nos três motores de agente sem nenhuma falha de segurança, 915 testes Go e 592 testes em Rust, threat model e 29 ADRs.

<details>
<summary>O que tem dentro</summary>
<br>

O servidor é um plano de inferência e controle de admissão na frente do llama.cpp, mais o encanamento de Windows para rodá-lo como serviço supervisionado; o app é a frente dele em Tauri 2. Até dezembro de 2026 eram dois repositórios, o `local-ai-provider` e o `IA_SH_2`.

- **Invariantes de segurança verificados por testes.** Todo listener é loopback literal, o header `Authorization` do cliente nunca chega ao modelo, não existe fallback para a nuvem e os logs só têm metadados. Rota, modelo ou encoding desconhecido falha fechado.
- **Uma janela, uma vaga na GPU.** O chat e os agentes de código (OpenCode, Claude Agent e Codex pelo Agent Client Protocol) dividem uma vaga de inferência, por ordem de chegada. O agente abre no modo de permissão que você escolheu e falha fechado se o motor não tiver esse modo, e só lê a sua memória pessoal por uma ponte MCP que pergunta a você a cada leitura.
- **Medido, com a evidência linkada.** Overhead p95 de 18,2 ms no edge contra um gate de 50 ms; retenção de 12/12 fatos plantados até 1M tokens e decode de 35 tok/s em 128k no Qwen 4 35B-A3B numa placa de 16 GB; uma sessão real do Codex que corrigiu um teste Go em 114 s; e uma rodada ao vivo do app em que nada foi escrito sem permissão e nenhuma memória chegou ao modelo com a concessão negada.
- **Engenharia.** 10 executáveis Go (edge, supervisor com contenção por Job Object do Windows, monitor no navegador, servidores MCP e ferramentas) e um workspace Rust (árbitro de modos, cliente do servidor, memória, motores e um LLM falso); 915 testes e subtestes Go, 592 testes em Rust, threat model e 29 ADRs. A CI roda Staticcheck, govulncheck, race detector, clippy, Gitleaks no histórico completo e CodeQL; as releases do servidor saem com SBOM e somas SHA-256, e as do app com somas SHA-256 e a proveniência da build.
- **Status honesto.** Modelos passam por um gate de promoção, e a produção fica bloqueada até a última evidência chegar. Quando o protótipo v1 vazou uma credencial para os logs locais, documentei o caso num [relatório de incidente aberto](https://github.com/Sitr3n01/Local_AI/blob/main/server/incident-reports/2026-07-20-panel-zstd-credential-exposure.md) e transformei "logs só com metadados" em invariante testado.

**Tecnologias:** Go · Rust · Tauri 2 · llama.cpp · SQLite · Model Context Protocol · Agent Client Protocol · Windows API · PowerShell · AMD ROCm · GitHub Actions · CodeQL

</details>

### [XGB_P](https://github.com/Sitr3n01/XGB_P/blob/main/README.pt-BR.md) &nbsp; ![status: candidata v3.0.0](https://img.shields.io/badge/status-candidata%20v3.0.0-orange)

Barra de jogo pensada para o controle no modo Xbox de tela cheia do Windows 11, construída em torno do Steam Big Picture e de um DualSense. Um toque no PS abre a barra sobre o jogo, o controle navega por ela e a entrada volta para a Steam quando ela fecha, sem mexer em nenhum binário da Microsoft.

**Em números:** comandos chegam à Steam em 30–138 ms por um canal local, contra cerca de 1,1 s pelo shell, 95,9% menos passagens de layout a cada troca de painel, executável de 1,0 MB sem nenhum código de teste, 22 modos de verificação por candidata e 114 ADRs.

<details>
<summary>O que tem dentro</summary>
<br>

Um único processo WPF residente no .NET Framework que já vem com o Windows: nada para instalar, nenhum serviço, nenhum driver.

- **Entrada e foco entregues sem disputa.** A barra só abre quando o PS é solto, passa a Steam para o layout de desktop por um ciclo confirmado do Steam Input e bloqueia a navegação até a Steam soltar o controle. O foco volta para a janela exata de onde veio, e a ativação lê o modo Xbox pela API oficial e falha fechada.
- **Processos pela identidade.** Pausar, retomar e fechar conferem PID e horário de criação, um diário gravado antes de cada pausa retoma os jogos depois de uma queda, e a troca de jogo espera a Steam encerrar a sessão para a sobreposição dela não ficar presa na tela.
- **Uma barra para o PC inteiro.** Jogos abertos, acesso rápido e mídia no Início; pesquisa de programas digitada num teclado pelo controle; áudio por app, captura do AMD ReLive e ajustes gráficos pelo ADLX; sensores do HWiNFO e do RTSS, em que dado ausente aparece como indisponível, nunca como número inventado. Bateria pelo Logitech G HUB, controle de TV Samsung e despertar pelo PS são opcionais e ficam desligados ou só de leitura até serem configurados.
- **Invariantes no gate.** O DualSense é só lido, APIs de injeção como `WriteProcessMemory` são recusadas no código, e nada é instalado: nenhum pacote, certificado, serviço ou tarefa agendada.
- **Engenharia.** Cerca de 26,9 mil linhas de C# 5, mais 10 mil linhas de suítes de verificação que só entram numa build de testes separada. Cada rodada de verificação gera um recibo amarrado ao SHA-256 do executável, e o gate recusa recibos desatualizados ou adulterados. A CI roda as checagens estáticas, as duas builds e as suítes com fixtures; Gitleaks cobre o histórico completo, CodeQL e Dependabot estão ativos e o workflow de release anexa a proveniência da build.
- **Status honesto.** Implementado, aprovado no gate local e na CI, e em uso diário no meu computador. A validação física no modo Xbox (Steam, DSX, jogos reais, a TV) ainda está pendente, por isso nenhuma release foi publicada.

**Tecnologias:** C# · WPF · .NET Framework 4.8 · Windows API · Steam · DualSense (HID) · AMD ADLX · HWiNFO · RTSS · GitHub Actions · CodeQL

</details>

## Desenvolvimento de jogos

Projetos em equipe desenvolvidos em Unity 6 no programa de incubação Brasília Game Hub (junho–dezembro de 2026).

### [ExoBeast](https://github.com/Matt040205/ExoBeast/blob/main/README.pt-BR.md) &nbsp; ![status: em desenvolvimento](https://img.shields.io/badge/status-em%20desenvolvimento-orange)

Tower defense cooperativo para 1 a 4 jogadores online, incubado no Brasília Game Hub. Sou responsável pelo multiplayer de ponta a ponta (cerca de 9,1 mil linhas de C#): login e lobbies no Epic Online Services, Unity Relay e o fluxo de sessão no Netcode for GameObjects.

<details>
<summary>Mais</summary>
<br>

O host é a autoridade do estado de jogo. Também fiz as otimizações de rede, uma refatoração do lobby em oito sprints sob um quality gate no estilo ratchet, a integração com FMOD, duas ferramentas de editor (Exo Config e uma ponte Blender → Unity) e cerca de 140 testes NUnit.

</details>

### [Loopia](https://github.com/Matt040205/Loopia/blob/main/README.pt-BR.md) &nbsp; ![status: protótipo](https://img.shields.io/badge/status-prot%C3%B3tipo-orange)

Protótipo de estratégia em loop: o herói percorre sozinho um anel hexagonal gerado proceduralmente, enquanto o jogador molda o mundo com cartas de ilha. Escrevi toda a programação de gameplay da versão atual (cerca de 5,6 mil linhas de C#); os créditos estão no [README](https://github.com/Matt040205/Loopia/blob/main/README.pt-BR.md#equipe) do projeto.

<details>
<summary>Mais</summary>
<br>

Em `Assets/Scripts/Hex`: um gerador de anel que continua sendo um ciclo válido enquanto fica irregular, NavMesh assado em tempo de jogo com links de pulo entre as ilhas, cartas data-driven que simulam uma volta inteira antes de aceitar uma colocação, combate automático, IA dos inimigos e save em JSON.

</details>

## Outros projetos

- **[Quality Review](https://github.com/Sitr3n01/quality_review):** quality gate determinístico de CI/CD para codebases com assistência de IA, com skills para Claude Code e Codex. Ratchets sobre um baseline deixam as métricas melhorarem e bloqueiam regressões; a IA só explica o veredito. A mesma abordagem guiou a refatoração do lobby do ExoBeast.
- **[LUMINA](https://github.com/Sitr3n01/lumina):** app desktop Windows local-first para quem aluga por temporada, com sincronização iCal entre Airbnb e Booking.com, detecção de conflitos, documentos e notificações. Electron, React e FastAPI; release Alpha.

## Como eu trabalho

Minha abordagem começa pela compreensão do problema, de seus objetivos e das dificuldades envolvidas. Gosto de investigar diferentes caminhos antes de definir uma solução, combinando pesquisas técnicas, ferramentas agênticas de IA e experimentação prática.

Tenho uma curiosidade constante por hardware, software e novas tecnologias, o que me motiva a explorar diferentes ferramentas, metodologias e possibilidades. Nesse processo, procuro entender não apenas como cada solução funciona, mas também suas vantagens, limitações e impactos em desempenho, complexidade e manutenção.

A partir dessa investigação, planejo uma arquitetura adequada às necessidades do projeto e desenvolvo a solução de forma incremental, utilizando testes e verificações determinísticas para validar cada etapa. Meu objetivo é construir soluções bem fundamentadas, com código de qualidade e resultados alinhados ao que foi planejado.

## Stack

**Principal:** Python, Django, Wagtail, FastAPI, Go, PostgreSQL, HTMX, React, Docker Compose, GitHub Actions, Unity 6 e C#.

<details>
<summary>Stack completa por área</summary>
<br>

| Área | Tecnologias |
|---|---|
| **Backend** | Python, Django, Wagtail, FastAPI, SQLAlchemy, Pydantic, Go, APIs REST |
| **Frontend** | HTMX, Alpine.js, Tailwind CSS, three.js (WebGL), GSAP, React, Vite, TypeScript, JavaScript |
| **Dados** | PostgreSQL, SQLite |
| **DevOps** | Docker Compose, Nginx, Gunicorn, Cloudflare, Sentry, Let's Encrypt, VPS Linux, GitHub Actions, Git |
| **Qualidade** | pytest, Ruff, ESLint, Staticcheck, govulncheck, CodeQL, Gitleaks, SBOM, quality gates |
| **Segurança** | Threat modeling, CSP, OAuth, gestão de credenciais, hardening de ACL e firewall, menor privilégio |
| **Sistemas** | Windows API (Job Objects, Credential Manager, ACLs, named pipes), PowerShell, supervisão de processos |
| **IA** | Inferência local (llama.cpp), APIs compatíveis com a OpenAI, Model Context Protocol, Agent Client Protocol, APIs de LLM, agentes de código |
| **Jogos** | Unity 6, C#, Netcode for GameObjects, Epic Online Services, Unity Relay, FMOD, NUnit, addons do Blender em Python |
| **Desktop** | Tauri 2 (Rust), WPF (.NET Framework), Electron, PyInstaller, electron-builder |

</details>

## Agora

<!-- Atualize esta seção sempre que mudar. Um "Agora" desatualizado pesa mais contra do que nenhum. -->

- Local AI: a rodada ao vivo do app no runtime novo do llama.cpp, que liga as ferramentas de agente para o Qwen 4 e o gpt-oss, e a qualificação do servidor para produção.
- news_portal: rodar a suíte de testes contra PostgreSQL no CI e migrar para o Wagtail 8.
- ExoBeast: validar sessões online pela internet pública, atrás de NAT.
- XGB_P: validação física da 3.0.0 no modo Xbox, antes da primeira release da 3.0.0.

## Formação

**Tecnólogo em Jogos Digitais**, IESB, Brasília (conclusão prevista em dezembro de 2026)
