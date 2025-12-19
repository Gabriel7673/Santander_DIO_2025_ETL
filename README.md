# Santander_DIO_2025_ETL

Este projeto consiste na formação de um processo simples de ETL, com suas etapas descritas abaixo:

* **Extract**: Os dados climáticos são extraídos de um arquivo CSV chamado dados_climaticos.csv e carregados em um DataFrame do pandas.
* **Transform**: Nesta etapa, os dados são preparados. Linhas com dados ausentes são removidas. A coluna de data é padronizada para um formato consistente (%Y-%m-%d) para garantir a integridade e facilitar análises posteriores.
* **Load**: Finalmente, os dados transformados são carregados em um script SQL (insert_dados_climaticos.sql). Este script contém comandos INSERT para popular uma tabela tlb_dados_climaticos com a data formatada, temperatura e umidade. Além disso, o script gera uma VIEW SQL chamada agregacoes para fornecer estatísticas sumárias dos dados climáticos, como temperaturas média, máxima e mínima, e umidade média.
