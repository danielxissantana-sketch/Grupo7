# Tema 7 — Do Ticket ao Pull Request: Orquestrador Multi-Agente de Engenharia de Software

Projeto desenvolvido para a disciplina **Projetos de IA na Programação**, com o objetivo de automatizar o ciclo de resolução de *issues* do GitHub até a abertura de *Pull Requests* validados por testes, utilizando arquitetura multi-agente com limites explícitos de execução e intervenção humana (*Human-in-the-Loop*).

---

## Integrantes — Grupo 7

* **Daniel Cosme de Santana** - RA 2410004 - Projeto Integrador - EAD_PROINT_100.DD-BD-PI-10-74.2026.74 (Backend; Produto; Interface; IA e Infraestrutura)
* **Giovana de Jesus Oliveira** - RA 2402906 - Projeto Integrador - EAD_PROINT_100.DD-ADS-PI-10-74.2026.74 (Avaliação; co-responsável por Dados e Qualidade)
* **Rodrigo Forcinito Cruz** - RA 2522857 - Projeto Integrador - EAD_PROINT_100.DD-BD-PI-10-74.2026.74 (co-responsável por Dados, Qualidade e Documentação ABNT)

---

## Problema e Objetivo

Agentes autônomos de engenharia de software frequentemente falham por três motivos principais: não sabem quando parar para pedir esclarecimentos humanos, entram em loops infinitos de correção consumindo excesso de tokens e abrem *Pull Requests* sem validação real de testes.

**Solução implementada:** Um grafo multi-agente orquestrado via **LangGraph** integrado a modelos locais (**Ollama / `llama3.2`**) a custo zero, com:
* Orçamento explícito de execução (**Max Passos** e **Max Tokens**).
* Pausa automática para esclarecimento humano quando a *issue* possui ambiguidade ou falta de especificações.
* Execução automatizada de testes com `pytest` antes da abertura do *Pull Request*.
* Painel web em tempo real e exportação automática de métricas comparativas (multi-agente vs. *baseline* de chamada única) para avaliação das rubricas.

---

## Arquitetura e Fluxo Multi-Agente

O sistema é executado em ambiente containerizado (**Docker**) e coordena quatro agentes especializados conectados por estado persistente (`MemorySaver`):

1. **Agente Planejador (`planner_node`):** Lê o título e a descrição da *issue* diretamente via API do GitHub. Se identificar ausência de informação crítica, pausa o fluxo (`PRECISA_ESCLARECIMENTO:`) e solicita resposta do operador no painel; caso contrário, estrutura o plano técnico de ação.
2. **Agente Programador (`programmer_node`):** Inspeciona os arquivos no diretório `/workspace`, analisa o plano aprovado e prepara as alterações necessárias para atender aos requisitos da *issue*.
3. **Agente Testador (`tester_node`):** Executa a suíte de testes (`pytest`) sobre o `/workspace`, validando se a solução atende aos critérios de aceitação sem quebrar funcionalidades existentes.
4. **Agente Revisor & PR (`reviewer_node`):** Consolida as notas técnicas e os resultados dos testes, cria ou sincroniza a branch dedicada da *issue* (`issue-<numero>-agent`), registra o commit da solução em `resolucoes/` e abre automaticamente o **Pull Request** na branch `main`.

---

## Funcionalidades Implementadas

* **Painel Web em Tempo Real (`http://localhost:8000`):**
  * Acompanhamento ao vivo da ativação de cada agente via *Server-Sent Events* (SSE).
  * Configuração dinâmica de limites (`Max Passos` e `Max Tokens`) e escolha da branch base.
  * Interface interativa **Human-in-the-Loop** para responder dúvidas do Planejador e retomar o fluxo exatamente do ponto de pausa (`/resume/{issue_number}`).
* **Quadro Consolidado de Resultado Final (Rubrica & Relatório):**
  * Confirmação automática do número e título da *issue* em execução.
  * Indicador visual direto de aprovação nos testes (**Passou no pytest?: Sim / Não**).
  * Contabilização de **Tokens Usados** e cronômetro de **Tempo (segundos)** de resolução.
  * Diagnóstico categorizado de falhas (`GitHubError`, `OllamaError`, `TestFailure`, `LimitExceeded`, `ReviewerGitHubError`).
* **Relatórios Automáticos e Comparação com Baseline (`eval/`):**
  * Registro automático de todas as execuções do orquestrador em `eval/relatorio_execucoes.csv` e consolidação em `eval/RELATORIO_METRICAS.md`.
  * Execução paralela de *baseline* com chamada única ao `llama3.2` (`eval/baseline_eval.py`) e geração da tabela comparativa (`eval/tabela2.md` e `eval/tabela2.csv`).

---

## Estrutura do Repositório

```text
Grupo7/
├── .github/
│   └── workflows/
│       └── ci.yml                  # Pipeline de integração contínua (pytest automático)
├── backend/
│   ├── agents/
│   │   ├── graph.py                # Definição do grafo LangGraph e transições condicionais
│   │   ├── nodes.py                # Lógica dos 4 agentes e gerador automático de relatórios
│   │   └── state.py                # Tipagem do estado compartilhado (AgentState)
│   ├── metrics/
│   │   └── error_classifier.py     # Classificação e diagnóstico amigável de falhas
│   ├── tools/
│   │   ├── github_client.py        # Integração com GitHub API (issues, branches, commits e PRs)
│   │   └── workspace_tools.py      # Leitura e manipulação segura de arquivos no workspace
│   ├── main.py                     # API FastAPI, endpoints /run, /resume, /metrics e /stream
│   └── requirements.txt            # Dependências Python do backend
├── frontend/
│   └── index.html                  # Interface web do painel de controle e monitoramento
├── docs/
│   ├── DOCUMENTACAO_TECNICA.md     # Documentação técnica completa (arquitetura, ADRs, API, LGPD)
│   └── trabalho_pesquisa_grupo7.pdf # Trabalho de pesquisa em formato ABNT (12 a 20 páginas)
├── eval/
│   ├── relatorio_execucoes.csv     # Dados brutos das execuções do sistema multi-agente
│   ├── RELATORIO_METRICAS.md       # Resumo consolidado de métricas e análise de falhas
│   ├── run_eval.py                 # Script para regenerar as métricas do multi-agente
│   ├── baseline_eval.py            # Script de execução do baseline (chamada única ao Ollama)
│   ├── baseline_execucoes.csv      # Dados brutos das execuções do baseline
│   ├── consolidar_tabela2.py       # Script que gera a Tabela 2 comparativa
│   ├── tabela2.md                  # Tabela comparativa (multi-agente vs. baseline)
│   └── tabela2.csv                 # Dados consolidados da Tabela 2
├── evidencias/
│   ├── README.md                   # Índice rastreável ligando afirmações do artigo às evidências
│   ├── demo_orquestrador_grupo7.mp4 # Vídeo de demonstração em tela inteira (3 a 5 minutos)
│   ├── execucao_completa.log       # Logs completos com data, hora e decisões dos 4 agentes
│   └── 01..05_*.png                # Capturas de tela (painel, pausa humana, PR, limites e CI verde)
├── resolucoes/                     # Planos técnicos gerados automaticamente por issue/PR
├── src/                            # Código-fonte da aplicação alvo
├── tests/
│   └── test_orquestrador.py        # Suíte de testes automatizados executada pelo pytest
├── PROMPTS.md                      # Registro das 10+ interações de IA na engenharia do projeto
├── LICENSE                         # Licença do projeto
├── .env.example                    # Modelo de variáveis de ambiente necessárias (sem chaves)
├── .gitignore                      # Proteção contra versionamento de segredos (.env) e cache
├── Dockerfile                      # Imagem Python 3.11 com Git e dependências do orquestrador
└── docker-compose.yml              # Orquestração do container e volumes locais