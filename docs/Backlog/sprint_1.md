# Sprint 1 — Fundação, Contratos & Pipeline Simulado

- **Período:** 28/12/2026 (Seg) → 06/01/2027 (Qua) *(9 dias — absorve o feriado de Ano Novo)*
- **Alinhamento (Segunda):** 04/01/2027
- **Entrega (Quarta):** 06/01/2027
- **Objetivo:** Congelar os contratos de dados (Dataset + SQLite), colocar o pipeline ponta a ponta rodando com `--mock` e iniciar a produção paralela do banco de perguntas (150 primeiras).
- **Voltar:** [Backlog Geral](./backlog_geral.md) | [Cronograma](../cronogramas/cronograma_sprints.md)

---

## Tasks por Membro

### Membro 1 (`@N1dlan95`) — Coleta & Infra de API
- [ ] **[S1-M1-T1]** Refatorar a CLI em `app.py` com `argparse` expondo os subcomandos `coletar`, `corrigir` e `analisar` (além de `--config`, `--mock` e `--limit`).
- [ ] **[S1-M1-T2]** Configurar carregamento seguro de variáveis de ambiente (`python-dotenv`) e criar `.env.example` (`GEMINI_API_KEY`, `OPENAI_API_KEY`) sem expor chaves no Git.
- [ ] **[S1-M1-T3]** Implementar `MockProvider` na interface `LLMProvider` para permitir rodar `coletar --mock` sem consumir cota de API.

### Membro 2 (`@Arthur-Donato`) — Curadoria, Metodologia & Auditoria
- [ ] **[S1-M2-T1]** Documentar a definição operacional da variável aleatória binária (`1 = acerto`, `0 = falha/alucinação`), incluindo regra para respostas evasivas ou parcialmente corretas.
- [ ] **[S1-M2-T2]** Definir e versionar em `config/experiment.yaml` o *system prompt* curto e padronizado (resposta direta em no máximo 1 frase/termo) para estabilizar a variância de tokens.
- [ ] **[S1-M2-T3]** Criar o mini-lote de 10 perguntas de teste (`data/questions_sample.csv`) no contrato oficial (`id`, `categoria`, `dificuldade`, `pergunta`, `gabarito`, `sinonimos_aceitos`).
- [ ] **[S1-M2-T4]** Redigir as primeiras **75 perguntas** de suas categorias (ex.: *Ciência* e *Geografia*, 25 fáceis / 25 médias / 25 difíceis) em `data/questions_m2.csv`.

### Membro 3 (`@Joaodev1409`) — Banco de Dados, Corretor & Qualidade
- [ ] **[S1-M3-T1]** Atualizar e congelar o schema SQLite em `src/db.py` (`runs`, `questions`, `responses`, `grades`), adicionando `dificuldade` e `sinonimos_aceitos` em `questions` e padronizando `grades` para a regra `1 = acerto, 0 = falha`.
- [ ] **[S1-M3-T2]** Implementar gerador de dados simulados (*mock DB* com ≥ 100 respostas Bernoulli sintéticas em lotes de 20, latências e tokens realistas) para destravar o Membro 4 em paralelo.
- [ ] **[S1-M3-T3]** Criar teste de fumaça (*smoke test*) validando o fluxo `coletar --mock` → `corrigir` → `analisar`.
- [ ] **[S1-M3-T4]** Redigir as primeiras **75 perguntas** de suas categorias (ex.: *História* e *Computação*, 25 fáceis / 25 médias / 25 difíceis) em `data/questions_m3.csv`.

### Membro 4 (`@LucasDefensor`) — Estatística, Modelagem & Relatório
- [ ] **[S1-M4-T1]** Conectar o subcomando `analisar` às consultas do SQLite para exibir um resumo inicial no terminal (taxa empírica $\hat{p}$, média e desvio padrão de latência e tokens) usando o *mock DB*.
- [ ] **[S1-M4-T2]** Criar o esqueleto de `notebooks/relatorio_final.ipynb` com as seções oficiais (Introdução, Metodologia, EDA, Modelos Discretos, Modelos Contínuos, Aderência/Superdispersão e Conclusões) já lendo o *mock DB*.

---

## Critérios de Aceite (*Definition of Done*)

- [ ] Contratos de Dataset e SQLite (`1 = acerto`, `0 = falha`) fechados e sem conflito entre código e documentação.
- [ ] `python app.py coletar --mock`, `corrigir` e `analisar` executam sem erros de ponta a ponta.
- [ ] *System prompt* e `.env.example` versionados no repositório.
- [ ] 150 perguntas iniciais rascunhadas (75 em `questions_m2.csv` + 75 em `questions_m3.csv`) + mini-lote de 10 perguntas validado.
- [ ] Esqueleto do notebook executa sobre o *mock DB* sem erros.
