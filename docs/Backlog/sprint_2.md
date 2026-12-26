# Sprint 2 — 300 Perguntas, Infra Resiliente, Corretor & Discretos no Mock

- **Período:** 07/01/2027 (Qui) → 13/01/2027 (Qua) *(7 dias)*
- **Alinhamento (Segunda):** 11/01/2027
- **Entrega (Quarta):** 13/01/2027
- **Objetivo:** Concluir e validar o banco de 300 perguntas, finalizar toda a resiliência da coleta (`perf_counter`, *rate limit*, `COMMIT` por req, *resume*), concluir o corretor automático e montar descritivas + modelos discretos no *mock DB*.
- **Voltar:** [Backlog Geral](./backlog_geral.md) | [Cronograma](../cronogramas/cronograma_sprints.md)

---

## Tasks por Membro

### Membro 1 (`@N1dlan95`) — Coleta & Infra de API
- [ ] **[S2-M1-T1]** Padronizar medição de latência em milissegundos usando exclusivamente `time.perf_counter()` nos providers (`gemini.py` e `openai_api.py`).
- [ ] **[S2-M1-T2]** Garantir extração e normalização de `input_tokens` e `output_tokens` nos SDKs, tratando metadados nulos com segurança.
- [ ] **[S2-M1-T3]** Aprimorar o controle de *rate limit* (RPM) e *backoff* exponencial em `src/pipeline/runner.py` com logs claros de espera e *retry* (HTTP 429/5xx).
- [ ] **[S2-M1-T4]** Alterar `src/pipeline/runner.py` para executar `conn.commit()` após **cada requisição individual** e implementar retomada (*resume*) para pular perguntas já coletadas em um `run_id`.

### Membro 2 (`@Arthur-Donato`) — Curadoria, Metodologia & Auditoria
- [ ] **[S2-M2-T1]** Concluir suas **150 perguntas** (+75 novas em `data/questions_m2.csv`) com `sinonimos_aceitos` preenchidos para reduzir falsos negativos.
- [ ] **[S2-M2-T2]** Realizar **revisão cruzada de ambiguidade** nas 150 perguntas do Membro 3 (remover dependência temporal ou múltiplas interpretações válidas).
- [ ] **[S2-M2-T3]** Consolidar o arquivo final `data/questions.csv` com as **300 perguntas** balanceadas (100 fáceis, 100 médias, 100 difíceis).

### Membro 3 (`@Joaodev1409`) — Banco de Dados, Corretor & Qualidade
- [ ] **[S2-M3-T1]** Concluir suas **150 perguntas** (+75 novas em `data/questions_m3.csv`) com `sinonimos_aceitos` preenchidos e fazer revisão cruzada nas 150 perguntas do Membro 2.
- [ ] **[S2-M3-T2]** Implementar script/função de importação e validação de `data/questions.csv` para o SQLite (checando IDs únicos, campos obrigatórios e balanceamento por dificuldade).
- [ ] **[S2-M3-T3]** Implementar o **corretor automático completo** em `src/pipeline/evaluator.py` (remoção de acentos, pontuação, *casefolding*, espaços extras + checagem em `gabarito` e `sinonimos_aceitos`).
- [ ] **[S2-M3-T4]** Escrever testes unitários para o carregador de perguntas, *rate limiter* e corretor automático (casos com acento, sinônimo, pontuação e resposta evasiva).

### Membro 4 (`@LucasDefensor`) — Estatística, Modelagem & Relatório
- [ ] **[S2-M4-T1]** Criar utilitários de extração SQLite → DataFrames/arrays (`pandas`/`numpy`) separando variáveis discretas (acertos/falhas por lote de 20 e dificuldade) e contínuas (`latency_ms`, `output_tokens`).
- [ ] **[S2-M4-T2]** Auditar o balanceamento do banco de 300 perguntas (contagem por categoria/dificuldade e distribuição de tamanho dos prompts).
- [ ] **[S2-M4-T3]** Implementar no notebook (rodando no *mock DB*) as **estatísticas descritivas** e a **modelagem discreta**: Binomial em lotes de 20 com IC 95%, Geométrica (até 1ª falha) e Binomial Negativa (até $r$-ésima falha).

---

## Critérios de Aceite (*Definition of Done*)

- [ ] `data/questions.csv` consolidado com 300 perguntas válidas, revisadas de forma cruzada (M2↔M3) e importadas no SQLite.
- [ ] Runner mede latência com `perf_counter()`, respeita RPM, faz `COMMIT` por requisição e suporta *resume*.
- [ ] Corretor automático implementado e passando nos testes unitários.
- [ ] Notebook executa descritivas e modelos discretos completos sobre o *mock DB*.

> **Ponto de Sincronização (Fim da S2 → S3):** Com as 300 perguntas no SQLite, o runner resiliente e o corretor prontos, a equipe está desbloqueada para executar a **coleta piloto real** na Sprint 3.
