# Sprint 5 — Modelagem Final Real, Aderência, Superdispersão & Apresentação

- **Período:** 28/01/2027 (Qui) → 03/02/2027 (Qua) *(7 dias)*
- **Alinhamento (Segunda):** 01/02/2027
- **Entrega e Apresentação (Quarta):** 03/02/2027
- **Objetivo:** Executar a modelagem probabilística completa sobre os dados reais, validar aderência e superdispersão, exportar gráficos/tabelas finais, finalizar o relatório e apresentar o projeto em sala.
- **Voltar:** [Backlog Geral](./backlog_geral.md) | [Cronograma](../cronogramas/cronograma_sprints.md)

---

## Tasks por Membro

### Membro 1 (`@N1dlan95`) — Coleta & Infra de API
- [ ] **[S5-M1-T1]** Congelar versão final do código de coleta e CLI, revisando `README.md` com instruções completas de instalação, `.env` e reprodução do experimento.
- [ ] **[S5-M1-T2]** Montar a seção de **Arquitetura & Engenharia de Coleta** nos slides da apresentação final (lotes de 20, `perf_counter()`, *rate limit*, resiliência SQLite).

### Membro 2 (`@Arthur-Donato`) — Curadoria, Metodologia & Auditoria
- [ ] **[S5-M2-T1]** Consolidar o texto final de **Metodologia, Curadoria e Auditoria** no notebook (composição das 300 perguntas, *system prompt*, viés do corretor nos 10% e limitações).
- [ ] **[S5-M2-T2]** Montar a seção de **Metodologia Experimental & Limitações** nos slides e revisar clareza textual/formatação do relatório final.

### Membro 3 (`@Joaodev1409`) — Banco de Dados, Corretor & Qualidade
- [ ] **[S5-M3-T1]** Revisar e validar nos dados reais os resultados de `src/analytics/validation.py` (KS, Qui-quadrado, AIC/BIC, independência/homogeneidade entre lotes e **diagnóstico de superdispersão por dificuldade**).
- [ ] **[S5-M3-T2]** Montar a seção de **Corretor Automático, Auditoria (10%) & Validação Estatística** nos slides finais.

### Membro 4 (`@LucasDefensor`) — Estatística, Modelagem & Relatório
- [ ] **[S5-M4-T1]** Executar e interpretar no notebook **toda a modelagem discreta real** (Binomial em lotes de 20 com IC 95%, Geométrica e Binomial Negativa) e **contínua real** (Normal, Exponencial deslocada e Log-Normal para latência e tokens).
- [ ] **[S5-M4-T2]** Exportar em alta resolução (`docs/figuras/`) todos os gráficos e tabelas finais (QQ-plots, histogramas com curvas ajustadas, comparativo AIC/BIC, IC 95% por lote e taxa de falha por dificuldade).
- [ ] **[S5-M4-T3]** Realizar execução limpa (*Restart & Run All*) de `notebooks/relatorio_final.ipynb` garantindo zero erros.
- [ ] **[S5-M4-T4]** Montar a seção de **Resultados Probabilísticos & Conclusões** nos slides e coordenar o ensaio final com a equipe.

---

## Critérios de Aceite (*Definition of Done*)

- [ ] `notebooks/relatorio_final.ipynb` executa do início ao fim (*Restart & Run All*) sem erros sobre os dados reais.
- [ ] Gráficos (QQ-plots, histogramas ajustados, IC 95%, superdispersão) e tabelas (AIC/BIC, KS, Qui-quadrado) exportados em alta resolução.
- [ ] Análise de superdispersão por dificuldade (`facil` / `media` / `dificil`) documentada e interpretada.
- [ ] `README.md` atualizado e slides/roteiro de apresentação final prontos e ensaiados para 03/02/2027.
