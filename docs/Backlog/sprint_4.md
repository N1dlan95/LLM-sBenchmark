# Sprint 4 — Coleta Completa, Backup CSV, Auditoria 10% & Descritivas Reais

- **Período:** 21/01/2027 (Qui) → 27/01/2027 (Qua) *(7 dias)*
- **Alinhamento (Segunda):** 25/01/2027
- **Entrega (Quarta):** 27/01/2027
- **Objetivo:** Executar a coleta completa (300+ perguntas em lotes de 20 e horários variados), garantir backup CSV, corrigir 100% da base, auditar 10% manualmente e já rodar as estatísticas descritivas nos dados reais.
- **Voltar:** [Backlog Geral](./backlog_geral.md) | [Cronograma](../cronogramas/cronograma_sprints.md)

---

## Tasks por Membro

### Membro 1 (`@N1dlan95`) — Coleta & Infra de API
- [ ] **[S4-M1-T1]** Executar a **coleta completa** (300+ perguntas) em lotes de 20, distribuída em horários variados do dia para capturar variações reais de latência e carga da API.
- [ ] **[S4-M1-T2]** Monitorar logs de execução, *rate limits* e eventuais *retries* garantindo integridade de todos os lotes no SQLite.
- [ ] **[S4-M1-T3]** Executar o **backup em CSV** consolidado (`runs`, `questions`, `responses`, `grades`) em `data/backups/`.

### Membro 2 (`@Arthur-Donato`) — Curadoria, Metodologia & Auditoria
- [ ] **[S4-M2-T1]** Sortear (com semente fixa para reprodutibilidade) uma **amostra aleatória estratificada de 10%** das respostas coletadas e executar a **revisão manual completa**.
- [ ] **[S4-M2-T2]** Registrar a auditoria manual no SQLite (`evaluation_method = 'manual'`) e documentar casos limítrofes e ameaças à validade observadas.

### Membro 3 (`@Joaodev1409`) — Banco de Dados, Corretor & Qualidade
- [ ] **[S4-M3-T1]** Executar o corretor automático em 100% da base coletada (`python app.py corrigir`).
- [ ] **[S4-M3-T2]** Calcular o **viés e a acurácia do corretor automático** comparando as notas automáticas com a auditoria manual de 10% (taxa de FP, FN, acurácia e coeficiente Kappa).
- [ ] **[S4-M3-T3]** Validar integridade referencial e ausência de registros duplicados/nulos no SQLite e nos CSVs de backup antes da entrega ao Membro 4.

### Membro 4 (`@LucasDefensor`) — Estatística, Modelagem & Relatório
- [ ] **[S4-M4-T1]** Trocar a fonte do notebook do *mock DB* para a **base real** e gerar todas as **estatísticas descritivas** (média, mediana, variância, DP, IQR, assimetria, curtose; proporções globais e por categoria/dificuldade).
- [ ] **[S4-M4-T2]** Construir e validar as **séries discretas reais** (contagem de falhas por lote de 20 $X_i$, tentativas até a 1ª falha e até a $r$-ésima falha) salvando as tabelas resumo.

---

## Critérios de Aceite (*Definition of Done*)

- [ ] Base completa (≥ 300 respostas por condição) coletada em lotes de 20 e horários variados, com backup em CSV validado.
- [ ] 100% das respostas corrigidas automaticamente e checadas quanto à integridade.
- [ ] Amostra aleatória estratificada de 10% auditada manualmente com viés do corretor (FP, FN, Kappa) calculado.
- [ ] Tabelas de estatísticas descritivas e séries discretas reais geradas sem erros.

> **Ponto de Sincronização (Fim da S4 → S5):** A base real auditada está congelada e pronta para a execução final dos modelos e testes de aderência no notebook.
