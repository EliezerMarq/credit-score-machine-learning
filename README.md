# Credit Score – Classificação com Machine Learning

## 📌 Sobre o projeto

Este projeto tem como objetivo desenvolver e comparar modelos de Machine Learning para a classificação de Credit Score, utilizando os algoritmos Naive Bayes e Árvore de Decisão.

O projeto foi desenvolvido a partir dos conhecimentos adquiridos durante o curso de Ciência de Dados da EBAC, aplicando técnicas de aprendizado supervisionado a um problema de classificação de crédito.

## 🎯 Objetivos

- Analisar e compreender a base de dados.
- Verificar a distribuição das classes.
- Desenvolver modelos de classificação.
- Avaliar o desempenho dos algoritmos.
- Identificar as variáveis mais relevantes.
- Comparar os resultados obtidos pelos modelos.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📊 Base de dados

A base possui 164 registros, divididos em 123 registros de treinamento e 41 registros de teste.

As variáveis utilizadas foram:

- Idade (Age)
- Gênero (Gender)
- Renda (Income)
- Escolaridade (Education)
- Estado civil (Marital Status)
- Número de filhos (Number of Children)
- Propriedade de imóvel (Home Ownership)

A variável alvo é o Credit Score, representado por três classes.

## 🧠 Metodologia

O desenvolvimento do projeto foi dividido nas seguintes etapas:

1. Carregamento e análise dos dados.
2. Verificação do balanceamento das classes.
3. Treinamento do algoritmo Naive Bayes.
4. Treinamento da Árvore de Decisão utilizando o índice de Gini.
5. Avaliação dos modelos nos dados de treinamento e teste.
6. Análise da importância das variáveis.
7. Comparação dos resultados.

## 📈 Resultados

| Modelo | Acurácia treino | Acurácia teste | F1-score macro (teste) |
|---|---:|---:|---:|
| Naive Bayes | 98,37% | 100% | 100% |
| Árvore de Decisão | 100% | 97,56% | 96,85% |

Na análise da importância das variáveis da Árvore de Decisão, destacaram-se:

- Home Ownership: 67,35%.
- Income: 28,76%.
- Age: 3,89%.

## 💡 Conclusão

Os dois algoritmos apresentaram bons resultados na classificação do Credit Score. O Naive Bayes apresentou um desempenho ligeiramente superior nos dados de teste, enquanto a Árvore de Decisão permitiu uma melhor interpretação das decisões tomadas pelo modelo e da importância das variáveis.

Apesar dos bons resultados, a quantidade de registros é pequena, sendo necessário realizar novas análises e validações para verificar a capacidade de generalização dos modelos.

## 🚀 Melhorias futuras

- Aplicação de validação cruzada.
- Otimização de hiperparâmetros.
- Análise do desbalanceamento das classes.
- Comparação com outros algoritmos de classificação.
- Avaliação de possíveis vieses nas decisões de crédito.
- Desenvolvimento de uma aplicação interativa para demonstração dos modelos.

## 👨‍💻 Autor

**Eliezer Amilton Marques**

Professor de Matemática e profissional com formação em Ciência de Dados pela EBAC, com interesse em Inteligência Artificial, Machine Learning e análise de dados.

---

Projeto desenvolvido para fins educacionais e de portfólio.
