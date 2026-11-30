# Análise de Dados de Vendas de um Restaurante

**Estudante:** David Dominici Silva Lima  
**Equipe:** Dominici  
**Modalidade:** Projeto individual

## Objetivo
Analisar dados de vendas de um restaurante para praticar exploração, preparação, análise estatística e visualização de dados.

## Base de dados
O arquivo `dados/vendas_restaurante.csv` contém 1.000 registros **simulados para fins educacionais**. As informações incluem data, horário, produto, categoria, quantidade, preço, valor total e forma de pagamento. Os registros não correspondem a vendas reais.

## Perguntas investigadas
1. Quais produtos tiveram maior quantidade vendida?
2. Qual categoria apresentou maior faturamento?
3. Em quais horários ocorreu maior quantidade de registros de venda?
4. Qual forma de pagamento foi mais utilizada?
5. Existe diferença estatisticamente significativa entre o valor médio das vendas em dias úteis e nos fins de semana?

## Ferramentas
- Python
- Pandas e NumPy: leitura, organização e tratamento dos dados
- Matplotlib: visualizações
- SciPy: teste t de Welch

## Como executar
Abra `analise_restaurante_individual.ipynb` no Jupyter Notebook, JupyterLab ou Google Colab. Se estiver no Colab, envie a pasta `dados` junto com o notebook, mantendo a estrutura de diretórios. O notebook lê a base usando o caminho relativo:

```python
pd.read_csv('dados/vendas_restaurante.csv')
```

Execute as células em ordem, usando a opção de reiniciar e executar tudo.

## Principais etapas
1. Inspeção de dimensões, tipos, valores ausentes e duplicatas.
2. Tratamento dos campos e criação de variáveis de dia da semana, tipo de dia e período.
3. Análise de produtos, faturamento, horários e formas de pagamento.
4. Cálculo de medidas estatísticas e criação de gráficos.
5. Teste t de Welch, com nível de significância de 5%, para comparar valores médios entre dias úteis e fins de semana.

## Conclusão e limitações
Os resultados são calculados no notebook a partir da base simulada. Eles demonstram como a análise de dados pode apoiar decisões hipotéticas sobre estoque e atendimento, mas não representam evidências sobre um restaurante real.

## Desenvolvimento
Trabalho desenvolvido individualmente por David Dominici Silva Lima, da equipe Dominici.
