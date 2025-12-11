Santander Dev Week 2023 — Projeto ETL com Python

Este repositório contém o projeto desenvolvido durante o desafio Santander Dev Week 2023 (DIO), recriando e aprimorando um pipeline ETL — Extract, Transform, Load — utilizando Python, Google Colab e uma API REST (ou dados manuais, quando necessário).

## Objetivo do Projeto

Criar um pipeline ETL capaz de:

* Extrair dados de uma API REST (ou de arquivos manuais, caso a API gratuita não esteja disponível)
* Transformar e padronizar os dados
* Carregar as informações tratadas em arquivos estruturados

---

## Contexto Importante

O desafio original propunha o uso de uma API gratuita.
Contudo, como a disponibilidade dessa API pode variar, utilizou-se uma alternativa com dados manuais gerados no próprio notebook, garantindo que o pipeline funcionasse mesmo sem acesso externo.

---

## Estrutura do Projeto

```
etl-santander/
│
├── etl_pipeline.ipynb     → Notebook principal do projeto
├── users_news.json        → Dados de saída do processo ETL
├── users.json             → Base de usuários gerada manualmente
├── news.json              → Base de notícias gerada manualmente
└── README.md              → Documentação do projeto
```

---

## Tecnologias Utilizadas

* Python 3
* Google Colab
* Bibliotecas: requests, json, pandas (opcional)

---

## Fluxo ETL Implementado

### 1. Extração (Extract)

* Tentativa de acesso à API gratuita
* Caso indisponível, geração de dados locais simulados

### 2. Transformação (Transform)

* Padronização dos campos
* Associação entre usuários e suas notícias
* Limpeza e estruturação das informações

### 3. Carga (Load)

* Salvamento do resultado final no arquivo `users_news.json`

---

## Arquivo Final Gerado

**users_news.json**
Contém a junção final entre usuários e suas respectivas notícias (manualmente geradas, se a API não estiver disponível).

---

## Como Executar

1. Abra o arquivo `etl_pipeline.ipynb` no Google Colab ou Jupyter Notebook
2. Execute as células em sequência
3. O arquivo final será gerado automaticamente na pasta raiz do projeto

---

## Observações

Este projeto segue as diretrizes do desafio da DIO, com adaptações devido à instabilidade da API gratuita. Todas as etapas foram implementadas respeitando o fluxo ETL proposto no desafio.


