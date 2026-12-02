# Análise do Índice de Preços ao Produtor (IPP) — SQL e Power BI

## Sobre o projeto

Este projeto tem como objetivo analisar a evolução dos preços recebidos pelos produtores industriais brasileiros, utilizando dados do **Índice de Preços ao Produtor (IPP)**, divulgado pelo Instituto Brasileiro de Geografia e Estatística (IBGE) e disponibilizado pela plataforma Base dos Dados.

Por meio de consultas SQL e de um dashboard interativo desenvolvido no Power BI, foram investigadas as variações dos preços entre diferentes atividades industriais. A análise busca identificar os setores com as maiores altas e quedas, comparar os resultados ao longo dos anos e observar a evolução dos números-índice.

O projeto foi desenvolvido como prática de análise de dados, contemplando etapas de obtenção, armazenamento, exploração, preparação e visualização dos dados.

## Objetivos

- Identificar as atividades industriais com as maiores altas e menores variações acumuladas no ano.
- Comparar o comportamento das variações acumuladas entre diferentes anos.
- Analisar a evolução mensal do número-índice por atividade industrial.
- Identificar as atividades com as maiores altas e quedas em um mês específico.
- Construir um dashboard interativo que facilite a exploração e a interpretação dos resultados.

## Tecnologias e ferramentas

| Tecnologia/ferramenta | Utilização no projeto |
|---|---|
| **MySQL** | Armazenamento e consulta dos dados. |
| **SQL** | Filtragem, ordenação, agrupamentos, agregações e classificação das atividades industriais. |
| **MySQL Workbench** | Acesso ao banco de dados e execução das consultas SQL. |
| **Power BI Desktop** | Construção do dashboard e das visualizações interativas. |
| **Power Query** | Preparação dos dados, tratamento dos tipos de coluna e ajustes antes do carregamento no modelo. |
| **DAX** | Criação de medidas para os indicadores apresentados nos cartões do dashboard. |

## Base de dados

Os dados utilizados foram obtidos na plataforma [Base dos Dados — Índice de Preços ao Produtor](https://basedosdados.org/dataset/d8a9dda3-a160-45f1-ac52-cbf793e6f722). A fonte original dos indicadores é o **IBGE**, por meio do IPP.

Foi utilizada a tabela **Mês Indústria Atividade**, que reúne informações mensais do índice de preços e de suas variações por atividade industrial.

### Características do arquivo utilizado

- **Fonte original:** Instituto Brasileiro de Geografia e Estatística (IBGE).
- **Plataforma de acesso:** Base dos Dados.
- **Tabela:** Mês Indústria Atividade.
- **Registros:** 3.381 linhas.
- **Colunas:** 8.
- **Atividades:** 23 divisões industriais presentes no arquivo utilizado.
- **Período presente no arquivo:** dezembro de 2009 a fevereiro de 2022.

> **Observação sobre o período:** o arquivo utilizado contém apenas dezembro de 2009 e janeiro e fevereiro de 2022 nas extremidades da série. Portanto, esses anos não representam períodos completos. Para a comparação anual, foram utilizados os anos completos de 2010 a 2021.

### Variáveis utilizadas

| Coluna | Descrição |
|---|---|
| `ano` | Ano de referência do registro. |
| `mes` | Mês de referência do registro. |
| `divisao` | Código da atividade industrial. |
| `descricao_divisao` | Descrição da atividade industrial. |
| `numero_indice` | Número-índice dos preços, com referência em dezembro de 2018 = 100. |
| `variacao_mensal` | Variação em relação ao mês imediatamente anterior. |
| `variacao_anual` | Variação acumulada no ano, em relação a dezembro do ano anterior. |
| `variacao_doze_meses` | Variação em relação ao mesmo mês do ano anterior. |

O IPP acompanha a variação média dos preços de venda recebidos pelos produtores. Portanto, ele não representa diretamente os preços finais pagos pelos consumidores.

## Perguntas investigadas

A análise foi organizada em três frentes:

### 1. Quais atividades industriais apresentaram as maiores altas e menores variações acumuladas?

Foram comparadas as variações acumuladas no ano entre as atividades industriais. Para representar o resultado de cada ano completo, foram utilizados os registros de dezembro, considerando o período de 2010 a 2021.

### 2. Como os preços industriais evoluíram ao longo do tempo?

Foi analisada a evolução mensal do número-índice de cada atividade industrial, permitindo acompanhar as mudanças no nível do índice ao longo dos meses e anos.

### 3. Quais atividades apresentaram as maiores altas e quedas mensais?

Foram comparadas as variações mensais das atividades industriais, identificando os setores com os maiores aumentos e as maiores reduções no período selecionado.

## Dashboard

O relatório foi organizado em três páginas, cada uma com uma finalidade analítica.

### Página 1 — Ranking de Variações

Apresenta as atividades industriais ordenadas de acordo com suas variações acumuladas no ano. A página possui filtro interativo de ano e cartões com indicadores de maior alta, menor variação e quantidade de atividades com queda.

![Página 1 — Ranking de Variações](read-imagens/pagina1.png)

### Página 2 — Evolução dos Preços

Apresenta um gráfico de linhas com a evolução mensal do número-índice. Por meio de uma segmentação por atividade industrial, é possível selecionar diferentes setores e acompanhar o comportamento de seus índices ao longo do tempo.

![Página 2 — Evolução dos Preços](read-imagens/pagina2.png)

### Página 3 — Variações Mensais

Apresenta um gráfico de barras horizontais para comparar os aumentos e as quedas mensais entre as atividades industriais. A página possui filtros interativos de ano e mês, além de cartões que identificam a maior alta, a maior queda e a quantidade de atividades com variações positivas e negativas.

![Página 3 — Variações Mensais](read-imagens/pagina3.png)

## Principais resultados

A análise identificou diferenças no comportamento dos preços entre as atividades industriais, tanto na comparação acumulada do ano quanto nas variações de curto prazo.

### Variação acumulada em 2021

Na comparação realizada em dezembro de 2021, as 23 atividades presentes no arquivo apresentaram variações acumuladas positivas. As maiores variações identificadas foram:

| Atividade industrial | Variação acumulada em 2021 |
|---|---:|
| Fabricação de coque, de produtos derivados do petróleo e de biocombustíveis | **+69,68%** |
| Fabricação de outros produtos químicos | **+64,08%** |
| Metalurgia | **+41,78%** |

A menor variação acumulada foi registrada na fabricação de produtos do fumo, com **+5,62%**. Portanto, nesse recorte, não houve atividade com queda acumulada no ano.

### Variação mensal em dezembro de 2021

Na comparação com o mês imediatamente anterior, os resultados do dashboard apontaram:

- **Maior alta:** Fabricação de outros produtos químicos, com aproximadamente **+2,56%**.
- **Maior queda:** Metalurgia, com aproximadamente **-3,28%**.
- **Atividades com alta:** 17.
- **Atividades com queda:** 6.

Esses resultados mostram que uma atividade pode apresentar aumento acumulado ao longo do ano e, ao mesmo tempo, registrar uma queda em um mês específico. Por isso, é importante distinguir a variação mensal da variação acumulada no ano.

## Metodologia e considerações

- Para comparar os resultados anuais, foi utilizada a coluna `variacao_anual` no registro de dezembro de cada ano completo.
- Para analisar as oscilações de curto prazo, foi utilizada a coluna `variacao_mensal`.
- Para acompanhar a evolução do nível do índice, foi utilizada a coluna `numero_indice` ao longo do tempo.
- As consultas SQL foram utilizadas para explorar, filtrar, ordenar e classificar os registros. O Power Query foi utilizado na preparação dos dados, e medidas DAX foram criadas para os indicadores dos cartões.
- O número-índice e as variações percentuais representam medidas diferentes. As variações acumuladas de meses diferentes não devem ser somadas para obter o resultado anual; para essa comparação, foi utilizado o valor de dezembro.
- Os resultados apresentados referem-se ao arquivo e ao período utilizados neste projeto. A base contém períodos incompletos em 2009 e 2022, que não foram tratados como anos completos nas comparações anuais.

## Fontes

- [Base dos Dados — Índice de Preços ao Produtor](https://basedosdados.org/dataset/d8a9dda3-a160-45f1-ac52-cbf793e6f722)
- [IBGE — Índice de Preços ao Produtor (IPP)](https://www.ibge.gov.br/estatisticas/economicas/precos-e-custos/9282-indice-de-precos-ao-produtor.html)
- [IBGE — Informações e séries históricas do IPP](https://www.ibge.gov.br/estatisticas/economicas/industria/9282-indices-de-precos-ao-produtor.html)

---

**Projeto desenvolvido para fins de estudo e portfólio, com o objetivo de praticar SQL, análise de dados e visualização de informações utilizando Power BI.**
