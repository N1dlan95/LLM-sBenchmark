# Backlog Geral — Modelagem Probabilística da Alucinação e da Incerteza em LLMs

Painel central de acompanhamento do projeto (**28/12/2026 a 03/02/2027**).  
Ver também: [Cronograma de Sprints](../cronogramas/cronograma_sprints.md) | [Checklist Semanal](../cronogramas/checklist_alinhamento_semanal.md)

---

## Contratos do Dia 1 (Base do Trabalho Paralelo)

Para que os 4 membros trabalhem simultaneamente sem bloqueios nem conflitos de Git, dois contratos ficam congelados na abertura da Sprint 1:

1. **Contrato do Dataset (`data/questions_*.csv` / `questions.csv`):**
   - Colunas obrigatórias: `id`, `categoria`, `dificuldade` (`facil` | `media` | `dificil`), `pergunta`, `gabarito`, `sinonimos_aceitos` (separados por `|`).
   - Divisão sem redundância: **Membro 2** produz 150 perguntas (ex.: *Ciência* + *Geografia*) em `data/questions_m2.csv`; **Membro 3** produz 150 perguntas (ex.: *História* + *Computação*) em `data/questions_m3.csv`.
2. **Contrato do SQLite (`src/db.py`):**
   - Tabelas: `runs`, `questions`, `responses`, `grades`.
   - Variável binária padronizada: **`1 = acerto`, `0 = falha/alucinação`** (ajustar coluna de `grades` na Sprint 1 para eliminar ambiguidade entre código e estatística).
   - **Mock DB:** Um banco simulado gerado pelo mesmo schema permite que M1, M3 e M4 desenvolvam e testem em paralelo antes da coleta real.

---

## Divisão por Papéis e Donos de Arquivos

| Papel | Responsabilidade Principal | Arquivos de Domínio (Zero Conflito) |
| :--- | :--- | :--- |
| **Membro 1 (`@N1dlan95`) — Coleta & Infra de API** | CLI, integração com LLMs (Gemini, OpenAI, Mock), latência (`perf_counter`), tokens, *rate limit*, `COMMIT` por requisição, *resume*, piloto, coleta completa e backup CSV. | `app.py`, `src/providers/`, `src/pipeline/runner.py`, `.env.example`, `README.md` |
| **Membro 2 (`@Arthur-Donato`) — Curadoria, Metodologia & Auditoria** | Regra binária, *system prompt*, autoria de **150 perguntas** (Cat. A/B), consolidação do dataset de 300, revisão manual do piloto, auditoria manual de 10% e texto de metodologia/limitações. | `config/experiment.yaml`, `data/questions_m2.csv`, `data/questions.csv`, `docs/` |
| **Membro 3 (`@Joaodev1409`) — Banco de Dados, Corretor & Qualidade** | Schema SQLite, gerador de *mock DB*, autoria de **150 perguntas** (Cat. C/D), importador/validador, corretor automático, testes automatizados e cálculo do viés/Kappa da auditoria. | `src/db.py`, `data/questions_m3.csv`, `src/pipeline/evaluator.py`, `tests/` |
| **Membro 4 (`@LucasDefensor`) — Estatística, Modelagem & Relatório** | Extração SQLite → DataFrame, estatísticas descritivas, modelos discretos e contínuos, testes de aderência/superdispersão, gráficos e notebook final (construído desde a S1 no *mock DB*). | `src/analytics/`, `notebooks/relatorio_final.ipynb`, `docs/figuras/` |

---

## Painel de Acompanhamento das Sprints

- [ ] **[Sprint 1 — Fundação, Contratos & Pipeline Simulado](./sprint_1.md)** *(28/12 → 06/01 | Alinhamento: 04/01)*
- [ ] **[Sprint 2 — 300 Perguntas, Infra Resiliente, Corretor & Discretos no Mock](./sprint_2.md)** *(07/01 → 13/01 | Alinhamento: 11/01)*
- [ ] **[Sprint 3 — Coleta Piloto Real, Validação do Corretor & Notebook Completo no Mock](./sprint_3.md)** *(14/01 → 20/01 | Alinhamento: 18/01)*
- [ ] **[Sprint 4 — Coleta Completa, Backup CSV, Auditoria 10% & Descritivas Reais](./sprint_4.md)** *(21/01 → 27/01 | Alinhamento: 25/01)*
- [ ] **[Sprint 5 — Modelagem Final Real, Aderência, Superdispersão & Apresentação](./sprint_5.md)** *(28/01 → 03/02 | Alinhamento: 01/02)*

---

## Guia Rápido: Onde Cada Membro Acompanha Suas Tasks

- **Membro 1 (`@N1dlan95` — Coleta & API):** `[S1-M1]` em [sprint_1.md](./sprint_1.md) · `[S2-M1]` em [sprint_2.md](./sprint_2.md) · `[S3-M1]` em [sprint_3.md](./sprint_3.md) · `[S4-M1]` em [sprint_4.md](./sprint_4.md) · `[S5-M1]` em [sprint_5.md](./sprint_5.md)
- **Membro 2 (`@Arthur-Donato` — Curadoria & Metodologia):** `[S1-M2]` em [sprint_1.md](./sprint_1.md) · `[S2-M2]` em [sprint_2.md](./sprint_2.md) · `[S3-M2]` em [sprint_3.md](./sprint_3.md) · `[S4-M2]` em [sprint_4.md](./sprint_4.md) · `[S5-M2]` em [sprint_5.md](./sprint_5.md)
- **Membro 3 (`@Joaodev1409` — BD, Corretor & QA):** `[S1-M3]` em [sprint_1.md](./sprint_1.md) · `[S2-M3]` em [sprint_2.md](./sprint_2.md) · `[S3-M3]` em [sprint_3.md](./sprint_3.md) · `[S4-M3]` em [sprint_4.md](./sprint_4.md) · `[S5-M3]` em [sprint_5.md](./sprint_5.md)
- **Membro 4 (`@LucasDefensor` — Estatística & Relatório):** `[S1-M4]` em [sprint_1.md](./sprint_1.md) · `[S2-M4]` em [sprint_2.md](./sprint_2.md) · `[S3-M4]` em [sprint_3.md](./sprint_3.md) · `[S4-M4]` em [sprint_4.md](./sprint_4.md) · `[S5-M4]` em [sprint_5.md](./sprint_5.md)
