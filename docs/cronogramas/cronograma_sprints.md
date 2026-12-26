# Cronograma de Sprints — Modelagem Probabilística da Alucinação e da Incerteza em LLMs

- **Início do ciclo:** Segunda-feira, 28/12/2026
- **Entrega final e apresentação:** Quarta-feira, 03/02/2027
- **Duração das Sprints:** 1 semana corrida (**Quinta → Quarta**; Sprint 1 tem 9 dias para absorver o feriado de Ano Novo)
- **Rito de alinhamento (Weekly — 10 min):** Toda segunda-feira (04/01, 11/01, 18/01, 25/01 e 01/02/2027) — ver [Checklist Semanal](./checklist_alinhamento_semanal.md)
- **Rito de entrega (Sprint Review):** Toda quarta-feira (06/01, 13/01, 20/01, 27/01 e 03/02/2027)
- **Painel de tarefas e papéis:** [Backlog Geral](../Backlog/backlog_geral.md)

---

## Tabela Resumo das 5 Sprints

| Sprint | Período | Alinhamento (Seg) | Entrega (Qua) | Foco Principal | Critério de Aceite (*Definition of Done*) | Backlog |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | 28/12 → 06/01 *(9d)* | 04/01/2027 | **06/01/2027** | Contratos fechados (Dataset + SQLite), CLI (`coletar`/`corrigir`/`analisar`), `.env`, provider `--mock`, *mock DB*, esqueleto do notebook e primeiras 150 perguntas (75 M2 + 75 M3). | CLI roda ponta a ponta com `--mock`; schema SQLite alinhado (`1 = acerto`, `0 = falha`); *system prompt* fechado; 150 primeiras perguntas rascunhadas; notebook executa resumo no *mock DB*. | [sprint_1.md](../Backlog/sprint_1.md) |
| **Sprint 2** | 07/01 → 13/01 *(7d)* | 11/01/2027 | **13/01/2027** | Infra de coleta completa (`perf_counter`, tokens, *rate limit*, `COMMIT` por req, *resume*), **300 perguntas** revisadas e importadas, corretor automático completo e modelos discretos no *mock DB*. | 300 perguntas válidas no SQLite (revisão cruzada M2↔M3); runner resiliente testado; corretor com normalização + sinônimos validado por testes unitários; descritivas e modelos discretos rodando no *mock DB*. | [sprint_2.md](../Backlog/sprint_2.md) |
| **Sprint 3** | 14/01 → 20/01 *(7d)* | 18/01/2027 | **20/01/2027** | **Coleta piloto real** (20–30 perguntas), conferência manual 100%, validação do corretor (≥ 90%), teste de interrupção SQLite, backup CSV e modelos contínuos + aderência prontos no *mock DB*. | Piloto real salvo individualmente no SQLite sem perda em interrupção simulada; corretor atinge ≥ 90% de concordância manual; notebook completo (discretos + contínuos + KS/Qui²/QQ/AIC/BIC) rodando no *mock DB*. | [sprint_3.md](../Backlog/sprint_3.md) |
| **Sprint 4** | 21/01 → 27/01 *(7d)* | 25/01/2027 | **27/01/2027** | **Coleta completa** (300+ perguntas em lotes de 20 e horários variados), backup CSV, correção total, **auditoria manual de 10%** (viés/Kappa) e descritivas/séries nos dados reais. | ≥ 300 respostas reais coletadas com backup CSV; 100% corrigidas automaticamente; amostra estratificada de 10% auditada com viés/Kappa calculado; descritivas e séries discretas reais geradas. | [sprint_4.md](../Backlog/sprint_4.md) |
| **Sprint 5** | 28/01 → 03/02 *(7d)* | 01/02/2027 | **03/02/2027** | Modelagem probabilística final nos dados reais, testes de aderência, superdispersão por dificuldade, exportação de gráficos, `README.md` final e apresentação em sala. | `notebooks/relatorio_final.ipynb` executa limpo (*Restart & Run All*) com dados reais; gráficos/tabelas exportados; análise de superdispersão concluída; slides e divisão de fala prontos. | [sprint_5.md](../Backlog/sprint_5.md) |

---

## Mapa de Paralelismo (Trilhas Independentes)

Para evitar trabalho linear, a equipe fecha **2 contratos no Dia 1 (28/12)** — formato do CSV/JSON das perguntas e schema do SQLite — e trabalha em **4 trilhas paralelas** usando *mock DB* até a entrada dos dados reais:

| Membro (Trilha) | Sprint 1 (06/01) | Sprint 2 (13/01) | Sprint 3 (20/01) | Sprint 4 (27/01) | Sprint 5 (03/02) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **M1 (`@N1dlan95`) — Coleta & API** | CLI (`coletar`/`corrigir`/`analisar`), `.env`, `--mock`. | `perf_counter()`, tokens, *rate limit*, `COMMIT` por req e *resume*. | **Piloto real** (20–30 perguntas) + ajustes + rotina backup CSV. | **Coleta completa** (300+ em lotes de 20, horários variados) + backup CSV. | *Freeze* do código, `README.md` de reprodução e slides de Arquitetura. |
| **M2 (`@Arthur-Donato`) — Curadoria & Metodologia** | Regra binária, *system prompt*, mini-lote (10) + **75 perguntas** (Cat. A/B). | Fecha **150 perguntas** + sinônimos + revisão cruzada M3 + consolidação das 300. | Conferência manual 100% do piloto + refino de sinônimos/*prompt*. | **Auditoria manual 10%** (semente fixa) + registro de limitações. | Texto final de Metodologia, Curadoria e Limitações (notebook + slides). |
| **M3 (`@Joaodev1409`) — BD, Corretor & QA** | Schema `db.py` + gerador *mock DB* + **75 perguntas** (Cat. C/D). | Fecha **150 perguntas** + importador/validador + **corretor completo** + testes. | Valida corretor no piloto (matriz de confusão ≥ 90%) + teste de interrupção. | Correção 100% da base + cálculo de **viés/Kappa** + integridade DB/CSV. | Revisão de `validation.py` (aderência/superdispersão) + slides de QA. |
| **M4 (`@LucasDefensor`) — Estatística & Relatório** | Subcomando `analisar` + esqueleto do notebook no *mock DB*. | Extração SQLite → DataFrame + **descritivas + modelos discretos** no *mock DB*. | **Modelos contínuos + KS/Qui²/QQ/AIC/BIC/superdispersão** no *mock DB* + EDA piloto. | Roda descritivas e séries discretas nos **dados reais** (troca `.db`). | Roda **modelagem final real**, exporta gráficos, interpreta e fecha slides. |

---

## Pontos de Sincronização (Apenas 2 Handoffs Críticos)

1. **Fim da Sprint 2 (13/01) → Início da Sprint 3:** Dataset consolidado de 300 perguntas + runner resiliente + corretor automático se integram para executar e validar a **coleta piloto real**.
2. **Fim da Sprint 4 (27/01) → Início da Sprint 5:** Base completa coletada, corrigida e auditada (10%) substitui o *mock DB* no notebook já pronto, liberando a Sprint 5 para interpretação estatística e ensaio da apresentação.
