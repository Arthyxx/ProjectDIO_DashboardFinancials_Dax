# 📊 Power BI – Financials Dashboard
🚀 Desafio de Projeto DIO – Modelagem e Dashboard de Vendas

Este repositório contém o desenvolvimento completo do desafio de projeto da **DIO (Digital Innovation One)**, envolvendo a criação de um **modelo dimensional em estrela** no Power BI e a construção de um **dashboard analítico interativo** com base na base de dados *Financials*.

---

## 🧠 Objetivo do Projeto
O projeto teve como objetivo aplicar conceitos de modelagem dimensional, ETL no Power Query e DAX no Power BI, resultando em uma solução analítica capaz de responder perguntas como:

- Qual o total de vendas e lucro por produto?
- Qual a margem média e o percentual de desconto aplicado?
- Como estão as vendas por país e segmento?
- Quais produtos e faixas de desconto geram mais lucro?

---

## 🧩 Estrutura do Modelo (Star Schema)
### 📚 Tabelas Dimensionais
| Dimensão | Descrição |
|-----------|------------|
| D_Produtos | Informações dos produtos (nome, valores de venda e manufatura). |
| D_Descontos | Categorias de desconto e médias associadas. |
| D_Detalhes | País e segmento de atuação (Country × Segment). |
| D_Produtos_Detalhes | Detalhes agregados de preços e manufatura por produto. |

### 📦 Tabela Fato
| Fato | Descrição |
|------|------------|
| F_Vendas | Consolidado de vendas, lucros, descontos e unidades vendidas. |

---

## ⚙️ Processo de Construção (ETL + Modelagem)
1. **Importação dos dados** da planilha *Financials.xlsx* para o Power BI.  
2. **Criação da tabela de origem (`financials_origem`)** como base de referência.  
3. **Transformações no Power Query:**
   - Criação das dimensões e da tabela fato.
   - Utilização de operações de *Agrupar Por*, *Coluna Condicional* e *Mesclar Consultas*.
   - Criação de chaves substitutas (ID) com colunas de índice.
4. **Modelagem em Estrela:**
   - Relacionamentos 1:N das dimensões com a Fato (`D_Produtos`, `D_Descontos`, `D_Detalhes` → `F_Vendas`).  
   - Direção de filtro única e sem ambiguidade.

---

## 💡 Medidas e Funções DAX Principais
| Medida | Descrição / Fórmula |
|---------|----------------------|
| **Total Sales** | `SUM(F_Vendas[Sales])` |
| **Total Profit** | `SUM(F_Vendas[Profit])` |
| **Gross Sales** | `SUM(F_Vendas[Gross Sales])` |
| **Total Discounts** | `SUM(F_Vendas[Discounts])` |
| **Units Sold** | `SUM(F_Vendas[Units Sold])` |
| **Margem %** | `DIVIDE([Total Profit], [Total Sales])` |
| **Desconto %** | `DIVIDE([Total Discounts], [Gross Sales])` |
| **Ticket Médio** | `DIVIDE([Total Sales], [Units Sold])` |

---

## 📊 Painel Analítico – Power BI
### Página Única: Visão Geral
| Visual | Campos |
|---------|---------|
| 📋 Cartões | Total Sales, Total Profit, Units Sold, Margem %, Desconto % |
| 📈 Linha | Total Sales por Ano e Mês |
| 📊 Barras | Total Sales por Produto |
| 🧱 Colunas | Total Profit por Faixa de Desconto |
| 🥧 Rosca | Total Sales por Segmento |
| 🎛️ Filtros | Country, Segment |

---

## 🧠 Insights Principais
- Margem média de lucro: **14,2%**
- Desconto médio aplicado: **7,2%**
- Produto com maior volume de vendas: **Paseo**
- Segmento mais representativo: **Enterprise** (44% das vendas)
- País com maior receita total: **Estados Unidos**

---

## 🧰 Tecnologias Utilizadas
- Power BI Desktop (Power Query + DAX)
- Modelagem Dimensional (Star Schema)
- Ferramentas de visualização e storytelling de dados

---

## 📂 Estrutura do Repositório
```
📁 PowerBI_Financials_DIO/
 ┣ 📊 ProjectDIO_Dashboard_Ecommerce_DAX.pbix        # Relatório Power BI
 ┣ 📸 modelo_estrela.png               # Esquema em estrela do modelo
 ┗ 📘 README.md                        # Documentação do projeto
```

---

## 👨‍💻 Autor
**Arthur Gonçalves**  
Estudante de Ciência da Computação – Estácio  
Projeto desenvolvido como parte do Desafio de Projeto da DIO: *Power BI - Modelagem e Dashboard de Vendas*.

📎 [LinkedIn](https://www.linkedin.comin/arthur-gonçalves-3957a4233/) • [GitHub](https://github.com/Arthyxx)
