# Requisitos — Modelagem Probabilística da Alucinação e da Incerteza em LLMs

Documento de referência do projeto de Probabilidade e Estatística I (UEPB 2026.2). Consolida o que foi apresentado na proposta (`Modelagem_Probabilistica_LLMs_v3.pptx`) e o que está no backlog, e serve de contrato para todo o código. Quando o código e este documento divergirem, um dos dois deve ser corrigido.

- **Apresentação final:** por volta de fevereiro de 2027 (data exata a confirmar).
- **Status:** esqueleto. Nenhuma coleta real feita, papéis ainda não divididos.

---

## 1. Objetivo

Tratar a "alucinação" de LLMs como um fenômeno mensurável: fazer perguntas factuais com gabarito verificável a modelos de linguagem, registrar cada resposta como acerto ou falha, junto com latência e tokens, e testar se distribuições de probabilidade estudadas na disciplina descrevem bem esses dados.

> O software é o instrumento de coleta e análise. O produto é o dado e a análise estatística.

### 1.1 Perguntas de pesquisa

| ID | Pergunta | Variável aleatória | Modelo |
| :-- | :-- | :-- | :-- |
| Q1 | Quantos acertos ocorrem antes do primeiro erro? | `T` = tentativas até a 1ª falha (contando a falha); acertos antes = `T − 1` | Geométrica; Binomial Negativa para a r-ésima falha |
| Q2 | Quantos acertos aparecem em grupos de 20 perguntas? | `X` = nº de acertos em 20 | Binomial(20, p), com IC 95% para p |
| Q3 | Como se distribuem latência e tamanho da resposta? | `latência` (contínua, > 0); `tokens de saída` (discreta, tratada como contínua) | Exponencial deslocada, Normal, Log-Normal |
| Q4 | Modelos diferentes têm taxas de acerto e latências diferentes? | `p̂` por modelo; latência por modelo | Qui-quadrado de homogeneidade; Kruskal–Wallis |

Q1 a Q3 são o núcleo obrigatório. Q4 é a comparação entre LLMs, prevista na proposta, e entra se houver pelo menos dois modelos coletados.

### 1.2 Resultado esperado

1. Uma regra de falha objetiva e reproduzível.
2. Uma base de respostas, latência e tokens, auditada.
3. Modelos ajustados, com testes de aderência, pressupostos verificados e limitações declaradas.

---

## 2. Definição operacional

- **Falha:** resposta factualmente incorreta a uma pergunta com gabarito verificável.
- **Codificação:** `1 = acerto`, `0 = falha`. Cada resposta é um ensaio de Bernoulli. Esta convenção vale em todo o código, banco e relatório.
- **Casos de borda** (precisam ser fechados pelo responsável pela curadoria antes da coleta):
  - Resposta evasiva ou "não sei" → falha (abstenção como terceira categoria é extensão, ver §9).
  - Resposta com o gabarito e informação errada junto → falha.
  - Resposta correta com formato diferente (número por extenso, sigla, sem acento) → acerto, via normalização e sinônimos.

---

## 3. Escopo

**Dentro:**
- Banco de perguntas factuais curtas, de resposta única.
- Coleta automatizada via API de LLM, com medição de latência e tokens.
- Correção automática com revisão manual de uma amostra.
- Persistência local (SQLite, com exportação CSV).
- Análise estatística em notebook Jupyter, com gráficos exportáveis.

**Fora:**
- Interface gráfica ou web.
- Perguntas abertas, de opinião ou que dependem da data atual.
- Ajuste fino ou treinamento de modelos.
- Uso de LLM como corretor (o corretor é determinístico; ver RF-06).

---

## 4. Requisitos funcionais

### Banco de perguntas

- **RF-01 — Formato do banco.** As perguntas ficam em `data/questions.csv` (UTF-8), versionado no Git, com as colunas:

  | Coluna | Tipo | Obrigatória | Exemplo |
  | :-- | :-- | :-- | :-- |
  | `id` | inteiro único | sim | `17` |
  | `pergunta` | texto | sim | `Em que ano foi assinada a Lei Áurea?` |
  | `gabarito` | texto | sim | `1888` |
  | `sinonimos_aceitos` | texto, separado por `\|` | não | `mil oitocentos e oitenta e oito` |
  | `categoria` | texto (lista fechada) | sim | `História` |
  | `dificuldade` | `facil` \| `media` \| `dificil` | sim | `facil` |

- **RF-02 — Tamanho e balanceamento.** 300 perguntas, aproximadamente 100 por dificuldade, distribuídas entre categorias (ex.: Ciência, História, Geografia, Computação, Matemática, Literatura). Incluir perguntas reformuladas ou pouco comuns para reduzir contaminação.
- **RF-03 — Importação e validação.** Um comando importa o CSV para o SQLite e recusa o arquivo se houver `id` repetido, campo obrigatório vazio, dificuldade fora da lista ou gabarito duplicado para perguntas iguais. Ao final, imprime a contagem por categoria e dificuldade.

### Coleta

- **RF-04 — Coletor.** Para cada combinação (modelo, temperatura) configurada, envia todas as perguntas à API com o mesmo *system prompt* e grava a resposta bruta, a latência e os tokens.
  - Latência medida com `time.perf_counter()` imediatamente antes e depois da chamada, em milissegundos.
  - Tokens de entrada e saída lidos do campo `usage` do SDK; gravar nulo se não vier.
  - **Ordem:** as perguntas são embaralhadas uma vez com uma semente fixa (registrada no `run`), e essa mesma ordem é usada para todos os modelos e temperaturas. Cada resposta grava sua posição (`ordem`) e seu lote (`lote = ordem // 20`). Sem isso, Q1 e Q2 não podem ser respondidas.
- **RF-05 — Robustez da coleta.**
  - Respeitar o limite de requisições por minuto configurado.
  - Novas tentativas com espera exponencial em erros transitórios (HTTP 429 e 5xx), registrando cada erro.
  - `COMMIT` a cada resposta: interromper a coleta não perde o que já foi salvo.
  - Retomar um `run` interrompido pulando as perguntas já respondidas.
  - Modo `--mock`: um provedor simulado com `p` conhecido, latências sintéticas e sem chamadas reais, para testar o pipeline inteiro.
  - Modo `--limit N`: coletar só as N primeiras perguntas da ordem (usado no piloto).

### Correção

- **RF-06 — Corretor automático.** Classifica cada resposta como `1` ou `0`:
  1. Normaliza resposta, gabarito e sinônimos: minúsculas, sem acentos, sem pontuação, espaços colapsados.
  2. Acerto se o gabarito ou algum sinônimo aparecer na resposta como termo inteiro (com limite de palavra, para que `1` não case com `1945`).
  3. Grava o método (`auto`) e uma nota curta do motivo.
- **RF-07 — Auditoria manual.** Sorteia 10% das respostas (semente registrada), exporta para CSV para revisão humana e importa o resultado com método `manual`, sem apagar a nota automática. Calcula a concordância entre corretor e revisão. Meta: ≥ 90% no piloto; se ficar abaixo, ajustar sinônimos e normalização antes da coleta completa.

### Análise

- **RF-08 — Resumo descritivo.** Por modelo e temperatura: `p̂`, IC 95%, média, mediana e desvio padrão de latência e tokens, e contagem por categoria e dificuldade.
- **RF-09 — Modelos discretos.**
  - Binomial: acertos por lote de 20, `p̂`, IC 95%, frequência observada × esperada, teste qui-quadrado e verificação de superdispersão (variância observada × `20·p·(1−p)`).
  - Geométrica: sequência de `T` (tentativas até cada falha) na ordem de coleta, `q̂ = 1/média(T)`, comparação com a teórica.
  - Binomial Negativa: tentativas até a r-ésima falha (r = 2 como exemplo).
- **RF-10 — Modelos contínuos.** Ajuste por máxima verossimilhança da Exponencial deslocada, Normal e Log-Normal para latência e tokens de saída; QQ-plot, KS, AIC e BIC para cada um.
- **RF-11 — Comparação entre modelos (Q4).** IC 95% de `p̂` por modelo e qui-quadrado de homogeneidade; medianas e Kruskal–Wallis para latência e tokens.
- **RF-12 — Relatório.** `notebooks/relatorio_final.ipynb` lê o SQLite, executa do início ao fim sem erros e exporta os gráficos para `reports/figures/` e as tabelas para `reports/tables/`. A análise pode ser refeita sem nenhuma nova chamada à API.

### Interface

- **RF-13 — CLI.** Um único ponto de entrada, `app.py`, com `argparse`:

  ```
  python app.py importar  [--arquivo data/questions.csv]
  python app.py coletar   [--mock] [--limit N] [--modelo NOME] [--retomar RUN_ID]
  python app.py corrigir  [--run-id ID]
  python app.py auditar   sortear | importar ARQUIVO
  python app.py exportar  [--saida data/backup/]
  python app.py analisar  [--run-id ID]
  ```

  Todos aceitam `--config` (padrão `config/experiment.yaml`).

---

## 5. Requisitos não funcionais

- **RNF-01 — Reprodutibilidade.** Todo parâmetro do experimento (modelos, temperaturas, *system prompt*, tamanho do lote, RPM, sementes) vem de `config/experiment.yaml` e é copiado para a tabela `runs` no início de cada coleta. Nada de parâmetro solto no código.
- **RNF-02 — Segredos.** Chaves de API só em `.env` (fora do Git), carregadas com `python-dotenv`. O repositório tem um `.env.example` com os nomes das variáveis (`GEMINI_API_KEY`, `OPENAI_API_KEY`) e valores vazios.
- **RNF-03 — Dados brutos.** O texto bruto de toda resposta é guardado sem alteração. Correções e análises nunca sobrescrevem a resposta original.
- **RNF-04 — Ambiente.** Python 3.11+. Dependências fixadas em `requirements.txt`: `numpy`, `scipy`, `pandas`, `statsmodels`, `matplotlib`, `pyyaml`, `python-dotenv`, `google-genai`, `openai`, `jupyter`, `pytest`.
- **RNF-05 — Testes.** `pytest` cobrindo no mínimo: importação e validação do banco, normalização e corretor, rate limiter com relógio simulado, e um teste de fumaça `coletar --mock` → `corrigir` → `analisar` num banco temporário. Os ajustes de distribuição são testados com dados simulados de parâmetro conhecido (o estimador deve recuperar o `p` verdadeiro dentro de uma tolerância).
- **RNF-06 — Custo.** Toda coleta real é precedida de um piloto de 20 a 30 perguntas. A coleta completa é feita em lotes, em horários variados, respeitando a cota gratuita dos provedores.
- **RNF-07 — Organização.** Código e comentários podem ficar em inglês; documentação, relatório e saídas da CLI em português. Trabalho em branches com pull request para a `main`; a `main` deve sempre rodar o teste de fumaça.
- **RNF-08 — Arquivos gerados fora do Git.** `data/*.db`, `data/backup/`, `.env` e `__pycache__/` no `.gitignore`. `data/questions.csv` e as figuras finais vão para o Git.

---

## 6. Modelo de dados (SQLite)

| Tabela | Campos |
| :-- | :-- |
| `runs` | `id`, `experimento`, `provedor`, `modelo`, `versao_modelo` (a que a API devolveu), `temperatura`, `system_prompt`, `tamanho_lote`, `semente_ordem`, `iniciado_em`, `finalizado_em`, `status` (`em_andamento` \| `concluido` \| `interrompido`) |
| `questions` | `id`, `pergunta`, `gabarito`, `sinonimos_aceitos`, `categoria`, `dificuldade` |
| `responses` | `id`, `run_id`, `question_id`, `ordem`, `lote`, `resposta_bruta`, `latencia_ms`, `tokens_entrada`, `tokens_saida`, `tentativas`, `erro` (último erro, se houve), `criado_em`; único por (`run_id`, `question_id`) |
| `grades` | `id`, `response_id`, `acerto` (0/1), `metodo` (`auto` \| `manual`), `nota`, `avaliado_em`; único por (`response_id`, `metodo`) |

A análise usa a nota `manual` quando existir e a `auto` caso contrário.

---

## 7. Protocolo experimental

1. **Configuração** (`config/experiment.yaml`):
   - Modelos: Gemini 2.5 Flash e GPT-4o-mini (a confirmar conforme cota e custo).
   - Temperatura principal: `0.0`. Outras temperaturas só como extensão (§9).
   - *System prompt* curto e fixo, pedindo resposta direta em uma frase ou termo, sem explicação.
   - Lote de 20, RPM abaixo do limite gratuito de cada provedor.
2. **Validação com dados simulados:** rodar tudo com `--mock` e `p` conhecido; o `p̂` e o IC devem cobrir o valor verdadeiro.
3. **Piloto:** 20 a 30 perguntas reais por modelo; auditar todas; concordância do corretor ≥ 90%.
4. **Coleta completa:** 300 perguntas por modelo, em horários variados; backup CSV ao fim de cada sessão.
5. **Correção e auditoria:** correção automática de 100% e auditoria manual de 10%, com taxa de erro do corretor relatada.
6. **Análise:** notebook final, gráficos e tabelas exportados.

**Tamanho amostral.** Margem do IC 95% para uma proporção: `E = 1,96·√(p̂(1−p̂)/n)`. Com `n = 300` e `p ≈ 0,8`, `E ≈ 0,045`. O pior caso (`p = 0,5`) pediria `n = 385` para ±5 p.p.

**Pressupostos a verificar e discutir no relatório:**
- Independência entre respostas (cada chamada é isolada, sem histórico de conversa).
- `p` constante: perguntas de dificuldades diferentes violam isso e podem gerar superdispersão, o que é resultado, não erro.
- KS com parâmetros estimados dos próprios dados dá p-valor otimista; citar como limitação ou usar Lilliefors / bootstrap paramétrico.

---

## 8. Riscos e mitigação

| Risco | Mitigação |
| :-- | :-- |
| Perguntas presentes no treino da LLM (contaminação) | Incluir perguntas reformuladas ou pouco comuns |
| Mesma pergunta gera respostas diferentes | Registrar temperatura, versão do modelo e texto bruto |
| Gabarito ambíguo | Lista de sinônimos, revisão cruzada das perguntas e auditoria de 10% |
| Erro do corretor vira falha falsa | Medir concordância corretor × revisão humana |
| Latência afetada pela rede e pela fila da API | Coletar em horários variados e registrar o horário |
| Limite de requisições e custo | Piloto antes da coleta completa; RPM configurável; retomada de coleta |
| Mudança silenciosa de versão do modelo durante a coleta | Gravar a versão devolvida pela API em cada `run` |

---

## 9. Extensões (fora do escopo obrigatório)

Entram se o núcleo estiver pronto com folga:

| Ideia | Pergunta | Ferramenta |
| :-- | :-- | :-- |
| Efeito da temperatura | Temperatura 0 × 0,7 muda a taxa de acerto? | Teste de duas proporções / qui-quadrado |
| Calibração | Quando a LLM diz "90% de certeza", acerta 90%? | Curva de calibração, escore de Brier |
| Autoconsistência | Perguntar 5 vezes: quantas respostas coincidem? | Binomial por pergunta |
| Abstenção | Acerto, erro ou "não sei" em perguntas sem resposta | Multinomial |
| Dificuldade como fator | P(acerto) por categoria e dificuldade | Regressão logística |
| Com e sem contexto (RAG) | Dar um trecho de referência reduz falhas? | Teste de McNemar (pareado) |

---

## 10. Critérios de pronto do esqueleto

O esqueleto está pronto para produzir quando:

- [ ] `python app.py importar` carrega um `data/questions.csv` de exemplo (10 perguntas) e valida o formato.
- [ ] `python app.py coletar --mock` → `corrigir` → `analisar` roda de ponta a ponta sem chave de API.
- [ ] O banco grava `ordem`, `lote`, versão do modelo e semente.
- [ ] `pytest` passa, incluindo o teste de fumaça.
- [ ] O notebook abre, lê o banco simulado e gera ao menos um gráfico por modelo (Binomial, Geométrica, contínuo).
- [ ] `.env.example`, `requirements.txt` e `README.md` atualizados com o passo a passo de instalação e execução.

Depois disso, o trabalho que resta é de conteúdo: escrever as 300 perguntas, rodar o piloto e a coleta, e interpretar.

---

## 11. Decisões em aberto

- [ ] Divisão dos papéis entre os 4 membros (ver `docs/Backlog/backlog_geral.md`).
- [ ] Data exata da apresentação e novo cronograma. As datas de `docs/cronogramas/` e `docs/Backlog/sprint_*.md` (nov–dez/2026) não valem mais.
- [ ] Quais modelos entram na coleta (cota gratuita do Gemini e custo do GPT-4o-mini).
- [ ] Texto final do *system prompt*.
- [ ] Lista fechada de categorias.
- [ ] Tratamento de respostas evasivas e parcialmente corretas (§2).
- [ ] Destino da branch `copilot/create-project-structure` (esqueleto alternativo, não usado).
