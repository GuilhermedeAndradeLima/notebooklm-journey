# Caderno de Estudos — Python para Análise de Dados

Projeto feito para o desafio do Bootcamp **Accenture - Python para Análise e Automação de Dados** da DIO. A ideia foi usar o NotebookLM para organizar meus estudos sobre Python com foco em análise de dados.

---

## O que eu quis aprender

Estou no início dos estudos em programação e quero entender como Python é usado para analisar dados. Escolhi esse tema porque aparece muito no bootcamp e parece ser algo bem pedido no mercado.

Meus objetivos foram:
- Aprender como manipular arquivos com Python
- Entender o que é o Pandas e como ele funciona
- Ver como visualizar dados com gráficos
- Criar um material que eu possa consultar depois

---

## Fontes que usei

Selecionei 4 fontes gratuitas e coloquei no NotebookLM:

1. Documentação oficial do Pandas - https://pandas.pydata.org/docs/user_guide/index.html
2. Python for Data Analysis (livro aberto do Wes McKinney) - https://wesmckinney.com/book/
3. Kaggle Learn — Pandas - https://www.kaggle.com/learn/pandas
4. Real Python — explorando datasets com Pandas - https://realpython.com/pandas-python-explore-dataset/

---

## Prompts que testei no NotebookLM

Aqui registrei as perguntas que fiz e o que aprendi com cada uma.

**Pergunta 1:**
> "O que é o Pandas e para que serve?"

Funcionou bem como introdução, muito bem explicado os conceitos de definição. Mas ainda engessado e sem muitos exemplos.

**Pergunta 2 (refinada):**
> "Qual a diferença entre Series e DataFrame no Pandas? Me dá um exemplo de cada."

Muito melhor! Aí a resposta ficou mais clara e com exemplos práticos.

**Pergunta 3:**
> "Como faço para limpar dados nulos com Pandas?"

Boa resposta, mas percebi que precisava perguntar de forma mais específica. Testei assim:

**Pergunta 3 refinada:**
> "Me explica quando é melhor remover um valor nulo e quando é melhor substituir por outro valor, com exemplos simples."

Ficou bem melhor. Aprendi que perguntas mais específicas geram respostas mais úteis.

**Dificuldade que tive:** quando fazia perguntas muito longas com várias partes, o NotebookLM às vezes misturava as respostas. Resolvi dividindo em perguntas menores.

---

## Miniguia — o que aprendi

### Resumo rápido

**Pandas** é uma biblioteca Python para trabalhar com dados em forma de tabela. As duas estruturas principais são:
- **Series** — uma coluna só, com índice
- **DataFrame** — uma tabela inteira, com linhas e colunas

Comandos que mais usei:

```python
import pandas as pd

df = pd.read_csv("arquivo.csv")  # lê um arquivo
df.head()                        # mostra as primeiras linhas
df.info()                        # mostra os tipos de cada coluna
df.dropna()                      # remove linhas com valores nulos
df.fillna(0)                     # substitui nulos por zero
df["coluna"].mean()              # calcula a média de uma coluna
```

Para visualizar dados, aprendi que existe o **Matplotlib** (mais básico) e o **Seaborn** (mais bonito e fácil para gráficos estatísticos).

---

### Glossário

| Termo | O que significa |
|-------|----------------|
| DataFrame | Tabela de dados do Pandas (linhas e colunas) |
| Series | Uma coluna do DataFrame, com índice |
| Valor nulo | Dado faltando (aparece como `NaN`) |
| EDA | Análise exploratória — etapa de "conhecer" os dados antes de analisar |
| Dtype | Tipo de dado de uma coluna (número, texto, data...) |

---

### Prompts para revisar depois

> "Me explica o que é um DataFrame no Pandas com um exemplo simples."

> "Quais são os primeiros passos para explorar um dataset novo com Pandas?"

> "Quando usar Matplotlib e quando usar Seaborn para fazer gráficos?"

---

Feito durante o Bootcamp Accenture na DIO — ainda estou aprendendo! 🐍
