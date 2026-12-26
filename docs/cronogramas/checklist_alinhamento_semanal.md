# Checklist de Alinhamento Semanal (10 Minutos)

**Quando:** Toda segunda-feira (**04/01, 11/01, 18/01, 25/01 e 01/02/2027**).  
**Papel no ciclo:** Check-in de meio de sprint (a sprint roda de quinta a quarta) para destravar bloqueios antes do *freeze* de terça-feira à noite e da entrega de quarta-feira.

---

## Roteiro Cronometrado (10 min)

### 1. Status Rápido por Membro (0:00 – 03:00 | ~45s por pessoa)
Cada integrante responde objetivamente apenas 3 perguntas:
- [ ] Quais checkboxes da minha sprint já fechei desde quinta-feira?
- [ ] O que falta para o *freeze* de terça-feira à noite?
- [ ] Existe algum bloqueio técnico (API, dataset, SQLite, biblioteca ou contrato)?

### 2. Verificação de Contratos & Paralelismo (03:00 – 06:00)
- [ ] **Contrato de Dados:** As colunas do SQLite (`runs`, `questions`, `responses`, `grades` com `1 = acerto, 0 = falha`) e o CSV/JSON das perguntas continuam idênticos entre todas as trilhas?
- [ ] **Branch / Git:** Cada membro está com commits atualizados na sua área de arquivos sem conflitos na `main`?
- [ ] **Reprodutibilidade:** `.env.example` e `requirements.txt` refletem todas as dependências atuais?

### 3. Check Específico da Semana (06:00 – 08:30)
- **04/01 (Sprint 1 — Entrega 06/01):** Contratos fechados? Pipeline `--mock` rodando ponta a ponta? M2 e M3 com as 75 primeiras perguntas cada? Notebook abrindo o *mock DB*?
- **11/01 (Sprint 2 — Entrega 13/01):** 300 perguntas prontas para revisão cruzada M2↔M3? Runner com `perf_counter()`, *rate limit*, `COMMIT` por req e *resume* testados? Corretor e modelos discretos rodando no *mock DB*?
- **18/01 (Sprint 3 — Entrega 20/01):** Coleta piloto (20–30 perguntas reais) concluída? Conferência manual 100% feita e corretor atingindo ≥ 90%? Notebook completo (incluindo contínuos e aderência) rodando no *mock DB*?
- **25/01 (Sprint 4 — Entrega 27/01):** Coleta completa (300+ perguntas em lotes de 20 e horários variados) finalizada com backup CSV? Auditoria manual de 10% sorteada e viés/Kappa calculado? Descritivas reais geradas?
- **01/02 (Sprint 5 — Entrega 03/02):** `notebooks/relatorio_final.ipynb` executando limpo (*Restart & Run All*) nos dados reais? Gráficos exportados em alta resolução? Slides finalizados e divisão de fala ensaiada?

### 4. Plano de Fechamento até Quarta-feira (08:30 – 10:00)
- [ ] Definir dono e prazo para qualquer impedimento encontrado.
- [ ] Confirmar *freeze* de código na **terça-feira à noite** (evita quebras no dia da entrega).
- [ ] Confirmar quem demonstra/apresenta os entregáveis da quarta-feira.
