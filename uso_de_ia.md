# Uso de IA (Anexo D)

| Nº | Data | Integrante | Ferramenta | Etapa e o que foi pedido | O que foi aproveitado | O que a equipe alterou ou verificou | Link |
|----|------|------------|------------|--------------------------|----------------------|-------------------------------------|------|
| 1 | 25/11/2026 | Caio | Cursor | Tirar dúvida sobre o PDF: o que é cada frente e o que entra na Frente 1 | Confirmei que Frente 1 = limpeza + diário | Conferi de novo na seção 2 do enunciado | - |
| 2 | 25/11/2026 | Caio | Cursor | Revisar se a limpeza e o diário cobriam nulos, datas, outliers e pedidos sem item | Checklist do que conferir antes do handoff | Rodei `02_limpeza.py` e conferi as contagens do impacto | - |
| 3 | 26/11/2026 | João Manoel | Cursor | Dúvida se o cliente entra pelo `customer_id` do pedido e se esse merge duplica item | Confirmei que o join é N:1 e que a contagem de linhas tem que bater | Rodei `03_transformacoes.py`: 112.650 antes e depois | - |
| 4 | 26/11/2026 | João Manoel | Cursor | Perguntei o que fazer na razão quando preço + frete do pedido dá zero | Deixar o campo vazio nesse caso, em vez de estourar a divisão | Coloquei a condição no código e contei: 0 pedidos com total zero | - |
| 5 | 26/11/2026 | João Manoel | Cursor | Dúvida no MinMax e no Z-score quando não há variação na coluna | Vi que a conta divide por zero. O combinado foi gravar 0 e não apagar a coluna original | Nenhuma coluna escalada tinha variância zero. Conferi média 0 e desvio 1 no Z-score de `price` | - |
| 6 | 26/11/2026 | Ryan | Claude | Usei Claude para melhorar o código | - | - | - |
| 7 | 27/11/2026 | Geovanny | ChatGPT | Desenvolvimento das três páginas do dashboard Streamlit, incluindo indicadores, tabelas, gráficos e filtros interativos | Orientações de programação, cálculos e correções de erros | Executei o código e testei o funcionamento das páginas e dos filtros | - |
| 8 | 27/11/2026 | Geovanny | ChatGPT | Organização, revisão e preparação do dashboard para publicação | Orientações para ajustes e publicação no Streamlit Community Cloud | Revisei os códigos e acompanhei a publicação do dashboard | - |
| 9 | 30/11/2026 | Geovanny | ChatGPT | Validação final do dashboard publicado | Orientações para testar a aplicação | Testei o acesso público, a navegação, os filtros, as tabelas e os gráficos das três páginas | https://wztrsvflwfutj2ftcm2e6f.streamlit.app/ |
| 10 | 30/11/2026 | Erick | Claude | Ajuda no README (Processo e Desafios), texto da Parte B do relatório, prints do painel, histograma do frete passo a passo do deploy no Streamlit e junção das branches do README/relatório e do painel na main (conflito no uso_de_ia.md e renumeração dos registros) | Usei o texto e as figuras como base | Conferi cada número com o `docs/diario_decisoes.md`, o `docs/testes_pipeline.md` e o CSV final e testei as 3 páginas do painel publicado | - |

Diário de decisões, sumário executivo, respostas de negócio e conclusões foram escritos pela equipe, sem IA.
