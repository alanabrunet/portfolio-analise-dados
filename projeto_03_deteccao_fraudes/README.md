# Projeto 03 — Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Este projeto tem como objetivo desenvolver e avaliar modelos de Machine Learning para identificar transações fraudulentas em operações com cartões de crédito, utilizando Python.

O desafio consiste em detectar fraudes em uma base de dados altamente desbalanceada, na qual as transações legítimas representam a grande maioria dos registros.

## Base de dados

Foi utilizado o dataset Credit Card Fraud Detection, disponibilizado pelo TensorFlow:

[Download da base de dados](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

## Etapas desenvolvidas

- Análise exploratória dos dados.
- Identificação e remoção de registros duplicados.
- Pré-processamento e padronização das variáveis.
- Separação dos dados em conjuntos de treinamento e teste.
- Tratamento do desbalanceamento das classes.
- Treinamento de modelos de classificação.
- Otimização de hiperparâmetros com GridSearchCV.
- Avaliação e comparação dos resultados.

## Modelos utilizados

- Regressão Logística.
- Random Forest.
- Random Forest otimizado.
- XGBoost.

## Resultados

O Random Forest original apresentou o melhor equilíbrio geral entre as métricas avaliadas:

- Precisão: 97,14%.
- Recall: 71,58%.
- F1-score: 82,42%.
- PR-AUC: 0,8160.

A análise demonstrou a importância de utilizar diferentes métricas para avaliar modelos em problemas de classificação com classes desbalanceadas.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- XGBoost
- Google Colab

## Objetivo de aprendizagem

Aplicar conhecimentos de análise de dados e Machine Learning na resolução de um problema real, desenvolvendo habilidades em preparação de dados, treinamento de modelos, otimização e avaliação de algoritmos.

## Autora

Alana Brunet

[GitHub](https://github.com/alanabrunet)
