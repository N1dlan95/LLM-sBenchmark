# Sprint 3 — Coleta Piloto Real, Validação do Corretor & Notebook Completo no Mock

- **Período:** 14/01/2027 (Qui) → 20/01/2027 (Qua) *(7 dias)*
- **Alinhamento (Segunda):** 18/01/2027
- **Entrega (Quarta):** 20/01/2027
- **Objetivo:** Executar a coleta piloto real (20–30 perguntas), validar o corretor automático frente à conferência manual (meta ≥ 90%), comprovar resiliência do SQLite e fechar 100% da estrutura do notebook estatístico no *mock DB*.
- **Voltar:** [Backlog Geral](./backlog_geral.md) | [Cronograma](../cronogramas/cronograma_sprints.md)

---

## Tasks por Membro

### Membro 1 (`@N1dlan95`) — Coleta & Infra de API
- [ ] **[S3-M1-T1]** Executar a **coleta piloto real** com 20 a 30 perguntas estratificadas por dificuldade, registrando horários, modelos e temperaturas configuradas.
- [ ] **[S3-M1-T2]** Aplicar eventuais ajustes no runner/providers descobertos no piloto (timeouts, limites de RPM reais, parsing de tokens).
- [ ] **[S3-M1-T3]** Implementar e testar a rotina de **backup automático em CSV** exportando `runs`, `questions`, `responses` e `grades` para `data/backups/`.

### Membro 2 (`@Arthur-Donato`) — Curadoria, Metodologia & Auditoria
- [ ] **[S3-M2-T1]** Realizar conferência manual integral (100%) das 20–30 respostas da coleta piloto aplicando a regra operacional (`1 = acerto`, `0 = falha`).
- [ ] **[S3-M2-T2]** Catalogar padrões reais de resposta observados no piloto (ex.: pontuação extra, unidades, explicações curtas) e refinar `sinonimos_aceitos` e *system prompt* antes da coleta completa.

### Membro 3 (`@Joaodev1409`) — Banco de Dados, Corretor & Qualidade
- [ ] **[S3-M3-T1]** Criar teste automatizado simulando interrupção abrupta no meio de um lote para comprovar que registros já comitados permanecem intactos no SQLite e que o *resume* continua de onde parou.
- [ ] **[S3-M3-T2]** Comparar o corretor automático com o gabarito manual do piloto (M2), gerando matriz de confusão (VP, VN, FP, FN) e taxa de concordância; ajustar normalização até atingir **≥ 90%**.

### Membro 4 (`@LucasDefensor`) — Estatística, Modelagem & Relatório
- [ ] **[S3-M4-T1]** Implementar no notebook (rodando no *mock DB*) a **modelagem contínua** (Normal, Exponencial deslocada e Log-Normal para latência e tokens).
- [ ] **[S3-M4-T2]** Integrar no notebook (rodando no *mock DB*) todos os **testes de aderência e diagnósticos**: Kolmogorov-Smirnov (KS), Qui-quadrado, QQ-plots, tabela comparativa AIC/BIC e **diagnóstico de superdispersão por dificuldade**.
- [ ] **[S3-M4-T3]** Rodar uma análise exploratória preliminar (EDA) sobre os dados reais do piloto para checar escala de latência, tokens e taxa empírica inicial de falhas.

---

## Critérios de Aceite (*Definition of Done*)

- [ ] Coleta piloto concluída com 20–30 respostas reais salvas individualmente no SQLite e rotina de backup CSV testada.
- [ ] Teste de interrupção + *resume* comprovado sem perda de dados.
- [ ] Corretor automático atinge **≥ 90% de concordância** frente à conferência manual do piloto.
- [ ] Notebook `notebooks/relatorio_final.ipynb` já contém **todas** as análises (discretas, contínuas, aderência e superdispersão) executando sem erros no *mock DB*.
