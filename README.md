# Projeto-Analise-Exploratoria-FreteOlist

Trabalho final de Ciência de Dados (UNIFSA) — Briefing 4 (precificação de frete Olist).

## Equipe e frentes (PDF seção 2)

| Pessoa | Frente | Entrega | Status |
|--------|--------|---------|--------|
| **Caio** | **Frente 1** | Limpeza + diário (`02_limpeza.py`, `docs/diario_decisoes.md`) | Feita |
| **João Manoel** | Frente 2 | Transforms, features, dicionário (`03_transformacoes.py`, `docs/dicionario_dados.md`) | Feita |
| **Ryan** | Frente 3 | Pipeline + CSV final (`04_pipeline.py`, `05_testes_pipeline.py`) | Feita |
| **Geroba** | Frente 4 | Painel Streamlit | Feito |
| **Erick** | Entrega final | README, relatório PDF (A/B/C) e envio (`docs/relatorio_final.pdf`) | Feita |

Há também EDA de apoio em `notebooks/01_eda.ipynb` (entrada da limpeza).

## Perguntas (Briefing 4)

1. Em quais estados o frete pesa mais no valor do pedido?
2. Peso e dimensões justificam o frete cobrado?
3. Onde a revisão do frete teria mais impacto?

## Dados brutos

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Baixe o zip do Kaggle e coloque estes 5 arquivos em `data/raw/` (a pasta não vai para o GitHub):

```text
data/raw/
├── olist_orders_dataset.csv
├── olist_order_items_dataset.csv
├── olist_products_dataset.csv
├── olist_customers_dataset.csv
└── olist_sellers_dataset.csv
```

Os outros arquivos do zip (geolocation, payments, reviews e tradução de categoria) não são usados.

## Ambiente

Linux, Mac ou Git Bash no Windows:

```bash
python3 -m venv .venv
source .venv/bin/activate        # no Git Bash do Windows: source .venv/Scripts/activate
pip install -r requirements.txt
```

PowerShell no Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Testado com Python 3.12 e pandas 2.2.3 e 3.0.6 (o CSV final sai idêntico nas duas versões).

Todos os comandos abaixo rodam na pasta raiz do projeto.

## Frente 1 — limpeza

```bash
python 02_limpeza.py
```

- Função principal: `limpar_bases(orders, items, products, customers, sellers)`
- Diário: `docs/diario_decisoes.md`
- Saída de referência: `data/processed/*_limpo.csv` (gerada localmente; brutos não são alterados)

## Frente 2 — transformações

```bash
python 03_transformacoes.py
```

- Chama `limpar_bases` do `02_limpeza.py` e não refaz a limpeza
- Saída: `data/processed/itens_transformados.csv` (gerada localmente)
- Dicionário: `docs/dicionario_dados.md`
- Decisões: continuação em `docs/diario_decisoes.md`

## Frente 3 — pipeline e CSV final

```bash
python 04_pipeline.py                 # base completa: gera o CSV final
python 05_testes_pipeline.py          # 8 cenários de teste (rodar depois do 04)
python 04_pipeline.py --amostra 300   # recorte de 300 pedidos, só mostra na tela
```

- Função principal: `preprocessar(orders, items, products, customers, sellers)`. Recebe os 5 DataFrames brutos e devolve a tabela final, uma linha por item. Chama `limpar_bases` (Frente 1) e as funções do `03_transformacoes.py` (Frente 2).
- Saída: `data/processed/olist_frete_analitico.csv` (112.650 linhas, 47 colunas, 76,4 MB). Esse arquivo fica no repositório.
- Colunas: as mesmas do `docs/dicionario_dados.md`
- Descrição do pipeline e histórico dos merges: `docs/pipeline.md`
- Testes e resultados: `docs/testes_pipeline.md`

Para usar a função em outro script (o painel, por exemplo):

```python
import importlib

pipeline = importlib.import_module("04_pipeline")
df = pipeline.preprocessar(*pipeline.ler_brutos())
```

## Frente 4 — painel

```bash
streamlit run app.py
```

Lê o `data/processed/olist_frete_analitico.csv`. Uma página por pergunta.

## Processo

Seguimos o CRISP-DM:

1. Negócio: as 3 perguntas do Briefing 4.
2. Dados: EDA das 5 tabelas no `notebooks/01_eda.ipynb` e diagnóstico em `docs/diagnostico_e_contrato.md`.
3. Preparação: limpeza (`02_limpeza.py`), merges e features (`03_transformacoes.py`) e pipeline (`04_pipeline.py`), que gera o CSV final.
4. Avaliação: testes do pipeline (`05_testes_pipeline.py`), painel no Streamlit e relatório em PDF.

## Desafios

- A base tem uma linha por item, então o frete do pedido aparece repetido. Somamos por `order_id` e contamos cada pedido uma vez.
- O merge podia duplicar linhas. Tiramos chaves repetidas e conferimos: 112.650 linhas antes e depois.
- 775 pedidos (0,78%) não tinham item. Foram removidos porque não têm preço nem frete.
- O teste com 1 pedido deu erro no MinMax (divisão por zero). O João corrigiu e os 8 testes passaram.
- O CSV precisava ficar abaixo de 100 MB no GitHub. Ficou com 76,4 MB.

## Conclusões

Com esse trabalho, conseguimos perceber que o frete tem um impacto maior em alguns estados do que em outros. Vimos também que o peso e o volume dos produtos têm relação com o valor do frete, com correlações de 0,45 e 0,37, respectivamente, mas não são os únicos fatores que podem influenciar nesse valor. Na nossa visão, uma revisão dos preços do frete poderia beneficiar bastante os clientes. Porém, sentimos falta de algumas informações, como a distância percorrida e os contratos com as transportadoras, que poderiam ajudar a entender melhor esses valores. Durante o trabalho, conseguimos colocar em prática o que aprendemos na disciplina e entender melhor a importância da ciência de dados para analisar problemas reais.

## Links

- GitHub: https://github.com/caio089/Projeto-Analise-Exploratoria-FreteOlist
- Streamlit: https://wztrsvflwfutj2ftcm2e6f.streamlit.app
