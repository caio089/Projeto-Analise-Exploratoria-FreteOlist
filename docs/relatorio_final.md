CENTRO UNIVERSITÁRIO SANTO AGOSTINHO — UNIFSA
CURSO DE ENGENHARIA DE SOFTWARE
DISCIPLINA: CIÊNCIA DE DADOS

CAIO CAMPOS SILVA
ERICK RUAN NUNES VIEIRA
GEOVANNY AGUIAR
JOÃO MANOEL DE SOUSA MORAIS
RYAN PORTO ANTUNES

ANÁLISE EXPLORATÓRIA DA PRECIFICAÇÃO DE FRETE NO E-COMMERCE OLIST

Briefing 4 — Área de precificação de frete

TERESINA – PI
2026

---

# Parte A — Sumário executivo

## Pergunta 1 — Em quais estados o frete pesa mais?

Com base na nossa análise, identificamos que os estados onde o frete representa uma maior parte do valor total do pedido são Roraima (22,2%), Maranhão (20,9%), Rondônia (19,8%), Amazonas (19,7%) e Piauí (19,6%). Já São Paulo apresentou o menor percentual, com 12,1%. Também observamos que Roraima possui poucos pedidos, o que deve ser considerado na interpretação dos resultados.

## Pergunta 2 — Peso e dimensões justificam o frete?

Durante a análise, percebemos que produtos mais pesados e maiores tendem a apresentar um frete mais caro. Produtos de até 500 gramas possuem um frete mediano de R$ 15,10, enquanto produtos acima de 5 kg chegam a R$ 30,01. Porém, a correlação encontrada mostra que o peso e as dimensões explicam apenas parte do valor do frete, indicando que outros fatores também podem influenciar na cobrança.

## Pergunta 3 — Onde a revisão do frete teria mais impacto?

Acreditamos que uma revisão da política de frete teria maior impacto proporcional nos estados das regiões Norte e Nordeste, principalmente no Maranhão e no Piauí, onde o frete representa uma parcela elevada do valor dos pedidos. Entretanto, São Paulo, Rio de Janeiro e Minas Gerais também devem ser considerados, pois juntos concentram 66,6% dos pedidos. Dessa forma, uma redução no frete nesses estados poderia beneficiar uma quantidade maior de clientes.

## Recomendações

Na nossa opinião, a Olist deveria analisar melhor o valor do frete nos estados onde ele pesa mais no bolso dos clientes, principalmente no Maranhão e no Piauí. Também achamos interessante buscar formas de diminuir o frete nos estados que possuem mais pedidos, pois isso beneficiaria mais clientes. Seria interessante analisar também outros fatores que podem estar deixando o frete mais caro.

---

# Parte B — Relatório técnico

## 1. Contexto

A Olist é um marketplace que liga pequenos vendedores a compradores no Brasil todo. O frete é cobrado por item e entra no valor que o cliente paga, então ele mexe direto na decisão de compra. O briefing pediu para a equipe responder três perguntas:

1. Em quais estados o frete pesa mais no valor total do pedido?
2. O peso e as dimensões do produto justificam o frete cobrado?
3. Onde uma revisão da política de frete teria maior impacto para os clientes?

O trabalho é só de análise exploratória e pré-processamento. Não fizemos nenhum modelo de previsão ou classificação.

## 2. Bases e joins

Usamos 5 arquivos do dataset público da Olist no Kaggle:

| Arquivo | Linhas | Colunas | Para que usamos |
|---|---:|---:|---|
| olist_orders_dataset.csv | 99.441 | 8 | pedido, status, data da compra, cliente |
| olist_order_items_dataset.csv | 112.650 | 7 | preço e frete de cada item |
| olist_products_dataset.csv | 32.951 | 9 | categoria, peso e medidas |
| olist_customers_dataset.csv | 99.441 | 5 | estado do cliente |
| olist_sellers_dataset.csv | 3.095 | 4 | estado do vendedor |

Não usamos o arquivo de geolocalização, porque o enunciado proíbe.

A tabela final tem uma linha por item de pedido (`order_id` + `order_item_id`). Escolhemos o item porque é nele que estão o frete, o preço e o produto. Os joins partem sempre do item:

| Merge | Chave | Tipo | Linhas antes | Linhas depois | Itens sem par |
|---|---|---|---:|---:|---:|
| items + orders | order_id | left, N:1 | 112.650 | 112.650 | 0 |
| + products | product_id | left, N:1 | 112.650 | 112.650 | 0 |
| + customers | customer_id | left, N:1 | 112.650 | 112.650 | 0 |
| + sellers | seller_id | left, N:1 | 112.650 | 112.650 | 0 |

O número de linhas não mudou em nenhum merge, então nenhum frete foi contado duas vezes.

## 3. CRISP-DM

1. Entendimento do negócio: começamos pelas 3 perguntas do briefing.
2. Entendimento dos dados: EDA das 5 tabelas no `notebooks/01_eda.ipynb`.
3. Preparação dos dados: limpeza (`02_limpeza.py`), merges e features (`03_transformacoes.py`) e o pipeline que junta tudo (`04_pipeline.py`).
4. Modelagem: não se aplica, o enunciado proíbe modelos.
5. Avaliação: testes do pipeline em 8 cenários (`05_testes_pipeline.py`).
6. Implantação: painel publicado no Streamlit e este relatório.

## 4. Análise exploratória (EDA)

O que encontramos olhando as tabelas brutas:

- Tipos: as datas estavam como texto. Preço, frete, peso e medidas já eram números.
- Nulos: só em `orders` e `products`. `items`, `customers` e `sellers` não tinham nenhum.

| Tabela | Campo | Nulos | Motivo provável |
|---|---|---:|---|
| orders | `order_approved_at` | 160 | pedido não aprovado |
| orders | `order_delivered_carrier_date` | 1.783 | não saiu para a transportadora |
| orders | `order_delivered_customer_date` | 2.965 | não foi entregue |
| products | `product_category_name` | 610 | produto sem categoria |
| products | peso e medidas | 2 | cadastro incompleto |

- Duplicados: nenhuma linha repetida nas 5 tabelas, e as chaves eram únicas.
- Pedidos sem item: 775 pedidos não tinham nenhum item, a maioria `unavailable` (603) ou `canceled` (164).
- Item × pedido: são 112.650 itens para 98.666 pedidos com item, porque um pedido pode ter vários itens (média de 1,14, máximo de 21). Por isso o frete do pedido precisa ser somado por `order_id` antes de comparar estados.
- Valores extremos: o frete vai de R$ 0 (383 itens) até R$ 409,68, com média perto de R$ 20. O preço vai de R$ 0,85 até R$ 6.735. Em 4.119 itens o frete era maior que o preço.
- Peso: 4 produtos com peso zero ou negativo.
- Estados: os clientes se concentram em SP, RJ e MG, e os vendedores em SP, PR e MG.

![Figura 1 — Distribuição do frete por item, cortada no percentil 99 (R$ 84,52). A mediana é R$ 16,26 e o máximo R$ 409,68.](figuras/eda_frete.png)

## 5. Etapas técnicas

Limpeza (Frente 1, `02_limpeza.py`):

O número entre parênteses é a decisão correspondente na Parte C.

- Convertemos as datas para data de verdade. O que não dava para converter virou vazio. (nº 1)
- Padronizamos os textos: UF em maiúsculo, status em minúsculo e categoria vazia virou `sem_categoria`. (nº 2)
- Tiramos chaves repetidas e linhas sem identificador. (nº 3)
- Tiramos só preço e frete negativos. Não cortamos frete alto nem frete zero, porque são casos reais e fazem parte da pergunta. (nº 4)
- Peso e medidas zerados ou negativos viraram vazio. Não preenchemos com média para não inventar uma relação entre peso e frete. (nº 5)
- Removemos os 775 pedidos sem item. (nº 6)
- Não filtramos por status do pedido, para não apagar frete que foi cobrado. (nº 7)
- Conferimos que nenhuma chave ficou sem par antes dos merges. (nº 8 e 9)

Feature engineering (Frente 2, `03_transformacoes.py`), com 4 técnicas diferentes:

| Técnica | Coluna criada | Como | Decisão |
|---|---|---|---|
| Aritmética | `volume_cm3` | comprimento × altura × largura | nº 10 |
| Agregação | `soma_price_pedido`, `soma_freight_pedido` | soma do preço e do frete por `order_id` | nº 11 |
| Razão | `frete_sobre_total_pedido` | frete do pedido ÷ (preço + frete do pedido), vazio se o total for zero | nº 12 |
| Temporal | `ano_compra`, `mes_compra` | tirados da data da compra | nº 13 |

Codificação: criamos `customer_state_cod`, `seller_state_cod` e `product_category_cod`, mas mantivemos as colunas em texto para o painel mostrar o nome do estado e da categoria. (nº 14)

Normalização: geramos versões MinMax (`_minmax`, de 0 a 1) e Z-score (`_zscore`, média 0 e desvio 1) para preço, frete, peso, as três medidas, volume, somas do pedido e a razão do frete. Quando a coluna não varia, a fórmula divide por zero, então gravamos 0 nesse caso. (nº 15)

Seleção de atributos: tiramos cidade, CEP e as datas que não eram a da compra, porque não ajudam nas 3 perguntas. Também tiramos numéricas com correlação muito baixa com o frete. Não tiramos nada que as perguntas usam (estado, preço, frete, peso, medidas e ids). A tabela final ficou com 47 colunas, todas descritas em `docs/dicionario_dados.md`. (nº 16 e 18)

## 6. Pipeline

A função `preprocessar(orders, items, products, customers, sellers)`, no `04_pipeline.py`, recebe os 5 arquivos brutos e devolve a tabela final. Ela chama a limpeza, faz os merges, cria as features, codifica, normaliza, aplica a seleção de atributos e confere o resultado no fim: mesma quantidade de linhas que os itens, chave única e as 47 colunas na ordem do dicionário. (nº 17)

```
5 CSVs brutos (data/raw/)
        |
        v
limpar_bases ............ Frente 1 (02_limpeza.py)
        |
        v
juntar_tabelas .......... Frente 2 (03_transformacoes.py)
        |
        v
criar_features + codificar_categorias ... Frente 2
        |
        v
seleção de atributos (lista fixa) ....... Frente 3
        |
        v
MinMax e Z-score ........ Frente 2
        |
        v
conferência final ....... Frente 3
        |
        v
data/processed/olist_frete_analitico.csv
```

Se um item não acha pedido, produto, cliente ou vendedor, ele continua na tabela com o campo vazio (nº 19). Os códigos e as escalas são calculados sobre os dados que entram, então num recorte eles mudam (nº 20).

Testamos o pipeline em 8 cenários no `05_testes_pipeline.py`:

| Cenário | Resultado |
|---|---|
| Base completa | 112.650 linhas × 47 colunas |
| CSV final × dicionário | 76,4 MB, colunas e valores conferidos |
| Categoria ausente | 24 itens viraram `sem_categoria` |
| Amostra de 1 pedido | 1 pedido, 1 item |
| Amostra de 2 pedidos | 2 pedidos, 2 itens |
| Amostra de 10 pedidos | 10 pedidos, 11 itens |
| Amostra de 500 pedidos | 500 pedidos, 558 itens |
| Chave sem par | item fica na tabela com campo vazio |

Na primeira rodada, o teste com 1 pedido falhou: com um valor só, o MinMax dividia por zero e dava erro. O João corrigiu e os 8 testes passaram.

Para mostrar ao vivo com uma amostra nova:

```
python 04_pipeline.py --amostra 300
```

O CSV final (`data/processed/olist_frete_analitico.csv`) tem 76,4 MB e ficou no GitHub, abaixo do limite de 100 MB. (nº 21 e 22)

## 7. Painel e gráficos

O painel no Streamlit lê o CSV final e tem uma página para cada pergunta:

- Frete por estado: ranking das UFs pelo percentual do frete no valor dos pedidos, com o número de pedidos ao lado. Filtros: estados e mínimo de pedidos.
- Peso e dimensões: relação entre peso, volume e frete, e o frete médio por faixa de peso e de volume. Filtros: categoria e peso máximo.
- Impacto da política: estados comparados por quantidade de pedidos, frete total e participação do frete. Filtros: estados e mínimo de pedidos.

![Figura 2 — Página Frete por estado: percentual do frete no valor total dos pedidos de cada UF.](figuras/painel_estados.png)

![Figura 3 — Página Peso e dimensões: frete médio por faixa de peso do produto.](figuras/painel_peso.png)

![Figura 4 — Página Impacto da política: cada ponto é um estado, com o total de pedidos no eixo horizontal e a participação do frete no vertical. O tamanho do ponto é o frete total.](figuras/painel_impacto.png)

## 8. Impacto da limpeza

| Tabela | Antes | Depois | Removidas |
|---|---:|---:|---:|
| orders | 99.441 | 98.666 | 775 (0,78%) |
| order_items | 112.650 | 112.650 | 0 |
| products | 32.951 | 32.951 | 0 |
| customers | 99.441 | 99.441 | 0 |
| sellers | 3.095 | 3.095 | 0 |

A limpeza não mudou o frete. Como não removemos nenhum item nem cortamos valores altos, a distribuição do `freight_value` continuou igual. O que mudou foi: tipos e textos arrumados, peso inválido virando vazio e a saída dos 775 pedidos sem item, que não tinham preço nem frete.

## 9. Conclusão

Com esse trabalho, conseguimos perceber que o frete tem um impacto maior em alguns estados do que em outros. Vimos também que o peso e o volume dos produtos têm relação com o valor do frete, com correlações de 0,45 e 0,37, respectivamente, mas não são os únicos fatores que podem influenciar nesse valor. Na nossa visão, uma revisão dos preços do frete poderia beneficiar bastante os clientes. Porém, sentimos falta de algumas informações, como a distância percorrida e os contratos com as transportadoras, que poderiam ajudar a entender melhor esses valores. Durante o trabalho, conseguimos colocar em prática o que aprendemos na disciplina e entender melhor a importância da ciência de dados para analisar problemas reais.

---

# Parte C — Diário de decisões

## Diário de Decisões — Anexo B

**Frente 1 (limpeza e tratamento)** · Responsável: Caio  
**Base:** Briefing 4 (precificação de frete) · Olist  

Registrei cada decisão abaixo depois de olhar a EDA e rodar `python 02_limpeza.py` nos CSVs brutos. Os impactos (contagem e %) saíram dessa execução.

| Nº | Etapa | Problema encontrado | Decisão tomada | Justificativa | Impacto nos dados |
|----|-------|---------------------|----------------|---------------|-------------------|
| 1 | Tipos / datas | As datas em `orders` e o `shipping_limit_date` em `items` estavam como texto. | Converti tudo com `to_datetime(..., errors="coerce")`. Se vier lixo, vira NaT. | Eu preciso das datas em formato de verdade pra qualquer análise de tempo depois. Usei `coerce` porque preferi NaT controlado a estourar erro no meio do processo. | 5 colunas de data em orders + 1 em items convertidas. `order_approved_at` segue com 160 NaT (já eram nulos na base). |
| 2 | Padronização de texto | UF, cidade e status podiam vir com caixa/espaço diferente; 610 produtos sem categoria. | UF em maiúsculo sem espaço; status em minúsculo; cidade só com `strip`; categoria vazia vira `sem_categoria`. | Nas perguntas 1 e 3 a gente agrupa por estado. Se “sp” e “SP” aparecerem separados, a conta fica errada. Preferi marcar categoria faltando com um nome claro do que deixar nulo escondido. | 610 produtos (1,85% de `products`) ficaram como `sem_categoria`. Nas outras tabelas só padronizei texto, sem tirar linha. |
| 3 | Chaves / duplicatas | Se a chave de negócio repetir, o merge depois multiplica linha e infla frete/preço. | `drop_duplicates` por chave (`order_id`; `order_id`+`order_item_id`; `product_id`; `customer_id`; `seller_id`) e removi linha sem identificador mínimo. | A EDA já apontou granularidade de item e joins N:1. Mesmo com 0 duplicata na prática, deixei a regra no código pra limpeza ser segura se a base mudar. | 0 linhas removidas por duplicata ou chave nula nas 5 tabelas. |
| 4 | Monetários / outliers | Frete vai até R$ 409,68 e preço até R$ 6.735; tem frete zero e casos de frete maior que o preço. | Só tirei preço/frete negativo ou não numérico. Não cortei extremo alto nem frete zero. | O cliente quer saber se o frete é caro e se faz sentido. Se eu cortar os valores altos agora, eu maquio a resposta. Frete maior que o preço pode ser real. Negativo, pra mim, não faz sentido e aí sim eu tiro. | 0 linhas removidas em `items` (não tinha negativo). Frete igual: média ≈ 20,03; mediana 16,27; máx. 409,68. |
| 5 | Peso e dimensões | 2 produtos sem peso/dimensão e 4 com peso ≤ 0. | Mantive o produto. Peso/dimensão inválidos viram NaN. Não preenchi com média. | A pergunta 2 liga frete com peso e dimensão. Se eu inventar peso médio, eu crio uma relação falsa. Melhor NaN explícito pra tratar depois com critério claro. | Peso ausente no fim: **6** (2 nulos + 4 que zerei). Dimensões nulas originais: 2. **0** produtos excluídos. |
| 6 | Pedidos sem item | 775 pedidos sem linha em `order_items` (quase tudo `unavailable`/`canceled`). | Removi esses pedidos de `orders`. Mantive todos os itens. Merge futuro parte de `items`. | Sem item não tem `price` nem `freight_value`. Pro briefing de frete esses pedidos só atrapalham a contagem. | `orders`: 99.441 → **98.666** (−775; **0,78%**). `items` ficou igual (112.650). |
| 7 | Status do pedido | Tem pedido que não é `delivered` e mesmo assim tem item/frete. | Não filtrei a base só por status nesta frente. Status ficou padronizado pra quem for filtrar depois. | Se eu deixar só `delivered` agora, eu apago frete que foi cobrado em outros status. Acho mais honesto filtrar isso na análise/painel, com a regra escrita, e não esconder na limpeza. | Depois da limpeza: delivered 96.478; shipped 1.106; canceled 461; invoiced 312; processing 301; unavailable 6; approved 2. |
| 8 | Integridade referencial | Antes do merge da Frente 2, preciso saber se sobrou chave órfã. | Conferi items→orders, orders→customers, items→products e items→sellers depois da limpeza. | Se passar órfão, o join cria nulo em cascata ou some com linha sem a gente perceber. Quis deixar isso fechado aqui. | Cobertura **100%** nos quatro relacionamentos; 0 órfãos. Chaves únicas ok nas 5 tabelas. |

## Comparativo de volume (antes → depois)

| Tabela | Antes | Depois | Removidas | % |
|--------|------:|-------:|----------:|--:|
| orders | 99.441 | 98.666 | 775 | 0,78% |
| order_items | 112.650 | 112.650 | 0 | 0% |
| products | 32.951 | 32.951 | 0 | 0% |
| customers | 99.441 | 99.441 | 0 | 0% |
| sellers | 3.095 | 3.095 | 0 | 0% |

## Diário de Decisões — Anexo B (continuação)

**Frente 2 (transformação e feature engineering)** · Responsável: João Manoel  
**Base:** saídas da Frente 1 (`limpar_bases`) · Olist  

Rodei `python 03_transformacoes.py`. A limpeza não foi refeita. Os números abaixo saíram dessa execução. A tabela continua com uma linha por item.

| Nº | Etapa | Problema encontrado | Decisão tomada | Justificativa | Impacto nos dados |
|----|-------|---------------------|----------------|---------------|-------------------|
| 9 | Merges | Juntar orders, products, customers e sellers no item pode multiplicar linha se a chave do outro lado repetir. Aí o frete entra duas vezes. | Juntei nesta ordem: items → orders (`order_id`) → products (`product_id`) → customers (`customer_id` do pedido) → sellers (`seller_id` do item). Conferi se o número de linhas mudou. | O diagnóstico já tinha esses joins como N:1. Se a linha cresce, a pergunta 1 infla preço e frete. Por isso a checagem ficou no código, não só no olho. | 112.650 linhas antes e 112.650 depois. Nenhum merge multiplicou item. |
| 10 | Feature aritmética | A pergunta 2 fala de dimensão, mas comprimento, altura e largura separados não dizem o tamanho da caixa. | Criei `volume_cm3` = comprimento × altura × largura. | É a conta mais direta de volume. Se um lado está vazio, o volume fica vazio. Não preenchi com média, pelo mesmo motivo da limpeza: não quero inventar tamanho. | 18 itens ficaram sem volume (faltou dimensão). O resto recebeu a coluna nova. Nenhuma linha foi apagada. |
| 11 | Feature de agregação | `price` e `freight_value` são do item. As perguntas 1 e 3 olham o pedido. | Somei preço e frete por `order_id` (`soma_price_pedido` e `soma_freight_pedido`) e repeti o valor em cada item daquele pedido. | Agregar antes de comparar UF é o que o contrato pede. Usei `transform`, então a soma volta na mesma linha e a base não vira uma linha por pedido. | 0 linhas criadas ou removidas. A soma do pedido aparece em todo item daquele `order_id`. |
| 12 | Feature de razão | Quero a parte do frete no valor do pedido, não só no item. Se preço + frete der 0, a divisão quebra. | `frete_sobre_total_pedido` = soma do frete / (soma do preço + soma do frete). Se o total for 0, deixo vazio. | A pergunta 1 é “em quais estados o frete pesa mais”. No item isso engana quando o pedido tem vários produtos. Total zero não apareceu, mas deixei a proteção. | 0 razões vazias. A razão ficou entre 0 e cerca de 0,96. Não somei essa coluna de novo: ela já é do pedido inteiro. |
| 13 | Feature temporal | A data de compra estava só como timestamp. | Extraí `ano_compra` e `mes_compra` de `order_purchase_timestamp`. | O painel e a frente do Ryan podem recortar período sem converter data de novo. Mantive o timestamp original. | Anos 2016, 2017 e 2018. Mês de 1 a 12. 0 linhas removidas. |
| 14 | Codificação | UF e categoria são texto. Modelo costuma pedir número, e o painel precisa do nome legível. | Criei `customer_state_cod`, `seller_state_cod` e `product_category_cod`. As colunas de texto continuam. | Se eu trocasse o texto pelo número, o painel ia mostrar código no lugar de SP. One-hot de 74 categorias ia espalhar coluna demais sem ajudar as três perguntas. | 27 UFs de cliente e 74 categorias. O texto original não saiu. |
| 15 | MinMax e Z-score | Preço, frete, peso, dimensão e volume estão em unidades diferentes. Se o máximo for igual ao mínimo, ou o desvio for 0, a fórmula divide por zero. | Gerei `_minmax` e `_zscore` para preço, frete, peso, três dimensões, volume, somas do pedido e a razão. O valor original ficou. Se não houver variação, a escala vira 0 onde existe número. | As perguntas usam o valor em real e em grama. A escala é apoio, não substituto. Não escalei id, mês, ano nem código de categoria. | Nenhuma dessas colunas tinha variância zero nesta base. MinMax de `price` foi de 0 a 1. Z-score de `price` ficou com média 0 e desvio 1. |
| 16 | Seleção de atributos | Tinha coluna que não entra nas perguntas (cidade, CEP, datas de entrega) e outras numéricas fracas perto do frete. | Tirei cidade, CEP e as datas que não são a compra. Nas numéricas que sobraram, tirei as com correlação absoluta com `freight_value` abaixo de 0,05. Não mexi em `customer_state`, `price`, `freight_value`, peso, dimensões e ids. | Cidade e CEP não respondem as três perguntas e ainda incham a tabela. O corte de 0,05 é simples: abaixo disso a coluna quase não anda junto com o frete. Peso e dimensão ficam mesmo com correlação que for, porque a pergunta 2 depende deles. | Saíram 9 colunas no filtro (cidades, CEPs e 5 datas). Por correlação saíram `product_name_lenght` (0,024) e `product_photos_qty` (0,022). `product_description_lenght` ficou (correlação 0,094). Variância zero: nenhuma. Base final: 112.650 linhas e 47 colunas. |

## Diário de Decisões — Anexo B (continuação)

**Frente 3 (pipeline e reprodutibilidade)** · Responsável: Ryan  
**Base:** funções da Frente 1 (`limpar_bases`) e da Frente 2 (`03_transformacoes.py`) · Olist  

Rodei `python 04_pipeline.py` e `python 05_testes_pipeline.py`. Não refiz a limpeza nem as transformações: o pipeline só chama as funções do Caio e do João. Os números abaixo saíram dessas execuções.

| Nº | Etapa | Problema encontrado | Decisão tomada | Justificativa | Impacto nos dados |
|----|-------|---------------------|----------------|---------------|-------------------|
| 17 | Pipeline único | A limpeza e as transformações rodavam em scripts separados, cada um lendo os CSVs e gravando um arquivo intermediário. | Criei `preprocessar(orders, items, products, customers, sellers)` no `04_pipeline.py`. Ela chama `limpar_bases` e depois as funções do João, na mesma ordem do `transformar_bases`. Importei os dois arquivos com `importlib`, porque o nome começa com número. | Uma chamada leva dos brutos à tabela final, sem copiar regra de ninguém. Se alguém mudar uma regra da limpeza ou de uma feature, o pipeline já usa a versão nova. Se a mudança criar ou tirar coluna, o pipeline para e mostra qual coluna mudou, e aí é preciso atualizar `COLUNAS_FINAIS` e o dicionário junto. | Base completa: 112.650 itens → 112.650 linhas e 47 colunas. Resultado idêntico ao `transformar_bases` do João (`DataFrame.equals`). |
| 18 | Seleção de atributos | O `selecionar_atributos` recalcula a correlação e a variância nos dados que recebe. Em recortes de 2 a 5.000 pedidos, a tabela saiu com 47, 48 ou 49 colunas, às vezes sem `product_description_lenght`. | No pipeline, usei como lista fixa a seleção que o João fez na base completa: filtro simples + `product_name_lenght` e `product_photos_qty`. | O painel e os testes precisam das mesmas colunas em qualquer execução. A escolha das colunas foi feita uma vez, na base inteira, e ficou registrada no nº 16. | Sempre 47 colunas, na ordem do dicionário. Na base completa, igual ao resultado do João. |
| 19 | Chave sem par | A limpeza não tira item sem pedido, produto, cliente ou vendedor, e os merges são `left`. | Mantive o item na tabela, com vazio nas colunas da outra base. O pipeline mostra quantos itens ficaram sem par em cada merge (`historico_merges`). | Tirar o item apagaria frete que foi cobrado. Com a contagem na tela, o problema não passa sem ninguém ver. | Base real: 0 itens sem par nos 4 merges. No teste com ids inventados, os itens ficaram na tabela com campos vazios, e a UF vazia virou código `-1`. |
| 20 | Códigos e escalas | `*_cod`, `*_minmax` e `*_zscore` são calculados sobre os dados que entram no pipeline. | Não mudei o cálculo. Registrei que esses valores só valem dentro da mesma execução. | Num recorte, SP pode ter outro código e a escala muda. Para comparar recortes, o certo é usar as colunas originais (UF em texto, preço, frete). | Nenhuma mudança na base completa. |
| 21 | CSV final | O painel precisa de um arquivo único, e o GitHub não aceita arquivo acima de 100 MB. | Gravei `data/processed/olist_frete_analitico.csv` sem índice, com quebra de linha `\n` e sem arredondar. | Assim o arquivo sai igual no Windows, no Linux e no Mac. Arredondar mudaria os números da Frente 2. Uma regra no `.gitattributes` mantém o LF também no checkout do Windows. | 112.650 linhas, 47 colunas, 76,4 MB. Igual byte a byte no pandas 2.2.3 e no 3.0.6. |
| 22 | Testes | Precisava mostrar que o pipeline funciona fora da base cheia, sem ajuste manual. | Escrevi `05_testes_pipeline.py` com 8 cenários: completo, CSV x dicionário, categoria ausente, amostras de 1, 2, 10 e 500 pedidos e chave sem match. Todos conferem linhas, chave única, colunas e entrada sem alteração. | Um teste automático roda igual toda vez e pode ser repetido na apresentação. | 1ª rodada: 7 de 8 (o de 1 pedido quebrou no `_minmax` da Frente 2). O João corrigiu no commit `a8cc0ed`. 2ª rodada: 8 de 8. Depois da revisão do PR, os testes passaram a comparar as linhas com os itens limpos e o CSV versionado com a saída atual. 3ª rodada: 8 de 8. Detalhes em `docs/testes_pipeline.md`. |

