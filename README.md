# Análise Exploratória de Dados: Emendas Parlamentares (Pandas)

Este repositório contém o desenvolvimento de um exercício prático de Ciência de Dados, focado na exploração e diagnóstico de um conjunto de dados sobre emendas parlamentares brasileiras.

## Objetivos do Projeto
O objetivo principal foi aplicar técnicas de manipulação de dados com a biblioteca **Pandas** para entender a estrutura, a qualidade e as estatísticas básicas do orçamento público.

## Etapas do Desenvolvimento

1. **Carga e Visualização Inicial:** Importação do dataset `emendas.csv` e inspeção das primeiras 10 linhas para entender o formato dos registros.
2. **Dicionário de Variáveis:** Mapeamento técnico de cada coluna, definindo o papel de campos como identificadores, localizações geográficas e valores financeiros.
3. **Diagnóstico de Tipos de Dados:** Identificação de que as colunas de valores (como `Valor Pago` e `Valor Empenhado`) foram lidas como texto (`object`), o que exige tratamento futuro para cálculos matemáticos.
4. **Análise Temporal:** Ordenação dos dados para identificar o período de cobertura (2014 a 2023).
5. **Estatísticas Descritivas:** Uso do método `describe()` para analisar a distribuição das emendas ao longo dos anos e regiões.
6. **Integridade dos Dados:** Verificação de duplicatas, confirmando que o dataset não possui registros repetidos (0 duplicatas).

## Tecnologias Utilizadas
- **Linguagem:** Python 3.x
- **Biblioteca Principal:** Pandas
- **Ambientes:** Google Colab (desenvolvimento inicial) e VS Code (versionamento e finalização)

## Estrutura do Repositório
- `pandas_intro_ex1.ipynb`: Notebook contendo todo o código Python e as análises.
- `emendas.csv`: Base de dados utilizada (não incluída no commit pois o arquivo é muito grande).
- `README.md`: Documentação do projeto.

---
## Autoria
Este projeto foi desenvolvido por:
* *Gabrielle Keiko*
  * Aluna de Ciência de Dados e Machine Learning no *CEUB*
  * Introdução a Ciência de Dados 2026
  * E-mail institucional: gabrielle.keiko@sempreceub.com | E-mail pessoal: gkeiko.05@gmail.com
  * Meu Perfil no LinkedIn: https://www.linkedin.com/in/gabrielle-keiko-9baa6a2b3/
