# Análise de Dados de Vendas de um Restaurante

**Integrantes:** David Dominici e Jamilly Barbosa  
**Desafio:** Ciência de Dados

## Objetivo
Analisar pedidos de um restaurante para identificar produtos mais vendidos, categorias com maior faturamento, horários de movimento, formas de pagamento e possíveis diferenças no valor médio dos pedidos entre dias úteis e fins de semana.

## Perguntas investigadas
1. Quais produtos são mais vendidos em quantidade?
2. Quais categorias geram maior faturamento?
3. Em quais horários ocorre maior número de pedidos?
4. Qual forma de pagamento é mais utilizada?
5. O valor médio dos pedidos difere entre dias úteis e fins de semana?

## Base de dados
`dados/vendas_restaurante.csv` contém 1.000 registros **simulados para fins educacionais**. Não são dados reais de um estabelecimento. As colunas incluem pedido, data, hora, produto, categoria, quantidade, preço unitário, valor total e forma de pagamento.

## Principais conclusões
As conclusões quantitativas, tabelas e gráficos são calculados no notebook a partir da base. Consulte `analise_restaurante.ipynb` para os resultados e interpretações. Como os dados são simulados, não devem ser generalizados para restaurantes reais.

## Estrutura
```text
desafio_restaurante/
├── dados/
│   └── vendas_restaurante.csv
├── analise_restaurante.ipynb
└── README.md
```

## Como executar
Na pasta principal do projeto:

```bash
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook
```

Abra `analise_restaurante.ipynb` e selecione **Kernel → Reiniciar e executar tudo**. O notebook usa o caminho relativo `dados/vendas_restaurante.csv`.

## Observação
A base simulada deve ser mantida sem alterações. O tratamento é realizado dentro do notebook.
