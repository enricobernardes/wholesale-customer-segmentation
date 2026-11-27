# Segmentação de clientes de um distribuidor atacadista

## Resumo
Separei 440 clientes de um distribuidor em 4 grupos usando só o quanto cada um compra por categoria. Os grupos bateram com o canal de venda (varejo ou restaurante) sem que essa informação entrasse no modelo, sinal de que a segmentação capturou um comportamento real. **E daí:** o distribuidor pode parar de tratar todo mundo igual e direcionar mix de produtos, logística refrigerada e atendimento para cada perfil, além de dar atenção dedicada a 1 grande conta que pesa sozinha.

## Problema
O distribuidor atende restaurantes, mercados e clientes de todos os tamanhos com a mesma estratégia. Na prática, isso gera estoque parado de um lado e falta de produto ou de entrega do outro, e a negociação de preço ignora quem compra o quê. Sem saber quais tipos de cliente existem, não dá para planejar compras, frota e abordagem comercial por grupo.

**Como o notebook resolve:** agrupa os clientes pelo padrão de compra (K-Means), sem rótulo prévio, e depois confere se os grupos fazem sentido de negócio comparando com canal e região.
Clusterização (K-Means) de 440 clientes pelo gasto anual em 6 categorias de produto, para descobrir tipos de cliente sem rótulo prévio.

## Dados
- [Wholesale Customers (Kaggle)](https://www.kaggle.com/datasets/smitisinghal/wholesale-customers-data), originalmente do repositório UCI
- 440 clientes de um distribuidor em Portugal; gasto anual em Fresh, Milk, Grocery, Frozen, Detergents_Paper e Delicassen
- Channel (Horeca/Varejo) e Region (Lisboa/Porto/Outras) usados só para validação

## Abordagem e decisões
1. **Outliers mantidos:** os clientes extremos são altos em várias categorias ao mesmo tempo, padrão de cliente real de grande porte, não de erro
2. **RobustScaler:** escala por mediana/IQR, para os clientes gigantes não distorcerem a escala dos demais
3. **Channel e Region fora do X:** já são categorias conhecidas; entram só na validação
4. **Escolha do k:** o k = 2 tinha a melhor Silhouette (0,90), mas só isolava um cliente (439 vs 1), então foi descartado. Escolhido **k = 4** (Silhouette 0,52): 3 segmentos reais + 1 grande conta

## Resultados

| Segmento | Clientes | Perfil | Canal |
|---|---|---|---|
| Clientes padrão | 367 | Gasto moderado e equilibrado | 73% Horeca |
| Varejo de mercearia | 41 | Grocery, Milk e Detergents_Paper altos | 100% Varejo |
| Restaurantes de frescos e congelados | 31 | Fresh e Frozen altos | 94% Horeca |
| Grande conta | 1 | Muito alto em quase tudo | Horeca |

## Próximos passos
- Analisar a grande conta separadamente e reclusterizar sem ela
- Transformação logarítmica dos gastos e visualização com PCA

## Tecnologias
Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn

## Como rodar
Abra `wholesale_customer_segmentation.ipynb` no Kaggle, no Google Colab ou no Jupyter e rode tudo. O notebook procura o CSV no Kaggle, no Colab (`/content`) ou na pasta do notebook; se não achar, baixa direto do repositório UCI.

---
*Sintaxe com apoio da minha Caixa de Ferramentas e de IA; análise e conclusões são minhas.*
