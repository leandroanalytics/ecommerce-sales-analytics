# E-commerce Sales Analytics

Análise de vendas, clientes, logística e satisfação de um e-commerce brasileiro, com **Python (Pandas)**, **SQL (SQLite)** e **Power BI**.

> **Principal achado:** pedidos entregues com atraso recebem nota média **2,27**, contra **4,29** dos entregues no prazo. Mais da metade dos pedidos atrasados (**54%**) recebe nota 1.

## Sobre os Dados

- **Fonte:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle), dados públicos e anonimizados da Olist.
- **Período:** compras de setembro de 2016 a outubro de 2018.
- **Volume:** cerca de 100 mil pedidos, distribuídos em 9 tabelas (pedidos, itens, pagamentos, clientes, produtos, avaliações, vendedores, categorias e geolocalização).

## Objetivos

- Medir o desempenho comercial: faturamento, pedidos e ticket médio
- Identificar as categorias e os estados mais relevantes
- Avaliar o frete e o cumprimento dos prazos de entrega
- Quantificar o efeito dos atrasos na satisfação dos clientes
- Investigar por que os pedidos atrasam ou não chegam, e o que a base não permite responder

## Tecnologias

Python · Pandas · NumPy · Matplotlib · Jupyter · SQL (SQLite) · Power BI · DAX · Git/GitHub

## Estrutura do Projeto

```
ecommerce-sales-analytics/
├── data/
│   ├── raw/          # CSVs originais da Olist (não versionados, ver "Como reproduzir")
│   └── processed/    # tabelas agregadas geradas pelos notebooks
├── imagens/          # gráficos usados neste README
├── notebooks/
│   ├── 01_etl.ipynb                     # carga, qualidade dos dados, EDA e criação do banco SQLite
│   ├── 02_quantificacao_insights.ipynb  # cálculos que sustentam os números deste README
│   └── 03_investigacao_atrasos.ipynb    # por que os pedidos atrasam ou não chegam
├── powerbi/          # dashboard (.pbix)
├── sql/
│   └── analise_ecommerce.sql            # 32 consultas de negócio (inclui CTEs e window functions)
├── requirements.txt
└── README.md
```

## Principais Indicadores

| Indicador | Resultado |
| --- | --- |
| Faturamento total | R$ 16.008.872,12 |
| Total de pedidos | 99.441 |
| Ticket médio | R$ 160,99 |
| Clientes únicos | 96.096 |
| Nota média de satisfação | 4,09 / 5 |
| Frete médio por item | R$ 19,99 |
| Entregas no prazo | 93,23% |
| Atraso médio dos pedidos atrasados | 10,6 dias |

### Como as métricas foram calculadas

- **Faturamento:** soma de `payment_value`, ou seja, o valor pago pelo cliente, **incluindo frete**. Considera pedidos de todos os status; os cancelados e indisponíveis somam R$ 269,7 mil (1,7% do total).
- **Ticket médio:** faturamento ÷ número de pedidos (é um valor **por pedido**, não por cliente).
- **Clientes únicos:** contagem de `customer_unique_id`, já que o `customer_id` muda a cada pedido.
- **Nota média:** média de `review_score` de todas as avaliações.
- **Entregas no prazo:** pedidos cuja **data** de entrega é menor ou igual à **data** estimada, entre os 96.476 que têm as duas datas preenchidas. A comparação é feita só pelo dia, sem a hora: a data estimada não tem horário (é sempre 00:00), então quem recebeu no próprio dia previsto está no prazo. Comparando data e hora, 1.280 pedidos avaliados que chegaram no dia previsto seriam contados como atrasados, embora tenham nota média de 4,03, muito mais próxima da dos pedidos no prazo (4,29) do que da dos atrasados (2,27).
- **Atraso médio:** dias de calendário entre a data estimada e a data de entrega, considerando só os 6.535 pedidos atrasados.

## Dashboard (Power BI)

O dashboard tem duas páginas, com filtros sincronizados de período, estado, categoria, status do pedido e forma de pagamento. O arquivo está em [`powerbi/`](powerbi/).

### Página 1: Visão Comercial

Faturamento, pedidos, clientes e ticket médio, com a evolução mensal (jan/2017 a ago/2018), as principais categorias e estados e o valor médio da compra por faixa de parcelas.

![Dashboard: Visão Comercial](imagens/dashboard_visao_comercial.png)

### Página 2: Logística e Satisfação

Nota média, entregas no prazo e atraso médio, com o percentual de pedidos atrasados por estado, a nota por status da entrega e a distribuição das avaliações.

![Dashboard: Logística e Satisfação](imagens/dashboard_logistica_satisfacao.png)

**Medidas DAX criadas:** `% Atraso`, `Pedidos Entregues` e `Atraso Médio (dias)`. Também foram criadas colunas calculadas para o status da entrega, o mês/ano e as faixas de parcelamento.

## Principais Insights

### 1. Atrasos derrubam a satisfação

| Status da entrega | Avaliações | Nota média | Nota 1 | Nota 4 ou 5 |
| --- | --- | --- | --- | --- |
| No prazo | 89.949 | **4,29** | 6,6% | 82,6% |
| Com atraso | 6.410 | **2,27** | 53,7% | 26,7% |

A nota cai conforme o atraso aumenta: **3,29** para atrasos de até 3 dias e **2,10** entre 4 e 7 dias. A partir de uma semana de atraso, a nota média fica abaixo de 1,8. Quando um pedido atrasa, ele chega em média **10,6 dias** depois do prazo, ou seja, justamente na faixa em que a nota despenca.

![Nota média por tempo de atraso](imagens/nota_por_atraso.png)

Os atrasos representam só 6,8% das entregas, mas respondem por 37% das notas 1 dadas a pedidos entregues. Reduzir atrasos tende a ter mais efeito na nota geral do que qualquer outra alavanca analisada aqui.

### 2. Vendas concentradas no Sudeste

**SP, RJ e MG** concentram **66,5% dos clientes** e **62,6% do faturamento**. Só São Paulo responde por 41,9% dos clientes.

Os estados com mais atraso (entre os que têm mais de 500 entregas) são **MA (17,4%)**, **CE (13,8%)**, **BA (12,2%)** e **RJ (12,1%)**, contra 4,5% em SP. O RJ chama atenção por combinar alto volume com atraso acima da média.

![Clientes por estado](imagens/clientes_por_estado.png)

### 3. Volume e faturamento contam histórias diferentes nas categorias

| Categoria | Itens vendidos | Faturamento | Preço médio |
| --- | --- | --- | --- |
| cama_mesa_banho | 11.115 (1º) | R$ 1,04 mi (3º) | R$ 93 |
| beleza_saude | 9.670 (2º) | R$ 1,26 mi (1º) | R$ 130 |
| esporte_lazer | 8.641 (3º) | R$ 0,99 mi (4º) | R$ 114 |
| relogios_presentes | 5.991 (7º) | R$ 1,21 mi (2º) | R$ 201 |

`cama_mesa_banho` lidera em volume, mas com preço baixo. Já `relogios_presentes` vende pouco mais da metade desse volume e fica em 2º no faturamento, por causa do preço médio de R$ 201.

![Categorias mais vendidas](imagens/categorias_mais_vendidas.png)

### 4. Parcelamento viabiliza compras maiores

| Parcelas | Transações | Valor médio |
| --- | --- | --- |
| 1x | 50,6% | R$ 112 |
| 2x a 5x | 33,9% | R$ 148 |
| 6x a 10x | 15,2% | R$ 303 |

Metade dos pagamentos é à vista, mas as compras em 6x ou mais têm valor médio cerca de **2,7 vezes maior**.

### 5. Evolução do faturamento

![Faturamento mensal](imagens/faturamento_mensal.png)

O gráfico considera **janeiro de 2017 a agosto de 2018**. Os meses de 2016 e de setembro e outubro de 2018 foram excluídos porque têm poucos pedidos registrados na base, o que criaria quedas artificiais. O pico de novembro de 2017 coincide com a Black Friday.

## Investigação: por que os pedidos atrasam ou não chegam

Os insights acima mostram **o que** acontece. Esta seção investiga **por que**, e deixa claro o que a base responde e o que ela não responde. Detalhes no notebook [`03_investigacao_atrasos.ipynb`](notebooks/03_investigacao_atrasos.ipynb) e nas consultas 26 a 32 do SQL.

### Em qual etapa o atraso acontece?

| Etapa (mediana) | No prazo | Atrasados |
| --- | --- | --- |
| Aprovação do pagamento | 0,3 hora | 0,4 hora |
| Postagem pelo vendedor | 1,8 dia | 3,1 dias |
| **Transporte até o cliente** | **7,0 dias** | **26,2 dias** |

![Duração de cada etapa](imagens/etapas_atraso.png)

- **O transporte é o principal gargalo:** nos pedidos atrasados, ele leva quase 4 vezes mais tempo.
- **O vendedor também pesa:** quando ele posta depois do prazo combinado, a taxa de atraso sobe de **5,44%** para **20,87%**. Em 27,9% dos pedidos atrasados, o vendedor postou fora do prazo.
- **A distância conta:** entregas para outro estado atrasam **8,05%** das vezes, contra **4,50%** dentro do mesmo estado.
- **O prazo prometido não é o problema:** a mediana é de 23 dias nos pedidos no prazo e 22 dias nos atrasados. O atraso vem da execução, não da promessa.

### Quando o atraso acontece?

![Taxa de atraso por mês](imagens/atraso_por_mes.png)

A taxa de atraso dispara em **mar/2018 (19,0%)**, **fev/2018 (14,1%)** e **nov/2017 (12,4%)**, o mês da Black Friday. Fora desses picos, fica abaixo de 8%.

### Por que alguns pedidos não foram entregues?

São **2.963 pedidos** sem entrega concluída. A base não tem campo de motivo, mas o status mostra onde cada um parou:

| Status | Pedidos | O que significa |
| --- | --- | --- |
| shipped | 1.107 | Saíram para a transportadora e nunca tiveram entrega confirmada, todos com o prazo vencido no fim da base: indica extravio ou falta de baixa |
| canceled | 625 | Cancelados |
| unavailable | 609 | Produto indisponível depois da compra |
| invoiced, processing, created, approved | 622 | Parados antes do envio |

Esses pedidos têm nota média **1,75**. Entre os 1.903 que deixaram comentário, **699** dizem que não receberam o produto, **325** falam de cancelamento ou estorno e **110** citam Correios ou transportadora (classificação por palavras-chave, aproximada).

### Quanto dado incompleto existe?

| Problema | Quantidade |
| --- | --- |
| Pedidos sem data de entrega ao cliente | 2.965 |
| Pedidos sem data de postagem | 1.783 |
| Pedidos sem data de aprovação do pagamento | 160 |
| Pedidos sem nenhum item | 775 |
| Produtos sem categoria | 610 |
| Avaliações sem comentário | 58.247 de 99.224 |
| Pedidos "postados" antes da compra | 166 |
| Pedidos "entregues" antes de serem postados | 23 |

As análises de etapas desconsideram os pedidos com datas inconsistentes.

### O que a base não permite responder

- **Clientes não localizados e ocorrências no trajeto** (extravio, destinatário ausente, endereço incorreto): não há registro de tentativas de entrega. Como pista indireta, 278 clientes têm CEP ausente da tabela de geolocalização, e só 5 dos 5.749 comentários de pedidos atrasados ou não entregues citam endereço ou destinatário.
- **Motivo de recusa de pagamento** (sem limite, cartão bloqueado, antifraude): a tabela de pagamentos tem só forma, parcelas e valor. O que dá para medir: 160 pedidos nunca tiveram o pagamento aprovado (141 deles foram cancelados); o boleto leva **29 horas** para ser aprovado, contra 0,3 hora do cartão; e pedidos pagos com **voucher** são cancelados **5,31%** das vezes, contra cerca de 1% nas outras formas.

Para responder essas perguntas numa empresa, seria preciso cruzar estes dados com os eventos de rastreamento da transportadora e com os códigos de recusa do gateway de pagamento.

## Recomendações

1. **Atacar os atrasos no transporte**, a etapa que mais pesa, priorizando as rotas críticas (MA, CE, BA e RJ) e as entregas entre estados.
2. **Cobrar o prazo de postagem dos vendedores:** quem posta atrasado quase quadruplica a chance de atraso.
3. **Reforçar a operação nos meses de pico** (Black Friday e o primeiro trimestre), quando a taxa de atraso chega a 19%.
4. **Avisar o cliente antes que ele perceba o atraso.** Mesmo atrasos de até 3 dias já tiram 1 ponto da nota, e 1.573 comentários de pedidos atrasados dizem que o produto não chegou. Rastreamento e aviso proativo podem reduzir esse impacto.
5. **Acompanhar atraso e nota juntos** em um indicador mensal por estado.
6. **Usar o parcelamento** como alavanca em categorias de ticket alto, como `relogios_presentes`.

## Exemplos de SQL

As consultas foram executadas em um banco SQLite criado no notebook `01_etl.ipynb`. Arquivo completo: [`sql/analise_ecommerce.sql`](sql/analise_ecommerce.sql).

**Faturamento por estado**

```sql
SELECT
    c.customer_state AS estado,
    ROUND(SUM(p.payment_value), 2) AS faturamento_total
FROM olist_orders AS o
INNER JOIN olist_customers AS c
    ON o.customer_id = c.customer_id
INNER JOIN olist_order_payments AS p
    ON o.order_id = p.order_id
GROUP BY c.customer_state
ORDER BY faturamento_total DESC;
```

**Nota média por status da entrega**

```sql
SELECT
    CASE
        WHEN DATE(o.order_delivered_customer_date) <= DATE(o.order_estimated_delivery_date)
            THEN 'No Prazo'
        ELSE 'Atrasada'
    END AS status_entrega,
    COUNT(r.review_score) AS quantidade_avaliacoes,
    ROUND(AVG(r.review_score), 2) AS nota_media
FROM olist_orders AS o
INNER JOIN olist_order_reviews AS r
    ON o.order_id = r.order_id
WHERE o.order_delivered_customer_date IS NOT NULL
  AND o.order_estimated_delivery_date IS NOT NULL
GROUP BY status_entrega
ORDER BY nota_media DESC;
```

**Crescimento mensal do faturamento (CTE + window function `LAG`)**

```sql
WITH faturamento_mensal AS (
    SELECT
        STRFTIME('%Y-%m', o.order_purchase_timestamp) AS periodo,
        SUM(p.payment_value) AS faturamento
    FROM olist_orders AS o
    INNER JOIN olist_order_payments AS p
        ON o.order_id = p.order_id
    WHERE STRFTIME('%Y-%m', o.order_purchase_timestamp) BETWEEN '2017-01' AND '2018-08'
    GROUP BY periodo
)
SELECT
    periodo,
    ROUND(faturamento, 2) AS faturamento,
    ROUND(
        100.0 * (faturamento - LAG(faturamento) OVER (ORDER BY periodo))
        / LAG(faturamento) OVER (ORDER BY periodo),
        2
    ) AS variacao_percentual
FROM faturamento_mensal
ORDER BY periodo;
```

## Como Reproduzir

1. Clone o repositório:
   ```bash
   git clone https://github.com/leandroanalytics/ecommerce-sales-analytics.git
   cd ecommerce-sales-analytics
   ```
2. Baixe o dataset no [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) e coloque os 9 arquivos CSV em `data/raw/`.
3. Crie um ambiente virtual e instale as dependências:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # no Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. Execute os notebooks em ordem: `01_etl.ipynb` (gera `data/processed/` e o banco `ecommerce.db`), `02_quantificacao_insights.ipynb` e `03_investigacao_atrasos.ipynb`.
5. Para o dashboard, abra `powerbi/Ecommerce_Sales_Analytics.pbix` no Power BI Desktop.

## Limitações

- As relações encontradas (como atraso × nota) são **associações**, não prova de causa.
- Cerca de 3% dos clientes compraram mais de uma vez, então a base não permite análises robustas de recompra ou retenção.
- O faturamento inclui frete e pedidos cancelados; para receita líquida, esses valores precisariam ser descontados.
- A base não registra motivos de não entrega, ocorrências no trajeto nem recusas de pagamento (ver a seção de investigação).

## Autor

**Leandro Gomes** · Analista de Dados<br>
[GitHub](https://github.com/leandroanalytics) · [LinkedIn](https://www.linkedin.com/in/leandroanalytics)
