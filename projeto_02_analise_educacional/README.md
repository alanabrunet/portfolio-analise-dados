# Análise de Dados Educacionais com Machine Learning

## Sobre o projeto

Este projeto tem como objetivo explorar dados educacionais e aplicar técnicas introdutórias de Machine Learning para identificar padrões associados ao baixo desempenho acadêmico de estudantes.

A análise utiliza dados de estudantes do ensino médio, considerando características pessoais, familiares, escolares e acadêmicas.

## Objetivos

- Explorar e compreender os dados educacionais.
- Identificar características associadas ao baixo desempenho.
- Desenvolver um modelo de classificação com Machine Learning.
- Comparar o desempenho de modelos com e sem balanceamento de classes.
- Interpretar os resultados e reconhecer as limitações do modelo.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Etapas desenvolvidas

1. Carregamento e exploração dos dados.
2. Análise exploratória e visualização.
3. Preparação e pré-processamento dos dados.
4. Treinamento de modelo de Regressão Logística.
5. Avaliação com métricas de classificação.
6. Comparação entre modelo original e modelo balanceado.
7. Interpretação dos resultados.

## Principais resultados

O modelo original apresentou acurácia de aproximadamente 69,6%, mas teve dificuldade para identificar estudantes com baixo desempenho.

Após o balanceamento das classes, o Recall da classe de baixo desempenho aumentou de 30,8% para 69,2%, e o F1-score passou de 0,40 para 0,60.

Os resultados mostram a importância de avaliar diferentes métricas, especialmente quando as classes possuem distribuições diferentes.

## Limitações

O modelo foi desenvolvido para fins educacionais e experimentais. Seus resultados não devem ser utilizados isoladamente para tomar decisões sobre estudantes.

As associações identificadas não representam relações de causa e efeito.

## Nível do projeto

Projeto desenvolvido como parte do meu aprendizado prático em Análise de Dados e Machine Learning, aplicando conceitos estudados e documentando as etapas do processo.

## Fonte dos dados

Dataset: Student Performance

Instituição: UCI Machine Learning Repository

Link: https://archive.ics.uci.edu/dataset/320/student+performanceS