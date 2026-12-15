# Métricas e Regras

Este documento resume as principais métricas e regras usadas no dashboard.

A ideia é deixar claro o que cada indicador representa e quais decisões foram tomadas na construção da análise.

---

## MRR Ativo

Receita recorrente mensal dos clientes ativos.

```text
MRR Ativo = soma do valor mensal dos clientes ativos
```

Usei essa métrica para acompanhar o volume de receita que ainda está ativo na base.

---

## MRR Cancelado

Receita recorrente associada aos clientes cancelados no período.

```text
MRR Cancelado = soma do valor mensal dos clientes cancelados no período
```

Essa métrica ajuda a medir o impacto financeiro dos cancelamentos.

---

## Base Ativa

Quantidade de clientes com assinatura ativa no período analisado.

```text
Base Ativa = total de clientes ativos
```

Ela serve como base para outras métricas, como ARPU, churn e base impactada.

---

## ARPU

Receita média por cliente ativo.

```text
ARPU = MRR Ativo / Base Ativa
```

Usei o ARPU para entender quanto, em média, cada cliente ativo representa em receita mensal.

---

## Taxa de Churn

Percentual de clientes cancelados em relação à base ativa.

```text
Taxa de Churn = Clientes Cancelados / Clientes Ativos
```

A métrica foi usada para acompanhar a perda de clientes ao longo do tempo e comparar o desempenho dos planos.

---

## CSAT Médio

Média das avaliações de satisfação registradas nos tickets de suporte.

```text
CSAT Médio = média das avaliações de CSAT
```

Quando o cliente não possui avaliação registrada, o valor não foi tratado como zero. Isso evita distorcer a média de satisfação.

---

## Base Impactada

Percentual da base ativa que teve pelo menos um ticket de bug crítico.

```text
Base Impactada = Clientes ativos com bug crítico / Clientes ativos
```

Essa métrica foi criada para medir o impacto dos bugs críticos sobre a base de clientes.

---

## Score de Risco dos Clientes

O score de risco foi criado para priorizar clientes que podem exigir atenção.

Ele considera dois fatores:

* quantidade de tickets de bug crítico;
* CSAT médio do cliente.

Clientes sem bug crítico e sem CSAT registrado não entram no ranking, pois não há sinal suficiente para avaliar risco.

### Pontuação por bugs críticos

| Tickets de Bug Crítico | Pontuação |
| ---------------------: | --------: |
|                      0 |         0 |
|                 1 a 10 |        10 |
|                11 a 25 |        20 |
|                26 a 40 |        30 |
|                41 a 54 |        40 |
|             55 ou mais |        50 |

### Pontuação por CSAT

|    CSAT Médio | Pontuação |
| ------------: | --------: |
|   4,5 ou mais |         0 |
|    4,0 a 4,49 |        10 |
|    3,5 a 3,99 |        20 |
|    3,0 a 3,49 |        30 |
|    2,5 a 2,99 |        40 |
| Abaixo de 2,5 |        50 |

### Classificação final

```text
Score de Risco = Pontuação por Bugs + Pontuação por CSAT
```

|        Score | Nível de Risco |
| -----------: | -------------- |
| Menor que 30 | Baixo          |
|   De 30 a 59 | Médio          |
|   60 ou mais | Alto           |

Essa regra é simples de interpretar e foi pensada para apoiar a priorização operacional, não para prever churn de forma estatística.

Veja também o [exemplo numérico do Score de Risco](#exemplo-numérico-do-score-de-risco), com a interpretação dos pontos e dos casos sem CSAT.

---

## Plano em destaque

O plano em destaque foi definido considerando principalmente:

* menor taxa de churn;
* receita relevante;
* bons níveis de satisfação.

---

## Eixo temporal dinâmico

O gráfico principal alterna automaticamente entre visão anual e mensal.

A regra usada foi:

```text
Sem ano selecionado → mostrar anos no eixo
Com ano selecionado → mostrar meses daquele ano
```

Isso permite usar um único gráfico para analisar tanto a visão geral por ano quanto o detalhe mensal de um ano específico.

---

## Tooltips personalizados

Foram criados tooltips para trazer mais detalhe sem poluir a tela principal.

### Tooltip por período

Mostra o resumo do mês ou ano selecionado no gráfico principal:

* MRR Ativo;
* Clientes Ativos;
* MRR Cancelado;
* Clientes Cancelados.

### Tooltip por plano

Mostra os principais indicadores do plano selecionado:

* MRR;
* Base Ativa;
* ARPU;
* participação na receita;
* churn;
* CSAT.

---

## Exemplos numéricos de interpretação

### Indicadores de receita, churn e bugs críticos

Os valores abaixo são fictícios e servem apenas para ilustrar as fórmulas deste projeto, sem representar resultados da base original.

Considere um período com 100 clientes ativos, 8 clientes cancelados, R$ 15.000 de MRR Ativo e 12 clientes ativos com pelo menos um ticket de bug crítico.

| Indicador | Cálculo | Resultado |
| --- | --- | ---: |
| ARPU | R$ 15.000 / 100 | R$ 150 |
| Taxa de Churn | 8 / 100 | 8% |
| Base Impactada | 12 / 100 | 12% |

Os 12 clientes impactados são contados uma única vez por cliente, independentemente do número de tickets. Já o churn utiliza a base ativa como denominador, conforme a definição adotada neste projeto; outras empresas podem utilizar a base no início do período.

Esses indicadores respondem a perguntas diferentes: o ARPU resume a receita média, o churn indica cancelamentos e a Base Impactada dimensiona a incidência de bugs críticos. Não é possível concluir que os bugs causaram os cancelamentos apenas a partir desses totais.


### Exemplo numérico do Score de Risco

Considere um cliente fictício com **18 tickets de bug crítico** e **CSAT médio de 3,2**:

| Componente | Valor observado | Faixa aplicada | Pontos |
| --- | ---: | --- | ---: |
| Bugs críticos | 18 tickets | 11 a 25 tickets | 20 |
| CSAT médio | 3,2 | 3,0 a 3,49 | 30 |
| **Score de Risco** |  | **20 + 30** | **50** |

O resultado é **50 pontos, classificado como risco médio** (faixa de 30 a 59). Isso indica prioridade intermediária para acompanhamento, de acordo com os critérios definidos no projeto. A pontuação é um indicador operacional: **não representa 50% de probabilidade de churn** e não comprova que os bugs causaram uma eventual insatisfação ou cancelamento.

### Limite de interpretação quando não há CSAT

A ausência de avaliação deve continuar sendo tratada como **CSAT não registrado**, e não como nota zero. Sem uma nota, não há base para calcular a parcela de pontos de CSAT nem para concluir que o cliente está satisfeito ou insatisfeito.

Por exemplo, um cliente com 18 tickets de bug crítico e sem CSAT registrado tem evidência para a parcela de bugs (20 pontos), mas não tem informação para calcular a parcela de CSAT. Não se deve inventar uma nota, somar uma pontuação presumida nem apresentar uma classificação completa como se os dois fatores estivessem disponíveis. A regra documentada exclui do ranking o cliente que não tem bug crítico **e** não tem CSAT; para os demais casos sem CSAT, a interpretação deve deixar explícita a informação ausente e respeitar o comportamento da medida implementada no dashboard.

---

## Observação sobre os dados

Os dados foram estruturados em um banco PostgreSQL no Supabase.

As consultas SQL usadas na preparação das tabelas estão na pasta `sql/`.

