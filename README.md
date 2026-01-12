# 📊 Sales Performance Dashboard (Excel)

Dashboard de vendas desenvolvido em **Microsoft Excel**, com uso de **Power Query**, **Tabelas Dinâmicas**, **Segmentações de Dados** e **KPIs**, com foco em análise **trimestral** de desempenho comercial.

O projeto foi criado como exercício prático de análise de dados e visualização, priorizando clareza, consistência visual e simplicidade analítica.

---

## 🎯 Objetivo do Projeto

Responder, de forma visual e objetiva, às seguintes perguntas de negócio:

- Qual é o faturamento total e o volume de pedidos no período analisado?
- Quem são os vendedores que mais contribuem para o faturamento?
- Como as vendas evoluíram ao longo dos trimestres?
- Como filtros como vendedor, promoção e período impactam os resultados?

O dashboard foi pensado para permitir **análise exploratória rápida**, com poucos KPIs e gráficos essenciais.

---

## 📁 Estrutura do Arquivo

O arquivo Excel está organizado da seguinte forma:

- **Base**  
  Dados brutos, sem transformações manuais.

- **Base_padronizada**  
  Base tratada via **Power Query**, com:
  - Padronização de tipos
  - Criação de colunas de **Ano** e **Trimestre**
  - Estrutura pronta para análise

- **KPIs / Dashboard**  
  Contém:
  - Cartões de KPI
  - Gráfico de faturamento por vendedor ao longo do tempo
  - Segmentações de dados (slicers)

---

## 🧾 Dados Utilizados

A base de dados contém registros de vendas com as seguintes colunas principais:

- `Date` – Data da venda  
- `Year, quarter` – Ano e trimestre (derivado no Power Query)  
- `Region` – Região da venda  
- `Product` – Produto vendido  
- `Quantity` – Quantidade  
- `UnitPrice` – Preço unitário  
- `Salesperson` – Vendedor responsável  
- `TotalPrice` – Valor total da venda  
- `PaymentMethod` – Método de pagamento  
- `Promotion` – Promoção aplicada  
- `OrderID` – Identificador do pedido  

Os dados cobrem o período de **01/01/2023 a 30/06/2025**.

---

## 📌 KPIs Destacados

O dashboard apresenta os seguintes indicadores principais:

- **Total Revenue**  
  Soma do valor total das vendas no período selecionado.

- **Number of Orders**  
  Quantidade total de pedidos.

- **Average Ticket**  
  Faturamento total dividido pelo número de pedidos.

Esses KPIs se atualizam dinamicamente conforme os filtros aplicados.

---

## 📈 Visualizações

- **Gráfico de colunas**  
  Faturamento trimestral por vendedor.

- **Segmentações de dados (Slicers)**  
  - Ano / Trimestre  
  - Vendedor  
  - Promoção  

Todos os elementos estão conectados à mesma origem de dados para garantir consistência nos filtros.

---

## 🎨 Design e Visual

O dashboard utiliza uma paleta de cores neutra e corporativa:

- Branco (`#FFFFFF`) - fundo para os cartões e gráficos
- Azul escuro (`#1F3A5F`) — fundo para os sliders e a cor de KPIs
- Cinza claro (`#E6E9ED`) — fundo do dashboard
- Cinza escuro (`#4F5D73`) — titulos

O layout prioriza:
- Pouca poluição visual
- Leitura rápida
- Hierarquia clara de informação

---

## 🔁 Como Reproduzir o Projeto

1. Copiar os dados da aba **Base**.

2. No **Power Query**, criar a coluna **Year, quarter** a partir da coluna de data, utilizando a fórmula:

    ```m
    Number.ToText(Date.Year([Date])) & " Q" & Number.ToText(Date.QuarterOfYear([Date]))
    ```

3. No **Power Query**, criar uma nova coluna **Promotion**, substituindo valores nulos por **None** (ou outro texto autoexplicativo).

4. Carregar os dados tratados no Excel.

5. Gerar as **Tabelas Dinâmicas** a partir da tabela modificada:
- uma para os **KPIs**
- outra para o **gráfico**

6. Na Tabela Dinâmica de **KPIs**, inserir:
- **Year, quarter**
- **Salesperson**
- no campo **Valores**, incluir:
  - **TotalPrice**
  - **Quantity**  
Ajustar os formatos das medidas (moeda em USD e números inteiros com separador).

7. Na Tabela Dinâmica do **gráfico**, utilizar os mesmos campos, exceto **Quantity**, para evitar poluição visual.

8. A partir da segunda Tabela Dinâmica, gerar um gráfico que represente melhor os dados.

9. Selecionar uma Tabela Dinâmica e inserir **Segmentações de Dados** para:
- **Year, quarter**
- **Salesperson**
- **Promotion**  
Ajustar o visual das segmentações removendo bordas e aplicando a paleta do projeto.

10. Criar um **template visual** na aba de dashboard utilizando **3 a 4 cores** para destacar as informações relevantes.  
 A paleta utilizada está descrita neste documento e disponível na aba **Assets** do arquivo .xlsx.

11. Editar o gráfico:
 - remoção de bordas  
 - remoção do fundo  
 - ocultação dos botões do gráfico

12. Criar os cartões de **KPIs** utilizando formas:
 - forma branca como fundo  
 - forma transparente vinculada à célula do KPI  
 - forma azul com o título da métrica  
 Agrupar os elementos para evitar desconfigurações acidentais.

13. Inserir uma **logo genérica** e informações contextuais do dataset, como:
 - período dos dados  
 - data de geração  
 - data de atualização do dashboard

14. Testar as **segmentações de dados**, garantindo que estejam corretamente conectadas aos KPIs e ao gráfico.

15. Após os testes, remover painéis auxiliares e salvar o arquivo final.


---

## 🛠️ Ferramentas Utilizadas

- Microsoft Excel
- Power Query
- Tabelas Dinâmicas
- Segmentações de Dados
- Gráficos Dinâmicos
- Microsoft Copilot
- ChatGPT
> Observação: ferramentas de IA foram utilizadas como apoio ao processo, sem substituição do raciocínio analítico ou das decisões de modelagem e visualização.

---

## 📌 Observações

Este projeto foi desenvolvido para a entrega do curso **Análise de Dados com Excel e Copilot** com foco em **simplicidade e clareza**, evitando métricas excessivas ou análises artificiais.  
A intenção é demonstrar **raciocínio analítico**, organização de dados e boas práticas mais básicas de visualização em Excel.

---
