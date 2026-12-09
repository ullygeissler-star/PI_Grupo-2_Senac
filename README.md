# Projeto Integrador: Ciência de Dados Aplicada a Situações de Mercado

**Curso:** Tecnologia em Bancos de Dados – Senac EAD (4º Período)  
**Repositório:** Grupo 2

## Integrantes do Grupo

* CARLOS EDUARDO FERREIRA SOUZA
* CHRISTIAN ARREBOLA GASPAR
* MATHEUS DE ARAUJO VERAS
* TAIANI SERRAO MARQUES
* ULLY DE OLIVEIRA GEISSLER

## Sobre o Projeto

Análise exploratória de dados (ETL, tratamento relacional e visualização) aplicada a uma operação hipotética de comércio eletrônico brasileiro (*marketplace*), utilizando os microdados públicos da **Olist** (99.441 pedidos, entregas, categorias de produtos, meios de pagamento e avaliações de clientes).

## Links de Acesso

* **Notebook Interativo (Google Colab):** [Abrir no Colab](https://colab.research.google.com/drive/16aIPHglwsCRhCaSpBmk3i7jbIkAp-39m?usp=sharing)
* **Base de Dados Original:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Estrutura dos Arquivos

* `PI_Grupo_2.ipynb`: notebook com carga e cruzamento das tabelas (`merge`), análise exploratória com Pandas e NumPy e as 5 visualizações com Matplotlib.
* `olist_orders_dataset.csv`, `olist_order_items_dataset.csv`, `olist_products_dataset.csv`, `olist_customers_dataset.csv`, `olist_order_payments_dataset.csv` e `olist_order_reviews_dataset.csv`: as seis tabelas utilizadas pelo notebook.
* `olist_sellers_dataset.csv` e `product_category_name_translation.csv`: tabelas complementares da base original, não utilizadas nesta primeira etapa.

## Como Executar

Abra o notebook no Google Colab, carregue na sessão os seis arquivos CSV listados acima e execute todas as células em ordem.

## Tecnologias Utilizadas

* **Python 3** (Google Colab / Jupyter Notebook)
* **Pandas & NumPy** (tratamento, cruzamento relacional e análise estatística)
* **Matplotlib** (construção das 5 visualizações)
